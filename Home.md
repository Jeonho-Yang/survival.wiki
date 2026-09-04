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
