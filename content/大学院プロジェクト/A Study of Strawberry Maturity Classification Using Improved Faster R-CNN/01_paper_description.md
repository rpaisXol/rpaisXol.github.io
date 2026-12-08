---
title: 01. 논문 설명
description: 논문에 대한 설명 및 요약
created: 2024-08-31
---
## **Abstract**

- 본 논문에서는 딸기의 성숙도를 효과적으로 분류하기 위해 기존 Faster-RCNN의 구조를 개선한 객체 탐지 모델을 제안한다.
- 기존 Faster R-CNN의 Backbone을 MobileNetV3-Large로 교체하여 모델을 경량화하고, Rol Pooling 대신 Rol Align을 적용하여 객체 공간의 정보를 더욱 정확하게 추출
- 공개되어 있는 KGCV_Strawberry 데이터셋을 사용하여 실험을 수행하였으며, 성능 평가를 위해 정밀도(precision), 재현율(recall), F1 점수, 그리고 평균 정밀도(mAP)를 측정하였습니다. 
- 실험 결과, 제안된 모델은 모든 클래스에 대해 평균 정밀도 71.35%, 재현율 71.07%, F1 점수 71.21%를 기록하였습니다. 
- 제안된 모델의 처리 속도는 27.6543ms로, 기존 ResNet 기반 모델들보다 약 2ms 더 빠릅니다.
- 실험 결과, 기존 ResNet 기반 모델과 비교하여 탐지 성능의 저하를 최소화하면서 추론 속도를 개선하였습니다.

## Introduction

- 딸기 재배 과정에서 성숙도를 정확하게 판단하는 것은 수확 시기를 결정하고 농산물의 품질을 유지하는 데 중요한 요소이다.

- 그러나 기존의 딸기 수확 및 성숙도 판단은 대부분 작업자의 육안 검사에 의존하기 때문에 많은 노동력과 시간이 필요하며, 작업자의 판단에 따라 결과가 달라질 수 있다.

- 이를 해결하기 위해 Computer Vision과 Deep Learning을 활용한 자동화된 딸기 탐지 및 성숙도 분류 기술이 필요하다.

- 특히 스마트팜 환경에서 모바일 및 임베디드 디바이스에 객체 탐지 모델을 적용하기 위해서는 높은 탐지 정확도뿐만 아니라 빠른 추론 속도와 낮은 연산 비용이 요구된다.

본 연구의 목적은 다음과 같다.
1. 딸기의 위치 및 성숙도 자동 분류
2. MobileNetV3-Large를 활용한 Faster R-CNN 모델 경량화
3. Rol Align을 활용한 공간 정보 손실 최소화
4. 탐지 성능과 추론 속도 사이 trade-off

## Background Theory

### Faster R-CNN

- Faster R-CNN은 객체가 존재할 가능성이 높은 영역을 먼저 탐색하고, 해당 영역에 대한 객체 분류와 위치 예측을 수행하는 Two-Stage Object Detection 모델

![[01_paper_description-1796694192266.webp]]

Faster R-CNN은 다음과 같은 구성 요소로 이루어진다.

| 구성 요소       | 역할                               |
| ----------- | -------------------------------- |
| Backbone    | 입력 이미지에서 특징 추출                   |
| Feature Map | 이미지의 공간적·의미적 특징 표현               |
| RPN         | 객체가 존재할 가능성이 높은 후보 영역 생성         |
| RoI Pooling | 크기가 서로 다른 후보 영역을 고정된 크기의 특징으로 변환 |
| Class       | 객체의 클래스 예측                       |
| Corrdinates | 객체의 위치 및 크기 보정                   |
- Faster R-CNN의 핵심은 RPN(Region Proposal Network)이다.
- 기존 R-CNN 계열에서 외부 알고리즘을 통해 수행하던 후보 영역 생성을 신경망 내부에서 처리함으로써 객체 탐지의 효율성을 향상
- 본 연구에서는 이러한 문제를 개선하기 위해서 Backbone과 Rol 연산을 변경하였다.

## **Experiment and Methods**

### Image Acquisition

- 본 연구에서는 딸기 객체 탐지 및 성숙도 분류 위해서 공개 데이터셋인 KGCV_Strawberry를 사용
- 전체 이미지 숫자는 1,477장, 딸기의 클래스는 7단계 성숙도(`Flower`, `Small Green`, `Green`, `White`, `Turning Red`, `Red`, `Overripe`)로 구분
- Flower는 개화 단계, Small Green은 초기 열매, Green은 녹색 열매, White은 백색 열매, Turning Red는 착색 단계, Red는 완숙 단계, Overripe은 과숙 단계

### **Proposed Method**

### Fruit Maturity Classification Framework

본 연구에선 제안한 딸기 성숙도 분류 프레임워크는 크게 두 개의 네트워크로 구성된다.
- Detection Netowrk: Imrproed Faster R-CNN 기반 딸기 탐지
- Train Estimation Network: DenseNet-121 기반 딸기 성숙도 분류
- 본 논문에서는 딸기의 성숙도를 분석하기 위한 프레임워크를 제안

![[01_paper_description-1796698021887.webp]]

프레임워크는 두 가지 주요 네트워크로 구성된다.

1. **Detection Network**
- Improved Faster R-CNN을 이용하여 입력 이미지에 존재하는 개별 딸기의 위치를 탐지하고 Bounding Box를 생성
- 생성된 Bounding Box의 좌표를 이용하여 원본 이미지에서 개별 딸기 영역을 잘라냄
- 이렇게 추출된 이미지를 Fruit Image Patch라고 함

1. **Trait Estimation Network**
- 추출된 Fruit Image Patch를 DenseNet-121의 입력으로 사용하여 딸기 성숙도를 분류
- DenseNet은 이전 계층의 특징을 이후 계층에서 재사용하는 Dense Connection 구조를 사용
- 이를 통해 여러 계층에서 추출한 특징을 활용
- 이처럼 객체 탐지와 성숙도 분류를 별도의 네트워크로 구성해 개별 딸기에 대한 분석 수행

### **Improved Faster R-CNN**

![[01_paper_description-1796708124042.webp]]

**(1) MobileNetV3-Large**

- 기존 ResNet50 기반 Backbone을 MobileNetV3-Large로 교체

- MobileNetV3-Large는 모바일 및 임베디드 환경에서 효율적인 연산을 수행할 수 있도록 설계된 경량 CNN 아키텍처

MobileNetV3-Large은 다음과 같은 구성 요소로 이루어진다.

|기술|설명|
|---|---|
|Depthwise Separable Convolution|공간적 특징 추출과 채널 간 특징 결합을 분리하여 연산량 감소|
|Inverted Residual|채널 확장 및 축소를 통해 효율적으로 특징 추출|
|Linear Bottleneck|채널 축소 과정에서 비선형 활성화에 의한 정보 손실 방지|
|Squeeze-and-Excitation|중요도가 높은 채널의 특징을 강조|
|Hard-Swish|연산 효율을 고려한 비선형 활성화 함수|
- Depthwise Separable Convolution은 일반적인 Convolution 연산을 Depthwise Convolution과 Pointwise Convolution으로 분리하는 방식이다.

- 이러한 구조를 활용함으로써 제한된 컴퓨팅 자원을 가진 디바이스에서도 효율적인 특징 추출을 수행

**(2) RoI Align**

- 기존 Faster R-CNN의 Rol Pooling은 크기가 서로 다른 후보 영역을 일정한 크기의 Feature Map으로 변환하는 과정에서 좌표를 정수 단위로 양자화

- 이 과정에서 실제 객체의 위치와 추출된 특징 영역 사이에 오차가 발생하는데, 이를 공간적 불일치(Spatial Misalignment)라고 함

- Rol Align은 이러한 문제를 해결하기 위해 좌표를 정수로 변환하지 않고, 쌍선형 보간법(Bilinear Interpolation)을 사용하여 실수 좌표의 특징 값을 계산

두 개를 비교한 표는 다음과 같다.

| 구분                     | RoI Pooling   | RoI Align    |
| ---------------------- | ------------- | ------------ |
| 좌표 처리                  | 정수 좌표로 양자화    | 실수 좌표 유지     |
| Bilinear Interpolation | 사용하지 않음       | 사용           |
| 공간 정보 손실               | 발생 가능         | 상대적으로 적음     |
| 객체 위치 정렬               | 오차 발생 가능      | 보다 정밀한 정렬    |
| 작은 객체 탐지               | 양자화 오차의 영향이 큼 | 양자화 오차 완화 가능 |

- 이미지 내에서 작은 영역을 차지하는 객체는 좌표 양자화에 따른 상대적인 정보 손실이 큼
- 본 논문에서는 Rol Align을 적용하여 객체의 공간 정보를 더 정확하게 유지

### **Evaluation Metrics**

- 객체 탐지 모델의 성능을 평가하기 위해 Precision, F1 Score, mAP@0.5 및 mAP@0.5:0.95를 사용
- 객체 탐지의 결과를 다음과 같이 구분

| 용어                  | 설명                           |
| ------------------- | ---------------------------- |
| TP (True Positive)  | 실제 딸기를 올바르게 탐지한 경우           |
| FP (False Positive) | 배경을 딸기로 탐지하거나 잘못된 탐지로 판단된 경우 |
| FN (False Negative) | 실제 존재하는 딸기를 탐지하지 못한 경우       |
| TN (True Positive)  |                              |

**(1) Precision**

모델이 탐지한 객체 중 실제 객체를 올바르게 탐지한 비율이다.

$$
Precision=\frac{TP}{TP+FP}
$$

Precision이 높을수록 잘못된 탐지가 적다는 것을 의미한다.


**(2) Recall**

실제로 존재하는 객체 중 모델이 올바르게 탐지한 비율이다.

$$
Recall=\frac{TP}{TP+FN}
$$

Recall이 높을수록 놓치는 객체가 적다는 것을 의미한다.

**(3) F1 Score**

Precision과 Recall의 조화평균으로, 두 평가 지표를 종합적으로 평가한다.

$$
F1=2\times\frac{Precision\times Recall} {Precision+Recall}
$$


**(4) mAP (Mean Average Precision)**

각 클래스에 대한 Precision-Recall Curve를 기반으로 AP(Average Precision)를 계산하고, 
이를 전체 클래스에 대해 평균한 값이다.

$$
mAP=\frac{1}{N}\sum_{i=1}^{N}AP_i
$$

여기서 N은 전체 클래스의 수이며, AP는 i번째 클래스의 AP를 의미한다.

| 평가 지표          | 설명                                                     |
| -------------- | ------------------------------------------------------ |
| `mAP@0.5`      | IoU Threshold가 0.5일 때의 mAP                             |
| `mAP@0.5:0.95` | IoU Threshold를 0.5부터 0.95까지 0.05 간격으로 변경하여 계산한 mAP의 평균 |

mAP@0.5:0.95는 보다 높은 IoU 기준까지 포함하기 때문에 객체 탐지 및 위치 예측 성능을 더욱 엄격하게 평가한다.

## Result

### **Strawberry Classification Maturity Stage**

제안한 모델의 성능을 평가하기 위해 RResNet18, ResNet34, ResNet50, ResNet101 기반의 Faster R-CNN과 제안 된 모델과 비교 실험을 수행하였다.

![[01_paper_description-1796717401434.webp]]

**(1) Detection Performance**

- 실험 결과, ResNet101 기반의 Faster R-CNN이 가장 높은 탐지 성능을 나타냈다.
- 제안 된 모델은 ResNet50 기반 모델과 비교하였을 때 mAP@0.5는 2.5%p 감소하였지만, Recall과 F1 Score에서는 소폭 높은 성능을 나타냈다.
- 이는 경량 Backbone을 사용하면서도 기존 모델과 비교적 유사한 탐지 성능을 유지하였다는 것을 의미한다.

**(2) Inference Speed**

- 제안 모델은 27.6543ms의 추론 시간을 기록하여 비교 대상 중 가장 빠른 추론 속도를 나타냈다.
- 특히 ResNet50 기반 모델과 비교하여 약 2.52ms의 추론 시간 감소를 달성하였다.

**(3) Performance and Speed Trade-off**

- 객체 탐지 모델의 성능을 개선하는 과정에서는 일반적으로 탐지 정확도와 연산 비용 사이에 Trade-off가 발생한다.
- 본 연구에서는 탐지 정확도를 최대화하는 것보다 **탐지 성능의 저하를 최소화하면서 추론 시간을 감소시키는 것**에 초점을 맞추었다.
- 따라서 제안 모델이 모든 평가 지표에서 가장 우수한 것은 아니지만, 경량화 목적에 부합하는 실험 결과를 보여주었다.

## **Conclusion**

- 본 연구에서는 딸기의 성숙도를 효과적으로 분류하기 위해 MobileNetV3-Large와 RoI Align을 적용한 Improved Faster R-CNN 모델을 제안하였다.

- MobileNetV3-Large를 통해 효율적인 특징 추출을 수행하고, RoI Align을 통해 객체의 공간 정보 손실을 최소화하고자 하였다.

- 실험 결과, 기존 ResNet 기반의 Faster R-CNN과 비교하여 탐지 성능의 저하를 최소화하면서 추론 시간을 감소시킬 수 있었다.


향후 연구에서는 다음과 같은 방향으로 모델을 개선할 수 있다.
- 다양한 임베디드 및 모바일 디바이스에서 추론 성능 검증
- 모델의 추가적인 경량화 및 최적화
- 다양한 촬영 환경에서 모델의 일반화 성능 개선
- 다른 품종의 딸기 및 농작물에 대한 적용 가능성 검증
