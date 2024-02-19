## 훈련 세트와 테스트 세트 
* 데이터를 훈련 세트와 테스트 세트로 나누어 모델을 훈련하고 평가
* 훈련 세트는 모델을 학습하는 데 사용하고, 테스트 세트는 학습된 모델의 성능을 평가하는 데 사용
* 이를 통해 모델이 훈련 데이터에만 과적합되지 않고 일반화할 수 있는지 확인할 수 있음

## 회귀 모델 평가
* 평균 제곱 오차(Mean Squared Error), 평균 절대 오차(Mean Absolute Error), 결정 계수(Coefficient of Determination) 등이 사용
* 이들은 예측값과 실제값의 차이를 측정하여 모델의 예측 성능을 평가

### 1. 결정 계수 (Coefficient of Determination; R2 score)
* 모델이 얼마나 잘 데이터를 설명하는지를 나타내는 지표
* 예측 값의 변동을 실제 값의 변동으로 나눈 값 
* 0-1 사이의 값을 가지며, 값이 1에 가까울수록 모델이 데이터를 잘 설명

<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|from sklearn.metrics import r2_score|r2_score 함수 불러오기||
|r2_score(target_train, model.predict(features_train))|결정 계수 값 확인||
</details>

### 2. 평균 제곱 오차(Mean Squared Error; MSE)
* 예측 값과 실제 값의 차이를 제곱하여 평균한 값
* 모델의 에러율을 확인
* 값이 작을수록 모델의 예측이 정확

<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|from sklearn.metrics import mean_squared_error|MSE 함수 불러오기|값이 1에 가까울수록 성능 좋음|
|mean_squared_error(target_train, model.predict(features_train))|평균 제곱 오차 값 확인|값이 작을수록 성능 좋음|
</details>

### 3. 평균 절대 오차(Mean Absolute Error)
* 예측 값과 실제 값의 차이를 절댓값으로 변환하여 평균한 값
* 값이 작을수록 모델의 예측이 정확

## 분류 모델 평가
* 정확도, 정밀도, 재현율 등이 사용

### 1. 정확도(Accuracy)
* 모델이 정확하게 예측한 샘플의 비율로, 전체 예측 결과 중 올바른 예측의 비율
* 분류 시 많이 사용도는 평가 지표
* 데이터가 불균형한 경우에는 정확도만으로는 모델의 성능을 올바르게 평가하기 어려울 수 있음

<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|from sklearn.metrics import accuracy_score|accuracy_score 함수 불러오기|
|accuracy_score(target_train, model.predict(features_train))|정확도 점수 가져오기|값이 1에 가까울수록 모델의 분류 성능이 좋음|
</details>

### 2. 정밀도와 재현율
* 정밀도 : 모델이 양성이라고 예측한 샘플 중 실제로 양성인 샘플의 비율
* 재현율 : 실제 양성인 샘플 중 모델이 양성이라고 정확히 예측한 샘플의 비율
* 정밀도는 거짓 양성을 줄이는 데 초점을 두고, 재현율은 거짓 음성을 줄이는 데 초점을 둠
* 이 두 지표는 상호 보완적인 특성을 가지고 있음

### 3. 오차 행렬(Confusion Matrix) 
* 분류 모델의 성능을 평가하기 위해 사용하는 행렬
* 실제 클래스와 예측한 클래스의 조합에 따라 TRUE POSITIVE, TRUE Negative, False Positive, False Negative의 개수를 나타냄
  * TN : 실제값이 Negative이고 예측값이 Negative
  * FP : 실제값이 Negative이고 예측값이 Positive
  * FN : 실제값이 Positive이고 예측값은 Negative 
  * TP는 실제값이 Positive이고 예측값도 Positive
* 오차 행렬을 통해 정확도 외에도 정밀도, 재현율, F1 스코어 등 다른 평가 지표를 계산할 수 있음 
  * 정밀도 : TP / (TP + FP)
  * 재현율 : TP / (TP + FN)
  * F1 score : (2 X 정밀도 X 재현율) / (정밀도 + 재현율)

<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|from sklearn.metrics import confusion_matrix|오차 행렬 모듈 가져오기||
|confusion_matrix(target_train, target_train_predict)|오차 행렬 결과값 확인|[[TN, FP][FN,TP]]|
</details>

### 4. F1 스코어
* 정밀도와 재현율의 조화 평균으로 계산되는 지표
* 불균형한 클래스 분포에서 모델의 성능을 평가할 때 유용하게 사용
* F1 스코어는 정밀도와 재현율이 모두 높을수록 1에 가까운 값을 가지며, 하나의 지표로 모델의 성능을 종합적으로 평가할 수 있음
* 매크로 평균
  * 각 클래스에 대해 구한 성능 지표를 단순히 평균내는 방법
  * 각 클래스의 성능 지표를 독립적으로 취급하여 클래스별로 동등한 중요도를 부여
  * 매크로 평균은 클래스의 크기와 상관없이 각 클래스의 성능에 동등한 가중치를 부여하는 방식
* 가중 평균
  * 클래스별로 구한 성능 지표를 클래스의 비율에 따라 가중 평균하여 계산하는 방법
  * 각 클래스의 크기(데이터의 분포)를 고려하여 클래스별 성능에 가중치를 부여
  * 가중 평균은 클래스의 크기에 따라 성능 지표에 더 큰 영향을 받는 방식

<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|from sklearn.metrics import classification_report|classification report 모듈 가져오기||
|classification_report(target_train,target_train_predict)|성능 지표 확인|precision : 정밀도 <br> recall : 재현율 <br> accuracy : 정확도 <br> macro avg : 매크로 평균 <br> weighted avg : 가중 평균|
</details>