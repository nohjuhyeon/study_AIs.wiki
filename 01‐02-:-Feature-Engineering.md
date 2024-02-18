## 특징 공학
* 컴퓨터가 학습을 수행할 때, 일반화된 수식이 적절하게 도출이 될 수 있도록 데이터를 다듬는 기법
* 데이터에 대한 이해와 도메인 지식을 활용하여 적절한 특성을 공학적으로 추출하고 변형하여 모델의 일반화 능력을 향상시키는데 도움

## 결측값 처리
* 결측값을 다른 값으로 대치하여 데이터의 공백 없이 학습을 수행
* 제거
  * 결측값이 있는 모든 행 제거
* 대치
  * 연속형 데이터 -> 평균값 OR 중앙값
  * 범주형 데이터 -> 최빈값
  * 시계열 데이터 -> 보간법
  * 머신러닝 알고리즘을 이용한 대치 : KNN

## Scaling
* 연속형 데이터의 Scale을 맞추는 작업
### Standard Scaler
* 모든 숫자 데이터를 평균 0/표준편차 1
### Min Max Scaler
* 모든 숫자 데이터를 최소값 0/최대값 1
### Robust Scaler
* 모든 숫자 데이터를 중앙값 0/IQR 1

## Encoding 
* 범주형 데이터를 연속형 숫자 데이터로 변환

### Label Encoding 
* 범주형 데이터의 각 항목을 정수로 변환

### One Hot Encoding
* 항목만큼 벡터화

## Cross Validation(교차 검증)
* 모든 학습 데이터를 교차로 바꿔 나가며 학습 수행

## Hyper Parameter Tuning
* 데이터를 학습할 때 알고리즘에 의해 발생하는 구조들을 사용자가 통제

### Hyper Parameter
* 알고리즘 내 수학 구조 /학습을 수행하면서 발생하는 구조
* Random Search : Random으로 부여해 가장 적절한 것 찾는 방법 
* Grid Search : 사용자가 사전에 지정한 방법대로 부여하여 해 찾는 방법

## Imbalanced Data Sampling
* 분류모델에서 Dataset 비율이 차이나는 경우, 항목 빈도수가 많거나 적은 쪽으로 비율 맞추어 학습하는 기법

### Under Sampling
* 데이터의 비율이 적은 쪽으로 한쪽의 데이터를 줄여주는 기법
* Random Under Sampling / Tomek's Link / KNN ....)

### Over Sampling
* 데이터의 비율이 많은 쪽으로 한쪽의 데이터를 늘려주는 기법
* Random Over Sampling / SMOTE / ADASYN ...
