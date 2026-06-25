# Token Usage Estimate — design-audit

This file helps you forecast the cost of running `/project:design-audit` before committing to a full run. Estimates are based on Claude Sonnet 4.6 pricing ($3.00 / 1M input tokens, $15.00 / 1M output tokens).

---

## Run Types

| Run type | When to use | What gets processed |
|---|---|---|
| **First-time (full audit)** | First run on a project, or after a major redesign | All scoped code files + all scoped Figma nodes |
| **Change-based audit** | Ongoing, after specific updates | Only changed files (via git diff) + only updated Figma components |
| **Scoped audit** | Checking one component, page, or folder | Single folder / single Figma page |

---

## Token Breakdown by Phase

Each run goes through the same phases. The number of tokens per phase scales with project size.

| Phase | What consumes tokens | Input | Output |
|---|---|---|---|
| Read code files | File contents (TSX, CSS, tokens) | High | None |
| Fetch Figma data | Node tree, properties, variable aliases | High | None |
| Run audit (6 categories) | Analysis across all findings | Medium | Medium |
| Generate HTML report | Full report with snippets and layout | Low | High |
| Write code comments | Per-finding comment text | Low | Medium |
| Post Figma comments | Per-finding comment text | Low | Medium |

---

## Estimated Token Usage by Project Size

### First-time full audit

| Project size | Code files | Figma components | Input tokens | Output tokens | Total tokens |
|---|---|---|---|---|---|
| Small (demo) | ~5 files | ~5 components | ~8,000 | ~3,500 | ~11,500 |
| Medium | ~30 files | ~20 components | ~40,000 | ~10,000 | ~50,000 |
| Large | ~100 files | ~50+ components | ~140,000 | ~25,000 | ~165,000 |

### Change-based audit (subsequent runs)

Processes only changed files and updated Figma nodes. Typically 10 to 20 percent of a full audit.

| Project size | Input tokens | Output tokens | Total tokens |
|---|---|---|---|
| Small | ~1,000 | ~700 | ~1,700 |
| Medium | ~6,000 | ~2,000 | ~8,000 |
| Large | ~20,000 | ~5,000 | ~25,000 |

### Scoped audit (single component or page)

| Scope | Input tokens | Output tokens | Total tokens |
|---|---|---|---|
| 1 component | ~500 | ~400 | ~900 |
| 1 Figma page | ~3,000 | ~1,500 | ~4,500 |
| 1 folder (5 to 10 files) | ~5,000 | ~2,500 | ~7,500 |

---

## Estimated Cost (Claude Sonnet 4.6)

| Run type | Project size | Estimated cost |
|---|---|---|
| First-time full audit | Small | ~$0.08 |
| First-time full audit | Medium | ~$0.27 |
| First-time full audit | Large | ~$0.84 |
| Change-based audit | Small | ~$0.01 |
| Change-based audit | Medium | ~$0.05 |
| Change-based audit | Large | ~$0.19 |
| Scoped (1 component) | Any | ~$0.01 |
| Scoped (1 folder) | Any | ~$0.04 |

---

## Tips for Keeping Costs Low

1. **Use scope selection.** The command always asks what to include before running. Auditing one folder or one Figma page costs a fraction of a full run.
2. **Use change-based mode for regular check-ins.** Reserve full audits for major milestones like a design system update or a new sprint kickoff.
3. **Avoid re-running unnecessarily.** The HTML report and code comments persist after each run. Review those first before triggering a new audit.
4. **Pipe bulky output to files.** If the codebase is large, redirecting intermediate output prevents it from flooding the context window, which would otherwise force a compaction and increase token usage.

---

## Notes

- All estimates assume English-language code and standard component complexity. Files with very long inline styles or large SVG data will increase input token counts.
- Figma files with deeply nested frames (depth greater than 3) require additional fetches and will increase input tokens for large projects.
- Output tokens scale with the number of findings. A clean codebase with few inconsistencies will produce a shorter report and lower output costs.
- Prices are based on Claude Sonnet 4.6 as of June 2026. Check [anthropic.com/pricing](https://anthropic.com/pricing) for the latest rates.
