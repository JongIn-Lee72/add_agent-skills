# Persona Data Preprocessing & Integration Guide

## 1) 문서 목적
본 문서는 Hugging Face `nvidia/Nemotron-Personas-Korea`를 Predictive Audience Lab의 페르소나 DB로 연동할 때,
서비스 목적(반응 예측/비교)과 API 성능을 동시에 만족하기 위한 전처리/인덱싱/연동 기준을 정의한다.

---

## 2) 데이터셋 개요
- Source: https://huggingface.co/datasets/nvidia/Nemotron-Personas-Korea
- 규모: 약 100만 rows, 다수 필드(대용량)
- 성격: 한국 분포 기반 합성 페르소나 데이터

운영 관점 핵심 결론:
- 원본 전체를 그대로 온라인 질의에 사용하면 검색/추론 latency 및 비용이 급격히 증가할 수 있음
- 목적 적합 필드 선별 + 계층형 인덱스 + 조건부 심층 추론이 필요

---

## 3) 서비스 목적 기반 최소 스키마

## 3.1 유지 필드 (MVP)
- `persona_id`
- `persona_type`
- `region_sido`  
  > **피드백 반영:** API 전체 성능을 위해 `region_sigungu`는 유지하지 않음
- `sex`
- `age_bucket` (원본 age에서 버킷화)
  > **도메인 필터:** 서비스 목적에 맞춰 `age >= 50` 샘플은 온라인 페르소나 DB에서 제외
- `occupation`
- `education`
- `persona_text`
- `source_dataset_version`

## 3.2 파생 필드
- `target_tags[]` (도메인 태그)
- `embedding_vector`
- `quality_score`
- `token_len`

## 3.3 제거/축약 기준
- 실시간 추론에 직접 사용되지 않는 장문/중복 필드
- `region_sigungu` 등 지나치게 세분화되어 검색 cardinality와 latency를 높이는 필드

---

## 4) 전처리 파이프라인

## Step A. 정합성/정규화
1. 결측치/이상치 검사
2. 범주 표준화(직업/학력/지역)
3. age -> age_bucket 변환
4. 연령 필터 적용: `age >= 50` 샘플 제거(오프라인 아카이브만 유지 가능)

## Step B. 텍스트 최적화
1. persona_text 정규화
2. 요약 텍스트 생성(120~180 tokens)
3. token_len 산출

## Step C. 중복 제거/샘플 균형
1. near-duplicate 제거
2. strata(성별/연령/직업/region_sido) 균형화
3. 과대표집 세그먼트 다운샘플링

## Step D. 임베딩/인덱스
1. 한국어 임베딩 생성
2. metadata index + vector index 분리
3. ANN 인덱스 구성(HNSW/IVF 등)

---

## 5) 검색/연동 아키텍처

## 5.1 Hybrid Retrieval
1. metadata pre-filter (`age_bucket`, `sex`, `region_sido`, `occupation`, `persona_type`)
2. vector search topK (예: 30)
3. rerank (적합도 + 다양성 + quality_score)
4. LLM 입력용 최종 컨텍스트 k=8~12

## 5.2 계층형 저장소
- Tier-0 (Hot): 고빈도 세그먼트(빠른 응답)
- Tier-1 (Warm): 일반 질의
- Tier-2 (Cold): 전체 원본/배치 분석

---

## 6) API 연동 정책
- `POST /simulations/target-profile:normalize`
  - target 입력을 표준 필드(특히 `region_sido`)로 정규화
- `POST /personas/search`
  - topK 기본값 작게 시작(예: 10~20), 필요시 확장
- `POST /simulations`
  - persona 컨텍스트 토큰 상한 적용

### 성능 가드레일
- 1회 시뮬레이션 최대 세그먼트 수 제한
- persona 컨텍스트 최대 토큰 제한
- cache hit 우선 정책

---

## 7) 비용/성능 최적화 기준

## 운영 KPI
- p95 retrieval latency
- p95 simulation latency
- Cost per Simulation
- Cache Hit Rate
- Premium Model Ratio

## 품질 KPI
- Winner Accuracy
- Rank Correlation
- Trust Score
- Interpretability Score

정책 원칙:
- 비용 KPI 개선과 함께 품질 KPI 비열화(non-inferiority) 확인

---

## 8) 검증 계획
- 파일럿 최소 20건, 권장 50건+
- Baseline(기존 정책) vs Optimized(본 문서 정책)
- 통과 기준(예시):
  - 비용 20% 이상 절감
  - 품질 지표 비열화
  - API p95 latency 목표 충족

---

## 9) 리스크 및 대응
- 리스크: 연령 상한 필터로 일부 시장 대표성 저하
  - 대응: 50+ 전용 분석이 필요해지면 별도 워크스페이스/정책으로 분리 운영
- 리스크: 지역 세분화 감소로 미세 타겟팅 약화
  - 대응: region_sido + 관심사/행동 태그 결합으로 보완
- 리스크: 캐시 stale 데이터
  - 대응: TTL + dataset version 기반 무효화
- 리스크: 검색 다양성 저하
  - 대응: rerank에 diversity 항목 강제
