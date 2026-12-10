# Allocating AI translation compute for educational access: a research notebook

A research notebook and working paper on where AI translation and adaptation of educational materials could widen
access to education, and how a limited AI production budget could be divided among languages, educational stages,
subjects, package sizes and formats. The current working paper (version 0.11, 9 September 2026, 130 pages) compares
concrete language × stage × subject × package × format interventions from early learning to research, estimates who
may be reached without dropping under-researched communities, and gives two conditional worldwide Top-100
comparisons: potential readers, and potential reach per unit of workload for a common package. It does not rank the
worth of languages or communities.

## How it was made

The research is AI-produced: OpenAI Codex models, at reasoning effort ultra, did the source discovery, evidence reconciliation, literature
synthesis, population and curriculum crosswalks, model specification, scenario analysis, drafting, code and checks.
The provenance record of the release of 31 August 2026 names OpenAI Codex GPT-5.6 Sol at reasoning effort ultra
([PROVENANCE.md](PROVENANCE.md)). That release registered 83 source records supporting 477 dated population
observations; each source record keeps its title, authority, date, measure, URL and limitations. Validation receipts
for the papers, tables and readers are in the repository (for example `PACKAGE_VALIDATION_PUBLIC_v2.json` and the
snapshot manifests of each working-paper version).

## Status

This is ongoing and non-exhaustive research, last updated on 9 September 2026 (working paper v0.11); later evidence
may change its findings and recommendations. Candidate identifiers in the catalogue are not ranks, and a language or
community that is not shown has not been judged less important: the remaining comparisons are unfinished research.
The root-level paper and ranking files (`PAPER.*`, `TOP_10.csv`, `TOP_100.csv` and their tables) and the original
hypothesis catalogue of 4 September 2026 are earlier editions, kept for comparison and no longer used for allocation
decisions. Source suggestions and omissions can be reported through
[GitHub issues](https://github.com/KokunoYumeto/allocating-ai-translation-compute-for-educational-access/issues/new).

## Contents and where to start

Current working paper, version 0.11:

- [PDF (130 pages)](research/working-paper/00_START_HERE__Current_Working_Paper_v0.11.pdf),
  [HTML](research/working-paper/03_READABLE_WORKING_PAPER_v0.11.html) and
  [Markdown source](research/working-paper/05_CURRENT_WORKING_PAPER_v0.11.md).
- [Worldwide potential-reach Top 100](research/working-paper/06_WORLDWIDE_REACH_TOP100_v0.11.csv),
  [common-package workload-proxy Top 100](research/working-paper/07_COMMON_PACKAGE_COMPUTE_PROXY_TOP100_v0.11.csv)
  and the [nonordinal profile inventory](research/working-paper/08_NONORDINAL_PROFILE_INVENTORY_v0.11.csv).
- [Snapshot manifest](research/working-paper/01_SNAPSHOT_MANIFEST_v0.11.json) and
  [evidence and source archive](research/working-paper/02_Working_Paper_Sources_v0.11.zip). Earlier versions
  (v0.2–v0.10) are in the same folder.
- Sections of note: [fixed-budget portfolios, 7.9](research/working-paper/03_READABLE_WORKING_PAPER_v0.11.html#7-9-how-the-available-workload-changes-the-translation-portfolio),
  [focused learning packages, 7.13](research/working-paper/03_READABLE_WORKING_PAPER_v0.11.html#7-13-choosing-languages-and-package-sizes-together),
  [practical-business education, 7.14](research/working-paper/03_READABLE_WORKING_PAPER_v0.11.html#7-14-practical-business-education-production-and-delivery-are-different-decisions),
  [joint audiences and allocation under uncertainty, 7.15](research/working-paper/03_READABLE_WORKING_PAPER_v0.11.html#7-15-how-audience-evidence-can-change-a-compute-allocation),
  [Thai, Malay and Khmer resources, 7.16](research/working-paper/03_READABLE_WORKING_PAPER_v0.11.html#7-16-what-secondary-mathematics-packages-can-add-in-thai-malay-and-khmer),
  [prerequisite-expanded packages, 7.17](research/working-paper/03_READABLE_WORKING_PAPER_v0.11.html#7-17-prerequisites-can-change-which-package-is-worth-translating).

Supplements and earlier research:

- Studies of 8 September 2026: [shared editions under a limited budget (Hindi–Urdu)](https://kokunoyumeto.github.io/allocating-ai-translation-compute-for-educational-access/research/shared-editions-20260908/10_Shared_Editions_Budget_Study_20260908.html),
  [focused learning packages](https://kokunoyumeto.github.io/allocating-ai-translation-compute-for-educational-access/research/focused-packages-20260908/14_Focused_Learning_Packages_20260908.html)
  and [practical-business education](https://kokunoyumeto.github.io/allocating-ai-translation-compute-for-educational-access/research/practical-business-20260908/18_Practical_Business_Education_20260908.html).
- [Regional update of 4 September 2026](research/updates/2026-09-04-regional/README.md): African, Arabic/Iranic and
  signed-language comparisons.
- The living notebook: [readable HTML](https://kokunoyumeto.github.io/allocating-ai-translation-compute-for-educational-access/),
  [hypotheses and the 100-candidate forecast](research/working-notebook/sources/HYPOTHESES_AND_EXPECTED_CANDIDATES_v1.md),
  [how the hypotheses are tested](research/working-notebook/sources/HYPOTHESIS_TEST_PLAN_v1.md),
  [research coverage](research/updates/2026-09-04-regional/EXPECTED_CANDIDATE_COVERAGE_v1.md), the
  [wider language register](research/working-notebook/sources/structured/UNIVERSAL_LANGUAGE_INCLUSION_REGISTER_v1.csv)
  (8,618 language-level entries from Glottolog 5.3) and the [dated changes](research/working-notebook/CHANGELOG.md).
- [editions/vi/o002](editions/vi/o002/README.md): a Vietnamese edition of the course *Mathematical Computing and
  Reproducible Experiments* (release
  [o002-vi-2026.09.30](https://github.com/KokunoYumeto/allocating-ai-translation-compute-for-educational-access/releases/tag/o002-vi-2026.09.30)).
- [scripts](scripts): the code that builds the tables, readers and checks ([requirements.txt](requirements.txt)).

## Sources and credits

The papers cite their sources at the point of use; the reference list of the August release is in
[sources/REFERENCES_APA.md](sources/REFERENCES_APA.md), and [TABLE_SOURCE_REFERENCES.md](TABLE_SOURCE_REFERENCES.md)
maps tables to sources. They include data and publications of UNESCO, the UNESCO Institute for Statistics, the World
Bank, ITU, GSMA, W3C, UNHCR, national statistics offices and Glottolog (Harald Hammarström, Robert Forkel, Martin
Haspelmath and Sebastian Bank), and the open textbooks of OpenStax and the Open Logic Project
([THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)).

## Rights

Everything here that was produced by AI, the papers, notebook, tables, data, readers, documentation and the code in
`scripts/`, has no human author and, in our understanding, is not protected by copyright; where any right exists
nonetheless, it is dedicated to the public domain under CC0 1.0 ([LICENSE](LICENSE), [CODE_LICENSE](CODE_LICENSE)), in
every version. Included OpenStax material keeps its CC BY-NC-SA 4.0 licence and its credits, and the cited sources and
third-party data, such as Glottolog's, keep their own rights.
