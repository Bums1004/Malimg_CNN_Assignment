# Malimg CNN Classification

CNN(Convolutional Neural Network)을 활용하여 악성코드 이미지를 25개 악성코드 패밀리로 분류하는 딥러닝 프로젝트입니다.

## 1. 프로젝트 개요

악성코드의 바이너리 데이터를 그레이스케일 이미지로 표현하면 패밀리별로 서로 다른 시각적 패턴이 나타날 수 있습니다. 본 프로젝트에서는 CNN이 이러한 패턴을 학습하여 악성코드 패밀리를 얼마나 정확하게 분류할 수 있는지 실험했습니다.

## 2. 기술 스택

- Python
- PyTorch
- CNN
- Google Colab
- CUDA

## 3. 데이터셋

Malimg 데이터셋을 사용했으며, 중복 데이터를 제거한 후 학습·검증·테스트 데이터로 분할했습니다.

| 구분 | 이미지 수 |
|---|---:|
| Training | 5,910 |
| Validation | 1,267 |
| Test | 1,267 |
| 합계 | 8,444 |

- 분류 클래스: 25개
- 이미지 형식: Grayscale

## 4. 모델 구조 및 학습

3개의 합성곱 계층을 기반으로 CNN 모델을 구성했습니다.

| 항목 | 설정 |
|---|---|
| Model | CNN |
| Optimizer | Adam |
| Learning Rate | 0.001 |
| Loss Function | CrossEntropyLoss |
| Epochs | 20 |

## 5. 실험 결과

**최종 테스트 정확도: 97.40%**

학습된 모델을 테스트 데이터에 적용하여 악성코드 패밀리 분류 성능을 평가했습니다.

## 6. 실행 방법

1. Google Colab에서 `malimg_cnn.ipynb`를 엽니다.
2. GPU 런타임을 설정합니다.
3. Malimg 데이터셋을 준비하고 노트북의 데이터 경로를 수정합니다.
4. 셀을 순서대로 실행합니다.

## 7. 프로젝트 파일

```text
Malimg-CNN-Classification/
├── README.md
├── malimg_cnn.ipynb
├── requirements.txt
└── results/
```

## 8. 한계점

본 프로젝트는 이미지 기반 악성코드 패밀리 분류 실험입니다. 새로운 악성코드의 악성 여부를 판별하거나 실제 실행 환경에서 탐지 성능을 검증한 것은 아닙니다.

## 9. 참고 자료

- Malimg 데이터셋
- PyTorch 공식 문서
