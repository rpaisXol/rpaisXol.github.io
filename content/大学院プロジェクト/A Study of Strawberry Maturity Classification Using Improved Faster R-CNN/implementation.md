---
title: "02. Faster R-CNN과 DenseNet-121로 논문 구현하기"
description: "LabelMe 변환부터 모델 학습, 전체 평가, n8n 실행까지의 Python 구현"
tags:
  - PyTorch
  - Computer-Vision
  - n8n
---

원본 사진에서 딸기 위치를 찾고, 그 박스를 원본에서 잘라 일곱 성숙 단계 중 하나로 분류하는 프로그램을 구현했다. 이 글은 데이터 준비부터 실제 예측 결과를 저장하는 단계까지 이어서 설명한다. 코드 블록은 프로젝트의 핵심 부분을 발췌하거나 동작을 설명할 수 있게 줄인 예제다. [논문과 그래프 해설](https://rpaisxol.github.io/%E5%A4%A7%E5%AD%A6%E9%99%A2%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88/a-study-of-strawberry-maturity-classification-using-improved-faster-r-cnn/)

## 1. LabelMe 데이터 준비와 673개 라벨 복구

### 원본 라벨에서 찾은 문제

[KGCV_Strawberry 데이터셋](https://doi.org/10.5281/zenodo.10957909)은 사진과 LabelMe JSON을 함께 제공한다. `random`과 `tagged`를 합칠 때 뒤에 수치가 붙은 라벨은 쉼표 앞의 성숙도 이름만 써야 한다.

초기 변환 코드는 `small green`을 처리했지만 원본의 `small g`는 건너뛰었다. 원본과 변환 후의 클래스별 개수를 비교하자 **소형 녹색 딸기 673개가 모두 빠져 있었다.** 그 결과 분류기는 그 클래스를 한 번도 보지 못했고, 탐지기는 해당 위치를 정답 박스 없이 학습했다.

~~~python
from data_prepare import MATURITY_LABEL_MAP, parse_label

raw_label = "small g, 8.84, 7.62, 0.4"
name = parse_label(raw_label)
if name not in MATURITY_LABEL_MAP:
    raise ValueError(f"지원하지 않는 성숙도 라벨: {raw_label}")

assert name == "small g"
assert MATURITY_LABEL_MAP[name] == 1
~~~

라벨 별칭은 같은 ID를 쓰게 하고, 알 수 없는 라벨은 오류로 처리했다. 변환에 문제가 생기면 클래스 카운트가 정상처럼 보이는 상태로 학습이 진행되는 일을 막을 수 있다.

### 한 박스에서 두 학습 입력 만들기

LabelMe 사각형은 모서리 두 점을 기록한다. 두 점을 정렬하고 사진 경계로 제한한 뒤, 탐지용 COCO JSON에는 `[x, y, w, h]`를 넣는다. 원본의 같은 영역을 잘라 분류용 JPEG 패치로 저장하고 `labels.csv`에 원본 이미지 ID를 함께 기록한다.

~~~python
def labelme_rectangle(points, width, height):
    (ax, ay), (bx, by) = points
    x1, x2 = sorted((ax, bx))
    y1, y2 = sorted((ay, by))
    x1, x2 = (max(0, min(x, width)) for x in (x1, x2))
    y1, y2 = (max(0, min(y, height)) for y in (y1, y2))
    if x2 <= x1 or y2 <= y1:
        return None
    return [x1, y1, x2 - x1, y2 - y1]
~~~

이 예제는 `convert_single_dataset`에 들어 있는 좌표 변환을 함수로 줄여 쓴 것이다. 변환 결과는 사진 1,477장과 유효 박스 3,992개였다. 원본 사각형 3,997개 중 경계 적용 후 면적이 0인 5개를 제외했다.

### 사진 단위로 학습과 검증 나누기

한 사진을 잘라 만든 패치를 임의로 섞으면 같은 배경과 조명이 학습과 검증에 동시에 들어갈 수 있다. 원본 사진을 먼저 나누고, 바이트가 완전히 같은 사진은 같은 그룹에 배정했다. 탐지와 분류는 `splits.json`을 공유한다.

~~~python
import pandas as pd
from training_utils import load_splits

splits = load_splits("dataset_prepared_v2/combined_annotations.json", seed=42)
patches = pd.read_csv("dataset_prepared_v2/labels.csv")
train_rows = patches[patches.image_id.isin(splits["train"])]
val_rows = patches[patches.image_id.isin(splits["val"])]

assert set(train_rows.image_id).isdisjoint(val_rows.image_id)
assert set(train_rows.maturity_class) == set(range(7))
~~~

학습 1,033장, 검증 222장, 테스트 222장이다. 이 분할은 원본 사진과 동일 파일을 기준으로 한다. 촬영 날짜가 다른 같은 식물까지 분리한 일반화 실험을 하려면 식물 ID나 촬영 세션을 기준으로 묶어야 한다.

## 2. 딸기 탐지기와 성숙도 분류기 연결

### 탐지기에서 박스 구하기

torchvision의 MobileNetV3-Large FPN Faster R-CNN을 사용했다. 모델은 기본적으로 MultiScaleRoIAlign을 사용하므로 후보 박스의 특징을 읽는 연산을 따로 작성할 필요가 없었다. 사전학습 가중치를 불러온 뒤 COCO 클래스 대신 배경과 딸기를 출력하도록 ROI 헤드를 바꿨다.

~~~python
from torchvision.models.detection import fasterrcnn_mobilenet_v3_large_fpn
from torchvision.models.detection.faster_rcnn import FastRCNNPredictor

model = fasterrcnn_mobilenet_v3_large_fpn(weights="DEFAULT", weights_backbone=None)
box_features = model.roi_heads.box_predictor.cls_score.in_features
model.roi_heads.box_predictor = FastRCNNPredictor(box_features, num_classes=2)
~~~

Dataset은 COCO 박스의 너비와 높이를 더해 torchvision이 받는 `[x1, y1, x2, y2]` 형태로 바꾼다. 학습에서 사진을 좌우 반전하는 경우에는 좌표도 함께 변환한다. 반전 전 왼쪽과 오른쪽 좌표를 동시에 보존해야 한다.

~~~python
# boxes는 [N, 4] 형태의 float32 텐서다.
boxes[:, [0, 2]] = image_width - boxes[:, [2, 0]]
~~~

### DenseNet-121에 열매 패치 넣기

DenseNet-121의 ImageNet 사전학습 가중치를 이용하고 마지막 선형층을 7개 출력으로 바꿨다. 입력 패치는 224×224 RGB로 바꾸고 ImageNet 통계로 정규화한다.

~~~python
from torch import nn
from torchvision.models import DenseNet121_Weights, densenet121

classifier = densenet121(weights=DenseNet121_Weights.DEFAULT)
classifier.classifier = nn.Linear(classifier.classifier.in_features, 7)
~~~

분류 학습은 정답 박스에서 자른 패치로 시작한다. 추론에서는 탐지기가 예측한 박스를 사용하므로 작게 잘리거나 주변 잎이 포함될 수 있다. 이 차이를 재현하기 위해 정답 박스 분류 점수와 전체 파이프라인 점수를 각각 기록했다.

추론 구현에서는 패치 좌표를 이미지 경계 안으로 제한하고 최대 16개씩 분류한다. 분류를 모두 끝낸 다음 복사한 이미지 위에 박스를 그린다. 예측 박스가 겹칠 때 먼저 그린 박스의 색이 뒤 패치에 섞이는 문제를 이 순서로 해결했다.

~~~python
from dataset import get_classification_transform
from inference import classify_boxes

# original은 그리기 전 PIL RGB 이미지, boxes는 원본 좌표의 [N, 4] 텐서다.
crops, probabilities = classify_boxes(
    original, boxes, classifier, device, get_classification_transform()
)
confidence, labels = probabilities.max(dim=1)
canvas = original.copy()
~~~

## 3. 학습 오류 해결과 최적 가중치 선택

### 탐지 학습이 끝난 뒤 분류기가 멈췄다

첫 실행에서는 Faster R-CNN이 학습을 마쳤지만 DenseNet 학습 시작 단계에서 `ReduceLROnPlateau`가 `verbose` 인자를 받지 않는다는 오류가 났다. 실행 명령과 일부 오래된 Python 함수의 인자도 맞지 않았다. 호출부와 시그니처에 `accum_steps`, `use_amp`를 맞추고, 현재 API에서 지원하는 인자만 스케줄러에 넘겼다. 학습률은 에폭 기록에 직접 남겼다. [PyTorch 스케줄러 문서](https://docs.pytorch.org/docs/stable/generated/torch.optim.lr_scheduler.ReduceLROnPlateau.html)

~~~python
import torch

optimizer = torch.optim.AdamW(classifier.parameters(), lr=1e-4)
scheduler = torch.optim.lr_scheduler.ReduceLROnPlateau(
    optimizer, mode="max", factor=0.5, patience=3
)

# 검증이 끝난 뒤의 코드
scheduler.step(val_metrics["macro_f1"])
learning_rate = optimizer.param_groups[0]["lr"]
~~~

### 메모리에 맞는 배치를 쓰고 손실을 누적하기

탐지 입력은 사진 한 장이 크기 때문에 작은 배치로 순전파한다. CUDA에서는 AMP를 사용하고, 메모리에 들어가는 배치를 여러 번 누적한 뒤 optimizer step을 호출했다. 배치마다 샘플 수가 다를 수 있으므로 평균 손실에 해당 배치의 샘플 수를 곱해 역전파한 다음, optimizer step 전에 실제로 누적된 샘플 수로 gradient를 나눴다. 이렇게 하면 끝부분 배치가 짧을 때도 샘플 기준으로 정규화된다.

~~~python
from training_utils import optimizer_step

sample_count = len(images)
with torch.autocast(device_type=device.type, enabled=use_amp):
    loss = sum(model(images, targets).values())

scaler.scale(loss * sample_count).backward()
window_samples += sample_count

if (step + 1) % accum_steps == 0 or step + 1 == len(loader):
    optimizer_step(model, optimizer, scaler, window_samples)
    window_samples = 0
~~~

`optimizer_step`에서 AMP scale을 먼저 풀고, 누적 샘플 수로 나눈 후 gradient clipping과 파라미터 갱신을 수행한다. 이 코드는 탐지 학습 루프의 핵심 부분이다.

탐지기는 SGD로, 분류기는 AdamW로 학습했다. 탐지기에는 학습률 warmup 이후 단계적으로 감소시키는 스케줄을 적용했다. 분류기에서만 plateau 스케줄러를 사용했다. 각 에폭의 기록을 JSON으로 저장하고 검증 AP50:95가 가장 높은 탐지 가중치와 검증 macro F1이 가장 높은 분류 가중치를 각각 저장했다. 이번 실험의 최적 에폭은 탐지 13, 분류 23이었다.

## 4. 위치와 성숙도를 함께 평가하기

`evaluation.py`에서는 탐지 전용 AP, 정답 패치 분류, 전체 파이프라인을 측정한다. 전체 평가에서는 탐지 점수와 최대 성숙도 확률을 곱해 예측을 정렬한다. 클래스별로 점수순 예측을 확인하며 같은 사진에서 아직 사용되지 않은 GT 박스 중 IoU가 가장 높은 박스에 연결한다.

~~~python
from torchvision.ops import box_iou

# prediction은 길이 4의 박스, gt_boxes는 같은 이미지의 해당 클래스 박스다.
ious = box_iou(prediction.reshape(1, 4), gt_boxes)[0]
available = [
    (float(iou), index)
    for index, iou in enumerate(ious)
    if index not in matched and float(iou) >= iou_threshold
]
best_match = max(available, default=None)
if best_match is not None:
    matched.add(best_match[1])
~~~

매칭 결과를 누적해 precision과 recall을 구하고 101개 recall 지점에서 보간한 AP를 기록한다. AP50과 AP50:95는 같은 예측 목록에 서로 다른 IoU 기준을 적용해 계산한다. 진단용 혼동행렬은 위치를 먼저 매칭하고, 클래스가 틀리면 비대각선에 기록한다. 대응되는 예측과 정답이 없는 경우는 각각 마지막 열과 행에 넣었다.

### 처음 실행할 때

Torch와 torchvision이 설치된 프로젝트 루트에서 작은 실행으로 파일이 정상 생성되는지 확인한다. 다음 예제는 연습용 경로에 두 모델을 1에폭씩 학습한다. 평가 설정과 학습 규모를 고른 뒤 테스트 세트로 최종 성능을 보고한다.

~~~powershell
python main.py train_all --output_dir dataset_practice --save_dir checkpoints_practice --det_epochs 1 --cls_epochs 1 --no_xlsx
python main.py evaluate --split val --anno_file dataset_practice/combined_annotations.json --det_weights checkpoints_practice/best_detection_model.pth --cls_weights checkpoints_practice/best_classification_model.pth --output reports/practice/evaluation.json --no_xlsx
~~~

`--no_xlsx`로 Excel 내보내기를 건너뛰어도 평가 JSON과 그래프, CSV는 저장된다. 기존 30에폭 실험을 확인하려면 `checkpoints_practice` 대신 `checkpoints_v2`의 최적 가중치를 사용한다.

## 5. n8n에서 평가와 예측 이미지 저장

### n8n과 Python이 맡는 역할

n8n은 시작점과 각 단계의 순서를 관리한다. 모델 학습과 실제 예측은 Python CLI가 수행한다. `workflow/run_stage.py`가 세 단계의 인자를 정하고, 같은 실행 ID 아래에 로그와 산출물을 저장한다. 실패한 단계에서 반환 코드가 0이 아니면 뒤 노드는 실행되지 않는다.

~~~python
import subprocess
import sys

# run_stage.py의 호출 방식을 간단히 옮긴 예제
args = [
    sys.executable, "-X", "utf8", "main.py", "inference",
    "--image", source_image,
    "--det_weights", detection_checkpoint,
    "--cls_weights", classification_checkpoint,
    "--threshold", ".001",
    "--maturity_threshold", "0.5",
    "--output", output_png,
]
subprocess.run(args, cwd=project_root, check=True)
~~~

n8n에서는 Manual Trigger가 다음 세 Execute Command 노드를 차례로 실행한다. 첫 노드가 분할과 가중치를 확인한다. 두 번째 노드가 평가 JSON, 그래프, CSV, Excel을 저장한다. 마지막 노드가 사진 한 장을 추론해 PNG를 저장한다. 별도의 학습을 선택한 경우에만 첫 단계에서 `train_all`을 실행한다. 이 구성은 n8n과 CUDA 환경을 같은 Windows 호스트에서 실행할 때 사용했다. [Execute Command 노드 문서](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.executecommand)

`workflow/strawberry_maturity.n8n.json`을 가져온 뒤 `workflow/config.json`에서 분할과 입력 사진을 선택한다. 기본값은 검증 분할과 기존 최적 체크포인트다. 각 실행은 `reports/n8n/` 아래에 평가 JSON, 그래프·CSV·Excel 보고서와 `maturity_prediction.png`를 저장한다. 전체 실행이 실패하면 해당 단계 로그에서 Python 오류를 확인할 수 있다.

[논문과 그래프 해설로 돌아가기](https://rpaisxol.github.io/%E5%A4%A7%E5%AD%A6%E9%99%A2%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88/a-study-of-strawberry-maturity-classification-using-improved-faster-r-cnn/)
