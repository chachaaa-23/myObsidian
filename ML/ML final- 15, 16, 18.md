16번 필수출제.
## 15. Forward propagation

### Step 1. 개념 설명

ML13은 입력층, 두 은닉층, 출력층을 거쳐 입력에서 출력 방향으로 값을 계산한다. 이 문제에서는 입력 차원 $I=D$, 첫 은닉층의 노드 집합 $H_1$의 크기가 $N_1$, 둘째 은닉층 $H_2$의 크기가 $N_2$, 출력 클래스 수가 $C$이다. 두 은닉층과 출력층을 $l=1,2,3$으로 표기한다. [1][2]

각 노드는 먼저 가중합 $a$를 계산하고, 은닉 노드는 여기에 활성화 함수 $\sigma$를 적용해 $b$를 만든다. $w_{ih}^{1}$의 아래첨자 $i,h$는 출발 노드와 도착 노드, 위첨자 $1$은 도착 층을 뜻한다. 따라서 $a_h^1$과 $b_h^1$의 위첨자도 제곱이 아닌 층 번호다. 출력층에서는 각 클래스의 점수 $a_k$를 softmax로 확률 $y_k$로 바꾼다. [2]

목표 벡터 $t$는 예측값을 만드는 전방 계산에는 들어가지 않는다. PPT에서는 $t$를 예측 $y$와 비교해 학습 목적함수를 정의할 때 사용한다. [2][3]

### Step 2. Exam answer (English)

![[Pasted image 20261212150744.png]]

For two hidden layers, let $I=D$, $L=3$, $|H_1|=N_1$, and $|H_2|=N_2$. [1][2]

At each first-layer unit $h\in H_1$, compute the weighted input and apply the activation function. [2]

$$
a_h^1=\sum_{i=1}^{D}w_{ih}^1x_i,\qquad
b_h^1=\sigma(a_h^1).
$$

At each second-layer unit $j\in H_2$, repeat this computation using the first layer’s outputs. [2]

$$
a_j^2=\sum_{h\in H_1}w_{hj}^2b_h^1,\qquad
b_j^2=\sigma(a_j^2).
$$

For each class $k$, compute an output score and normalize all $C$ scores with softmax. [2]

$$
a_k=\sum_{j\in H_2}w_{jk}^3b_j^2,\qquad
y_k=\frac{e^{a_k}}{\sum_{c=1}^{C}e^{a_c}}.
$$

The target vector $t$ is used to define the training objective after the forward output $y$ is obtained. [3]

### Step 3. 답안 해설

> For two hidden layers, let $I=D$, $L=3$, $|H_1|=N_1$, and $|H_2|=N_2$.

**해석:** 문제의 차원을 PPT의 층 표기에 대응시킨다. $I$는 입력 차원, $L=3$은 첫 은닉층·둘째 은닉층·출력층을 뜻한다. $|H_1|$, $|H_2|$는 각 은닉층의 노드 수다. [1][2]

> At each first-layer unit $h\in H_1$, compute the weighted input and apply the activation function.

**해석:** 입력 $x_i$에 연결 가중치 $w_{ih}^{1}$를 곱해 모두 더한 값이 $a_h^1$이다. 여기에 $\sigma$를 적용한 $b_h^1$이 첫 은닉층의 출력이다. $i$는 입력 성분 번호, $h$는 첫 은닉층 노드 번호다. [2]

> At each second-layer unit $j\in H_2$, repeat this computation using the first layer’s outputs.

**해석:** 둘째 은닉층은 원래 입력 $x$ 대신 첫 은닉층 출력 $b_h^1$을 받는다. $w_{hj}^{2}$는 첫 은닉층 $h$에서 둘째 은닉층 $j$로 가는 가중치다. [2]

> For each class $k$, compute an output score and normalize all $C$ scores with softmax.

**해석:** $a_k$는 클래스 $k$의 softmax 입력 점수다. 분모에서 모든 클래스의 $e^{a_c}$를 합하므로, $y_k$는 클래스 $k$에 대한 정규화된 출력 확률이다. [2]

> The target vector $t$ is used to define the training objective after the forward output $y$ is obtained.

**해석:** 전방 전파는 $x$로 $y$를 구하는 과정이다. 정답 $t$는 그다음 손실을 계산할 때 등장한다. [2][3]

### Step 4. PPT 근거

| 번호 | 파일 | 슬라이드 | 제목 및 확인한 내용 |
| --- | --- | ---: | --- |
| [1] | ML13 | 17 | *feed forward neural networks* — $C$개 클래스와 $L$개 층의 표기 |
| [2] | ML13 | 18 | *forward propagation in detail* — 첫 층·은닉층·출력층의 $a,b,w$ 식과 softmax |
| [3] | ML13 | 20 | *objective function to train* — 입력·목표 $(x,t)$와 출력 $y$로 학습 목적함수 정의 |

## 16. Backpropagation

### Step 1. 개념 설명

역전파는 손실 $\mathcal L(x,t)$을 줄이기 위해 필요한 각 가중치의 기울기를 연쇄법칙으로 구한다. ML13은 출력층 오차를 $\delta_k=\partial\mathcal L/\partial a_k$, 은닉층 오차를 $\delta_j^l=\partial\mathcal L/\partial a_j^l$로 정의한다. 즉, 델타는 해당 노드의 활성화 전 값 $a$가 바뀔 때 손실이 얼마나 바뀌는지를 나타낸다. [4][5]

다중 클래스 손실은 $-\sum_k t_k\ln y_k$이다. softmax에서는 한 점수 $a_k$가 분자뿐 아니라 모든 출력의 공통 분모에도 영향을 준다. 그래서 출력층 델타를 구할 때 모든 $y_{k'}$를 거치는 경로를 합한다. 그 결과가 $\delta_k=y_k-t_k$이다. [3][4]

은닉 노드도 다음 층의 여러 노드에 연결되므로, 다음 층 델타를 가중합한 뒤 $\sigma'(a)$를 곱한다. 마지막으로 PPT의 층별 식에 따라 가중치 기울기를 구하고, 그 반대 방향으로 가중치를 갱신한다. [5][6][7] 예시에 있는 bias $\theta$의 기울기 식은 지정된 ML13의 해당 역전파 슬라이드에서 확인되지 않아 넣지 않았다.

### Step 2. Exam answer (English)

![[Pasted image 20261212150759.png]]
For multiple classes, use the cross-entropy (negative log-likelihood) as the objective. [3]

$$
\mathcal L(x,t)=-\sum_{k=1}^{C}t_k\ln y_k.
$$

Define the output error $\delta_k=\partial\mathcal L/\partial a_k$, and differentiate through every softmax output by the chain rule. [4]

$$
\begin{aligned}
\frac{\partial\mathcal L}{\partial y_{k'}}&=-\frac{t_{k'}}{y_{k'}},\\
\frac{\partial y_{k'}}{\partial a_k}
&=y_k\mathbf{1}_{\{k=k'\}}-y_ky_{k'},\\
\delta_k
&=\sum_{k'=1}^{C}
\frac{\partial\mathcal L}{\partial y_{k'}}
\frac{\partial y_{k'}}{\partial a_k}
=y_k-t_k.
\end{aligned}
$$

Apply the chain rule backward through hidden layer 2 and then hidden layer 1. [5]

$$
\delta_j^2=\sigma'(a_j^2)\sum_{k=1}^{C}w_{jk}^3\delta_k,\qquad
\delta_h^1=\sigma'(a_h^1)\sum_{j\in H_2}w_{hj}^2\delta_j^2.
$$

Each weight gradient is the destination node’s delta multiplied by the source node’s output. [6]

$$
\begin{aligned}
\frac{\partial\mathcal L}{\partial w_{jk}^3}&=\delta_kb_j^2,\\
\frac{\partial\mathcal L}{\partial w_{hj}^2}&=\delta_j^2b_h^1,\\
\frac{\partial\mathcal L}{\partial w_{ih}^1}&=\delta_h^1x_i.
\end{aligned}
$$

Update the weights in the negative-gradient direction and repeat until the stopping criterion is met. [7][8]

$$
w\leftarrow w-\epsilon\frac{\partial\mathcal L}{\partial w}.
$$

### Step 3. 답안 해설

> For multiple classes, use the cross-entropy (negative log-likelihood) as the objective.

**해석:** 줄여야 할 값은 $\mathcal L=-\sum_k t_k\ln y_k$이다. $k$는 클래스 번호, $t_k$는 해당 클래스의 정답 성분, $y_k$는 예측 확률이다. $\sum_k$는 $C$개 클래스 전체에 대한 합이다. [3]

> Define the output error $\delta_k=\partial\mathcal L/\partial a_k$, and differentiate through every softmax output by the chain rule.

**해석:** $a_k$는 클래스 $k$의 softmax 입력이다. $a_k$를 바꾸면 다른 클래스의 확률도 바뀌므로 $k'$ 전체에 대해 연쇄법칙의 경로를 합한다. $\mathbf{1}_{\{k=k'\}}$는 두 번호가 같으면 1, 아니면 0이다. $\partial\mathcal L/\partial y_{k'}=-t_{k'}/y_{k'}$를 대입하면 출력 오차가 $\delta_k=y_k-t_k$, 즉 예측 − 정답으로 정리된다. [4]

> Apply the chain rule backward through hidden layer 2 and then hidden layer 1.

**해석:** $\delta_j^2$는 둘째 은닉층 $j$번 노드의 오차다. 출력층 델타 $\delta_k$를 연결 가중치 $w_{jk}^3$로 가중합하고 활성화 함수의 미분 $\sigma'(a_j^2)$를 곱한다. $\delta_h^1$도 같은 방식으로 둘째 은닉층 델타를 받아 계산한다. 위첨자 $1,2,3$은 제곱이 아닌 층 번호다. [5]

> Each weight gradient is the destination node’s delta multiplied by the source node’s output.

**해석:** 예를 들어 $w_{hj}^2$는 첫 은닉층 $h$에서 둘째 은닉층 $j$로 연결된다. 따라서 그 기울기는 **도착 노드의 오차 $\delta_j^2$ × 출발 노드의 출력 $b_h^1$**이다. 첫 층의 출발 값은 은닉층 출력이 아닌 입력 $x_i$다. [6]

> Update the weights in the negative-gradient direction and repeat until the stopping criterion is met.

**해석:** $\partial\mathcal L/\partial w$는 손실이 증가하는 방향의 기울기이므로 그 방향을 빼서 가중치를 갱신한다. $\epsilon$은 한 번에 움직이는 크기인 learning rate다. ML14의 알고리즘은 정지 조건을 만족할 때까지 이 계산을 반복한다. [7][8]

**PPT의 추가 주의점:** ML13은 역전파 식에서 $\sigma'$ 또는 가중치 때문에 vanishing gradient problem이 생길 수 있다고 표시한다. [5]

### Step 4. PPT 근거

| 번호 | 파일 | 슬라이드 | 제목 및 확인한 내용 |
| --- | --- | ---: | --- |
| [3] | ML13 | 20 | *objective function to train* — 다중 클래스 cross-entropy |
| [4] | ML13 | 22 | *error backward propagation in the last layer* — softmax 미분과 $\delta_k=y_k-t_k$ |
| [5] | ML13 | 23 | *error backward propagation* — 델타 정의, 은닉층 점화식, vanishing gradient 표시 |
| [6] | ML13 | 24 | *gradients in backward propagation* — 출력층·은닉층·첫 층의 가중치 기울기 |
| [7] | ML14 | 12 | *gradient descent methods* — 학습률을 곱한 기울기 업데이트 |
| [8] | ML14 | 15 | *stochastic gradient descent (SGD)* — 정지 조건까지 반복 |

## >18. Ridge, Lasso, and Bayesian perspective

### Step 1. 개념 설명

Ridge와 Lasso는 원래 회귀 목적함수 $J(w)$에 **가중치 크기에 대한 벌점**을 더한다. Ridge의 L2 벌점은 $\lVert w\rVert_2^2=w^Tw$, Lasso의 L1 벌점은 $\lVert w\rVert_1=\sum_j|w_j|$이다. $\lambda$는 벌점의 크기를 정한다. [1]

ML15는 Bayesian 관점에서 사후확률이 **가능도 × 사전분포**에 비례한다고 놓는다. 가우시안 관측 오차에서는 음의 로그 가능도가 제곱오차 항이 된다. 여기에 평균 0인 **가우시안 가중치 사전분포**를 쓰면 음의 로그 사전분포가 L2 벌점이 되어 Ridge와 연결된다. **라플라스 사전분포**는 L1 벌점이 되어 Lasso와 연결된다. [2][3]

ML15 16쪽은 사후확률과 **음의 로그 사후확률 최소화**를 직접 적지만, *MAP*라는 약어는 쓰지 않는다. 따라서 답안에서도 그 약어 대신 PPT의 과정을 설명한다. [2]

### Step 2. Exam answer (English)

![[Pasted image 20261212150905.png]]
> Ridge and Lasso add different weight penalties to the original regression objective. [1]

$$
J_{\mathrm{Ridge}}(w)=J(w)+\frac{\lambda}{2}\lVert w\rVert_2^2,
\qquad
J_{\mathrm{Lasso}}(w)=J(w)+\lambda\lVert w\rVert_1.
$$

> In the Bayesian view, the posterior is proportional to the likelihood times the weight prior. [2]

$$
p(w\mid X,t,\alpha,\beta)\propto
p(t\mid X,w,\beta)\,p(w\mid\alpha).
$$

> With Gaussian observation noise and a zero-mean Gaussian weight prior, minimizing the negative log posterior gives a squared-error term and an L2 penalty. [2]

$$
-\ln p(w\mid X,t,\alpha,\beta)
=\frac{\beta}{2}\sum_{n=1}^{N}\bigl(t_n-y(x_n,w)\bigr)^2
+\frac{\alpha}{2}w^Tw+\text{constant}.
$$

> Thus, the Gaussian prior leads to Ridge regression, whereas a Laplacian prior $p(w\mid\alpha)\propto\exp(-\alpha\lVert w\rVert_1)$ leads to Lasso regression. [2][3]

### Step 3. 답안 해설

> Ridge and Lasso add different weight penalties to the original regression objective.

**해석:** 같은 $J(w)$에 Ridge는 **L2 제곱**, Lasso는 **L1** 벌점을 더한다. $w$는 가중치 벡터이고 $\lambda$는 벌점의 세기를 정한다. 앞의 $1/2$은 PPT에 적힌 Ridge 목적함수의 계수다. [1]

> In the Bayesian view, the posterior is proportional to the likelihood times the weight prior.

**해석:** $p(w\mid X,t,\alpha,\beta)$는 데이터를 본 뒤 가중치 $w$에 대한 사후확률이다. $p(t\mid X,w,\beta)$는 관측값의 가능도, $p(w\mid\alpha)$는 가중치의 사전분포다. $\alpha,\beta$는 PPT의 두 분포에 들어가는 매개변수다. [2]

> With Gaussian observation noise and a zero-mean Gaussian weight prior, minimizing the negative log posterior gives a squared-error term and an L2 penalty.

**해석:** PPT의 가우시안 가능도에서 $\sum_n(t_n-y(x_n,w))^2$가 나오고, 가우시안 가중치 사전분포에서 $w^Tw=\lVert w\rVert_2^2$가 나온다. 그래서 음의 로그 사후확률을 줄이는 식이 Ridge 형태가 된다. $N$은 샘플 수, $y(x_n,w)$는 $n$번째 입력에 대한 모델 출력이다. [2]

> Thus, the Gaussian prior leads to Ridge regression, whereas a Laplacian prior leads to Lasso regression.

**해석:** 라플라스 사전분포의 지수 부분에 $-\alpha\lVert w\rVert_1$이 있으므로, 음의 로그를 취하면 L1 벌점이 된다. ML15 17쪽은 두 사전분포와 Ridge·Lasso의 대응을 명시한다. [3]

### Step 4. PPT 근거

| 번호 | 파일 | 슬라이드 | 제목 및 확인한 내용 |
| --- | --- | ---: | --- |
| [1] | ML15_regularization.pdf | 13, 15 | *shrinkage regularization / shrinkage regularization approaches* — 회귀 목적함수의 L2·L1 벌점 |
| [2] | ML15_regularization.pdf | 16 | *Bayesian point of view* — 사후확률, 가우시안 가능도·사전분포, 음의 로그 사후확률 식 |
| [3] | ML15_regularization.pdf | 17 | *Bayesian point of view* — Gaussian prior → Ridge, Laplacian prior → Lasso |
