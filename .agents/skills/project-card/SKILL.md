---
name: project-card
description: Use when filling out or refreshing a project's PROJECT_CARD.md. Know where to find design, patient, cell type, stain, and imaging facts.
version: 0.2.0
author: Dave Bunten (d33bs), Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [project-card, documentation, metadata, high-content-imaging, ontology]
    related_skills: []
---

# Project Card

Fill out or refresh a project's `PROJECT_CARD.md` (copied from
`templates/project_card_template.md` in this repo; see `project_card.md`
here for the full field reference) by gathering real facts from the target
project's repo and data, not by guessing or leaving placeholders.

## When to Use

- A new project repo needs its first `PROJECT_CARD.md`.
- An existing `PROJECT_CARD.md` is stale (data moved, design changed, new
  collaborators) and needs a refresh (plus a changelog entry if the card keeps one).
- Someone asks to "fill out the project card" or "write a project card"
  for a project.

## Procedure

1. Copy `templates/project_card_template.md` from this playbooks repo into
   the target project's root as `PROJECT_CARD.md` if it doesn't already
   exist. If it exists, read it first — never blind-overwrite an existing
   card; merge new findings into the existing structure.
1. Determine data classification (section 1 of the card) early, before
   filling anything else in — it governs whether later fields may be
   written inline or must be references only (see Pitfalls).
1. Work section by section. For each field, search the target repo and its
   linked data location before asking the user — the evidence usually
   already exists in one of the sources in the table below. Only ask the
   user for a field once you've actually looked and it's genuinely missing
   (e.g. an IRB approval number not recorded in any repo file).
1. Keep the card public-safe and outline-only: it states the project, not
   where the facts came from. Do not write inline source comments, message
   dates, ticket numbers, email addresses or "per the email" phrasing into
   it; name the source of each fact in your report to the user instead
   (see Content rules).
1. For a field that does not apply, write "N/A" with a one-line reason per
   the template. For a field that applies but has no source yet, write plain
   `TBD`; do not delete the row or section, and do not add commentary about
   who to ask.
1. If the project's image share is mounted, read the acquisition metadata
   (see [Phenix / Harmony metadata](references/phenix-harmony-metadata.md))
   and treat it as the authority for the Assay, Imaging and Data sections.
   Read metadata files only — never walk 100K+ image files over a network
   share. Where a protocol or proposal setting disagrees with the files,
   the files win in the card and the disagreement becomes an open question.
1. Ground every named biological and material entity with a verified link
   (see [Biological grounding](references/biological-grounding.md)).
1. If plates were acquired, extract the platemap from the acquisition
   metadata rather than inferring it (see
   [Platemaps](references/platemap-and-cytodxrx.md)).
1. If the card keeps a Changelog (it is optional), append a row recording
   what was filled in or updated and the date. Do not add a Changelog the
   user has removed.
1. Run the target repo's own markdown gate before handing back changes —
   check its `.pre-commit-config.yaml` first; don't assume it matches this
   playbooks repo's gate (mdformat-gfm + mdformat-frontmatter + codespell).
1. Report which sections you filled from evidence, which you left as
   "N/A" or `TBD`, which still need the user's input, any contradictions
   between sources, and which follow-ups below are still open — don't claim
   the card is complete if any field is a guess.

## Where to look for each field

| Project card field                                                           | Look here first                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Data classification (open / confidential / highly confidential / HIPAA)      | any data use agreement (DUA) or data transfer agreement with the collaborator, the IRB protocol, repo visibility (public vs. private) and its license file, and — when none of those exist yet — ask the PI/project lead directly; never infer it from the data alone                                                                                                                                                                                                                                                                                      |
| Design (hypothesis, arms, perturbations, controls, replicates, plate layout) | README, `configs/`/`metadata/` plate maps or platemap CSVs, an analysis repo's `0.download-data`-style first module, any `plan.md`/design doc, the GitHub issue/PR that kicked off the project                                                                                                                                                                                                                                                                                                                                                             |
| Plating/seeding conditions (density, coating, fixation variant)              | the platemap CSV itself — real plate maps commonly carry `cell_line,row,column,well,seeding_density,condition` columns; the README section describing plate layout usually narrates what `condition` values mean (e.g. "Standard", "Synthemax coated", "double PFA fixation")                                                                                                                                                                                                                                                                              |
| Control cell line(s)                                                         | the platemap/well metadata (a line repeated across every plate, e.g. U2-OS, is usually the control) and the README's data/plate-map narration                                                                                                                                                                                                                                                                                                                                                                                                              |
| Patients / subjects                                                          | clinical/sample metadata file (columns like `patient_id`, `subject_id`, `age`, `sex`, `diagnosis`) — note this is **often a `.docx` or `.xlsx` under `metadata/`, not a CSV**, so read it directly rather than assuming plaintext; IRB protocol documents; README "Data"/"Plate map details" section which often narrates per-patient diagnosis/subtype and sex in prose even when the structured file doesn't                                                                                                                                             |
| Cell types                                                                   | sample/plate metadata columns (`cell_line`, `cell_type`), assay protocol doc, CellProfiler pipeline naming conventions, the repo name itself (projects are often named after the cell line or disease)                                                                                                                                                                                                                                                                                                                                                     |
| Stains / channels                                                            | CellProfiler `.cppipe` pipeline (channel names in `LoadData`/`NamesAndTypes` modules), the README's channel table, and the image filename/metadata convention actually used for the channel code — seen in practice as `d0`-`d4` filename suffixes, wavelength codes (`405`/`488`/`555`/`640`) in filenames, or a numbered TIFF acquisition order paired with a channel name in an instrument XML sidecar (e.g. Opera Phenix); illumination-correction file names are another cross-check                                                                  |
| Image formats (file type, bit depth, dimensions)                             | check the README first — instrument specs are often stated directly there (e.g. "Objective: 60x/1.35 NA oil immersion", "Bit depth: 16-bit", "Dimensions: (Z, Y, X)"); if absent, open an actual representative image file's header/metadata rather than inferring from the pipeline — use `file <path>`, `python -c "from PIL import Image; ..."`, or `tifffile`/Bio-Formats info. Projects pulling data from more than one collaborator or instrument (e.g. CQ1 vs. Opera Phenix) can have more than one answer here — record each instrument separately |
| Data location & access                                                       | repo README / data strategy references, `.dvc`/`.gitattributes` for LFS, known storage patterns from this lab's [Data Strategy](../../../data_strategy.md) (S3 buckets, Isilon paths, Alpine scratch/project dirs)                                                                                                                                                                                                                                                                                                                                         |
| Contacts & provenance                                                        | repo `CONTRIBUTING.md`/CODEOWNERS, `git shortlog -sn`, README acknowledgments                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |

These patterns were confirmed against real WayScience project repos (e.g.
`pediatric_cancer_atlas_profiling`, `predicting_cardiac_fibrosis_etiologies`,
`nf1_schwann_cell_painting_data`, `NF1_3D_organoid_profiling_pipeline`) —
when in doubt, check how a similar published project in the org described
the same field rather than inventing a new shape for it.

## Card structure beyond the template

Sections 1-7 describe the whole project in its broader outlook: aims, planned
design, groups, assay, acquisition protocol, storage layout. Add these after
the last template section (the Changelog, when the card keeps one) so the
template's numbering and links stay stable, numbering them with the next free
section numbers:

- **Dataset section** (`## <N>. <Dataset name>`, e.g. a pilot, with Design and
  samples, Data, Open questions and a task list). Dataset-specific facts go
  here: counts, conditions tested, plate layout and figure, platemap files,
  file counts and sizes, plate-to-folder table. Add one section per dataset
  (pilot, production) as they arrive. In sections 1-7 say what is selected
  or planned and point to the dataset section instead of writing "this
  pilot" or "this run".
- **Open questions** (`## <N+1>. Open questions`, grouped e.g. Imaging,
  Experimental design, Data and governance). Each states what is unknown
  or inconsistent and why it matters ("Matters for:"), then a "Priority:"
  line (High blocks the analysis or the screen design, Medium changes how
  results are read, Low is housekeeping) and a "Best asked of:" line naming
  a role or group, never a person or email. Order questions by priority
  within each group. When answered, put the answer in the section it belongs to and
  delete the question; keep no "Resolved" list. Link a card `TBD` to its
  question and remove the link when the question is deleted. Typical
  sources: acquired data that differs from what was requested, near-duplicate
  channels, metadata vs protocol mismatches, unrandomized plate layouts,
  missing control wells, and governance items (classification, IRB, DUA,
  canonical data copy).
- **Task list** (plain `- [x]` / `- [ ]` items, only tasks the user names).

## Content rules

- Public-safe and outline-only. Never write "per the email", message dates,
  ticket numbers, or comments citing who said what.
- No specific cases: no patient, sample or donor IDs and no email addresses
  in the card. When the user confirms the data are de-identified, sample IDs
  may go in a metadata file (e.g. `metadata/<dataset>/platemap.csv`) that
  the card points to.
- Server and share paths stay out by default. Include them (Windows and
  macOS forms, plus a plate-to-folder table) only when the user asks, taken
  from the live mount rather than a ticket's string, which is often mangled.
- No funding amounts or award terms; name the funder only.
- People are listed by role with real names, not handles. The person
  running the agent may appear as analyst (and as changelog author, if the card
  keeps a changelog), but never as the source of facts.
- When sources disagree, pick the later or more specific version and raise
  the discrepancy in chat or as an open question, not as a card fact.
- Follow the target repo's markdown conventions (e.g. one sentence per line
  if its authors use that).

## Suggest follow-ups

After drafting, check each item and offer the ones that are missing; do not
add them unasked.

- **Platemap.** If plates were acquired and the card has no platemap file or
  layout figure, offer to extract the platemap, check it against CytoDxRx,
  and add a layout figure with the code that makes it. If a platemap exists,
  offer a check of what its layout allows: replicate independence, position
  confounding, controls.
- **Data directory listing.** If the Data section only says where the data
  live, offer a short tree of the top-level folders with one line on what
  each holds, plus a plate-to-folder table. Read folder names and small
  metadata files only. Suggest where derived tables belong (`metadata/<dataset>/`,
  a `data/` folder for small derived tables; images and profiles stay on
  shared storage).
- **Personnel.** If Contacts has gaps or reads as a flat list, offer a
  roster of roles and names: PI, project lead, co-investigators, analysts,
  sample and wet-lab contributors, imaging core. No emails, handles or
  affiliations. Flag missing roles (no project lead, no data owner) as
  `TBD`.

## References

- [Biological grounding](references/biological-grounding.md): which
  ontology or registry to link for each card field, how to look terms up
  and verify links.
- [Phenix / Harmony metadata](references/phenix-harmony-metadata.md): where
  acquisition facts live on a mounted Opera Phenix share.
- [Platemaps](references/platemap-and-cytodxrx.md): extracting platemaps,
  placing files, and checking CytoDxRx readiness.

## Pitfalls

- Treat data classification as a gate, not just a field: once it's anything
  other than "open" and the repo is (or may become) public, do not write
  actual patient identifiers, dates of birth, or other direct identifiers
  into `PROJECT_CARD.md` — write the location of the restricted metadata
  file instead and leave the identifiers there. Get this backwards and the
  card itself becomes the leak.
- Don't infer image format, bit depth, or dimensions purely from code
  comments or a pipeline file — these drift from reality; check an actual
  image file when one is reachable, or the README's stated instrument specs.
- Don't assume one microscope/format per project — pipelines are sometimes
  built specifically to handle more than one acquisition format across
  collaborators or data waves; list each instrument if more than one is used.
- Don't assume patient-level metadata is a CSV — it is just as often a
  `.docx` or `.xlsx` file, or only narrated in README prose; read whichever
  form actually exists rather than searching only for structured files.
- If a project has multiple independent data waves/batches (different cell
  lines, different timing, different platemap layouts), don't collapse them
  into one answer per field — call out each wave distinctly, the same way
  the source project's own README does.
- Don't fabricate patient counts, IRB numbers, or demographics — if the
  repo and reachable data don't state it, leave the field as `TBD` and flag
  it in your report.
- Don't guess data classification either — if no DUA/IRB/visibility signal
  settles it, leave it `TBD`, treat the data as not open, and ask the
  PI/project lead rather than defaulting to "open".
- Don't copy planned numbers (wells, channels, z-planes, exposure) into the
  card once the acquired data is reachable; write what the files contain,
  and do not list a channel, z-plane count or modality the metadata does not
  show.
- Don't name the user's fork as the related repository; use the org repo
  even when `origin` is the fork.
- A stale card is worse than a missing one only if nobody notices it's
  stale — if the card keeps a Changelog, always add a row so readers can see
  when a field was last verified.
- Match the target repo's own markdown formatting gate before finishing;
  don't assume it's the same as this playbooks repo's.

## Verification

- Every filled field traces to a source you can name in your report (file
  path, command output, or explicit "user-provided") — nothing is a guess,
  and the card itself cites no sources.
- Every named disease, phenotype, process, cell type, tissue, species,
  stain, instrument, plate and kit has a verified link or a short `TBD`.
- A grep of the card for emails, ticket numbers, message dates, sample IDs
  and "per the email" phrasing returns nothing.
- Every section of the template is present in the output card, with
  "N/A — reason" for inapplicable ones, never a deleted section.
- Data classification is set, and if it's not "open", no direct patient
  identifiers appear anywhere else in the card.
- The target repo's own lint/pre-commit passes on the new/edited
  `PROJECT_CARD.md`.
- If the card keeps a Changelog, it has a new row dated today describing
  what changed.
