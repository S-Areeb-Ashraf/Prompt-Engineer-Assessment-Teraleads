# Teraleads Prompt Engineer Assessment

---

## Repository Structure

```
teraleads-prompt-engineer-assessment/
├── task1_prompt_engineering/     # Prompt analysis, v2 rewrite, eval design, adversarial tests
├── task2_reminder_service/       # Python package: SSML generation + async TTS client
├── task2b_bug_analysis/          # Three Python bug analyses
├── task3_rag_design/             # Voice FAQ RAG system architecture
├── task4_arabic_localization/    # Gulf Arabic localization brief
├── task5_critique/               # Junior engineer answer critique
└── docs/                         # Full assessment solutions document (.docx)
```

---

## Task Summary

| Task | Topic | Location |
|------|-------|----------|
| Task 1 | Prompt Iteration & Evaluation | `task1_prompt_engineering/` |
| Task 2 | `reminder_service` Python Package | `task2_reminder_service/` |
| Task 2b | Python Bug Analysis | `task2b_bug_analysis/` |
| Task 3 | RAG System Design | `task3_rag_design/` |
| Task 4 | Arabic/Saudi Localization | `task4_arabic_localization/` |
| Task 5 | Junior Engineer Critique | `task5_critique/` |

---

## Quickstart (Task 2 — Python Package)

```bash
cd task2_reminder_service
pip install -e ".[dev]"
pytest
```

All 18 tests pass in under 5 seconds.

---

## Written Deliverables

All written answers (Tasks 1, 2b, 3, 4, 5) are available in two places:
- **This repo** — as individual Markdown files inside each task folder
- **Google Doc** — shared with the Teraleads review team (linked in submission email)
- **Full document** — `docs/Teraleads_Assessment_Solutions.docx`

---

## Key Design Decisions (Quick Reference)

- **Task 1:** V2 prompt enforces turn-by-turn slot collection, digit readback, explicit scope boundaries, and a typed tool call schema — addressing 7 identified failure modes in the original prompt.
- **Task 2:** `Appointment` model is frozen (immutable) to enforce idempotency at the type level. Kill switch chosen over circuit breaker for operational simplicity in a batch-oriented service.
- **Task 3:** Hybrid retrieval (dense + BM25) with reranking. Hard 10-second voice output cap. PHI scan at ingest before any content enters the vector store.
- **Task 4:** Family-mediated booking is the primary UX difference in the Saudi market. Gulf Arabic requires a TTS engine with Gulf voice support, not MSA.
- **Task 5:** Temperature increases hallucination (not decreases). "Do not hallucinate" instructions have no mechanistic effect. LoRA fine-tuning does not reliably fix hallucinations.
