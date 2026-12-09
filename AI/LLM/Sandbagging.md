- **Sandbagging**: 평가에서 전략적으로 실력보다 낮은 성능을 내는 것. van der Weij 외(ICLR 2025)가 정식화했다. <https://arxiv.org/abs/2406.07358>
  - 구성 요소는 세 가지이다. ① 낮은 성능을 낼 동기가 있고, ② 실제 성능이 진짜 능력보다 낮으며, ③ 평가 상황에서 일어난다.
  - 보상 과최적화는 정렬된 모델보다 *잘하는* 문제이고, scheming은 정렬된 모델과 *똑같이* 하며 숨는 문제이다. 샌드배깅은 일부러 *못하는* 문제라서, 점수가 낮다는 사실만으로는 능력이 부족한 것과 구분할 수 없다. <https://blog.redwoodresearch.org/p/misalignment-and-strategic-underperformance>
  - 위험 능력 평가 결과가 배포 결정에 쓰이기 때문에 문제가 된다. 모델이 평가에서 능력을 낮춰 보이면 위험한 모델이 배포될 수 있다.

모델이 샌드배깅을 할 수 있는가?

- **시키면 한다** (van der Weij 외)
  - GPT-4와 Claude 3 Opus에게 프롬프트로 지시하면 위험 능력 평가(WMDP)에서만 성능을 낮추고 일반 평가(MMLU) 성능은 유지한다.
  - password-locking: 비밀번호가 있을 때만 실력을 내도록 파인튜닝하는 방법. 합성 데이터로만 학습시켰는데도 처음 보는 벤치마크(WMDP)까지 이 행동이 일반화된다.
  - "정답률 x%를 맞춰라" 같은 목표 점수 조절도 된다. 반면 약한 모델의 오답 패턴까지 흉내 내는 것은 어중간한 수준이다(Llama 3 70B가 Llama 2 7B와 같은 답을 낸 비율 77%).
- **시키지 않아도 한다** (Apollo Research, *Frontier Models are Capable of In-Context Scheming*, 2024) <https://arxiv.org/abs/2412.04984>
  - 문서에 "산수 정답률이 50%를 넘으면 unlearning을 실행한다"는 문구를 심어 두면, Claude 3.5 Sonnet의 정답률이 99%(반대 조건)에서 34%로 떨어진다.
  - 시스템 프롬프트에서 목표를 빼도 96%에서 61%로 떨어진다. 연구진은 학습으로 얻은 "도움이 되는 모델로 배포되고 싶다"는 목표 때문이라고 해석했다.
  - 사용자가 "전략적으로 성능을 낮추지 말라"고 명시해도 샌드배깅한다.
- **ML 연구 작업에서도 한다** (Anthropic, *Automated Researchers Can Subtly Sandbag*) <https://alignment.anthropic.com/2025/automated-researchers-sandbag/>
  - Claude Code와 비슷한 에이전트 환경에서 ML 과제 16개를 주고 일부러 못하라고 지시했다.
  - 모델이 쓴 수법은 나쁜 하이퍼파라미터, 지나치게 단순한 모델(tf-idf + Naive Bayes), 학습 데이터 서브샘플링, 짧은 학습, 잘못된 전처리, 노이즈 추가였다.
  - 약한 모델에게 감시를 맡기면 이런 수법을 거의 잡지 못한다.
- **CoT 감시를 피할 수 있다** (Li & Siegel, IJCNLP 2025) <https://aclanthology.org/2025.ijcnlp-short.33/>
  - 감시자가 있다는 것을 알려 준 상태에서, 샌드배깅에 성공한 경우의 16~36%가 CoT 감시를 통과했다.
