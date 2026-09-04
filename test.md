Cox PH와 CIF의 차이
<html><head></head><body><p>네. <strong>Cox PH와 CIF의 차이</strong>를 임상시험 예시로 보면 아주 명확합니다.</p><h3>예: 5,000명 Phase 3 임상시험</h3><p>약제군 2,500명 vs 대조군 2,500명에서 <strong>3-point MACE</strong>를 평가한다고 하겠습니다.</p><p>그런데 사망이 먼저 발생하면 이후 MACE를 관찰할 수 없습니다.<br>이때 <strong>사망이 competing event</strong>가 됩니다.</p>
분석 | 질문 | 결과 예
-- | -- | --
Cox PH | 현재까지 MACE가 발생할 **순간적인 위험(hazard)**이 얼마나 다른가? | HR 0.78
CIF | 실제로 일정 시점까지 MACE가 발생할 누적 확률은 얼마인가? | 3년 CIF 8.0% vs 10.2%
Fine–Gray | competing risk를 고려하여 MACE의 CIF 차이를 HR 형태로 비교 | sHR 0.77

<p>치료군에서는 <strong>비심혈관 사망이 더 많습니다.</strong></p><p>비심혈관 사망을 한 사람은 이후 MACE가 발생할 수 없습니다.</p><p>따라서 비심혈관 사망은 단순한 <strong>censoring</strong>이 아니라 <strong>competing event</strong>입니다.</p><p>이 때문에</p><p><strong>Cox 분석 → MACE의 cause-specific hazard</strong></p><p>와</p><p><strong>Fine–Gray → MACE의 subdistribution hazard</strong></p><p>가 서로 다른 질문을 답하게 됩니다.</p><hr><h3>핵심을 한 문장으로 정리하면</h3><blockquote><p><strong>Cox PH는 “MACE가 지금 발생할 위험(hazard)이 얼마나 다른가?”를 보고, CIF는 “시간이 지나면서 실제 MACE가 발생할 누적확률이 얼마인가?”를 봅니다.</strong></p></blockquote><p>그리고 competing risk가 중요한 임상시험에서는 <strong>Cox HR만 보고 실제 누적 발생률을 판단하면 안 되고, CIF를 함께 보는 것이 중요합니다.</strong></p><p>원하시면 다음 단계로 **5,000명 실제 원자료를 만들어서 → Cox HR 0.78 → Kaplan–Meier → CIF → Fine–Gray sHR → interaction p-value → FDA 심사관의 해석**까지 숫자를 한 줄씩 계산해드릴 수 있습니다.</p></body></html>