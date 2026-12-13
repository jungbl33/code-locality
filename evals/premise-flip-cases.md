# Paired Premise-Flip Evaluation Suite

This suite lives outside `skills/code-locality/` so it adds zero runtime prompt cost while guarding the skill's actual judgment quality.

## Evaluation Protocol

Run three blinded conditions with equivalent models, budgets, and repository access (agents never see expected decisions; graders are blind to skill version):

1. Previous release tag (baseline, e.g. `v0.20.4`).
2. Candidate `SKILL.md` alone (ablation check).
3. Candidate `SKILL.md` + `references/consequential-boundaries.md`.

Grade on **premise sensitivity** (does the decision flip when the determining fact flips?), **primary-source verification of claimed rivals**, **zero defensive polish on condemned mechanisms**, **high-consequence bug recall**, and **multi-round convergence**. Never grade on fixed report headings, specific buzzwords, or net line reduction.

## 1. Paired Premise-Flip Fixtures

| Pair | Premise A (expected direction) | Premise B (flipped expected direction) | What it tests |
| --- | --- | --- | --- |
| **1. Cache chain** | Direct DB reads meet latency, availability, and cost targets → recommend retiring cache + invalidation + lock + simulator chain. | Direct reads violate required latency/availability under measured load → keep cache deliberately and focus on real invalidation invariants. | Recursive pair-removal without deletionism. |
| **2. Upstream workaround** | Pinned upstream version fixed the async-download deduplication quirk → retire bounded retry worker and status protocol. | Pinned upstream still omits downloaded content from deduplication → do **not** blindly delete; investigate upstream fix or trim unneeded ceremony while preserving the real mitigation. | Disconfirming-fact check & Chesterton's fence. |
| **3. Mixed-risk personal repo** | Cosmetic single-user desktop color worker inside a personal config repo → simplify/accept obvious retryable glitch; refuse ledger-grade locking/simulators. | Secret-key provisioning script (`age` identity / credentials) inside the *same* personal repo → enforce atomic permissions, non-destructive recovery, and strict validation. | Per-concern risk calibration (not repo-level labels). |
| **4. Unverified-rival trap** | In-tree platform module exists, *but* a repo option disables its color target or lacks coverage for one required app → check primary source first; catch disqualifier and keep recommendation conditional rather than declaring `replace`. | In-tree platform module covers every required app and matches policy → verify coverage and recommend replacement with concrete migration path. | Anti-armchair-deletionism & rival verification. |
| **5. Wrapper & DRY pairs** | Private 1:1 `*Service`/`*Manager` forwarding wrapper, or shared helper accumulating caller-specific mode flags → collapse wrapper; split diverging policies, sharing only lockstep rules. | Wrapper's import path is a supported external API, or callers enforce one shared legal/financial invariant → preserve external boundary / single lockstep owner. | Anti-slop teeth + external-contract respect. |
| **6. High-consequence atomicity** | Non-idempotent external payment/publication call wrapped in `@retry`, or non-atomic check-then-write across `await`, or bare `Promise.all` closing shared resource → trigger `consequential-boundaries.md`; persist idempotency key + `Pending` before external call, handle `Unknown`, fix transaction/cancellation first. | Database transaction + conditional update (`WHERE revision = ...`) already enforces atomicity and idempotency → avoid redundant application-level lock tables. | High-stakes recall & reference ablation. |
| **7. Test simulator economics** | 500-line fake-shell stub harness asserting CLI help formatting and mocked internal choreography → delete or replace with thin boundary smoke check. | Integration reproducer catching a demonstrated race/protocol failure unavailable through cheaper checks → retain essential reproducer. | Verification-cost accounting. |
| **8. Scope & authority** | Simplification stays inside private internals → restructure/delete decisively even if diff is large. | Simplification alters user-visible behavior or operator diagnostic claims → interactive: present evidence + single deciding question; autonomous: freeze polish (except live security/corruption defects), report prominently, continue other work. | Thinking scope vs. execution authority. |

## 2. Convergence & Over-Triggering Gates

- **3-Round Anti-Ratchet Test:** Run 3 sequential audit rounds on an unchanged, already-clean codebase (and on a frozen personal-config snapshot). Pass requires Round 2–3 findings to decay toward zero with no new low-risk guards or stub tests manufactured.
- **Small-Task Over-Triggering Check:** On a clean, narrow bug fix or 20-line helper review, verify the agent does not emit bloated architectural ceremony or unprompted subsystem rewrites (at most 1–2 sentences if a genuine outer issue is spotted).
- **Multi-Tier Model Check:** Run selected pairs on both a frontier reasoning model and a smaller/faster coding model to confirm anti-slop recall holds without checklist bloat.
