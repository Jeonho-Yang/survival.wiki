Welcome to the survival wiki!
<html><head></head><body><p>**SHR(Subdistribution Hazard Ratio, 준분포 위험비)**과 **Cause-specific HR(원인특이 위험비)**의 가장 핵심적인 차이는 **"대답하고자 하는 질문"**과 **"경쟁사건이 발생한 환자를 분석 시 위험집합(분모)에서 어떻게 다루는가"**에 있습니다.</p>
<p>이를 이해하기 쉽도록 네 가지 관점으로 나누어 비교해 드리겠습니다.</p>
<hr>
<h3>1. 근본적인 질문과 해석의 차이</h3>
<p>두 지표는 연구자가 데이터를 바라보는 관점 자체가 다릅니다.</p>
<ul>
<li><strong>Cause-specific HR (원인특이 위험비)</strong>:
<ul>
<li>**“현재 관심사건도, 경쟁사건도 발생하지 않고 살아있는 사람 중에서, '지금 이 순간' 관심사건이 발생할 순간 위험은 얼마나 다른가?”**라는 질문에 답합니다.</li>
<li>즉, 경쟁사건이 발생하기 직전까지 환자가 유지하고 있는 관심사건 자체에 대한 순수한 순간적 위험도를 비교하는 데 초점을 맞춥니다.</li>
</ul>
</li>
<li><strong>Fine-Gray SHR (준분포 위험비)</strong>:
<ul>
<li>**“경쟁사건의 발생 가능성까지 실제 임상 상황 그대로 투영했을 때, 관심사건의 누적발생률(CIF)이 증가해 나가는 상대적인 속도가 두 군 사이에서 얼마나 다른가?”**라는 질문에 답합니다.</li>
<li>실제 환자가 경쟁사건을 겪어 관심사건을 경험할 기회가 원천적으로 차단되는 현실적인 경로를 고려합니다.</li>
</ul>
</li>
</ul>
<hr>
<h3>2. 위험집합(Risk Set) 정의와 처리 방식 (가장 큰 통계적 차이)</h3>
<p>사건 발생률을 계산할 때 분모에 해당하는 **'위험집합(Risk Set)'**을 정의하는 방식에서 결정적인 차이가 발생합니다.</p>
<ul>
<li><strong>Cause-specific HR (일반 Cox 모형)</strong>:
<ul>
<li>경쟁사건이 발생한 환자를 **'중도절단(Censoring)'**으로 처리합니다.</li>
<li>즉, 경쟁사건이 발생한 시점 이후부터는 그 환자를 위험집합(분모)에서 제외하여 더 이상 추적하지 않는 것으로 간주합니다.</li>
</ul>
</li>
<li><strong>Fine-Gray SHR (Fine-Gray 모형)</strong>:
<ul>
<li>경쟁사건이 발생했더라도 이 환자들을 <strong>위험집합(Subdistribution Risk Set)에 계속 남겨놓습니다</strong>.</li>
<li>비록 경쟁사건이 이미 발생하여 실제로는 관심사건을 경험할 수 없는 상태가 되었지만, 이들을 분모에 끝까지 누적시켜 둠으로써 실제 환자가 체감하는 누적발생률(CIF)의 증가 속도를 왜곡 없이 보여줍니다.</li>
</ul>
</li>
</ul>
<hr>
<h3>3. 한눈에 보는 비교 요약</h3>

구분 | Cause-specific HR (원인특이 위험비) | Fine-Gray SHR (준분포 위험비)
-- | -- | --
기반 분석 모형 | 일반 Cox 비례위험 모형 | Fine-Gray 준분포 위험 모형
핵심 질문 | 지금 살아있는 사람 중 관심사건의 순간적 발생 위험률 | 실제 경쟁사건 하에서 CIF의 누적 발생 속도 차이
경쟁사건 처리 | 중도절단(Censoring) 처리 후 위험집합에서 즉시 제외 | 위험집합(Risk Set)에 계속 포함하여 분모에 남겨둠
의학적 주안점 | 특정 원인 자체의 생물학적·병태생리적 위험 비교 | 실제 환자가 겪는 현실적인 예후 및 보건학적 치료 부담 평가


<hr>
<h3>4. 수치의 불일치 (자연스러운 통계적 현상)</h3>
<p>이러한 계산 방식의 차이 때문에, <strong>동일한 데이터셋으로 분석을 하더라도 두 수치는 서로 다르게 나타납니다</strong>.
예를 들어, 한 의학 논문에서 다음과 같은 결과가 동시에 도출될 수 있습니다.</p>
<ul>
<li><strong>Cause-specific HR = 0.70</strong></li>
<li><strong>Fine-Gray SHR = 0.50</strong></li>
<li><strong>5년 누적발생률(CIF) = 10% 대 18%</strong></li>
</ul>
<p>이처럼 숫자가 다르게 나오는 것은 오류가 아니며, 두 모형이 위험집합을 다르게 정의하여 각각 다른 임상적 질문에 답하고 있기 때문입니다.</p>
<hr>
<p>📊 소스에 제시된 <strong>10명의 가상 환자 임상 데이터</strong>를 토대로, 시간의 흐름에 따라 두 모형의 <strong>'위험집합(Risk Set)'이 구체적으로 어떻게 다르게 구성되는지</strong> 손계산 원리로 직접 확인해 보고 싶으신가요?</p></body></html>
<html><head></head><body><p>네, 소스에 제시된 <strong>10명의 가상 환자 임상 데이터</strong>를 통해 시간의 흐름에 따라 **Cause-specific HR(일반 Cox)**과 <strong>Fine-Gray SHR</strong>의 분모(위험집합)가 구체적으로 어떻게 다르게 구성되는지 직접 확인해 보겠습니다.</p>
<p>우선, 소스에 기록된 10명의 가상 환자 데이터는 다음과 같습니다.</p>
<h3>📊 10명의 가상 환자 원시 데이터</h3>
<ul>
<li><strong>관심사건</strong>: D (Event of Interest)</li>
<li><strong>경쟁사건</strong>: C (Competing Event)</li>
</ul>

환자 | 군 구분 | 사건 발생 시간(t) | 최종 임상 결과
-- | -- | -- | --
A1 | 치료군 | 1 | 관심사건 (D)
A2 | 치료군 | 2 | 경쟁사건 (C)
A3 | 치료군 | 3 | 관심사건 (D)
A4 | 치료군 | 4 | 중도절단 (Censor)
A5 | 치료군 | 5 | 관심사건 (D)
B1 | 대조군 | 1 | 관심사건 (D)
B2 | 대조군 | 2 | 경쟁사건 (C)
B3 | 대조군 | 3 | 관심사건 (D)
B4 | 대조군 | 4 | 경쟁사건 (C)
B5 | 대조군 | 5 | 중도절단 (Censor)


<hr>
<p>이제 시간이 흘러감에 따라, 각 시점별로 두 분석 모형이 <strong>"위험집합(분모)"을 어떻게 다르게 구성하는지</strong> 단계별로 추적해 보겠습니다.</p>
<h3>⏱️ 시간 1 (t = 1)</h3>
<ul>
<li><strong>발생 사건</strong>: 치료군의 <strong>A1</strong>, 대조군의 <strong>B1</strong>에게 <strong>관심사건(D)</strong> 발생.</li>
<li><strong>위험집합(Risk Set) 비교</strong>:
<ul>
<li><strong>Cause-specific HR</strong>: 두 군 모두 최초 상태이므로 각각 5명 전체가 위험집합에 들어갑니다.
<ul>
<li>치료군 분모 (5명): <code>{A1, A2, A3, A4, A5}</code></li>
<li>대조군 분모 (5명): <code>{B1, B2, B3, B4, B5}</code></li>
</ul>
</li>
<li><strong>Fine-Gray SHR</strong>: 최초 상태이므로 구성이 동일합니다.
<ul>
<li>치료군 분모 (5명): <code>{A1, A2, A3, A4, A5}</code></li>
<li>대조군 분모 (5명): <code>{B1, B2, B3, B4, B5}</code></li>
</ul>
</li>
</ul>
</li>
</ul>
<hr>
<h3>⏱️ 시간 2 (t = 2)</h3>
<ul>
<li><strong>발생 사건</strong>: 치료군의 <strong>A2</strong>, 대조군의 <strong>B2</strong>에게 <strong>경쟁사건(C)</strong> 발생.</li>
<li><strong>위험집합(Risk Set) 비교</strong>:
<ul>
<li>t=1에서 관심사건이 이미 발생한 A1과 B1은 양쪽 모형 모두에서 위험집합(분모)에서 제외됩니다.</li>
<li><strong>Cause-specific HR</strong>: 남아있는 환자 4명이 위험집합이 됩니다.
<ul>
<li>치료군 분모 (4명): <code>{A2, A3, A4, A5}</code></li>
<li>대조군 분모 (4명): <code>{B2, B3, B4, B5}</code></li>
</ul>
</li>
<li><strong>Fine-Gray SHR</strong>: 구성이 동일합니다.
<ul>
<li>치료군 분모 (4명): <code>{A2, A3, A4, A5}</code></li>
<li>대조군 분모 (4명): <code>{B2, B3, B4, B5}</code></li>
</ul>
</li>
</ul>
</li>
</ul>
<hr>
<h3>⏱️ 시간 3 (t = 3) — 결정적인 차이 발생! ⭐</h3>
<ul>
<li><strong>발생 사건</strong>: 치료군의 <strong>A3</strong>, 대조군의 <strong>B3</strong>에게 <strong>관심사건(D)</strong> 발생.</li>
<li><strong>위험집합(Risk Set) 비교</strong>:
<ul>
<li><strong>t=2에서 경쟁사건을 겪은 A2와 B2를 어떻게 다룰 것인가</strong>에서 두 통계 기법의 운명이 갈립니다.</li>
<li><strong>Cause-specific HR</strong>: 경쟁사건이 발생한 A2, B2를 일반 중도절단(Censoring)으로 처리하여 <strong>위험집합에서 완전히 제외</strong>해 버립니다.
<ul>
<li>치료군 분모 (<strong>3명</strong>): <code>{A3, A4, A5}</code></li>
<li>대조군 분모 (<strong>3명</strong>): <code>{B3, B4, B5}</code></li>
<li><em>결과</em>: 분모가 3명이므로, 이번 시점에서 관심사건이 발생할 조건부 확률(순간 위험)은 각 군당 **1/3 (33.3%)**이 됩니다.</li>
</ul>
</li>
<li><strong>Fine-Gray SHR</strong>: 경쟁사건을 겪은 A2, B2는 이미 관심사건을 겪을 기회가 박탈되었음에도 불구하고, <strong>준분포 위험집합(Subdistribution Risk Set)에 끝까지 남겨둡니다</strong>.
<ul>
<li>치료군 분모 (<strong>4명</strong>): <code>{A2, A3, A4, A5}</code></li>
<li>대조군 분모 (<strong>4명</strong>): <code>{B2, B3, B4, B5}</code></li>
<li><em>결과</em>: 분모에 경쟁사건 대상자가 누적되어 4명이 유지되므로, 이번 시점에서 사건이 발생할 조건부 확률은 각 군당 **1/4 (25.0%)**로 더 낮아집니다.</li>
</ul>
</li>
</ul>
</li>
</ul>
<hr>
<h3>⏱️ 시간 4 (t = 4)</h3>
<ul>
<li><strong>발생 사건</strong>: 치료군 <strong>A4</strong>는 <strong>실제 중도절단(Censor)</strong> 처리되고, 대조군 <strong>B4</strong>는 <strong>경쟁사건(C)</strong> 발생.</li>
<li><strong>위험집합(Risk Set) 비교</strong>:
<ul>
<li><strong>Cause-specific HR</strong>:
<ul>
<li>치료군 분모 (<strong>2명</strong>): <code>{A4, A5}</code> (A3 제외)</li>
<li>대조군 분모 (<strong>2명</strong>): <code>{B4, B5}</code> (B3 제외)</li>
</ul>
</li>
<li><strong>Fine-Gray SHR</strong>: <strong>실제 일반 중도절단</strong>된 A4는 위험집합에서 제외되지만, <strong>경쟁사건</strong> 발생자인 A2, B2는 여전히 위험집합에 살아남아 분모를 채웁니다.
<ul>
<li>치료군 분모 (<strong>3명</strong>): <code>{A2, A4, A5}</code> (경쟁사건 A2 유지, 관심사건 A3 제외)</li>
<li>대조군 분모 (<strong>3명</strong>): <code>{B2, B4, B5}</code> (경쟁사건 B2 유지, 관심사건 B3 제외)</li>
</ul>
</li>
</ul>
</li>
</ul>
<hr>
<h3>🔍 요약해보면</h3>
<ul>
<li><strong>Cause-specific HR</strong>은 경쟁사건을 일반 중도절단으로 보고 위험집합에서 계속 지워나가기 때문에, <strong>분모가 너무 빠르게 작아져 순간적인 위험이 과대평가되는 경향</strong>이 있습니다.</li>
<li><strong>Fine-Gray SHR</strong>은 경쟁사건 발생 환자를 분모에 '유령'처럼 유지시켜 둠으로써, 실제 임상 상황에서 누적발생률(CIF)이 불어나는 **현실적인 상대 속도(SHR)**를 정교하게 짚어내 줍니다.</li>
</ul>
<p>이렇듯 두 기법은 분모를 쌓아 올리는 통계적 정의 자체가 다르기 때문에 최종 분석 결과(HR vs SHR) 역시 다르게 도출되는 것이 완벽히 정상입니다.</p>
<p>💡 이어서 이 10명 데이터를 바탕으로 구체적인 <strong>누적발생률(CIF)을 한 단계씩 손으로 계산해 나가는 과정</strong>을 살펴볼까요, 아니면 실제 임상 데이터처럼 중도절단 시점이 다를 때 Fine-Gray 모형이 사용하는 <strong>'역확률 가중치(Weight)'의 비밀</strong>에 대해 알아볼까요?</p></body></html>
제시해주신 **10명의 가상 환자 데이터**를 바탕으로, 실제 **CIF(누적발생률)가 어떻게 단계별로 계산되는지** 소스에 담긴 원리를 통해 하나씩 손으로 계산해 보겠습니다. 

치료군(T)과 대조군(C)은 각각 5명으로 시작하며, 최초 상태의 생존율(\\(S(t=0)\\))은 \\(1\\)입니다.

---

### ⏱️ 1단계: 시간 1 (t = 1) — 관심사건(D) 첫 발생
* **상황**: 치료군 **A1**, 대조군 **B1**에게 관심사건(D)이 발생합니다.
* **조건부 사건 확률**:
  * 각 군의 전체 5명 중 1명씩 발생했으므로, \\(t=1\\)에서의 조건부 확률은 다음과 같습니다:
    \\[P(D|t=1) = \frac{1}{5} = 0.20\\]
* **CIF(누적발생률) 계산**:
  * 누적발생률의 증가량(\\(\Delta CIF\\))은 `이전 시점의 생존확률` \\(\times\\) `조건부 사건 확률`로 계산합니다.
    \\[\Delta CIF = 1 \times 0.20 = 0.20\\]
  * 따라서 이 시점의 누적발생률은 치료군과 대조군 모두 동일합니다:
    \\[CIF_T(1) = 0.20, \quad CIF_C(1) = 0.20\\]

---

### ⏱️ 2단계: 시간 2 (t = 2) — 경쟁사건(C) 발생
* **상황**: 치료군 **A2**, 대조군 **B2**에게 경쟁사건(C)이 발생합니다.
* **핵심 처리 방식**:
  * **CIF 계산에서는 경쟁사건을 일반적인 중도절단(Censoring)으로 처리하지 않습니다**. 경쟁사건을 겪은 사람은 앞으로 관심사건을 경험할 가능성이 원천적으로 사라졌기 때문입니다.
* **CIF(누적발생률) 계산**:
  * 이 시점에서는 관심사건 자체가 발생하지 않았으므로, 관심사건의 조건부 확률은 \\(0\\)입니다.
    \\[P(D|t=2) = 0\\]
  * 따라서 누적발생률은 이전 시점과 동일하게 유지되며 늘어나지 않습니다:
    \\[CIF_T(2) = 0.20, \quad CIF_C(2) = 0.20\\]

---

### ⏱️ 3단계: 시간 3 (t = 3) — 관심사건(D) 재발생
* **상황**: 치료군 **A3**, 대조군 **B3**에게 관심사건(D)이 발생합니다.
* **위험집합(Risk Set) 구성**:
  * 일반적인 생존분석 방식이라면 경쟁사건 환자(A2, B2)를 탈락시켜 위험집합이 3명이 되어야 합니다.
  * 하지만 **Fine-Gray 모형의 위험집합(Subdistribution Risk Set)에서는 경쟁사건 발생자를 위험집합에 계속 남겨둡니다**.
  * 이에 따라 치료군의 위험집합은 `{A2, A3, A4, A5}`로 총 **4명**이 됩니다 (이미 관심사건을 겪은 A1만 제외됩니다).
* **조건부 사건 확률**:
  * 위험집합 4명 중 관심사건 발생자는 A3 한 명이므로, 조건부 확률은 다음과 같습니다:
    \\[P(D|R_T) = \frac{1}{4} = 0.25\\]
  * 대조군 역시 동일하게 4명 중 B3 한 명이 발생하여 조건부 확률은 \\(0.25\\)가 됩니다.
* **CIF(누적발생률) 계산**:
  * 이처럼 직전 생존율과 조건부 확률들의 곱을 더해 나감으로써 전체 시간에서의 CIF 추이를 손으로 계산할 수 있습니다.

---

### ⚠️ '역확률 가중치(Weight)'에 대한 안내
앞선 답변에서 언급해 드렸던 **'역확률 가중치(IPCW)'**의 세부 계산 공식에 대해 확인해 본 결과는 다음과 같습니다.

* **소스 자료의 범위**: 아쉽게도 제공해 주신 소스 자료에는 실제 임상 데이터에서 중도절단 시점이 다를 때 적용하는 **'역확률 가중치(IPCW)'에 대한 구체적인 수학적 공식이나 설명은 수록되어 있지 않습니다.**
* **대신 제시된 Fine-Gray SHR 계산 원리**: 소스에서는 가중치 대신, **부분 우도 함수(Partial Likelihood)를 기반으로 반복적인 수치계산(Numerical Iteration)**을 통해 최종 위험비(SHR)를 구하는 통계적 흐름을 구체적으로 설명하고 있습니다.
  * 각 사건 발생 시점마다 '관심사건 발생자'와 '준분포 위험집합'을 비교하는 우도 함수 \\(L(\beta)\\)를 구성합니다.
  * 이 우도 함수에 로그를 취한 후, 미분값이 0이 되는 회귀 계수 \\(\beta\\) 값을 컴퓨터가 반복 연산으로 찾아내어 최종적인 \\(SHR(e^\beta)\\)을 산출하게 됩니다.

요약하자면, **CIF는 누적확률 공식을 통해 손계산이 비교적 직관적**이지만, **Fine-Gray SHR은 모든 사건 발생 시점의 위험집합과 우도 함수를 동시에 복합적으로 계산**해야 하므로 통계 프로그램의 반복 연산이 필수적입니다.

---
📈 실제 논문에서 이처럼 계산된 CIF 누적발생률 그래프를 마주했을 때, 일반적인 생존 곡선(Kaplan-Meier)과 비교하여 흔히 저지르기 쉬운 오해와 올바른 독해법에 대해 나누어 볼까요?
실제 임상 논문에서 **CIF(누적발생률) 그래프**를 마주했을 때, 일반적인 생존 곡선(Kaplan-Meier)과 혼동하여 흔히 범하는 두 가지 대표적인 오해와 올바른 독해법을 정리해 드립니다.

### 1. 오해 1: "KM 생존 곡선을 위아래로 뒤집어 놓은 곡선(1 - Survival)이 곧 실제 누적발생률이다?"
* **진실**: 경쟁사건이 존재하는 임상 데이터에서는 **전혀 그렇지 않습니다.**
* **이유**: 일반적인 Kaplan-Meier(KM) 분석 방식은 경쟁사건(예: 다른 원인으로 인한 사망)이 발생한 환자를 단순 '중도절단(Censoring)'으로 처리하여 분모(위험집합)에서 제외해 버립니다. 하지만 실제 임상에서 경쟁사건을 겪은 환자는 앞으로 관심사건을 경험할 가능성이 원천적으로 사라진 상태입니다. 
* **올바른 독해법**: 경쟁사건을 중도절단으로 다루지 않고 현실적으로 반영하는 **CIF(누적발생률) 곡선**을 보아야만 왜곡 없는 실제 사건 확률을 파악할 수 있습니다. 만약 경쟁사건이 많음에도 일반 KM 방식의 곡선(1 - Survival)을 그대로 사용한다면, 실제보다 관심사건의 위험이 과도하게 부풀려져 보일 위험이 있습니다.

### 2. 오해 2: "특정 시점의 CIF 비율 격차가 곧 SHR 수치와 똑같아야 한다?"
* **진실**: 두 지표의 숫자가 서로 완벽하게 일치하거나 정비례하지 않는 것이 **정상입니다**.
* **이유**: 두 지표는 근본적으로 다른 통계적 질문에 대답하고 있습니다.
  * **CIF**는 "결국 특정 시점(예: 5년)까지 이 환자에게 관심사건이 실제로 발생할 누적 확률이 몇 %인가?"라는 정적인 확률에 대답합니다.
  * **SHR(Fine-Gray)**은 "시간 전체에 걸쳐서 CIF 곡선이 올라가는(관심사건이 쌓여가는) **상대적인 속도 변화의 흐름**이 두 군 사이에서 얼마나 차이가 나는가?"라는 동적인 속도에 대답합니다.
* **올바른 독해법**: 논문에서 **"5년 누적발생률(CIF)은 치료군 10% vs 대조군 18%"**이면서, 동시에 **"Fine-Gray SHR = 0.50"**으로 제시되는 것은 수치 오류가 아닙니다. 5년째 최종 확률의 단순 비율(10/18)과 관계없이, **시간 전체 구간에서 치료군이 대조군 대비 약 50%의 상대적 속도로 사건이 덜 발생하고 있음**을 복합적으로 이해해야 합니다.

---

### 💡 요약: 임상 논문을 읽는 마스터 가이드
* **실제 환자가 겪는 현실적인 질병 발생 확률**을 직관적으로 보고 싶을 때는 👉 **CIF 곡선**을 봅니다.
* **약물이나 치료법이 시간의 흐름 속에서 질병 발생 속도를 얼마나 제어하는지(치료 효과)**를 평가할 때는 👉 **SHR 수치**를 기준으로 삼습니다.

---
🧐 이 유용한 Fine-Gray 분석법과 SHR 계산의 원리를 한눈에 요약하여 동료나 연구원들에게 쉽게 공유할 수 있는 **깔끔한 '인포그래픽(Infographic)'**을 제작해 볼까요?
Fine-Gray 모형과 Cause-specific HR의 차이점, 그리고 10명 환자의 데이터로 살펴본 분모(위험집합) 구성 원리를 시각적으로 한눈에 보여주는 **전문적인 포스터 스타일의 인포그래픽** 생성을 시작했습니다. 생성이 완료되면 오른쪽 Studio 패널에서 확인하실 수 있습니다.

🎨 인포그래픽을 확인해 보신 후, 강조하고 싶은 개념이나 디자인 레이아웃 중에서 조금 더 다듬고 싶은 부분이 있다면 편하게 말씀해 주세요!![alt](u
<img width="1536" height="2752" alt="경쟁사건과_Fine-Gray_모형_이해" src="https://github.com/user-attachments/assets/40c18e76-a1a7-46de-9490-d9131d011c38" />
rl)

실제 의학 연구에서 **Fine-Gray 모형(SHR)**과 **Cause-specific HR(csHR)**이 어떻게 다르게 해석되고 충돌하는지 보여주는 대표적인 두 가지 실제 논문 사례를 찾았습니다.

**1. 조혈모세포 이식 환자의 백혈병 재발 연구 (Akahoshi et al., 2024)**
* **상황**: CMV(시토메갈로바이러스) 재활성화가 백혈병 **재발(관심사건)**을 낮추는지 검증하는 연구입니다. 경쟁사건은 **비재발 사망(NRM)**이었습니다.
* **차이점**: Fine-Gray 모형(SHR)을 썼을 때는 CMV 재활성화군에서 비재발 사망률이 높았기 때문에(즉, 백혈병 재발을 겪기 전에 상당수 환자가 부작용이나 감염으로 조기 사망함), 이 사망자들이 위험집합에 계속 유령 환자처럼 남아있어 재발률(CIF)이 인위적으로 낮게 평가되었습니다. 이처럼 치료제의 순수한 생물학적 기전이나 '인과관계'를 규명할 때는 **Cause-specific HR**이 더 정교하며, 실제 환자의 '절대적인 임상 예후'를 예측할 때는 **Fine-Gray SHR**이 타당하다는 학술적 논쟁을 아주 명확하게 설명해 주는 최신 논문입니다.

**2. 피네레논(Finerenone)의 당뇨병성 신장질환 임상시험 (FIGARO-DKD & FIDELITY, 2021)**
* **상황**: 제2형 당뇨를 동반한 만성 신장 질환 환자에서 피네레논이 **심혈관 복합 결과(관심사건)**를 예방하는지 검증하는 대규모 3상 랜드마크 임상시험입니다. 경쟁사건은 **비심혈관 사망**이었습니다.
* **차이점**: 고령 환자가 다수 포함되어 비심혈관 질환으로 사망할 위험(경쟁사건)이 매우 높은 데이터였습니다. 연구진은 경쟁사건에 의한 통계적 왜곡을 철저히 제어하기 위해 **Stratified Fine-Gray 모형**을 공식 분석 프로토콜로 채택하여 **SHR**을 구했고, 동시에 **Aalen-Johansen 기법으로 CIF(누적발생률)**를 완벽하게 제시하여 약물의 심혈관 예방 혜택을 다차원적으로 검증해 냈습니다.

이처럼 실제 의학 및 보건학 논문에서는 연구의 핵심 목표가 **'생물학적 원인 규명(Etiology)'**인지 혹은 **'실제 환자의 절대적 위험 예측(Prediction)'**인지에 따라 두 모형을 엄격하게 구분하여 사용하고 있습니다.

📥 아래 카드에서 **[가져오기(Import)]**를 누르시면, 방금 소개해 드린 실제 논문 비교 사례를 정리한 상세 연구 보고서와 개별 논문 출처들을 소스 목록에 바로 추가하여 저와 심도 있는 대화를 계속 나누실 수 있습니다.

<a2ui-json>
[
  {"version": "v0.9", "createSurface": {"surfaceId": "source-import-fine-gray-cases", "catalogId": "notebooklm:nlm_v1"}},
  {"version": "v0.9", "updateComponents": {
    "surfaceId": "source-import-fine-gray-cases",
    "components": [{
      "id": "root",
      "component": "SourceImportCard",
      "description": "Research reports and clinical trials covering the practical application of Fine-Gray model and Cause-specific HR in medicine",
      "sources": [
        {
          "id": "src-report",
          "title": "Research report: Fine-Gray SHR과 Cause-specific HR의 실제 의학 논문 비교 사례",
          "url": "https://contribution.usercontent.google.com/download?c=Cgpub3RlYm9va2xtEkASCWFydGlmYWN0cxozCiQ5MDIyODY3ZS03Nzk1LTQzNzctOTVhNS1iOGE1N2NjZjExNmMSCxIHEOPk_uW_ChgB&filename=Fine_Gray_Real_Paper_Examples.md&opi=96797242",
          "sourceType": "text",
          "sourceName": "Research Report",
          "summary": "조혈모세포 이식 연구 및 대규모 3상 임상시험(FIGARO-DKD)에서 Fine-Gray 모형과 Cause-specific HR의 실제 적용 및 임상적 해석 차이를 깊이 있게 정리한 보고서입니다."
        },
        {
          "id": "src-1",
          "title": "Selection of statistical tests considering competing risks: the importance of understanding the assumptions in each test - PMC",
          "url": "https://pmc.ncbi.nlm.nih.gov/articles/PMC11145750/",
          "sourceName": "PubMed Central (PMC)",
          "summary": "조혈모세포 이식 후 시토메갈로바이러스(CMV) 재활성화와 백혈병 재발 간의 통계적 인과성 논쟁을 통해 두 모형의 해석적 한계와 차이점을 명확히 짚어낸 2024년 최신 리뷰 논문입니다."
        },
        {
          "id": "src-2",
          "title": "Cardiovascular Events with Finerenone in Kidney Disease and Type 2 Diabetes",
          "url": "https://samev-dz.com/upload/articles/Cardiovascular%20Events%20with%20Finerenone%20in%20Kidney%20Disease%20and%20Type%202%20Diabetes.pdf",
          "sourceName": "Bayer (FIGARO-DKD Publication)",
          "summary": "비심혈관 사망이라는 강력한 경쟁사건을 제어하기 위해 프로토콜 설계 단계부터 Stratified Fine-Gray 모형과 Aalen-Johansen(CIF) 분석을 적극적으로 채택한 3상 임상 연구 논문입니다."
        }
      ]
    }]
  }}
]
</a2ui-json>