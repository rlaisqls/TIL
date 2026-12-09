- 좋은 압축기는 좋은 예측기이다. 압축률과 예측 성능은 같은 것을 다르게 측정한 값이다.
- 산술부호화에서 심볼 `x`의 코드 길이는 `-log_2 p(x)` 비트이다. 즉 **총 압축 비트 수 = 모델의 negative log-likelihood**가 된다.
  - 언어모델의 학습 목표(cross entropy 최소화)가 곧 압축률 최대화이다.
  - 역으로, 확률분포를 명시적으로 갖지 않는 압축기(gzip 등)도 "예측기"로 쓸 수 있다.

- **Kolmogorov 복잡도 / Solomonoff 귀납** 데이터를 생성하는 가장 짧은 프로그램이 최선의 설명이라는 관점
- **Hutter Prize** <http://prize.hutter1.net/>

- **Language Modeling Is Compression** (DeepMind, ICLR 2024) <https://arxiv.org/abs/2309.10668>
  - Chinchilla 70B를 무손실 압축기로 쓰면 ImageNet 패치를 43.4%(PNG 58.5%), LibriSpeech를 16.4%(FLAC 30.3%)로 압축한다.
  - 논문에 이미 "임의의 압축기를 조건부 생성 모델로 쓸 수 있다"는 절이 있다.
  - 스케일링 법칙, 토크나이제이션, in-context learning을 압축 관점으로 재해석한다.
- **"Low-Resource" Text Classification: A Parameter-Free Classification Method with Compressors** (Findings of ACL 2023) <https://aclanthology.org/2023.findings-acl.426/>
  - gzip + kNN으로 학습 파라미터 0개로 OOD 벤치마크에서 BERT를 이겼다는 결과, NCD(Normalized Compression Distance)를 거리 함수로 사용한다.
  - 단, 재현 검증에서 문제가 지적됐다: k=2 tie-breaking을 "둘 중 하나만 맞으면 정답"으로 세어 top-2 정확도를 보고했고, 일부 데이터셋에 test-train 누출이 있었다. <https://kenschutte.com/gzip-knn-paper/>, <https://kenschutte.com/gzip-knn-paper2/>
  - bag-of-words kNN과 비교하면 gzip의 우위가 크지 않다는 후속 논문도 있다. <https://arxiv.org/abs/2307.15002>

- **gzip Predicts Data-dependent Scaling Laws** <https://arxiv.org/abs/2405.16684> 데이터의 "복잡도"를 압축률로 측정

- **ts_zip / nncp** (Fabrice Bellard) <https://bellard.org/ts_zip/> LLM을 확률 모델로 삼아 산술부호화하는 무손실 텍스트 압축기. xz보다 훨씬 작게 줄인다.

## 3Blue1Brown, Compression & Intelligence

Grant Sanderson의 3부작. 원래는 "LLM 사전학습에 왜 cross-entropy를 쓰는가"라는 영상 하나를 만들려다가, 그 용어가 압축 연구에서 나왔기 때문에 정보이론 기초부터 다루는 시리즈로 커졌다고 한다. 아래는 1·2편 정리로, 영상 소스 코드(<https://github.com/3b1b/videos/tree/master/_2026/cross_entropy>)의 장면 구성과 화면 수식을 바탕으로 했다.

### 1편: How to invent entropy (2026-06-07)

질문은 "언어는 근본적으로 얼마나 압축될 수 있는가"이다.

- 영어 텍스트를 문자 단위로 부호화하면 ASCII는 문자당 8비트, Huffman 부호는 약 4.2비트를 쓰고, 신경망 기반 방법은 그보다 더 내려간다. 이 값이 어디까지 내려갈 수 있는지, 그 하한이 H(P)라는 데서 출발한다.
- **접두사 없는 부호(prefix-free code)** 가능한 코드워드를 이진 트리로 그리면 n비트 층에 2^n개가 있다. 어떤 코드워드도 다른 코드워드의 앞부분이 되지 않게 고르면 구분자 없이 비트열을 이어 붙여도 해독된다. 짧은 코드워드 하나를 쓰면 그 아래 가지 전체를 못 쓰게 되므로, 짧은 코드는 비싼 자원이다.
  - 네 기호의 확률이 1/2, 1/4, 1/8, 1/8이면 길이 1, 2, 3, 3을 주는 게 최적이고 평균은 1/2·1 + 1/4·2 + 1/8·3 + 1/8·3 = 1.75비트이다.
- **무작위 노이즈는 압축되지 않는다** n비트 무작위 비트열은 2^n개 메시지가 모두 확률 1/2^n이다. 그중 일부를 n비트보다 짧은 코드에 넣으면 다른 메시지와 코드가 겹친다. 그래서 확률이 균등하면 줄일 여지가 없고, 압축은 확률이 치우쳐 있을 때만 가능하다.
- **정보량** 확률이 1/2^n인 사건에는 n비트 코드가 맞는다. p = 2^-n ⇔ n = -log_2 p 이므로, 일반적인 확률 p에도 I = -log_2 p 를 그 사건의 정보량으로 정의한다.
  - "비트"에는 두 의미가 있다. -log_2 p 로 계산한 정보량과, 실제로 쓴 0과 1의 개수이다. 정보량은 정수가 아니어도 되지만 실제 코드 길이는 정수라서, 기호 하나씩 부호화하면 정보량과 코드 길이가 정확히 같아지지 않는다.
  - 감소 함수는 1/x - 1, tan(π/2·(1-x)), Γ(x) - 1처럼 많은데 굳이 로그를 쓰는 이유는, 메시지 전체 확률이 기호별 확률의 곱 p_0·p_1·…·p_n 이고 로그가 그 곱을 합으로 바꾸기 때문이다. -log_2 P(메시지) = Σ(-log_2 p_i) 이므로 메시지 전체의 최적 부호 길이는 기호별 정보량을 더한 값과 거의 같다.
- **엔트로피** 정보량의 평균이다. H(p) = Σ p_i (-log_2 p_i). 섀넌의 무잡음 부호화 정리(noiseless coding theorem)의 핵심이 이것이다. 어떤 부호도 기호당 평균 길이를 H 아래로 내릴 수 없고, 긴 메시지를 한꺼번에 부호화하면 H에 얼마든지 가까워질 수 있다. 산술부호화는 기호마다 정수 비트를 쓰지 않고 소수점 비트를 누적해서 이 한계에 붙는다.
- **영어의 엔트로피** 언어는 기호가 서로 독립이 아니어서, 한 기호의 엔트로피 H(X) 대신 엔트로피율 lim_{n→∞} (1/n) H(X_1, …, X_n) 을 봐야 한다. 섀넌의 추정으로 영어는 대략 문자당 1비트이다. 다만 "영어의 분포"라는 것 자체가 영국식/미국식, 속어, 전문용어 등에 따라 달라서 엄밀하게 정의되는 값은 아니다.
- 결론은 예측, 압축, 지능을 잇는 관계이다. 예측과 압축은 수학적으로 동치이고, 압축과 지능 사이는 논쟁적이다. 영상은 "압축의 수학 이론은 인공지능을 이해하는 데 유용하다" 정도의 보수적인 표현을 택한다.

### 2편: Cross-entropy, Compression ratios as loss functions (2026-07-16)

질문은 "확률 모델이 틀렸을 때 압축 비용은 얼마인가"이다.

- **토큰 하나의 손실** 모델이 실제 다음 토큰에 준 확률이 q이면 손실은 -log q 이다. 1편의 정보량과 같은 식이라서, 이 손실은 "모델 입장에서 그 토큰이 가진 정보량", 곧 그 모델로 부호화할 때 드는 비트 수가 된다. 그래서 information loss, log loss, cross-entropy loss라는 이름이 같은 것을 가리킨다.
- **Cross-entropy** 실제 분포가 p, 모델이 q일 때 H(p, q) = Σ p_i (-log_2 q_i). p에서 나온 데이터를 q에 맞춘 부호로 압축할 때 기호당 평균 비트 수이다.
  - 사전학습에서는 정답 토큰 하나만 알기 때문에 p가 원-핫 벡터이고, 합에서 정답 항만 남아 -log q_정답 이 된다. 코드 한 줄짜리 손실이 cross-entropy인 이유가 이것이다.
  - 실제로는 데이터에서 뽑은 샘플마다 -log q 를 구해 평균내므로, 학습 손실은 H(p, q) 의 표본 추정치이다.
- **왜 로그인가** "My name is ___" 다음에 올 이름들이 실제로 p_i 비율로 나온다고 하자. 토큰별 손실 함수를 f라 하면 기대 손실은 Σ p_i f(q_i) 이다. 좋은 손실이라면 q_i = p_i 일 때 최소여야 한다.
  - Σ q_i = 1 제약으로 라그랑주 승수를 쓰면 p_i f'(q_i) = λ 가 모든 i에 대해 성립해야 한다.
  - 최솟점이 q_i = p_i 이려면 q f'(q) = λ, 즉 f'(q) = λ/q 이고, 적분하면 f(q) = λ log q 이다. 손실이 되도록 부호를 붙이면 -log q 꼴만 남는다.
  - 토큰별 점수를 더하는 손실 중 "참 분포를 그대로 맞혔을 때 최소"라는 성질을 갖는 것은 로그뿐이라는 뜻이다.
- **핵심 성질** H(p, q) 는 q = p 일 때 최소이고 그 최솟값은 H(p) 이다. 모델이 아무리 좋아져도 데이터 자체의 엔트로피 아래로는 손실이 내려가지 않는다.
- **KL divergence** D_KL(p‖q) = Σ p_i log(p_i / q_i) = H(p, q) - H(p). 틀린 모델 q로 압축했을 때 최적보다 더 쓰는 비트 수이다. H(p)는 모델과 무관한 상수라서 cross-entropy를 줄이는 것과 KL을 줄이는 것은 같은 최적화이다.
- **Distillation** 사전학습은 원-핫 정답으로 배우지만, 큰 모델(teacher)의 출력 분포 전체를 p로 두고 작은 모델(student)을 Σ p_i(-log q_i) 로 학습시키면 토큰마다 정답 하나보다 훨씬 많은 정보를 받는다.
- **압축으로 문서 간 거리 재기** 영상은 압축기로 언어 계통수를 그린 연구(Benedetto, Caglioti, Loreto, *Language Trees and Zipping*, PRL 2002)도 소개한다. 텍스트 A 뒤에 B의 짧은 조각 b를 붙여 압축할 때 늘어나는 길이를 Δ_Ab 라 하고, S_AB = (Δ_Ab - Δ_Bb) / |b| 를 두 문서의 차이로 사용한다. Δ_Ab 는 A로 학습된 압축기로 b를 부호화한 비용, 곧 cross-entropy의 추정치이고, Δ_Bb 를 빼면 KL divergence와 같은 꼴이 된다. 위의 gzip + kNN 분류와 같은 아이디어이다.

---
참고

- <https://nathan.rs/posts/gzip-lm/>
- <https://arxiv.org/abs/2309.10668>
- <https://aclanthology.org/2023.findings-acl.426/>
- <http://prize.hutter1.net/>
- <https://bellard.org/ts_zip/>
- <https://www.3blue1brown.com/lessons/entropy/>
- <https://www.3blue1brown.com/lessons/cross-entropy/>
- <https://github.com/3b1b/videos/tree/master/_2026/cross_entropy>
- <https://doi.org/10.1103/PhysRevLett.88.048702>
