## 모델 학습
* 입력 데이터와 그에 대한 정답(레이블 또는 타겟)을 사용하여 내부 파라미터를 조정하고 입력 데이터의 패턴을 학습하는 과정
* 모델 학습을 통해 새로운 입력에 대한 예측을 수행할 수 있음

## 지도학습
* 목표변수(Y)와 설명변수(X)간 관계 수식화하고, 새로운 설명변수(X)에 대해 목표변수(Y)를 예측하는 기법
### 1. 회귀(Regression, Y : 연속형) 
* 정확한 수치 예측
* Linear Regression
  * 선형 회귀 모델로, 입력 변수와 출력 변수 간의 선형 관계를 가정 
  * 입력 변수의 선형 조합으로 출력 변수를 예측하는 모델
  * 단일 선형 함수로 이루어진 모델로, 입력 변수와 계수(coefficients)의 가중합에 절편(intercept)을 더하여 예측값을 구함
  * 선형 모델이기 때문에 변수의 계수 값들을 통해 변수의 영향력과 관계를 해석하기 쉬움.
  * 데이터가 선형적인 관계를 가지고 있을 때 유용하게 사용될 수 있음

<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|from sklearn import linear_model|선형 모델 불러오기|
|linear_model.LinearRegression()|선형 회귀 모델 생성|
|linearRegression.fit(feature_train,target_train)|선형 회귀 모델에 주어진 데이터 학습|feature_train : 참고할 데이터 <br> target_train : 예측할 데이터|
|linearRegression.predict(feature_train)|feature_train에 대한 예측 값 확인|
|linearRegression.coef_|각 입력 변수의 계수 값들을 배열 형태로 확인|이 계수 값은 해당 입력 변수가 출력 변수에 미치는 영향력을 나타냄 <br> 양수인 경우 해당 변수가 증가할수록 출력 변수도 증가 <br> 음수인 경우 해당 변수가 증가할수록 출력 변수는 감소|
|linearRegression.intercept_|선형 회귀 모델에서의 절편 값 확인### | 입력 변수가 0일 때의 출력 변수의 예측값을 나타내므로, 모델의 기본적인 위치나 평균 수준을 나타내는 역할을 함<br>절편 값을 통해 모델의 기본 예측 수준을 알 수 있음
|(linearRegression.coef_ * data_set).sum() + linearRegression.intercept_| 선형 회귀 모델의 계수와 절편을 사용하여 입력 데이터에 대한 예측값 계산|
</details>

* RandomForestRegressor
  * 앙상블 학습 방법 중 하나인 랜덤 포레스트(Random Forest)를 기반으로 한 회귀 모델
  * 다수의 결정 트리(Decision Tree) 모델을 조합하여 예측을 수행
  * 각 결정 트리는 입력 변수를 기반으로 예측을 수행하고, 이 예측값들의 평균 또는 투표를 통해 최종 예측값을 결정
  * 앙상블 모델로 여러 개의 결정 트리를 사용하기 때문에 개별 트리의 해석은 어려움
  * 변수의 상대적인 중요도를 추정할 수는 있지만, 정확한 변수의 영향력과 관계를 파악하기는 어려움
  * 비선형적인 관계를 잘 처리하고, 변수들 간의 상호작용을 고려할 수 있는 강력한 모델

<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|from sklearn.ensemble import RandomForestRegressor|랜덤포레스트 모델 불러오기|
|randomForestRegressor.fit(feature_train,target_train)|랜덤포레스트 모델에 주어진 데이터 학습|feature_train : 참고할 데이터 <br> target_train : 예측할 데이터|
|randomForestRegressor.predict(feature_train)|feature_train에 대한 예측 값 확인|
</details>

### 2. 분류(Classification, Y : 범주형) 
* 특정 항목 구분 예측
* Logistic Regression
  * 선형 분류 알고리즘으로, 입력 변수의 선형 결합을 통해 확률을 예측, 로지스틱 함수를 사용하여 예측값을 0과 1 사이의 확률로 변환
  * 모델의 계수(coefficient)를 통해 변수의 영향력을 해석할 수 있음
  * 선형 모델이기 때문에 과적합 경향이 적고, 적은 데이터에서도 잘 동작할 수 있음
  * 선형 관계를 전제로 하고 해석 가능성이 높음

<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|from sklearn import linear_model|선형 모델 불러오기|
|linear_model.LogisticRegression()|로지스틱 회귀 모델 생성|
|logisticRegression.fit(feature_train,target_train)|로지스틱 회귀 모델에 주어진 데이터 학습|feature_train : 참고할 데이터 <br> target_train : 예측할 데이터|
|logisticRegression.predict(feature_train)|feature_train에 대한 예측 값 확인|
|logisticRegression.predict_proba(feature_train)|feature_train에 대한 예측 확률 확인|
|logisticRegression.intercept_|feature_train에 대한 절편 확인|
</details>

* Decision Tree Classifer
  * 결정 트리 기반의 분류 알고리즘으로, 입력 변수에 대한 일련의 질문을 통해 데이터를 분할하고 예측
  * 트리 구조에서 각 노드는 특정 조건에 따라 데이터를 분류
  * 결정 트리는 질문과 분할에 따라 데이터를 구분하므로 각 노드의 조건과 분할 규칙을 통해 예측을 해석할 수 있음
  * 트리의 깊이가 깊어지면 과적합될 가능성이 높기 때문에, 적절한 가지치기(pruning) 또는 최대 깊이(max_depth) 설정이 필요
  * 비선형 관계를 다룰 수 있고 데이터의 구조를 시각적으로 이해할 수 있음

<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|from sklearn.tree import DecisionTreeClassifier|결정트리 모델 불러오기|
|decisionTreeClassifier.fit(feature_train,target_train)|결정트리 회귀 모델에 주어진 데이터 학습|feature_train : 참고할 데이터 <br> target_train : 예측할 데이터|
|decisionTreeClassifier.predict(feature_train)|feature_train에 대한 예측 값 확인|
|decisionTreeClassifier.predict_proba(feature_train)|feature_train에 대한 예측 확률 확인|
|from sklearn.tree import plot_tree|plot_tree 함수 불러오기|
|plot_tree(DecisionTreeClassifier(), feature_names=feature_train.columns.to_list(), filled=True)|결정 트리 모델 시각화|결정 트리 모델의 구조와 각 노드에서 사용된 특징, 클래스 등을 시각적으로 확인할 수 있는 시각화 결과 출력 <br> 모델이 어떻게 결정을 내리는지 이해할 수 있음<br>filled = True : 노드의 색상을 글래스별로 구분|
</details>

## 비지도학습
* 설명변수(X)들 간의 관계/연관성 등을 파악해 비슷한 데이터들이나 연관성 있는 데이터들끼리 묶는 기법
### 1. 군집분석(Clustering)
* 서로 유사한 특성 데이터끼리 묶는 작업
<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|from sklearn.cluster import KMeans|cluster 모듈의 KMeans 클래스 사용||
|KMeans(n_clusters=3)|K-Means 클러스터링 모델을 생성| n_clusters : K-Means 클러스터링에서 생성할 클러스터의 개수|
|KMeans.fit(feature_train)|K-Means 모델에 주어진 데이터 학습|
|KMeans.predict(test_x)|test_x 에 대한 예측값 확인|
|KMeans.cluster_centers_|K-Means 클러스터링 모델에서 학습된 클러스터 중심점(centroid)의 좌표 확인| 이를 통해 클러스터 중심점의 위치를 분석하거나 시각화하는 등의 작업을 수행
|KMeans.inertia_|클러스터링 결과로 형성된 클러스터들의 응집도(cohesion)|클러스터 내의 데이터 포인트들이 중심점 주변에 모여있고, 클러스터끼리는 거리가 멀어질수록 값이 작아짐<br> 클러스터링의 성능을 평가하고 비교하는 데 활용 <br> 일반적으로 inertia_ 값이 작을수록 좋은 클러스터링 결과로 판단<br> 그러나 inertia_ 값 자체만으로는 클러스터의 개수나 데이터의 분포에 대한 정보를 제공하지 않으므로, 다른 평가 지표와 함께 고려|
</details>

### 2. 연관분석(ASSOciation Analysis)
* 데이터 간 유사도를 계산해 서로 연관성 높은 데이터를 찾는 기법

## 강화 학습 
* 컴퓨터 시뮬레이션을 통해 주어진 환경에 대해 보상이 좋은 방향으로 학습하는 기법
* 데이터가 없이도 학습이 가능
