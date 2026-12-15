# ROADMAP — NormOS Host

**Status:** active · **Revised:** 2026-12-13 (previous version: pilot checklist, all boxes unchecked)  
**Architecture:** [ARCHITECTURE.md](../ARCHITECTURE.md) (HM-001)  
**Product documents:** [FUNCTIONALITY_MAP.md](product/FUNCTIONALITY_MAP.md) · [USER_QUESTIONS.md](product/USER_QUESTIONS.md) · [OPEN_QUESTIONS.md](product/OPEN_QUESTIONS.md) · [INVENTORY](product/INVENTORY_2026-12-13.md)  
**UI vocabulary:** Appendix B in `normos-lab-demo` (`docs/theory/appendix-B-interface-glossary.md`)

This roadmap is **ordered, not calendar-bound**. If work pauses, resume from the first open item. Progress is measured by checkboxes, not by elapsed time.

Legend: ✔ done (verified) · ~ partial · ☐ open · ? not verified

---

## Scope (revised)

A hosted web service. Nothing is installed on the user's computer. Hosted by the project operator (own server or cloud), not on municipality servers.

- Users: **hromadas** (registered; the hromada **admin** manages roles inside the hromada — working assumption, not final) and **individual users**
- Works only inside the processed norms package (currently 56 cards based on 43 acts) and says so openly
- Always shows the basis (act, article, edition date); gives no legal conclusions
- Form and substance are checked separately (see FUNCTIONALITY_MAP.md, block B)

**Not now:** the AI assistant on the internal base (hypothesis, block G), collision search (block H), procedure handbook (block C). They depend on user feedback and on the decisions in OPEN_QUESTIONS.md.

---

## What exists today (details: INVENTORY)

- [x] Django project, login / logout, admin
- [x] `Tenant` and `UserProfile` with roles (secretary, lawyer, viewer, hromada admin)
- [x] Text analysis: verbs, modality, roles, linked norm cards; highlighted document; inspector; graph; HTML export
- [x] Norms package `msu_ua`: 56 cards, verb registry (~88 lemmas), OOV queue
- [x] Research console (staff only): registry triage, OOV queue, golden tests (4/4)
- [x] Draft editor from templates (work in progress)
- [ ] Not real yet: chat (browser-side stub), "Documents" (static links), "Knowledge base" (empty link), `.docx` upload (claimed, not supported), search, saving of documents and results

---

## Original 14-day checklist: status on 2026-12-13

| Day | Task | Status |
|-----|------|:----:|
| 1 | README and ARCHITECTURE aligned with HM-001 | ~ (ARCHITECTURE rewritten 15 Aug) |
| 2 | Short `HOST.md` | ~ (still describes Flask/FastAPI; needs rewrite) |
| 3 | Tenant + user profile with `role`; `migrate` | ✔ |
| 4 | Superuser; first tenant in Admin | ✔ |
| 5 | Login / logout | ✔ |
| 6 | Login-required workspace (anonymous redirected) | ☐ (workspace and analysis API open without login) |
| 7 | Paste text → result page + disclaimer | ~ (real analysis exists; check the disclaimer on the result page) |
| 8 | Enforce `tenant_id` on any saved data | ☐ (nothing is saved yet) |
| 9 | Seed 2–3 test tenants, 3–4 users each | ? |
| 10 | Wire analysis core; replace stub | ✔ (Host's own pipeline, not the lab core) |
| 11 | Result UI in plain language | ☐ (internal wording still visible) |
| 12 | `Analysis` model (optional) | ☐ |
| 13 | `docs/PILOT.md` | ☐ (file does not exist) |
| 14 | Acceptance run: two tenants, isolation | ☐ |

---

## Next, in order

### Phase 1 — prepare the first showing (screenshots first, not the live app)

- [ ] 1.1 Decide what to hide from the menu (chat stub, "Knowledge base", the `.docx` claim) — OPEN_QUESTIONS B5
- [ ] 1.2 Plain-language labels on the screens that will be shown (Appendix B subset; legal review of the open items first)
- [ ] 1.3 Prepare the showing: 1–2 public documents run through the system in advance; screenshots; every item labelled "works / partly / planned"; one slide "what is covered" (56 cards, 43 acts)
- [ ] 1.4 Show each user separately; record answers in USER_QUESTIONS.md; update statuses in OPEN_QUESTIONS.md
- [ ] 1.5 After the showings: confirmed questions, coverage (in the package / partly / none), priorities → update FUNCTIONALITY_MAP.md

### Phase 2 — first improvements (order set by user feedback; typical candidates)

- [ ] 2.1 Search by keywords, act and article (A1–A4)
- [ ] 2.2 Completeness check, deadline extraction, three states with explanations (B2–B4)
- [ ] 2.3 Formal compliance of documents (B10–B12), list of checks written with a records-management specialist
- [ ] 2.4 First-run help, sample document, plain labels (E1–E2)
- [ ] 2.5 "No answer" queue (F2)
- [ ] 2.6 `.docx` upload (B8)

### Phase 3 — conditions before any user data is stored

- [ ] 3.1 Decision: what is stored, for how long, on what consent (OPEN_QUESTIONS B2); legal advice (Ю4)
- [ ] 3.2 Tenant isolation implemented and tested (original days 8 and 14)
- [ ] 3.3 How a hromada admin is verified; minimal rights set; admin succession
- [ ] 3.4 Login required on every page and API (security items are deferred by the owner; revisit before any user data)
- [ ] 3.5 Action log (who did what)

### Phase 4 — hypotheses (6–24 months)

- [ ] 4.1 Procedure handbook with the user's own regulation (C1–C3)
- [ ] 4.2 Assistant on the internal base, no external AI services (G1–G3)
- [ ] 4.3 Collision search between council decisions and laws (H1–H5)
- [ ] 4.4 Change impact: which decisions rely on a changed norm

---

## Acceptance

**Ready to show (screenshots):** Phase 1 items 1.1–1.3 done; every statement in the presentation has a "works / partly / planned" label.  
**Ready for a live pilot with a hromada:** Phase 3 items 3.1–3.4 done; two tenants verified for isolation; disclaimer visible on every result.

---

## Explicitly deferred

| Item | When to revisit |
|------|-----------------|
| Security hardening (`db.sqlite3` in the repository, open APIs) | Owner decision: deferred; revisit before Phase 3 |
| AI assistant / LLM connector | After Phase 1–2 feedback |
| Self-registration of hromadas | After 3.3 (verification design) |
| Postgres in production | Before an external pilot server |
| Wider `msu_ua` package | By user questions marked "not in the package" |
| Event bus / package manager | Per HM-001 "later" |

---

## How to use after a pause

1. Open this file.
2. Find the first open item in "Next, in order".
3. Continue from there.
4. If work taught something new, change **one** short note in the relevant product document — do not rewrite the roadmap from scratch.

---

*ROADMAP_HOST — ordered checklist; revised 2026-12-13.*
