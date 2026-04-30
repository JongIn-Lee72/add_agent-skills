# PRD: Predictive Audience Lab

## 1) Objective
Build a service that predicts likely audience reaction **before launch** for in-progress products or content.

Primary users (priority order):
1. Game planners
2. Brand marketers
3. Solo creators

Success means users can compare alternatives (e.g., A/B concept variants), receive explainable predictions, and make safer pre-launch decisions.

---

## 2) Problem Statement
Teams currently rely on intuition or generic LLM outputs that are hard to trust. They need:
- Persona-grounded forecast before spending production budget
- Evidence-backed explanation, not just a score
- Actionable guidance (what to improve, what to verify experimentally)

---

## 3) Users & Jobs-to-be-Done
### Primary Persona: Game Planner
- **When** planning a feature/event/live-ops concept
- **I want** to estimate segment-level reaction and risk before rollout
- **So I can** prioritize options with higher retention/engagement potential

### Secondary Persona: Brand Marketer
- Compare campaign message variants by target segment before launch.

### Tertiary Persona: Solo Creator
- Validate positioning/thumbnail/hooks quickly with minimal setup time.

---

## 4) Scope
### In Scope (MVP)
- Template GUI for target-user input
- Automatic persona query generation from target-user input
- Persona extraction from persona DB
- Template GUI for product/content input
- LLM simulation using product input + persona context
- Output bundle:
  1) Virtual interview
  2) SWOT
  3) Validation checklist (what to verify next)
  4) Predicted reaction summary
- Explainability metadata on outputs (rationale, confidence, failure conditions)

### Out of Scope (MVP)
- Real-time ad platform publishing integration
- Fully automated experimentation orchestration
- Industry-wide custom templates beyond the first core persona set

---

## 5) Product Workflow
1. User fills target-user template in GUI.
2. System normalizes fields and auto-builds persona DB query.
3. System retrieves target personas/segments from DB.
4. User fills product/content template in GUI.
5. Orchestrator sends product profile + persona context to selected LLM(s) (e.g., Opus, GPT).
6. System synthesizes and returns:
   - segment-level expected reactions
   - SWOT
   - virtual interview transcript snippets
   - validation checklist
7. User compares A/B variants and exports report.

---

## 6) Functional Requirements
### FR-1 Input Experience
- The system must provide guided template forms for:
  - target audience profile
  - product/content profile
- Time-to-first-result target: under 10 minutes for first-time users.

### FR-2 Persona Retrieval
- The system must convert structured + free-text target input into DB query filters.
- The system must support hybrid retrieval (metadata filters + semantic similarity).

### FR-3 Simulation Engine
- The system must run persona-grounded simulations per segment.
- The system must support at least one model-routing strategy (single model + optional fallback).

### FR-4 Output Artifacts
- The system must return four standard artifacts (virtual interview, SWOT, checklist, predicted reaction).
- The system must include explainability fields:
  - supporting factors
  - confidence level
  - conditions where prediction may fail

### FR-5 Comparison Mode
- The system should support A/B variant input and side-by-side comparison output.

---

## 7) Non-Functional Requirements
- **Usability:** Minimal cognitive load; guided templates, progressive disclosure.
- **Interpretability:** Every conclusion includes rationale and uncertainty.
- **Traceability:** Store prompt/model/version metadata for reproducibility.
- **Latency:** first full report in acceptable interactive time for planning workflow.
- **Security/Privacy:** avoid raw PII persistence by default; sanitize logs.

---

## 8) Architecture (Logical)
- **Frontend:** template-based GUI for target and product inputs + result viewer
- **Orchestrator API:**
  - input normalization
  - persona query builder
  - persona retriever
  - prompt composer
  - LLM router
  - result synthesizer
  - output validator
- **Data Layer:**
  - persona DB (metadata + vector embedding)
  - run logs / reports
  - template configuration

---

## 9) Metrics (Success Criteria)
### Product Metrics
- A/B test trust score improvement (vs baseline workflow)
- Prediction agreement with observed post-launch directionality
- User-perceived trust vs generic LLM output

### Operational Metrics
- Median time to first insight
- Completion rate of report generation
- Re-run rate for alternative variant exploration

---

## 10) Validation Plan
1. Pilot with game planners first (highest-priority persona).
2. Run 20+ paired evaluations:
   - generic LLM output vs persona-grounded output
3. Measure:
   - trust score
   - usefulness score
   - directional agreement after real-world A/B or launch data

---

## 11) Risks & Mitigations
- **Risk:** Persona dataset bias
  - **Mitigation:** segment coverage checks + calibration reviews
- **Risk:** Overconfidence in generated outputs
  - **Mitigation:** mandatory uncertainty/failure-condition fields
- **Risk:** Input fatigue
  - **Mitigation:** template defaults, saved profiles, quick mode

---

## 12) Release Plan
### Phase 1 (MVP)
- Core flow + 4 output artifacts + explainability fields

### Phase 2
- Game-specific simulation tuning and benchmark suite

### Phase 3
- Domain expansion (brand/creator templates) + collaboration/report features

---

## 13) Open Questions
- Which confidence calibration method should be the default?
- How should NIA dataset slices be versioned for reproducible simulation?
- What is the minimum benchmark threshold to claim “more trustworthy than generic LLM”?
