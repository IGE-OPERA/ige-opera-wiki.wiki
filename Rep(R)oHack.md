These checklists help us ensure our work is reproducible. We have separate checklists for code products and scientific papers.

The scientific paper checklist is now organized into criteria groups (G1–G7)
and used in a structured review process, operated in the
[opera-reprohack repository](https://github.com/IGE-OPERA/opera-reprohack)
(private, for group members). This page is a summary. The detailed, maintained
version of the criteria lives in `criteria.md`; the process in the `README`;
the roles in `ROLES.md` (all in the repo above).

## Code product

To be developed.

## Scientific paper

This checklist helps ensure your paper includes all code, data, and other
information a reader would need to check your work and reproduce your results.

### Criteria groups

The criteria are organized into seven groups. A group is a set of criteria —
not a group of people. For each assessment round, a review team of 2–3
assessors is assigned to each applicable group.

| Group | Scope | Assessed when |
|---|---|---|
| G1 | Paper text, availability & licensing (availability statements with DOIs, archiving, open access, code license, Software Heritage) | always |
| G2 | Analysis, figures & tables (data behind figures/tables, analysis code, workflows, environments) | always |
| G3 | Preprocessing & derived data (intermediate data products, preprocessing code) | preprocessing / intermediate data are produced |
| G4 | Observational & other external data (observations, third-party data, documentation, formats) | observational / external data are used |
| G5 | Simulation data: inputs & outputs (forcings, initial/boundary conditions, output data, documentation) | simulations are run |
| G6 | Model code & experiment setup (model source, patches, compilation, run configurations) | simulations are run |
| G7 | Machine learning components (training/inference code, training data, weights, hyperparameters, seeds, model card) | machine learning is used |

The full item lists live in the repo (`criteria.md`). The earlier inline
checklist was removed from this page — it is preserved in the page history.

### Levels

Each criterion has an intrinsic level — a property of the criterion:

| Level | Name | Meaning |
|---|---|---|
| L1 | Baseline reproducibility | Minimum to locate and check the work: DOIs, availability statements, READMEs, standard formats, scripts. |
| L2 | Reusability & rigor | Easy to reuse and verify: version pinning, access scripts, conventions, single-step automation, licensing, archiving. |
| L3 | Full replicability | Re-run without expert knowledge: containers, end-to-end automation, diamond open access. |

Levels describe criteria; priorities describe recommendations:
P1 before submission · P2 before publication · P3 future work
(default mapping L1→P1, L2→P2, L3→P3, overridable per item).

### Statuses and outcomes

Each item gets a status: `met` / `partial` / `missing` / `planned` / `N/A` /
`fixed` (`fixed` = was unmet in a previous round, now met).

The assessment is formative: each round produces recommendations for the
authors — one per unmet item, with a priority — never a pass/fail verdict.
The decision to submit stays with the authors.

### The review process

Human-operated through GitHub issues, during group meetings:

1. **Round setup** — a coordinator creates a tracker issue + one issue per
   applicable group (helper script); the manuscript is shared via a private
   link (PDFs never committed to the repository).
2. **Self-assessment** — authors pre-fill each item with a status and evidence,
   honestly, before the meeting.
3. **Meeting, 40 minutes per paper** — pitch (5 min) → parallel team review
   (20 min) → report-back (10 min) → synthesis with the authors (5 min).
4. **Round report** — the coordinator compiles the recommendations into the
   paper's round file and commits it.
5. **Iteration** — authors improve their material; at the next meeting a delta
   round re-checks unmet items plus a small regression spot-check.

Roles (coordinator, authors, assessors, reporter) are detailed in `ROLES.md`
in the repository.
