# 실험 설계서: A/B 신뢰도 검증 프로토콜 (MVP)

## 1) 목적
서비스의 A/B 사전 예측이 실제 결과 방향성과 유의미하게 일치하는지 검증하고,
일반 LLM 단독 방식 대비 신뢰도 우위가 있는지 평가한다.

---

## 2) 가설
- **H1 (Directionality):** 본 시스템의 A/B 승자 예측은 실제 실험 승자와 유의미하게 일치한다.
- **H2 (Trust):** 사용자 신뢰도 점수는 일반 LLM 결과보다 높다.
- **H3 (Actionability):** 보완 체크리스트 기반 수정안이 실제 성과 개선에 기여한다.

---

## 3) 실험 디자인

## 3.1 대상
- 1차: 게임 기획자 팀(우선)
- 2차: 브랜드 마케터, 1인 크리에이터

## 3.2 샘플
- 최소 `N=20` A/B 케이스(1차 파일럿)
- 권장 `N=50+` (통계 안정화)

## 3.3 비교군
- **Treatment:** Persona-grounded Predictive Audience Lab
- **Control:** Generic LLM only (동일 입력, 페르소나 검색/설명가능성 없이)

## 3.4 단위
- 실험 단위: A/B 케이스 1건
- 평가 단위: 세그먼트별 + 전체 집계

---

## 4) 절차
1. 실제 배포 전 A/B 초안을 준비
2. 동일 입력으로 Treatment/Control 각각 예측 생성
3. 각 방식의 승자 예측, 근거, 신뢰도, 체크리스트 저장
4. 실제 A/B 실행 후 관측 결과 수집(CTR/전환/잔존 등)
5. 사전 예측과 실제 결과를 매칭하여 정량 비교

---

## 5) 평가지표

## 5.1 정량 지표
- **Winner Accuracy:** 예측 승자 == 실제 승자 비율
- **Rank Correlation:** 세그먼트 선호 순위 상관
- **Calibration:** confidence bin별 실제 적중률 차이
- **Brier Score(선택):** 확률 예측 품질

## 5.2 정성 지표
- **Trust Score (Likert 1~7):** 결과를 의사결정에 사용할 의향
- **Interpretability Score:** “왜 이런 결론인지 이해 가능” 정도
- **Actionability Score:** 체크리스트가 수정 행동으로 이어지는 정도

---

## 6) 통계/판정 기준 (초안)
- H1 채택 기준: Winner Accuracy가 control 대비 **+10%p 이상** 또는 통계적으로 유의
- H2 채택 기준: 평균 Trust Score가 control 대비 **+0.7 이상**
- H3 채택 기준: 체크리스트 반영안의 실제 성과가 baseline 대비 개선 추세

> 참고: 최종 임계값은 도메인/샘플 수에 맞춰 파일럿 후 재보정

---

## 7) 데이터 수집 스키마
- `caseId`, `domain`, `date`
- `inputVersion`, `promptVersion`, `modelVersion`, `personaSliceVersion`
- `predictedWinner_treatment`, `predictedWinner_control`
- `confidence_treatment`, `confidence_control`
- `observedWinner`, `observedMetrics`
- `trustSurvey`, `interpretabilitySurvey`

---

## 8) 편향/위협 요인 및 완화
- **Selection bias:** 쉬운 케이스만 선택될 위험 → 케이스 선정 규칙 사전 등록
- **Leakage risk:** 사후 정보가 프롬프트에 유입될 위험 → 입력 잠금/로그 감사
- **Segment imbalance:** 특정 세그먼트 과대표집 → 가중치 또는 층화 집계
- **Novelty effect:** 초기 도구 신기효과 → 기간 확장 재측정

---

## 9) 실행 타임라인 (파일럿)
- Week 1: 프로토콜 확정/케이스 모집
- Week 2-4: 예측 생성 + 실제 A/B 운영
- Week 5: 집계/분석
- Week 6: 결과 리뷰 및 임계값 재설정

---

## 10) Go/No-Go 기준
- Go: H1/H2 최소 충족 + 운영 상 치명 리스크 없음
- No-Go: 방향성 정확도 우위 미확인 또는 신뢰도 개선 미미
