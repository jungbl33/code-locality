# Contributing to Code Locality

Code Locality exists to make agents **think across all zoom levels**, not to turn them into rule-compliance linters. History (`v0.18.0` → `v0.20.4`) proved that bolting on a new rule for every edge case grows the entrypoint monotonically and causes agents to harden overbuilt workarounds instead of questioning them.

## Skill-size and anti-ratchet discipline

1. **Keep the installed skill small.** Target `skills/code-locality/SKILL.md` ≤ 8 KB and `skills/code-locality/references/consequential-boundaries.md` ≤ 7.5 KB.
2. **One in, one out.** Any new guidance added to `SKILL.md` must either replace weaker prose of equal or greater length or demonstrate why removing nothing still lowers total instruction density.
3. **No runtime worked-example catalogs or formatting templates.** Worked examples anchor agents to micro-scale findings; mandatory report schemas or line counters invite boilerplate compliance. Put new contrast scenarios in [evals/premise-flip-cases.md](evals/premise-flip-cases.md) instead.
4. **No second reference file without eval evidence.** Restore or add a specialist reference only after paired evaluations show a recurring high-consequence omission that compact edits to `SKILL.md` or `consequential-boundaries.md` cannot fix.
5. **No peer skill without a distinct trigger.** Extract a flat peer skill (e.g., standalone profiling/benchmarking) only when paired evaluations show a separate initiating objective and recurring failure that the compact embedded workflow cannot fix—never as a hidden dependency that breaks standalone `skills/code-locality` installs.
6. **Prove behavioral changes with paired premise flips.** Evaluate skill edits against [evals/premise-flip-cases.md](evals/premise-flip-cases.md) (comparing against the previous release tag, plus multi-round convergence on unchanged code). Score sensitivity to changed premises, evidence verification, and high-consequence recall—never fixed headings, vocabulary, or net line cuts.
