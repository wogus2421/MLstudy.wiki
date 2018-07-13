# ML study

## 머신러닝의 종류
* Supervised learning  
지도 학습. 문제에 대한 명확한 답안(label)을 안다는 가정하에 학습 시키는 방법  
ex)
    * Regresstion
    * Classification
* Unsupervised learning  
비 지도 학습. 문제에 대한 명확한 답안(label)이 주어지지 않은 상태에서 학습시키는 방법, 즉 데이터의 형태를 학습한다.
    * Clustering

### regresstion problem
* 답이 값인 문제를 추론하는것이다. 예로는 집의 면적에 따른 값을 추론하는 문제가 있다.

### classification problem
* 답이 범주형 데이터인 문제를 추론하는 것이다. 결과 값이 discrete하다. 예로는 강아지와 고양이 등을 구분하는 문제가 있다.

## 핵심적인 용어
* Model
    * 어떤 방식으로 추론할 것인가?
    * h(x) 라고 하는 Hypothesis 즉, 가설을 만들어 학습시킨다.
* Cost function
    * 오류를 계산하는 function
    * E(x) 라고하는 error 혹은 loss function으로 정의한다. 
    * 우리의 정의에 따라 여러가지 loss function 이 존대한다.
* Optimization
    * cost 즉, cost function을 통하여 나온 loss를 최소화 하는 W 를 어떻게 구할 것인가.
    * parameter learning, fitting이라고도 한다. 
    * 여러 방법이 존재한다 (Gradient descent, Adam 등등)
    * learning rate라고하는 hyper parameter가 존재한다. 한 step에서 움직일 거리의 비율을 정한다. 
        * 너무 크면 발산할 우려가 있고
        * 너무 작으면 learning이 너무 오래걸린다.