## 15. Forward propagation: two hidden layers and softmax

### Step 1. 개념 설명

입력 $x\in\mathbb R^D$를 첫 은닉층($N_1$개), 둘째 은닉층($N_2$개), 출력층($C$개) 순서로 계산한다. 각 은닉층은 가중합 $a$에 $\sigma$를 적용하고, 출력층은 $C$개 점수에 softmax를 적용한다. 목표 $t$는 전방 계산에 사용되지 않는다. [1][2]

### Step 2. Exam answer (English)

> For each of the $N_1$ units in hidden layer 1, compute the weighted input and apply $\sigma$. [2]

$$
a_h^1=\sum_{i=1}^{D}w_{ih}^1x_i,\qquad b_h^1=\sigma(a_h^1).
$$

> For each of the $N_2$ units in hidden layer 2, use the outputs of layer 1. [2]

$$
a_j^2=\sum_{h=1}^{N_1}w_{hj}^2b_h^1,\qquad b_j^2=\sigma(a_j^2).
$$

> For each of the $C$ classes, compute the output score and apply softmax. [2]

$$
a_k=\sum_{j=1}^{N_2}w_{jk}^3b_j^2,\qquad y_k=\frac{e^{a_k}}{\sum_{c=1}^{C}e^{a_c}}.
$$

### Step 3. 답안 해설

> For each of the $N_1$ units in hidden layer 1, compute the weighted input and apply $\sigma$.

**해석:** 입력 성분 $x_i$의 가중합이 $a_h^1$, 활성화 함수의 결과가 $b_h^1$이다. 위첨자 $1$은 층 번호다. [2]

> For each of the $N_2$ units in hidden layer 2, use the outputs of layer 1.

**해석:** 둘째 은닉층은 $x$ 대신 첫 층의 출력 $b_h^1$을 받는다. [2]

> For each of the $C$ classes, compute the output score and apply softmax.

**해석:** $a_k$는 클래스 $k$의 점수, $y_k$는 softmax로 얻은 출력 확률이다. [2]

### Step 4. PPT 근거

| 번호 | 파일 | 슬라이드 | 핵심 내용 |
| --- | --- | ---: | --- |
| [1] | ML13_neural_networks.pdf | 17 | $L=3$의 층·노드 표기 |
| [2] | ML13_neural_networks.pdf | 18 | 입력층, 은닉층, 출력층 가중합·활성화·softmax 식 |

## 16. Backpropagation with cross-entropy

### Step 1. 개념 설명

역전파는 cross-entropy 손실의 기울기를 출력층에서 첫 층으로 연쇄법칙에 따라 계산한다. 출력 오차는 $\delta_k=\partial\mathcal L/\partial a_k$, 은닉층 오차는 $\delta_j^l=\partial\mathcal L/\partial a_j^l$이다. 가중치 기울기는 **도착 노드의 오차 × 출발 노드의 출력**이다. [1][2][3][4]

### Step 2. Exam answer (English)

> Use multiclass cross-entropy as the objective. [1]

$$
\mathcal L(x,t)=-\sum_{k=1}^{C}t_k\ln y_k.
$$

> Apply the chain rule through softmax to obtain the output error $\delta_k=\partial\mathcal L/\partial a_k$. [2]

$$
\frac{\partial\mathcal L}{\partial y_{k'}}=-\frac{t_{k'}}{y_{k'}},\quad
\frac{\partial y_{k'}}{\partial a_k}=y_k\delta_{kk'}-y_ky_{k'},\quad
\delta_k=\sum_{k'=1}^{C}\frac{\partial\mathcal L}{\partial y_{k'}}\frac{\partial y_{k'}}{\partial a_k}=y_k-t_k.
$$

> Propagate the error through hidden layers 2 and 1. [3]

$$
\delta_j^2=\sigma'(a_j^2)\sum_{k=1}^{C}\delta_kw_{jk}^3,\qquad
\delta_h^1=\sigma'(a_h^1)\sum_{j=1}^{N_2}\delta_j^2w_{hj}^2.
$$

> Compute each weight gradient from the destination error and source output. [4]

$$
\frac{\partial\mathcal L}{\partial w_{jk}^3}=\delta_kb_j^2,\quad
\frac{\partial\mathcal L}{\partial w_{hj}^2}=\delta_j^2b_h^1,\quad
\frac{\partial\mathcal L}{\partial w_{ih}^1}=\delta_h^1x_i.
$$

> Update each weight in the negative-gradient direction. [5]

$$
w\leftarrow w-\epsilon\frac{\partial\mathcal L}{\partial w}.
$$

### Step 3. 답안 해설

> Use multiclass cross-entropy as the objective.

**해석:** $t_k$는 클래스 $k$의 정답 성분, $y_k$는 예측 확률이며, $\mathcal L$을 줄인다. [1]

> Apply the chain rule through softmax to obtain the output error $\delta_k=\partial\mathcal L/\partial a_k$.

**해석:** $a_k$가 여러 softmax 출력에 영향을 주므로 $k'$ 전체를 합한다. $\delta_{kk'}$는 두 번호가 같을 때 1이다. 결과는 $\delta_k=y_k-t_k$다. [2]

> Propagate the error through hidden layers 2 and 1.

**해석:** 다음 층 오차의 가중합에 해당 노드 활성화 함수의 미분 $\sigma'$를 곱한다. [3]

> Compute each weight gradient from the destination error and source output.

**해석:** 출력층부터 첫 층까지 같은 규칙을 적용한다. 첫 층의 출발 값은 입력 $x_i$다. [4]

> Update each weight in the negative-gradient direction.

**해석:** $\epsilon$은 학습률이다. 구한 기울기를 이용해 손실이 줄어드는 방향으로 가중치를 바꾼다. [5]

### Step 4. PPT 근거

| 번호 | 파일 | 슬라이드 | 핵심 내용 |
| --- | --- | ---: | --- |
| [1] | ML13_neural_networks.pdf | 20 | 다중 클래스 cross-entropy |
| [2] | ML13_neural_networks.pdf | 22 | softmax 미분과 $\delta_k=y_k-t_k$ |
| [3] | ML13_neural_networks.pdf | 23 | 은닉층 오차의 역방향 점화식 |
| [4] | ML13_neural_networks.pdf | 24 | 층별 가중치 기울기 |
| [5] | ML14_numerical_optimization.pdf | 12 | 기울기와 학습률을 이용한 갱신 |

## 18. Ridge, Lasso, and the Bayesian view

### Step 1. 개념 설명

Ridge는 $J(w)$에 L2 제곱 벌점을, Lasso는 L1 벌점을 더한다. Bayesian 관점에서 사후확률은 가능도와 사전분포의 곱에 비례한다. 가우시안 사전분포의 음의 로그는 L2, 라플라스 사전분포의 음의 로그는 L1 벌점이 된다. [1][2][3]

### Step 2. Exam answer (English)

> Ridge and Lasso define two regularized objectives from $J(w)$. [1]

$$
J_{\mathrm{Ridge}}(w)=J(w)+\frac{\lambda}{2}\lVert w\rVert_2^2,\qquad
J_{\mathrm{Lasso}}(w)=J(w)+\lambda\lVert w\rVert_1.
$$

> In the Bayesian view, the posterior is proportional to likelihood times prior; minimizing its negative log produces a data-fit term plus a prior penalty. [2]

$$
p(w\mid X,t,\alpha,\beta)\propto p(t\mid X,w,\beta)p(w\mid\alpha).
$$

> With Gaussian observation noise, a zero-mean Gaussian prior yields Ridge, whereas a Laplacian prior yields Lasso. [2][3]

$$
p_{\mathrm G}(w\mid\alpha)\propto e^{-\alpha w^Tw/2},\qquad
p_{\mathrm L}(w\mid\alpha)\propto e^{-\alpha\lVert w\rVert_1}.
$$

### Step 3. 답안 해설

> Ridge and Lasso define two regularized objectives from $J(w)$.

**해석:** $\lambda$는 벌점의 크기다. $\lVert w\rVert_2^2=w^Tw$, $\lVert w\rVert_1=\sum_j|w_j|$이다. [1]

> In the Bayesian view, the posterior is proportional to likelihood times prior; minimizing its negative log produces a data-fit term plus a prior penalty.

**해석:** 데이터의 가능도에 가중치 사전분포를 곱해 사후확률을 만든다. 음의 로그를 취하면 두 항이 합으로 바뀐다. [2]

> With Gaussian observation noise, a zero-mean Gaussian prior yields Ridge, whereas a Laplacian prior yields Lasso.

**해석:** 가우시안 사전분포는 $w^Tw$ 벌점, 라플라스 사전분포는 $\lVert w\rVert_1$ 벌점을 만든다. [2][3]

> A Gaussian weight prior gives the L2 penalty in Ridge regression, while a Laplacian weight prior gives the L1 penalty in Lasso regression when minimizing the negative log posterior.

즉 Gaussian/Laplacian은 벌점의 이름이 아니라 사전분포(prior)**이고, 그 음의 로그가 각각 L2/L1 벌점이 됩니다. ML15 슬라이드 16–17의 핵심도 이 대응입니다.

### Step 4. PPT 근거

| 번호 | 파일 | 슬라이드 | 핵심 내용 |
| --- | --- | ---: | --- |
| [1] | ML15_regularization.pdf | 15 | Ridge·Lasso 목적함수와 L2·L1 벌점 |
| [2] | ML15_regularization.pdf | 16 | 사후확률, 가우시안 가능도와 사전분포, 음의 로그 사후확률 |
| [3] | ML15_regularization.pdf | 17 | Gaussian prior → Ridge, Laplacian prior → Lasso |

## 20. Gradient descent versus Newton's method

### Step 1. 개념 설명

두 방법은 모두 $f(w)$를 줄이기 위해 $w$를 갱신한다. Gradient descent는 기울기만 쓰고, Newton 방법은 Hessian $H$가 담은 2차 곡률도 쓴다. [1][2][3]

### Step 2. Exam answer (English)

> Gradient descent follows the negative gradient, with learning rate $\epsilon$ setting the step size. [1]

$$
w_{t+1}=w_t-\epsilon\nabla_w f(w_t).
$$

> Newton's method uses the Hessian $H=\nabla_w^2f(w_t)$ to include curvature in the update. [2][3]

$$
w_{t+1}=w_t-H^{-1}\nabla_w f(w_t).
$$

> Newton's method needs more computation and $n^2$ memory, and it may be unstable if $H$ is not invertible. [4]

### Step 3. 답안 해설

> Gradient descent follows the negative gradient, with learning rate $\epsilon$ setting the step size.

**해석:** 현재 위치의 기울기를 빼서 이동한다. $\epsilon$이 한 번에 움직이는 크기다. [1]

> Newton's method uses the Hessian $H=\nabla_w^2f(w_t)$ to include curvature in the update.

**해석:** $H$는 2차 미분 정보를 담는다. $H^{-1}$을 곱해 곡률에 따라 이동 방향과 크기를 조정한다. [2][3]

> Newton's method needs more computation and $n^2$ memory, and it may be unstable if $H$ is not invertible.

**해석:** Hessian을 계산·저장·적용해야 한다. $n$은 매개변수의 수에 해당한다. [4]

### Step 4. PPT 근거

| 번호 | 파일 | 슬라이드 | 핵심 내용 |
| --- | --- | ---: | --- |
| [1] | ML14_numerical_optimization.pdf | 12 | gradient descent 갱신식과 학습률 |
| [2] | ML14_numerical_optimization.pdf | 27 | Newton 방법의 곡률 정보 |
| [3] | ML14_numerical_optimization.pdf | 28 | 2차 근사와 $H^{-1}$ 갱신식 |
| [4] | ML14_numerical_optimization.pdf | 29 | 계산·메모리 비용과 역행렬 문제 |

## 21. Batch, stochastic, and mini-batch gradient descent

### Step 1. 개념 설명

차이는 **한 번의 기울기 계산에 쓰는 데이터 수**다. Batch는 전체 $N$개, stochastic은 보통 1개, mini-batch는 고른 $m$개를 쓴다. PPT는 batch의 이동 경로가 더 부드럽다고 비교한다. [1][2]

### Step 2. Exam answer (English)

> Batch gradient descent averages gradients over all $N$ examples; its update path is smoother. [1]

$$
w_{t+1}=w_t-\frac{\epsilon_t}{N}\sum_{i=1}^{N}f'(x_i;w_t).
$$

> Stochastic gradient descent usually updates from one example. [1]

$$
w_{t+1}=w_t-\epsilon_t f'(x_i;w_t).
$$

> Mini-batch gradient descent averages gradients over $m$ selected examples before updating $w$. [1][2]

$$
g\leftarrow\frac1m\sum_{i=1}^{m}\nabla_w\mathcal L(f(x_i;w),y_i),\qquad w\leftarrow w-\epsilon g.
$$

### Step 3. 답안 해설

> Batch gradient descent averages gradients over all $N$ examples; its update path is smoother.

**해석:** 전체 데이터의 평균 기울기를 쓴다. $f'(x_i;w_t)$는 샘플 $i$의 기울기다. [1]

> Stochastic gradient descent usually updates from one example.

**해석:** 한 샘플의 기울기로 바로 갱신한다. $\epsilon_t$는 학습률이다. [1]

> Mini-batch gradient descent averages gradients over $m$ selected examples before updating $w$.

**해석:** 선택한 $m$개 손실의 평균 기울기 $g$로 가중치를 갱신한다. [2]

### Step 4. PPT 근거

| 번호 | 파일 | 슬라이드 | 핵심 내용 |
| --- | --- | ---: | --- |
| [1] | ML14_numerical_optimization.pdf | 14 | batch·stochastic·mini-batch의 샘플 수, 갱신식, batch의 부드러운 경로 |
| [2] | ML14_numerical_optimization.pdf | 15 | mini-batch 평균 기울기와 갱신 |

## 22. Momentum in optimization

### Step 1. 개념 설명

Momentum은 PPT가 말하는 **기울기의 moving average**다. 이전 갱신을 속도 $v$에 이어받고 현재 mini-batch 기울기 $g$를 합쳐 $w$를 갱신한다. [1]

### Step 2. Exam answer (English)

> Momentum carries previous gradient steps in a velocity $v$, starting from $v=0$. [1]

> At each step, combine the previous velocity with the current mini-batch gradient $g$, then update $w$. [1]

$$
v\leftarrow\alpha v-\epsilon g,\qquad w\leftarrow w+v.
$$

### Step 3. 답안 해설

> Momentum carries previous gradient steps in a velocity $v$, starting from $v=0$.

**해석:** 이전 기울기의 영향을 $v$에 보관하는 것이 momentum의 핵심이다. [1]

> At each step, combine the previous velocity with the current mini-batch gradient $g$, then update $w$.

**해석:** $\alpha$는 이전 속도를 이어받는 계수, $\epsilon$은 학습률이다. 새 $v$를 가중치 $w$에 더한다. [1]

### Step 4. PPT 근거

| 번호 | 파일 | 슬라이드 | 핵심 내용 |
| --- | --- | ---: | --- |
| [1] | ML14_numerical_optimization.pdf | 17 | moving average of gradient, $v$와 $w$의 갱신 |

## 23. Distributed, compact, and sparse representations

### Step 1. 개념 설명

PPT는 신경망의 특징을 국소적 특징이 아닌 **분산된 요인**으로 설명하고, 이것이 일반화에 도움이 된다고 한다. Compact는 **전체 unit 수**, sparse는 **활성 unit 수**를 최소화한다. [1][2][3]

### Step 2. Exam answer (English)

> A distributed representation uses distributed rather than local factors and helps generalization. [1][2]

> A compact representation uses the minimum number of units, while a sparse representation uses the minimum number of **active** units. [3]

### Step 3. 답안 해설

> A distributed representation uses distributed rather than local factors and helps generalization.

**해석:** 특징이 특정 한 unit에 국한되지 않고 분산되어 표현된다. PPT는 일반화에 도움이 된다고 적는다. [1][2]

> A compact representation uses the minimum number of units, while a sparse representation uses the minimum number of **active** units.

**해석:** Compact의 기준은 전체 unit 수, sparse의 기준은 입력마다 켜지는 unit 수다. [3]

### Step 4. PPT 근거

| 번호 | 파일 | 슬라이드 | 핵심 내용 |
| --- | --- | ---: | --- |
| [1] | ML13_neural_networks.pdf | 28 | 신경망의 특징은 distributed factors, not local |
| [2] | ML16_intro2DL.pdf | 43 | distributed representation은 일반화에 도움 |
| [3] | ML16_intro2DL.pdf | 44 | compact는 최소 unit 수, sparse는 최소 active unit 수 |

## 24. RBM updates with contrastive divergence 1 (CD1)

### Step 1. 개념 설명

ML16은 RBM을 구성 요소로만 언급한다. Bishop 교재는 Boltzmann 분포와 Gibbs sampling을 설명하지만 CD1 갱신식은 제시하지 않는다. 따라서 **CD1 식과 positive/negative 통계는 Hinton 자료**를 근거로 한다. [1][2][3]

### Step 2. Exam answer (English)

> CD1 starts from training data $v^{(0)}$ and makes one Gibbs reconstruction $v^{(1)}$ through the hidden units. [2][3]

> Positive samples come from the observed $v^{(0)}$ and its hidden response; negative samples come from the reconstructed $v^{(1)}$ and its hidden response. [3]

> Update weights and biases by their positive statistics minus their negative statistics. [3]

$$
\Delta w_{ij}=\eta(\langle v_i h_j\rangle_0-\langle v_i h_j\rangle_1),\quad
\Delta a_i=\eta(\langle v_i\rangle_0-\langle v_i\rangle_1),\quad
\Delta b_j=\eta(\langle h_j\rangle_0-\langle h_j\rangle_1).
$$

### Step 3. 답안 해설

> CD1 starts from training data $v^{(0)}$ and makes one Gibbs reconstruction $v^{(1)}$ through the hidden units.

**해석:** $v$는 관측되는 visible unit, $h$는 hidden unit이다. $h^{(0)}\sim p(h\mid v^{(0)})$를 뽑고 $v^{(1)}\sim p(v\mid h^{(0)})$를 재구성한다. [2][3]

> Positive samples come from the observed $v^{(0)}$ and its hidden response; negative samples come from the reconstructed $v^{(1)}$ and its hidden response.

**해석:** Positive는 실제 데이터 쪽, negative는 한 번 재구성한 데이터 쪽이다. 여기서 positive/negative는 분류 label이 아니다. [3]

Update weights and biases by their positive statistics minus their negative statistics.
**해석:** $\langle\cdot\rangle_0$와 $\langle\cdot\rangle_1$은 각각 데이터와 재구성에서의 평균 통계다. $w_{ij}$는 가중치, $a_i,b_j$는 bias, $\eta$는 학습률이다. [3]

### Step 4. 근거

| 번호 | 출처 | 위치 | 핵심 내용 |
| --- | --- | --- | --- |
| [1] | ML16_intro2DL.pdf | 슬라이드 28 | RBM을 building block으로 언급. CD1 식 없음 |
| [2] | Bishop, *Pattern Recognition and Machine Learning* | 386–387, 542–543쪽 | Boltzmann 분포와 Gibbs sampling의 일반 원리. CD1 식 없음 |
| [3] | [Hinton, *A Practical Guide to Training Restricted Boltzmann Machines*](https://www.cs.toronto.edu/~hinton/absps/guideTR.pdf) | 3–6쪽 | RBM 조건부 확률, 한 단계 재구성, 데이터−재구성 갱신식 |

## 25. Content-based versus collaborative filtering; matrix factorization

### Step 1. 개념 설명

Content-based filtering은 항목 설명과 사용자 프로필을, collaborative filtering은 다른 사용자들의 평점·선호도를 쓴다. Matrix factorization은 알려진 평점에 맞춰 사용자 벡터 $p_u$와 항목 벡터 $q_i$를 학습한 뒤 내적으로 평점을 예측한다. [1][2][3][4]

### Step 2. Exam answer (English)

> Content-based filtering uses item descriptions and a user profile; it does not need a user community. [1][2]

> Collaborative filtering uses community rating feedback, but faces cold-start and sparsity problems. [1][2]

> Matrix factorization fits user vectors $p_u$ and item vectors $q_i$ to the known ratings $(u,i)\in K$. [3][4]

$$
\min_{p,q}\sum_{(u,i)\in K}(r_{ui}-p_u^Tq_i)^2.
$$

> It predicts user $x$'s rating of item $y$ by their vector inner product. [4]

$$
\hat r_{xy}=p_x^Tq_y.
$$

### Step 3. 답안 해설

> Content-based filtering uses item descriptions and a user profile; it does not need a user community.

**해석:** 항목의 내용과 사용자의 관심 프로필을 비교한다. 다른 사용자의 데이터는 필수가 아니다. [1][2]

> Collaborative filtering uses community rating feedback, but faces cold-start and sparsity problems.

**해석:** 다른 사용자들의 평점이 필요하다. 신규 사용자·항목의 정보 부족과 드문 평점 데이터가 문제다. [1][2]

> Matrix factorization fits user vectors $p_u$ and item vectors $q_i$ to the known ratings $(u,i)\in K$.

**해석:** $K$는 평점이 알려진 사용자–항목 쌍이다. $r_{ui}$와 $p_u^Tq_i$의 제곱 차이를 최소화한다. [3][4]

> It predicts user $x$'s rating of item $y$ by their vector inner product.

**해석:** 학습된 두 벡터의 내적 $p_x^Tq_y$가 예측 평점 $\hat r_{xy}$다. [4]

### Step 4. PPT 근거

| 번호 | 파일 | 슬라이드 | 핵심 내용 |
| --- | --- | ---: | --- |
| [1] | ML17_recommender_system.pdf | 6–7 | 두 추천 방식의 입력 정보·장단점 |
| [2] | ML17_recommender_system.pdf | 10 | collaborative filtering과 평점 피드백 |
| [3] | ML17_recommender_system.pdf | 15 | 사용자·항목의 latent vectors |
| [4] | ML17_recommender_system.pdf | 18 | 알려진 평점의 제곱오차 최소화와 $\hat r_{xy}=p_x^Tq_y$ |

## 26. Two SVM methods for nonlinear cases

### Step 1. 개념 설명

PPT는 비선형 상황을 두 가지로 나눈다. 일부 표본만 분리를 어기면 slack variables로 margin 제약을 완화한다. 클래스 분포 자체가 선형 분리되지 않으면 nonlinear mapping과 kernel trick을 쓴다. [1]

### Step 2. Exam answer (English)

> For an almost linearly separable dataset, slack variables relax the margin constraint and penalize violations. [1][2]

$$
\min_{w,b,\xi}\left(\frac12\lVert w\rVert^2+C\sum_{i=1}^{N}\xi_i\right),\qquad
\text{s.t. }y_i(w^Tx_i+b)\ge1-\xi_i,\quad \xi_i\ge0.
$$

> If class distributions are not linearly separable, map inputs to $\mathcal F$ and use a kernel for their feature-space inner products. [1][3]

$$
\phi:\mathbb R^I\to\mathcal F,\qquad
k(x,y)=\langle\phi(x),\phi(y)\rangle_{\mathcal F}.
$$

### Step 3. 답안 해설

> For an almost linearly separable dataset, slack variables relax the margin constraint and penalize violations.

**해석:** $\xi_i\ge0$로 $i$번째 제약을 완화한다. $C\sum_i\xi_i$는 위반에 대한 비용이며, $\xi_i$에 상한 $1$을 두지 않는다. [1][2]

> If class distributions are not linearly separable, map inputs to $\mathcal F$ and use a kernel for their feature-space inner products.

**해석:** $\phi$가 입력을 feature space로 옮긴다. Kernel $k$는 $\phi$를 직접 계산하지 않고 그 공간의 내적을 구한다. [1][3]

### Step 4. PPT 근거

| 번호 | 파일 | 슬라이드 | 핵심 내용 |
| --- | --- | ---: | --- |
| [1] | ML18_SVM.pdf | 14 | 일부 표본 위반에는 slack, 클래스 분포가 비선형이면 kernel trick |
| [2] | ML18_SVM.pdf | 15 | $\xi_i$ 제약, $C\sum_i\xi_i$ 벌점 |
| [3] | ML18_SVM.pdf | 17–18 | $\phi:\mathbb R^I\to\mathcal F$와 kernel 내적 |

## 27. Three HMM problems and their solutions

### Step 1. 개념 설명

HMM의 관측열을 $X=(x_1,\ldots,x_N)$, 숨은 상태열을 $Z=(z_1,\ldots,z_N)$, 매개변수를 $\theta=(\pi,A,\phi)$라고 한다. Evaluation은 관측열의 가능도, decoding은 최적 상태열, learning은 매개변수를 구하는 문제다. [1]

### Step 2. Exam answer (English)

> **Evaluation problem:** Given $\theta$ and $X$, compute $p(X\mid\theta)$ with the forward–backward algorithm; the forward part sums over possible states. [1][2]

$$
p(X)=\sum_{k=1}^{K}\alpha_N(k).
$$

> **Decoding problem:** Given $\theta$ and $X$, find the best state sequence with Viterbi, which maximizes over previous states and backtracks through stored predecessors. [1][3]

$$
\delta_{n+1}(k)=\max_{1\le i\le K}[\delta_n(i)A_{ik}]b_k(x_{n+1}).
$$

> **Learning problem:** Given $X$, estimate $\theta$ to maximize $p(X\mid\theta)$; Baum–Welch (EM) uses expected state and transition counts to update the parameters. [1][4]

### Step 3. 답안 해설

> **Evaluation problem:** Given $\theta$ and $X$, compute $p(X\mid\theta)$ with the forward–backward algorithm; the forward part sums over possible states.

**해석:** 모델이 관측열 $X$를 낼 가능도를 구한다. $\alpha_N(k)$는 마지막 상태가 $k$인 경우의 확률을 담고, 이를 모두 더한다. PPT의 $p(X)$는 $\theta$가 주어진 경우의 표기다. [1][2]

> **Decoding problem:** To find the most likely hidden-state sequence, use Viterbi. At each time and state, it computes the best path score $\delta_n(k)$, stores the previous state $\psi_n(k)$ that gave that score, and backtracks to recover the sequence.

**해석:** 상태열 중 확률이 가장 큰 경로를 찾는다. $\delta_n(k)$는 상태 $k$에서 끝나는 최고 경로 점수이며, 선택한 이전 상태를 저장해 역추적한다. [3]

> **Learning problem:** Given $X$, estimate $\theta$ to maximize $p(X\mid\theta)$; Baum–Welch (EM) uses expected state and transition counts to update the parameters.

**해석:** 관측열에 잘 맞도록 초기확률 $\pi$, 전이확률 $A$, 관측분포 $\phi$를 추정한다. PPT는 $\gamma$, $\xi$를 상태·전이의 기댓값 계산에 사용한다. [1][4]

### Step 4. PPT 근거

| 번호 | 파일 | 슬라이드 | 핵심 내용 |
| --- | --- | ---: | --- |
| [1] | ML19_HMM.pdf | 12 | 세 문제의 정의와 forward–backward, Viterbi, Baum–Welch의 대응 |
| [2] | ML19_HMM.pdf | 14 | forward 절차와 $p(X)=\sum_k\alpha_N(k)$ |
| [3] | ML19_HMM.pdf | 17–18 | Viterbi의 $\delta$ 최댓값과 이전 상태 저장·역추적 |
| [4] | ML19_HMM.pdf | 19–20 | Baum–Welch 학습, $\gamma$와 $\xi$로 매개변수 갱신