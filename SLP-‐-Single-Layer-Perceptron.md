### SLP (Single Layer Perceptron), 단층 퍼셉트론, 단일 퍼셉트론

- 가장 단순한 형태의 신경망으로서, Hidden Layer가 없고 Single Layer로 구성되어 있다.
- 퍼셉트론의 구조는 입력 feature와 가중치, activation function, 출력 값으로 구성되어 있다.
- 신경 세포에서 신호를 전달하는 축삭돌기의 역할을 퍼셉트론에서는 가중치가 대신하고,  
  입력 값과 가중치 값은 모두 인공 뉴런(활성 함수)으로 도착한다.
- 가중치의 값이 클수록 해당 입력 값이 중요하다는 뜻이고, 인공 뉴런(활성 함수)에 도착한 각 입력 값과 가중치 값을 곱한 뒤 전체 합한 값을 구한다.
- 인공 뉴런(활성 함수)은 보통 시그모이드 함수와 같은 계단 함수를 사용하여,
  합한 값을 확률로 변환하고 이 때, 임계치를 기준으로 0 또는 1을 출력한다.

<img src="https://github.com/SOYOUNGdev/study_deep_learning/assets/115638411/e07c3e64-2209-4eb0-93ee-dab1e7908c67" style="margin-left: 0">

- 로지스틱 회귀 모델이 인공 신경망에서는 하나의 인공 뉴런으로 볼 수 있다.
- 결과적으로 퍼셉트론은 회귀 모델과 마찬가지로 실제 값과 예측 값의 차이가 최소가 되는 가중치 값을 찾는 과정이 퍼셉트론이 학습하는 과정이다.
- 최초 가중치 값을 설정한 뒤 입력 feature 값으로 예측 값을 계산하고, 실제 값과의 차이를 구한 뒤 이를 줄일 수 있도록 가중치 값을 변경한다.
- 퍼셉트론의 활성화 정도를 편향(bias)으로 조절할 수 있으며, 편향을 통해 어느정도의 자극을 미리 주고 시작할 수 있다.
- 뉴런이 활성화되기 위해 필요한 자극을 1000이라고 가정하면, 입력 값을 500만 받아도 편향을 2로 주어 1000을 만들 수 있다.

<div style="display: flex;">
    <img src="https://github.com/SOYOUNGdev/study_deep_learning/assets/115638411/c0324e7d-27ec-4a96-beb8-1641f5f45acd" style="margin-left: 20px; margin-top: 10px">
    <img src="https://github.com/SOYOUNGdev/study_deep_learning/assets/115638411/b7b10898-b961-4d33-b062-d85e4ed0799e" style="margin-left: 50px">
</div>


- 퍼셉트론의 출력 값과 실제 값의 차이를 줄여나가는 방향성으로 계속해서 가중치 값을 변경하며, 이 때 경사하강법을 사용한다.

<img src="https://github.com/SOYOUNGdev/study_deep_learning/assets/115638411/9fc3ae6d-0cca-4e16-8ed9-9e35410cb88e" width="600px">

#### SGD (Stochastic Gradient Descent), 확률적 경사 하강법
- 경사 하강법 방식은 전체 학습 데이터를 기반으로 계산한다. 하지만 입력 데이터가 크고 레이어가 많을 수록 많은 자원이 소모된다.
- 일반적으로 메모리 부족으로 인해 연산이 불가능하기 때문에, 이를 극복하기 위해 SGD 방식이 도입되었다.
- 전체 학습 데이터 중, 단 한 건만 임의로 선택하여 경사 하강법을 실시하는 방식을 의미한다.
- 많은 건 수 중에 한 건만 실시하기 때문에, 빠르게 최적점을 찾을 수 있지만 노이즈가 심하다.
- 무작위로 추출된 샘플 데이터에 대해 경사 하강법을 실시하기 때문에 진폭이 크고 불안정해 보일 수 있다.
- 일반적으로 사용되지 않고, SGD를 얘기할 때에는 보통 미니 배치 경사 하강법을 의미한다.

<img src="https://github.com/SOYOUNGdev/study_deep_learning/assets/115638411/8978565b-5215-4722-99e5-fd75191a599c" width="600px">

#### Mini-Batch Gradient Descent, 미니 배치 경사 하강법
- 전체 학습 데이터 중, 특정 크기(Batch 크기)만큼 임의로 선택해서 경사 하강법을 실시한다. 이 또한, 확률적 경사 하강법

<img src="https://github.com/SOYOUNGdev/study_deep_learning/assets/115638411/0a9eb40c-8601-4516-aa3b-618bd1593dbd" width="800px">

- 전체 학습 데이터가 1000건이라고 하고, batch size를 100건이라 가정하면,  
  전체 데이터를 batch size만큼 나눠서 가져온 뒤 섞고, 경사하강법을 계산한다.  
  이 경우, 10번 반복해야 1000개의 데이터가 모두 학습되고 이를 epoch라고 한다. 즉, 10 epoch * 100 batch이다.

<img src="https://github.com/SOYOUNGdev/study_deep_learning/assets/115638411/bf5d3f71-2f5b-4026-89da-751a57b635a6" width="650px">
