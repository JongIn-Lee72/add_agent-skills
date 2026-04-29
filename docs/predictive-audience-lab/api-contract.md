# API Contract (MVP)

## 1) 설계 원칙
- Contract-first
- 일관된 에러 스키마
- 입력 경계 검증(Validation at boundary)
- 호환성: 필드 추가 우선, 파괴적 변경 금지

---

## 2) 공통 규약

### Base
- Base URL: `/v1`
- Content-Type: `application/json`
- Idempotency-Key 지원(시뮬레이션 생성)

### Error Shape
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request payload",
    "details": {}
  }
}
```

### Status Codes
- `200` 성공 조회
- `201` 생성 성공
- `400` 요청 형식 오류
- `404` 리소스 없음
- `409` 충돌(중복 실행 등)
- `422` 도메인 검증 실패
- `500` 서버 오류

---

## 3) 엔드포인트

## 3.1 타겟 정규화
`POST /simulations/target-profile:normalize`

### Request
```json
{
  "projectId": "proj_001",
  "targetInput": {
    "demographic": {"ageRange": "20-34", "region": "KR"},
    "psychographic": {"interests": ["gaming", "streaming"]},
    "behavioral": {"preferredChannels": ["youtube", "discord"]},
    "constraints": {"budgetLevel": "low"},
    "freeText": "모바일 RPG에 익숙한 라이트 유저"
  }
}
```

### Response 200
```json
{
  "normalizedTargetProfile": {
    "segments": ["light_rpg_players", "value_sensitive_users"],
    "attributes": {"ageRange": "20-34", "region": "KR"}
  },
  "queryPreview": {
    "metadataFilter": {"ageRange": "20-34", "region": "KR"},
    "semanticQuery": "light mobile RPG users with value sensitivity"
  }
}
```

## 3.2 페르소나 검색
`POST /personas/search`

### Request
```json
{
  "projectId": "proj_001",
  "normalizedTargetProfile": {
    "segments": ["light_rpg_players"]
  },
  "topK": 20
}
```

### Response 200
```json
{
  "personaCandidates": [
    {"personaId": "p_001", "score": 0.91, "tags": ["rpg", "casual"]}
  ],
  "segmentSummary": {
    "coverage": 0.84,
    "warnings": ["gender distribution skewed"]
  }
}
```

## 3.3 시뮬레이션 실행
`POST /simulations`

### Request
```json
{
  "projectId": "proj_001",
  "targetProfile": {"segments": ["light_rpg_players"]},
  "personaIds": ["p_001", "p_017"],
  "productProfile": {
    "category": "game_event",
    "coreMessage": "주말 한정 레이드",
    "variantA": {"title": "A안", "description": "고난도, 고보상"},
    "variantB": {"title": "B안", "description": "중난도, 안정 보상"}
  },
  "analysisOptions": {
    "outputs": ["virtual_interview", "swot", "validation_checklist", "reaction_summary"],
    "modelPolicy": "primary_gpt_fallback_opus"
  }
}
```

### Response 201
```json
{
  "simulationId": "sim_20260429_001",
  "status": "queued"
}
```

## 3.4 시뮬레이션 결과 조회
`GET /simulations/{simulationId}`

### Response 200
```json
{
  "simulationId": "sim_20260429_001",
  "status": "completed",
  "results": {
    "reactionSummary": {
      "segmentResults": [
        {
          "segment": "light_rpg_players",
          "variantPreference": "B",
          "confidence": 0.73,
          "rationale": ["lower fatigue risk", "clearer reward expectation"],
          "failureConditions": ["high-skill cohort ratio increases"]
        }
      ]
    },
    "virtualInterviews": [],
    "swot": {"strengths": [], "weaknesses": [], "opportunities": [], "threats": []},
    "validationChecklist": []
  },
  "trace": {
    "model": "gpt-x",
    "promptVersion": "pv_1.0.0",
    "personaSliceVersion": "nia_slice_2026_04"
  }
}
```

## 3.5 리포트 내보내기
`POST /simulations/{simulationId}/exports`

### Request
```json
{
  "format": "pdf"
}
```

### Response 201
```json
{
  "exportId": "exp_001",
  "downloadUrl": "https://..."
}
```

---

## 4) 데이터 모델 (요약)

### Simulation
- `simulationId`
- `projectId`
- `status` (`queued|running|completed|failed`)
- `targetProfile`
- `personaIds[]`
- `productProfile`
- `analysisOptions`
- `results`
- `trace` (model/prompt/data slice)
- `createdAt`, `updatedAt`

### Validation Rules (예시)
- `targetInput.demographic` 또는 `freeText` 중 최소 1개 필수
- `productProfile.variantA` 필수
- A/B 비교 모드일 때 `variantB` 필수
