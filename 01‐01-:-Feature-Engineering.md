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
### 1. Standard Scaler
* 모든 숫자 데이터를 평균 0/표준편차 1

<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|from sklearn.preprocessing import StandardScaler | StandardScaler 불러오기||
|standardScaler.fit(DataFrame[ ['column_name'] ])|data 학습시키기|데이터의 평균과 표준편차 기록<br>Series의 경우 1차원 배열이기 때문에 <br>Series_name.values.reshape(-1,1)로 넣어줘야 함|
|standardScaler.transform(DataFrame[ ['column_name'] ])|데이터 정규화시키기|Series의 경우 1차원 배열이기 때문에 <br>Series_name.values.reshape(-1,1)로 넣어줘야 함|
</details>

### 2. Min Max Scaler
* 모든 숫자 데이터를 최소값 0/최대값 1

<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|from sklearn.preprocessing import MinMaxScaler|MinMaxScaler 불러오기||
|minMaxScaler.fit(DataFrame[ ['column_name'] ])|data 학습시키기|데이터의 최솟값과 최댓값 기록<br>Series의 경우 1차원 배열이기 때문에 <br>Series_name.values.reshape(-1,1)로 넣어줘야 함|
|minMaxScaler.transform(DataFrame[ ['column_name'] ])|데이터 정규화시키기|Series의 경우 1차원 배열이기 때문에 <br>Series_name.values.reshape(-1,1)로 넣어줘야 함|
</details>

### 3. Robust Scaler
* 모든 숫자 데이터를 중앙값 0/IQR 1
* 이상치가 많은 데이터 셋에서 사용

<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|from sklearn.preprocessing import RobustScaler |RobustScaler 불러오기||
|robustScaler.fit(DataFrame[ ['column_name'] ])|data 학습시키기|데이터의 중앙값과 IQR 기록<br>Series의 경우 1차원 배열이기 때문에 <br>Series_name.values.reshape(-1,1)로 넣어줘야 함|
|robustScaler.transform(DataFrame[ ['column_name'] ])|데이터 정규화시키기|Series의 경우 1차원 배열이기 때문에 <br>Series_name.values.reshape(-1,1)로 넣어줘야 함|
</details>

## Encoding 
* 범주형 데이터를 연속형 숫자 데이터로 변환

### 1. Label Encoding 
* 범주형 데이터의 각 항목을 정수로 변환
* 범주 간의 순서나 관계를 고려하는 경우에 사용될 수 있음

<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|from sklearn.preprocessing import LabelEncoder |LabelEncoder 불러오기||
|labelEncoder.fit(DataFrame['column_name'])|인코딩할 column 학습하기||
|labelEncoder.transform(DataFrame['column_name'])|데이터 인코딩하기||
|labelEncoder.classes_|인코딩한 카테고리 목록 보기||
|labelEncoder.get_feature_names_out()|인코딩된 특성의 이름 목록 보기||
|labelEncoder.transform(DataFrame['column_name']).toarray()|인코딩한 데이터를 배열 형태로 변환|
|pd.DataFrame(data = encoder_array,columns = labelEncoder.get_features_names_out()|인코딩한 데이터 데이터 프레임으로 변환|
</details>

### 2. One Hot Encoding
* 항목만큼 벡터화
* 범주 간의 순서나 관계를 고려하지 않고 각 범주를 독립적으로 다루고자 할 때 사용될 수 있음

<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|from sklearn.preprocessing import OneHotEncoder|OneHotEncoder 불러오기||
|oneHotEncoder.fit(DataFrame[ ['column_name'] ])|인코딩할 column 학습하기||
|oneHotEncoder.transform(DataFrame[ ['column_name'] ])|데이터 인코딩하기||
|oneHotEncoder.categories_|인코딩한 카테고리 목록 보기||
|oneHotEncoder.get_feature_names_out()|인코딩된 특성의 이름 목록 보기||
|oneHotEncoder.transform(DataFrame[ ['column_name'] ]).toarray()|인코딩한 데이터를 배열 형태로 변환|
|pd.DataFrame(data = encoder_array,columns = oneHotEncoder.get_features_names_out()|인코딩한 데이터 데이터 프레임으로 변환|
</details>

## Cross Validation(교차 검증)
* 모든 학습 데이터를 교차로 바꿔 나가며 학습 수행
* 모델의 성능을 평가하고 일반화 성능을 추정하기 위해 사용되는 기법
### 1. GridSearchCV
* 머신러닝 모델에서 하이퍼파라미터 튜닝을 자동화하기 위해 사용되는 도구
* 주어진 하이퍼파라미터 그리드(grid)에서 가능한 모든 조합을 시도하여 최적의 조합을 찾음
* 먼저, 사용자가 지정한 하이퍼파라미터 그리드에서 가능한 모든 조합을 생성
* 그런 다음, 각 조합에 대해 교차 검증을 수행하여 모델의 성능을 평가
* 모든 조합에 대한 성능 평가가 완료되면, 최적의 조합과 그에 해당하는 모델을 반환
* 사용자는 수동으로 하이퍼파라미터를 조합하고 모델을 훈련시키는 번거로움을 덜 수 있음
* 또한, 모든 가능한 조합을 시도하기 때문에 최적의 조합을 찾을 확률이 높아짐
* 그러나 그리드의 크기가 커질수록 계산 비용이 증가하므로 주의

<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|from sklearn.model_selection import GridSearchCV|GridSearchCV 불러오기||
|GridSearchCV(estimator_model,hyper_parameters, scoring = scoring, cv=int)|가능한 모든 하이퍼파라미터 조합에 대해 교차 검증을 수행하여 최적의 조합 찾기| estimator_model : 하이퍼파라미터를 튜닝하고자 하는 모델 객체<br> hyper_parameters : 하이퍼파라미터 그리드, 딕셔너리 형태로 전달 <br> scoring : 모델의 성능을 평가하기 위한 지표 <br> cv : 교차 검증을 위한 폴드 수|
|from sklearn.metrics import  make_scorer<br>make_scorer(scoring_params)|사용자 정의 평가 지표 생성|
|grid_model.best_params_|최적의 조합|
|grid_model.best_estimator_|최적의 조합에 해당하는 모델|
|grid_model.scorer_|GridSearchCV 객체에서 사용된 평가 지표|
</details>

## Hyper Parameter Tuning
* 데이터를 학습할 때 알고리즘에 의해 발생하는 구조들을 사용자가 통제
### Hyper Parameter
* 알고리즘 내 수학 구조 /학습을 수행하면서 발생하는 구조
* Random Search : Random으로 부여해 가장 적절한 것 찾는 방법 
* Grid Search : 사용자가 사전에 지정한 방법대로 부여하여 해 찾는 방법

## Imbalanced Data Sampling
* 분류모델에서 Dataset 비율이 차이나는 경우, 항목 빈도수가 많거나 적은 쪽으로 비율 맞추어 학습하는 기법

### 1. Under Sampling
* 데이터의 비율이 적은 쪽으로 한쪽의 데이터를 줄여주는 기법
* Random Under Sampling / Tomek's Link / KNN ....)

<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|from imblearn.under_sampling import NearMiss|NearMiss 함수 불러오기||
|NearMiss(sampling_strategy=0.8)|NearMiss 객체 설정하기|sampling_stategy : 소수 클래스의 샘플 수와 다수 클래스의 샘플 수의 비율|
|underSampling.fit_resample(imbalance_features, imbalance_target)|sampling 실행하기|
</details>

### 2. Over Sampling
* 데이터의 비율이 많은 쪽으로 한쪽의 데이터를 늘려주는 기법
* Random Over Sampling / SMOTE / ADASYN ...
* SMOTE
  * 소수 클래스의 샘플을 합성하여 데이터의 균형을 맞추는 방법
  * 소수 클래스의 샘플을 증강시키는 것만을 수행하므로, 다수 클래스의 샘플은 변경되지 않음

<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|from imblearn.over_sampling import SMOTE|SMOTE 함수 불러오기||
|SMOTE(sampling_strategy=0.8)|SMOTE 객체 설정하기|sampling_stategy : 소수 클래스의 샘플 수와 다수 클래스의 샘플 수의 비율|
|overSampling.fit_resample(imbalance_features, imbalance_target)|sampling 실행하기|
</details>

* SMOTEENN
  * SMOTE로 소수 클래스의 샘플을 증강하고, 그 후에 ENN을 사용하여 잘못 분류된 샘플을 제거
  * 소수 클래스의 샘플을 증강하고, 동시에 잘못 분류된 샘플을 제거하여 데이터의 균형을 맞춤
<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|from imblearn.combine import SMOTEENN|SMOTEENN 함수 불러오기||
|SMOTEENN(sampling_strategy=0.8)|SMOTEENN 객체 설정하기|sampling_stategy : 소수 클래스의 샘플 수와 다수 클래스의 샘플 수의 비율|
|overSampling.fit_resample(imbalance_features, imbalance_target)|sampling 실행하기|
</details>