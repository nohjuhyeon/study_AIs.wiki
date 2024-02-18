## 모델 학습
* 입력 데이터와 그에 대한 정답(레이블 또는 타겟)을 사용하여 내부 파라미터를 조정하고 입력 데이터의 패턴을 학습하는 과정
* 모델 학습을 통해 새로운 입력에 대한 예측을 수행할 수 있음

## 지도학습
* 목표변수(Y)와 설명변수(X)간 관계 수식화하고, 새로운 설명변수(X)에 대해 목표변수(Y)를 예측하는 기법
### 회귀(Regression, Y : 연속형) 
* 정확한 수치 예측

<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|from sklearn import linear_model|선형 회귀 모델 불러오기|
|linear_model.LinearRegression()|선형 회귀 모델 생성|
|linearRegression.fit(feature_train,target_train)|선형 회귀 모델에 주어진 데이터 학습|feature_train : 참고할 데이터 <br> target_train : 예측할 데이터|
|linearRegression.predict(feature_train)|feature_train에 대한 예측 값 반환|
|linearRegression.coef_|각 입력 변수의 계수 값들을 배열 형태로 반환|이 계수 값은 해당 입력 변수가 출력 변수에 미치는 영향력을 나타냄 <br> 양수인 경우 해당 변수가 증가할수록 출력 변수도 증가 <br> 음수인 경우 해당 변수가 증가할수록 출력 변수는 감소|
|linearRegression.intercept_|선형 회귀 모델에서의 절편 값 반환| 입력 변수가 0일 때의 출력 변수의 예측값을 나타내므로, 모델의 기본적인 위치나 평균 수준을 나타내는 역할을 함<br>절편 값을 통해 모델의 기본 예측 수준을 알 수 있음
|(linearRegression.coef_ * data_set).sum() + linearRegression.intercept_| 선형 회귀 모델의 계수와 절편을 사용하여 입력 데이터에 대한 예측값 계산|
</details>


### 분류(Classification, Y : 범주형) 
* 특정 항목 구분 예측

## 비지도학습
* 설명변수(X)들 간의 관계/연관성 등을 파악해 비슷한 데이터들이나 연관성 있는 데이터들끼리 묶는 기법
* 군집분석(Clustering) : 서로 유사한 특성 데이터끼리 묶는 작업
* 연관분석(ASSOciation Analysis) : 데이터 간 유사도를 계산해 서로 연관성 높은 데이터를 찾는 기법

## 강화 학습 
* 컴퓨터 시뮬레이션을 통해 주어진 환경에 대해 보상이 좋은 방향으로 학습하는 기법
* 데이터가 없이도 학습이 가능
