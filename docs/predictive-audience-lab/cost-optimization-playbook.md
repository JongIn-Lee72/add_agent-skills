# 운영비 최소화 설계 가이드 (Cost Optimization Playbook)

## 1) 목적
Predictive Audience Lab의 신뢰도를 유지하면서, 시뮬레이션 1건당 비용(Cost per Simulation)을 지속적으로 낮추기 위한 운영/아키텍처 원칙을 정의한다.

---

## 2) 비용 구조 분해
운영비는 아래 3개 축이 대부분을 차지한다.

1. **LLM 추론 비용**
   - 결과 4종(가상 인터뷰/SWOT/체크리스트/예상 반응) 생성 토큰
   - A/B 비교 시 variant별 추가 토큰
2. **Retrieval 비용**
   - 페르소나 검색(topK 증가, 반복 조회)
3. **오퍼레이션 비용**
   - 재실행, 내보내기, 로그/모니터링, 장애 대응

---

## 3) 핵심 설계 원칙

## 원칙 A: Two-Stage Inference (기본 저비용, 조건부 고비용)
- **Stage A (저비용 기본 경로)**
  - 타겟 정규화, 1차 반응 요약, A/B 러프 비교
  - 기본 모델: 중저가/고속 모델
- **Stage B (정밀 경로)**
  - 가상 인터뷰 확장, 반례 분석, 신뢰도 보정
  - 승격 조건을 만족한 케이스만 고가 모델 사용

### 승격 조건 예시
- confidence < 0.60
- A/B preference margin < 0.05
- 사용자가 "심층 분석" 명시 요청

---

## 원칙 B: Output Progressive Generation (요약 우선)
- 기본 응답: 요약 + 핵심 근거 + 체크리스트 축약본
- 상세 산출물(인터뷰 전문, SWOT 상세)은 탭 클릭 시 지연 생성
- 목적: 평균 토큰 사용량 감소 + 초기 응답속도 개선

---

## 원칙 C: Retrieval Budgeting
- 기본 `topK`를 작게(예: 8~12) 시작하고 필요 시 확장
- `targetProfile` 해시 기반 캐시로 반복 검색 억제
- `personaSliceVersion` 단위 캐시 무효화 정책 적용

---

## 원칙 D: A/B Diff Inference
- 공통 컨텍스트는 한 번만 구성하고 Variant A/B는 차이점만 추론
- 동일 타겟·세그먼트에서 인터뷰 샘플 일부 재사용

---

## 원칙 E: Hard Budget Guardrails
프로젝트 단위로 아래 상한을 둔다.
- 월간 토큰 예산
- 실행당 최대 세그먼트 수
- 고가 모델 사용 비율 상한
- export 호출 빈도 상한

초과 시 자동 조치:
- 저비용 모드 강제 전환
- 상세 산출물 지연/제한
- 배치 큐 처리

---

## 4) 운영 정책(권장 기본값)
- 기본 모델 정책: `primary_cheap_fallback_premium`
- 초기 `topK`: 10
- 기본 생성:
  - reaction summary (필수)
  - validation checklist (축약)
  - virtual interview (3 persona 샘플)
  - SWOT (요약형)
- 심층 요청 시:
  - virtual interview 확장
  - 반례 탐색 강화
  - calibration 리포트 포함

---

## 5) 비용-품질 동시 관리 KPI

## 비용 KPI
- Cost per Simulation
- Token per Artifact
- Premium Model Ratio
- Cache Hit Rate

## 품질 KPI
- Winner Accuracy
- Rank Correlation
- Trust Score
- Interpretability Score

> 운영 원칙: 비용 KPI가 개선되어도 품질 KPI가 임계치 아래로 내려가면 롤백

---

## 6) 실험/검증 방법
- A/A 테스트: 정책 변경 전후 편향 점검
- A/B 테스트: 기존 정책 vs 비용 최적화 정책
- 최소 샘플: 20건(파일럿), 권장 50건 이상
- 판정: 비용 20% 절감 + 품질 지표 비열화(non-inferiority)

---

## 7) 실행 로드맵 (4주)
- Week 1: 계측 추가 (토큰/모델/캐시/latency)
- Week 2: Two-Stage Inference 적용
- Week 3: Progressive Generation + Guardrails 적용
- Week 4: 검증 리포트/운영 기준 확정

---

## 8) 리스크와 대응
- 리스크: 저비용화로 설명력 저하
  - 대응: 기본 응답에 근거/불확실성 필수 포함
- 리스크: 캐시로 인한 최신성 저하
  - 대응: TTL + 데이터 슬라이스 버전 기반 무효화
- 리스크: 모델 라우팅 복잡도 증가
  - 대응: 정책 버전 관리 + 실패 시 단일 경로 fallback
