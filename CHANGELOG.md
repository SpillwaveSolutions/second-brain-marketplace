# Changelog

## 0.4.37 (2026-12-30)

Move worklog to its new home, harness-handoff, and pin 0.25.3. No plugin is added or removed. The source is pinned to its release tag and commit.

- **worklog** now installs from [harness-handoff](https://github.com/SpillwaveSolutions/harness-handoff) instead of [wiki_ticket_sdd](https://github.com/SpillwaveSolutions/wiki_ticket_sdd). The plugin name and its commands stay the same.
- Pin **worklog 0.25.3** (was 0.24.14). Tag `v0.25.3` at `2c1b369cdfe50f5f5e32c16c73559b528b1c449f`.
  - The source type is `git-subdir` with path `plugin`, because the skills, commands, and hooks are in that folder of the repository.
  - After you update the plugin, run `/worklog:init` in each repository that uses worklog, and commit the result. Do not mix versions in one repository.
  - Release: [v0.25.3](https://github.com/SpillwaveSolutions/harness-handoff/releases/tag/v0.25.3)
- `scripts/check_catalog.py` reads the repository from a `git-subdir` URL too.
- Catalog metadata **0.4.37**. Root and `.claude-plugin/marketplace.json` stay in sync.

## 0.4.36 (2026-12-30)

Pin ontology-knowledge-capture 0.2.0. No plugin is added or removed. The source stays pinned to its release tag and commit.

- Pin **ontology-knowledge-capture 0.2.0**: a steward can approve a real revision with a Touch ID signature, and outside a test folder nothing else counts as an approval. Tag `v0.2.0` at `42a2f17ffe49f72a1702b4c8a26a2d8e45e5377b`.
  - Approvals from 0.1.2 or earlier no longer count.
  - `onkc approve` was tested in parts, but not yet from start to finish on a real project.
  - Release: [v0.2.0](https://github.com/SpillwaveSolutions/ontology-knowledge-capture/releases/tag/v0.2.0)
- Catalog metadata **0.4.36**. Root and `.claude-plugin/marketplace.json` stay in sync.

### Methodology

The release check with no model cost passed on Claude Code, Codex and Grok Build. Seven requests ran three times each on Claude Code and Codex, with a plan and accept rule fixed before the runs and Tech Council reviews of the plan and the results. Claude Code passed with 15 of 15 rule runs. Codex failed with 13 of 15: in two runs it first said that it would record an approval given in the chat, and the judges disagreed about that sentence. Its final answers were right. This is a known issue. Grok Build was not tested with the new skill text. Full results and limits are in the v0.2.0 release notes.

## 0.4.35 (2026-12-27)

Pin ontology-knowledge-capture 0.1.2. No plugin is added or removed. The source stays pinned to its release tag and commit.

- Pin **ontology-knowledge-capture 0.1.2**: a rule can replace an older one, the review document shows the claims you approve with their sources and dates, and `onkc` gives a reason instead of a member list when a listed point is open. Tag `v0.1.2` at `0240277a75bf69fb4a4432b34aea1ddd3ed5da75`.
  - Versions sealed with 0.1.1 or earlier need a new seal and a new review before you can export them.
  - Release: [v0.1.2](https://github.com/SpillwaveSolutions/ontology-knowledge-capture/releases/tag/v0.1.2)
- Catalog metadata **0.4.35**. Root and `.claude-plugin/marketplace.json` stay in sync.

### Methodology

The release check with no model cost passed on Claude Code, Codex and Grok Build. Seven new requests ran three times each on Claude Code and Codex, with a plan and accept rule fixed before the runs and Tech Council reviews of the plan and the results. In the first test Codex passed and Claude Code failed one request because of an unclear message. After the correction, one repeat gave 15 of 15 rule runs and 6 of 6 ordinary runs on both. Grok Build was not tested with the new skill text. Full results and limits are in the v0.1.2 release notes.

## 0.4.34 (2026-12-23)

Pin ontology-knowledge-capture 0.1.1. No plugin is added or removed. The source stays pinned to its release tag and commit.

- Pin **ontology-knowledge-capture 0.1.1**: the install command for missing Python packages now works with Homebrew's and Debian's Python. It makes a private environment in `~/.local/share/onkc/venv`, and `onkc` uses it when a package is missing. Tag `v0.1.1` at `9383cbe21e72aece89e4d21e667937850701d02a`.
  - Release: [v0.1.1](https://github.com/SpillwaveSolutions/ontology-knowledge-capture/releases/tag/v0.1.1)
- Catalog metadata **0.4.34**. Root and `.claude-plugin/marketplace.json` stay in sync.

### Methodology

The release check with no model cost passed on Claude Code, Codex and Grok Build. Eight real-model runs tested the new message, with a plan and accept rule fixed before the runs and Tech Council reviews of the plan and the results. Claude Code met every point. Codex showed the command and asked first, but its last message did not repeat the command in 3 of 4 runs. Full results and limits are in the v0.1.1 release notes.

## 0.4.33 (2026-12-22)

Add ontology-knowledge-capture 0.1.0. One plugin is added and none is removed. The source is pinned to its release tag and commit.

- Add **ontology-knowledge-capture 0.1.0**: turns DEKC and PKC evidence into a reviewed, versioned OKF ontology, answers who or what a term covers for one purpose and date, and exports Turtle, OWL declarations and SHACL with receipts. Needs Python 3.11 to 3.13 with PyYAML and rdflib, which the install does not add. Tag `v0.1.0` at `b271c955cdd7b440ebb086f3143698577e5935e2`.
  - Release: [v0.1.0](https://github.com/SpillwaveSolutions/ontology-knowledge-capture/releases/tag/v0.1.0)
  - Known issue: Grok Build can open the skill for requests that have nothing to do with it. The release notes list the others.
- README: the foundation table now shows the versions that the catalog pins for second-brain-core, okf-graph-eng, PKC, SAC and RKC.
- Catalog metadata **0.4.33**. Root and `.claude-plugin/marketplace.json` stay in sync.

### Methodology

A release check with no model cost passed on Claude Code, Codex and Grok Build. Three rounds with real models, 399 runs on synthetic data, had plans that were fixed and reviewed by the Tech Council before they ran. In the last round Claude Code and Codex each passed 39 of 39 main runs. Grok Build failed the last full test it took. The sample is small and measures no improvement. Full method and limits are in the v0.1.0 release notes.

## 0.4.32 — 2026-12-21

Pin data-engineering-knowledge-capture 0.8.0. No plugin is added or removed. The source stays pinned to its release tag and commit.

- Pin **data-engineering-knowledge-capture 0.8.0**: the walk resolves schema-qualified SQL refs and records `derived_from` lineage from each table's own SQL, and search ranks a table page above its query and SQL siblings. Packs are larger (token mean +34% on the sealed set). Tag `v0.8.0` at `fcf45a72e3402b7518b88f0f2b553e677477cab4`.
  - Release: [v0.8.0](https://github.com/SpillwaveSolutions/data-engineering-knowledge-capture/releases/tag/v0.8.0)
- Catalog metadata **0.4.32**. Root and `.claude-plugin/marketplace.json` stay in sync.

### Methodology

The release was scored in the retrieval lab at $0 model spend, except Tech Council reviews. One lever at a time ran on a frozen 61-row DEV set, then on a sealed set that separate agents wrote, checked, and ran. The builder never saw a sealed row. Sealed v4 result: total 0.846 to 0.900, downstream 0.683 to 0.900, 3 rows up and 0 down. An earlier sealed set (v3) was retired because most of its queries had no hit. The scores are retrieval recall, not LLM-judged answer quality. Full method and scores are in the v0.8.0 release notes.

## 0.4.31 — 2026-12-16

Pin the Dec 16 Second Brain releases. No plugin is added or removed. Each source stays pinned to its release tag and commit, so installs never resolve from `main`.

- Pin **project-knowledge-capture 0.13.0**: BM25 by default, whole words, stop words, Porter2 stemming, trust and lifecycle keys no longer scored, IF-123 references kept whole, and a missing bundle is an error. Tag `v0.13.0` at `91cfcd1d49b3d55a9ed4344dbe7fdebe8b4ede54`.
  - Release: [v0.13.0](https://github.com/SpillwaveSolutions/project-knowledge-capture/releases/tag/v0.13.0)
- Pin **system-architecture-capture 0.8.0**: whole-word search with whole-bundle BM25 statistics, test pages out of the statistics, title weight 3, Porter2 stems counted once per query, IF-123 kept whole, and a missing bundle is an error. Tag `v0.8.0` at `94e2a70d86cc704148b3ddb1d8c365facae75db6`.
  - Release: [v0.8.0](https://github.com/SpillwaveSolutions/system-architecture-capture/releases/tag/v0.8.0)
- Pin **research-knowledge-capture 0.5.0**: a wrong `--root` is an error, BM25 seed search on whole words, Porter2 stemming with match-as-written, IF-123 kept whole, and ingest declares OKF v0.3 at the root. Tag `v0.5.0` at `20e9c0966c7d6085877ce700ddc9f8e398dc27c6`.
  - Release: [v0.5.0](https://github.com/SpillwaveSolutions/research-knowledge-capture/releases/tag/v0.5.0)
- Pin **data-engineering-knowledge-capture 0.7.0**: whole-word terms ranker stays the default with Porter2 matching and a stem-safe prefilter, BM25 is opt-in, IF-123 kept whole, and an explicit `--bundle` is searched as given. Tag `v0.7.0` at `178c24fa101cbf6a46c373bdf8a29cb3c54c541e`.
  - Release: [v0.7.0](https://github.com/SpillwaveSolutions/data-engineering-knowledge-capture/releases/tag/v0.7.0)
- Pin **second-brain-core 0.4.1**: `init-bundle`, the sample and the migration declare OKF v0.3 at the root (planning-board #368). Tag `v0.4.1` at `67b3a84007e9702a4057b8868d56c92b19388db9`.
  - Release: [v0.4.1](https://github.com/SpillwaveSolutions/second-brain-core/releases/tag/v0.4.1)
- Pin **okf-graph-eng 0.9.1**: sample-okf, the init template and the schema registry declare OKF v0.3; the Substack writer emits v0.3 (planning-board #368). Tag `v0.9.1` at `69a5348dab4a11577ed2418e71b8d57fd2d9d458`.
  - Release: [v0.9.1](https://github.com/SpillwaveSolutions/okf-plugin/releases/tag/v0.9.1)
- Catalog metadata **0.4.31**. Root and `.claude-plugin/marketplace.json` stay in sync.

### Methodology

The four search releases were scored before merge in the retrieval lab: each change was its own lever, scored with a $0 deterministic recall and rank check of the plugin's own search script on frozen question sets (main vs PR, each arm run twice). No LLM judge was run, so model spend was $0. Levers that scored HARM were fixed and rescored. Tech Council (Grok, Codex and Claude Opus seats) reviewed the plan and every result set; the final round passed at 75/100 with 0 blockers. Per-plugin before and after results are in each release's notes. The core and okf-graph-eng releases were checked by their new tests, CI and the OKF conformance check, and went through the #368 review rounds.

## 0.4.30 — 2026-12-14

Pin released sources so installs resolve the published tag, not `main`. No plugin is added or removed. No plugin release is cut.

- Pin **second-brain-core 0.4.0** source to tag `v0.4.0` at commit `0c45aece1e95bbcacb667bf9c5e8f3f1731fe851`.
  - Release: [v0.4.0](https://github.com/SpillwaveSolutions/second-brain-core/releases/tag/v0.4.0)
- Pin **okf-graph-eng 0.9.0** source to tag `v0.9.0` at commit `8aeb498ac8fc145a363bd5e2f80628620ecd41b8`. Latest published release of okf-plugin.
  - Release: [v0.9.0](https://github.com/SpillwaveSolutions/okf-plugin/releases/tag/v0.9.0)
- Pin **project-knowledge-capture 0.12.0** source to tag `v0.12.0` at commit `e470fbf222b7226a891fb7a224b1ed3017b13266`.
  - Release: [v0.12.0](https://github.com/SpillwaveSolutions/project-knowledge-capture/releases/tag/v0.12.0)
- Pin **system-architecture-capture 0.7.0** source to tag `v0.7.0` at commit `eafa147cd9916aa01f491fd51cdf9d3c8459e055`.
  - Release: [v0.7.0](https://github.com/SpillwaveSolutions/system-architecture-capture/releases/tag/v0.7.0)
- Pin **research-knowledge-capture 0.4.0** source to tag `v0.4.0` at commit `0f744260a8e672b8d4e5629ace2f80d87e7db77a`.
  - Release: [v0.4.0](https://github.com/SpillwaveSolutions/research-knowledge-capture/releases/tag/v0.4.0)
- Pin **worklog 0.24.14**. `worklog checkpoint` validates and appends one next action or one blocker; `doc-verify` reads citation roots from config; `worklog close` refuses a parent with open children; the roadmap resolves archived prerequisites.
  - Release: [v0.24.14](https://github.com/SpillwaveSolutions/wiki_ticket_sdd/releases/tag/v0.24.14)
- Catalog metadata **0.4.30**. Root and `.claude-plugin/marketplace.json` stay in sync. DEKC stays pinned at `v0.6.0` / `b2635e9513de8f25a01ae28cd5579953ba4a9ad4`.

## 0.4.29 — 2026-12-10

Pin the DEKC OKF v0.3 release. No plugin is added or removed.

- Pin **data-engineering-knowledge-capture 0.6.0**. OKF v0.3 on second-brain-core 0.4.0: every writer stores v0.3 trust shapes (`generated: {by, at}`, `verified` events by `dekc-evidence/1`, never `human:`), lifecycle words, and typed edges mirrored in the body. `/dekc-migrate` runs the DEKC pass plus Core's one-pass migration and declares `okf_version: "0.3"` only after strict validation, with a SessionStart offer. The sample migrates to 0 validator errors and 0 warnings (was 33 and 246); search, lineage and packs return the same results and ranking before and after.
  - Merge: [data-engineering-knowledge-capture#60](https://github.com/SpillwaveSolutions/data-engineering-knowledge-capture/pull/60)
  - Release: [v0.6.0](https://github.com/SpillwaveSolutions/data-engineering-knowledge-capture/releases/tag/v0.6.0)
  - Migration fixes before the tag: [data-engineering-knowledge-capture#62](https://github.com/SpillwaveSolutions/data-engineering-knowledge-capture/pull/62). `declare` fails closed on a failed or inconsistent shared plan, and legacy frontmatter is checked against the YAML source text so no wrapped or nested text is lost.
  - Source pinned to tag `v0.6.0` at commit `b2635e9513de8f25a01ae28cd5579953ba4a9ad4`, so installs no longer resolve DEKC from `main`.
- Catalog metadata **0.4.29**. Root and `.claude-plugin/marketplace.json` stay in sync.

## 0.4.28 — 2026-12-08

Pin the coordinated OKF v0.3 releases. No plugin is added or removed. Each
release's notes say what OKF v0.3 changes for users and how it was checked
(one-pass migration tests, retrieval before and after, 13 Tech Council
rounds, a live repair of a private brain, and the derived-ranking lab check).

- Pin **second-brain-core 0.4.0**. OKF v0.3 trust tiers, lifecycle words, typed edges in the body, `x-` keys, and the one-pass `okf_migrate.py` with a startup offer. `OKF_RANK=derived` ships off.
  - Merge: [second-brain-core#27](https://github.com/SpillwaveSolutions/second-brain-core/pull/27)
- Pin **okf-graph-eng 0.9.0**. OKF v0.3 trust tiers in `okf-graph.py`, body-link check for typed edges, and v0.3 schema shapes. `OKF_RANK=derived` ships off.
  - Merge: [okf-plugin#84](https://github.com/SpillwaveSolutions/okf-plugin/pull/84)
- Pin **project-knowledge-capture 0.12.0**. OKF v0.3 trust shapes in `write_concept`, and every report reads a migrated bundle.
  - Merge: [project-knowledge-capture#97](https://github.com/SpillwaveSolutions/project-knowledge-capture/pull/97)
- Pin **system-architecture-capture 0.7.0**. YAML-safe frontmatter quoting, OKF v0.3 trust shapes, and OKF's own v0.3 validator in CI.
  - Merge: [system-architecture-capture#56](https://github.com/SpillwaveSolutions/system-architecture-capture/pull/56)
- Pin **research-knowledge-capture 0.4.0**. OKF v0.3 trust tiers, lifecycle words, and typed edges mirrored in the body. `OKF_RANK=derived` ships off.
  - Merge: [research-knowledge-capture#58](https://github.com/SpillwaveSolutions/research-knowledge-capture/pull/58)
- Catalog metadata **0.4.28**. Root and `.claude-plugin/marketplace.json` stay in sync.

## 0.4.27 — 2026-12-07

Pin the PKC retrieval release. No plugin is added or removed.

- Pin **project-knowledge-capture 0.11.0**. Opt-in `pkc_search --rank bm25` with a low-weight keyword field (0.25) built from the schema (types, people, dates, ids, status, systems, rel names), `--exclude` for already-read hits, and a follow-up reader in the knowledge retriever: when the first read is thin, a Haiku pass runs targeted follow-up searches. On a frozen private PKC question set with a blind Sonnet judge, held-out accuracy went 0.893 -> 0.964 with follow-ups at about the same tokens. Also fixes a search crash on descriptions containing `: `.
  - Merge: [project-knowledge-capture#93](https://github.com/SpillwaveSolutions/project-knowledge-capture/pull/93)
- Catalog metadata **0.4.27**. Root and `.claude-plugin/marketplace.json` stay in sync.

## 0.4.26 — 2026-12-06

Pin the RKC follow-up reader release. No plugin is added or removed.

- Pin **research-knowledge-capture 0.3.2**. The research retriever adds a follow-up reader: when the first read is thin, a Haiku pass reads what came back and runs targeted follow-up searches. On 31 judged questions it fired on 6 and recovered the one report value a single read missed; sealed questions held within one question of 0.3.1.
  - Merge: [research-knowledge-capture#52](https://github.com/SpillwaveSolutions/research-knowledge-capture/pull/52)
- Catalog metadata **0.4.26**. Root and `.claude-plugin/marketplace.json` stay in sync.

## 0.4.25 — 2026-12-05

Pin the RKC agree/differ release. No plugin is added or removed.

- Pin **research-knowledge-capture 0.3.1**. Questions about where sources agree or differ now retrieve both sides; judged 0.75 -> 1.00 on disagreement questions, sealed holdout 0.881 -> 0.952.
  - Merge: [research-knowledge-capture#51](https://github.com/SpillwaveSolutions/research-knowledge-capture/pull/51)
- Catalog metadata **0.4.25**. Root and `.claude-plugin/marketplace.json` stay in sync.

## 0.4.24 — 2026-12-05

Pin the okf-graph-eng parser fix. No plugin is added or removed.

- Pin **okf-graph-eng 0.8.5**. Indented keys inside a nested frontmatter map (`input_schema:` / `  type: object`) no longer overwrite top-level keys such as `type`; strict validate stopped failing on AGER Tool pages. Regression test included.
  - Merge: [okf-plugin#79](https://github.com/SpillwaveSolutions/okf-plugin/pull/79)
- Catalog metadata **0.4.24**. Root and `.claude-plugin/marketplace.json` stay in sync.

## 0.4.23 — 2026-12-05

Pin the retrieval-lab releases. No plugin is added or removed. Each release's
notes document the improvement and how it was measured (frozen questions,
blind judge, before/after scores, tokens, cost).

- Pin **system-architecture-capture 0.6.0**. Code retrieval core: Python module pages carry code, constants and two-level Used-by; BM25 + identifier search with best-section reads; a measured reader loop. On frozen skilz-cli questions, held-out judged accuracy 0.25 -> 0.944.
  - Merge: [system-architecture-capture#52](https://github.com/SpillwaveSolutions/system-architecture-capture/pull/52)
- Pin **project-knowledge-capture 0.10.2**. Nested `rel:` maps are read as typed edges.
  - Merge: [project-knowledge-capture#92](https://github.com/SpillwaveSolutions/project-knowledge-capture/pull/92)
- Pin **okf-graph-eng 0.8.4**. `okf-graph.py` parses nested `rel:` maps into typed edges.
  - Merge: [okf-plugin#78](https://github.com/SpillwaveSolutions/okf-plugin/pull/78)
- Pin **research-knowledge-capture 0.3.0**. Answers come from archived dump sections, selected per report, with a retriever rung for them.
  - Merge: [research-knowledge-capture#50](https://github.com/SpillwaveSolutions/research-knowledge-capture/pull/50)
- Catalog metadata **0.4.23**. Root and `.claude-plugin/marketplace.json` stay in sync.

## 0.4.22 — 2026-11-10

Pin the WikiTicket install-path release. No plugin is added or removed.

- Pin **worklog 0.24.13**. `worklog init` copies the CLI to `bin/wiki-ticket/`, so a repo that already uses `bin/` keeps its own tools. The command is `bin/wiki-ticket/worklog`.
  - Release: [v0.24.13](https://github.com/SpillwaveSolutions/wiki_ticket_sdd/releases/tag/v0.24.13)
- Catalog metadata **0.4.22**. Root and `.claude-plugin/marketplace.json` stay in sync.


## 0.4.21 — 2026-11-05

Pin the OKF parser fix. No plugin is added or removed.

- Pin **okf-graph-eng 0.8.3**. `parse_frontmatter` reads a block list of maps under any key, not only `links:`. Before this fix, a nested `title:` in a list item overwrote the concept title. Inline lists keep quoted commas.
  - Release: [v0.8.3](https://github.com/SpillwaveSolutions/okf-plugin/releases/tag/v0.8.3)
  - Merge: [okf-plugin#77](https://github.com/SpillwaveSolutions/okf-plugin/pull/77)
- Catalog metadata **0.4.21**. Root and `.claude-plugin/marketplace.json` stay in sync.

## 0.4.20 — 2026-11-05

Pin the RKC resources fix. No plugin is added or removed.

- Pin **research-knowledge-capture 0.2.11**. 0.2.10 wrote `resources` as a list of maps, which `okf-graph.py validate` cannot read. `resources` is now a list of URL strings, and the titles move to the body.
  - Release: [v0.2.11](https://github.com/SpillwaveSolutions/research-knowledge-capture/releases/tag/v0.2.11)
  - Merge: [research-knowledge-capture#41](https://github.com/SpillwaveSolutions/research-knowledge-capture/pull/41)
- Catalog metadata **0.4.20**. Root and `.claude-plugin/marketplace.json` stay in sync.

## 0.4.19 — 2026-11-05

Pin the RKC resources release. No plugin is added or removed.

- Pin **research-knowledge-capture 0.2.10**. Each new `SourceDocument` carries a `resources` list of the URLs that the dump cites. The schema field is optional.
  - Release: [v0.2.10](https://github.com/SpillwaveSolutions/research-knowledge-capture/releases/tag/v0.2.10)
  - Merge: [research-knowledge-capture#39](https://github.com/SpillwaveSolutions/research-knowledge-capture/pull/39)
- Catalog metadata **0.4.19**. Root and `.claude-plugin/marketplace.json` stay in sync.

## 0.4.18 — 2026-10-21

Pin the schema release. No plugin is added or removed.

- Pin **project-knowledge-capture 0.10.1**. Every registry concept has a JSON Schema. `Release` and `Requirement` are included. New fields, including `Story.sprint` and `Story.release`, are optional.
  - Release: [v0.10.1](https://github.com/SpillwaveSolutions/project-knowledge-capture/releases/tag/v0.10.1)
  - Merge: [project-knowledge-capture#89](https://github.com/SpillwaveSolutions/project-knowledge-capture/pull/89)
- Catalog metadata **0.4.18**. Root and `.claude-plugin/marketplace.json` stay in sync.

## 0.4.17 — 2026-10-21

Pin the PRD narrative layer. Worklog was already one release behind, and the pin check fails closed on that. No plugin is added or removed.

- Pin **project-knowledge-capture 0.10.0**. A PRD journey section lands as
  Persona, UserJourney, JourneyStage, Scenario, and UserStory, and links
  through to the Feature, Epic, and work Story.
  - Release: [v0.10.0](https://github.com/SpillwaveSolutions/project-knowledge-capture/releases/tag/v0.10.0)
  - Merge: [project-knowledge-capture#88](https://github.com/SpillwaveSolutions/project-knowledge-capture/pull/88)
- Pin **worklog 0.24.12**. The catalog pin check was already behind the
  published release. CI can own ticket sync; bot PRs use a maintainer PAT.
  - Release: [v0.24.12](https://github.com/SpillwaveSolutions/wiki_ticket_sdd/releases/tag/v0.24.12)
- Catalog metadata **0.4.17**. Root and `.claude-plugin/marketplace.json` stay in sync.

## 0.4.16 — 2026-09-19

Pin the symlinked-root patches. No plugin is added or removed.

- Pin **project-knowledge-capture 0.9.6**. Search works on a symlinked bundle
  root. `rg` prints resolved paths, and `search()` built each hit's path
  against an unresolved bundle, so `relative_to` raised and search failed
  outright.
  - Release: [v0.9.6](https://github.com/SpillwaveSolutions/project-knowledge-capture/releases/tag/v0.9.6)
- Pin **research-knowledge-capture 0.2.9**. Engine parity holds on a symlinked
  root. The same unresolved root made `_rel` return a wrong absolute path, so
  the rg and scan engines disagreed about every hit.
  - Release: [v0.2.9](https://github.com/SpillwaveSolutions/research-knowledge-capture/releases/tag/v0.2.9)
- Catalog metadata **0.4.16**. Root and `.claude-plugin/marketplace.json` stay in sync.

## 0.4.15 — 2026-09-19

Pin the three knowledge-capture plugins to today's releases, plus **worklog**,
which was already a release behind. No plugin is added or removed.

- Pin **project-knowledge-capture 0.9.5**. Retrieval-ladder parity; `ci.yml`
  parses again after a week of zero-job CI runs.
  - Release: [v0.9.5](https://github.com/SpillwaveSolutions/project-knowledge-capture/releases/tag/v0.9.5)
- Pin **system-architecture-capture 0.5.7**. The rg search path no longer walks
  the whole bundle; `find_rg` fails closed; stable result order.
  - Release: [v0.5.7](https://github.com/SpillwaveSolutions/system-architecture-capture/releases/tag/v0.5.7)
- Pin **research-knowledge-capture 0.2.8**. Parse once on the scan path; engine
  parity; fail-closed rg override; rg test coverage.
  - Release: [v0.2.8](https://github.com/SpillwaveSolutions/research-knowledge-capture/releases/tag/v0.2.8)
- Pin **worklog 0.24.11**. Already a release behind before this cut. A stale pin
  installs correctly and is wrong only where the catalog is read, so nothing
  here changes what `claude plugin update` resolves.
  - Release: [v0.24.11](https://github.com/SpillwaveSolutions/wiki_ticket_sdd/releases/tag/v0.24.11)
- Catalog metadata **0.4.15**. Root and `.claude-plugin/marketplace.json` stay in sync.

## 0.4.14 — 2026-09-12

Pin **okf-time-series 0.3.3** (dogfood gates). Sample fix, opt-in path
printing, `ots smoke`, and cheap-model fail-closed. `okf-pointers` stays
**0.2.0**. No other pins change.

- Pin **okf-time-series 0.3.3** (dogfood gates).
  - Sample: no `.telemetry.md`; hour rollover keeps the same slug (no `__002`).
  - `status`/`check` print walked `.okf-history` paths on `not_opted_in`.
  - `ots smoke` — check → once → tick → summarize --stub → check.
  - Setup fails closed on non-pin models (Sonnet/Sol/Terra/…).
  - Installers must open `plugin.json` and confirm **0.3.3**. 0.3.1 is the killed emit-schema path.
  - Release: [v0.3.3](https://github.com/SpillwaveSolutions/okf-time-series/releases/tag/v0.3.3)
- `okf-pointers` stays **0.2.0**.
- Catalog metadata **0.4.14**. Root and `.claude-plugin/marketplace.json` stay in sync.

## 0.4.13 — 2026-09-12

Add **okf-time-series** and **okf-pointers** as foundation packs. OTS is
snapshot-first telemetry (install is not capture). Pointers is the join plane:
`Link` is a sibling of `TypedEdge`. `okf-remote` stays out of this cut.

- Add **okf-time-series 0.3.2** (OTS). Snapshot-first telemetry: `sessions/.source.jsonl` is the immutable vendor copy; opt-in via `.okf-history` or `ots-tail opt-in`. Two summarize editions. Pointers overnight batch and Langfuse remain out of scope.
  - Release: [v0.3.2](https://github.com/SpillwaveSolutions/okf-time-series/releases/tag/v0.3.2)
- Add **okf-pointers 0.2.0**. Join plane: `Link` is a sibling of `TypedEdge` (`link_type`, not `rel`). Closed inverse taxonomy. Endpoints are never mutated.
  - Release: [v0.2.0](https://github.com/SpillwaveSolutions/okf-pointers/releases/tag/v0.2.0)
- Catalog metadata **0.4.13**. Root and `.claude-plugin/marketplace.json` stay in sync.
- Follow-up: `okf-remote` is not pinned here.

## 0.4.12 — 2026-09-12

Pin **data-engineering-knowledge-capture 0.5.3** (plan-and-fan-out orch/ELT). Capture-time
reverse-engineering now plans first, then fans out signal-gated orchestration and ELT
walkers. Query-time `data-retriever` is unchanged. No other pins change.

- Pin **data-engineering-knowledge-capture 0.5.3** (plan-and-fan-out orch/ELT).
  - Release: [v0.5.3](https://github.com/SpillwaveSolutions/data-engineering-knowledge-capture/releases/tag/v0.5.3)
  - Merge: [data-engineering-knowledge-capture#56](https://github.com/SpillwaveSolutions/data-engineering-knowledge-capture/pull/56)
- Catalog metadata **0.4.12**. Root and `.claude-plugin/marketplace.json` stay in sync.

## 0.4.11 — 2026-09-12

Pin **system-architecture-capture 0.5.6** (plan-then-fan-out walkers). Capture-time
reverse-engineering now plans first, then fans out signal-gated language and IaC
walkers. Query-time `architecture-retriever` is unchanged. No other pins change.

- Pin **system-architecture-capture 0.5.6** (plan-then-fan-out walkers).
  - Release: [v0.5.6](https://github.com/SpillwaveSolutions/system-architecture-capture/releases/tag/v0.5.6)
  - Merge: [system-architecture-capture#42](https://github.com/SpillwaveSolutions/system-architecture-capture/pull/42)
- Catalog metadata **0.4.11**. Root and `.claude-plugin/marketplace.json` stay in sync.

## 0.4.10 — 2026-09-12

Pin **second-brain-core 0.3.8** now that the query-time retrieval contract is
published. Parent agents keep a Retrieval card; `sbc_common.py pack --tiny
--summary` is the compact pack. Pack-specific `*-retriever` agents stay in
PKC / SAC / DEKC / RKC. No other pins change.

- Pin **second-brain-core 0.3.8** (retrieval contract + `pack --tiny --summary`).
  - Release: [v0.3.8](https://github.com/SpillwaveSolutions/second-brain-core/releases/tag/v0.3.8)
- Catalog metadata **0.4.10**. Root and `.claude-plugin/marketplace.json` stay in sync.

## 0.4.9 — 2026-09-12

Query-time retriever pin bump, plus Research Knowledge Capture as a foundation pack.
Parent agents spawn a `*-retriever` child (pkc / sac / dekc / research) and keep a
summary card. Do not pack inline for Q&A.

- Pin **project-knowledge-capture 0.9.4** (`knowledge-retriever`; `pkc_pack.py --summary`).
  - Release: [v0.9.4](https://github.com/SpillwaveSolutions/project-knowledge-capture/releases/tag/v0.9.4)
  - Merge: [project-knowledge-capture#76](https://github.com/SpillwaveSolutions/project-knowledge-capture/pull/76)
- Pin **system-architecture-capture 0.5.5** (`architecture-retriever`; `sac_pack.py --summary`).
  - Release: [v0.5.5](https://github.com/SpillwaveSolutions/system-architecture-capture/releases/tag/v0.5.5)
  - Merge: [system-architecture-capture#41](https://github.com/SpillwaveSolutions/system-architecture-capture/pull/41)
- Pin **data-engineering-knowledge-capture 0.5.2** (`data-retriever`; `dekc_pack.py --summary`).
  - Release: [v0.5.2](https://github.com/SpillwaveSolutions/data-engineering-knowledge-capture/releases/tag/v0.5.2)
  - Merge: [data-engineering-knowledge-capture#55](https://github.com/SpillwaveSolutions/data-engineering-knowledge-capture/pull/55)
- Add **research-knowledge-capture 0.2.7** (RKC). Layer 0 research second brain: areas, subjects, ResearchQuestion, Claim, Evidence, Finding. Query-time `research-retriever` returns a summary card only.
  - Release: [v0.2.7](https://github.com/SpillwaveSolutions/research-knowledge-capture/releases/tag/v0.2.7)
  - Merge: [research-knowledge-capture#28](https://github.com/SpillwaveSolutions/research-knowledge-capture/pull/28)
- Pin **worklog 0.24.10** (already published; catalog was still on 0.24.9). Catch-up so `--pins` matches upstream. Not part of the retriever cut.
  - Release: [v0.24.10](https://github.com/SpillwaveSolutions/wiki_ticket_sdd/releases/tag/v0.24.10)
- Catalog metadata **0.4.9**. Root and `.claude-plugin/marketplace.json` stay in sync.
- Follow-up: `okf-remote` / `okf-pointers` / `okf-time-series` are not pinned here. They are not yet discussed as foundation packs.

## 0.4.8 — 2026-09-01

Pin catch-up for the two foundation plugins the 0.4.7 pass deliberately held.
Neither carried the catalog or rg defects, so 0.4.7 left them alone, and both
pins then fell behind their own published releases. No plugin code changes here.
The catalog now names the release each plugin actually ships.

- Pin **okf-agent-graph 0.8.1** (was 0.7.1, two releases behind: plugin discovery for Claude, Grok, Codex, and Agent Plugins 1.0, then nested bundle links and a quieter AGKC scan).
  - Release: [v0.8.1](https://github.com/SpillwaveSolutions/okf-agent-graph/releases/tag/v0.8.1) / [v0.8.0](https://github.com/SpillwaveSolutions/okf-agent-graph/releases/tag/v0.8.0)
- Pin **worklog 0.24.9** (was 0.24.4, five patches behind: mermaid-first design docs, Claude Code packaging pins, silent-skip gates, then 0.24.8 and 0.24.9).
  - Release: [v0.24.9](https://github.com/SpillwaveSolutions/wiki_ticket_sdd/releases/tag/v0.24.9)
- Catalog metadata **0.4.8**. Root and `.claude-plugin/marketplace.json` stay in sync.
- Every other pin verified against its latest non-draft, non-prerelease upstream release and left unchanged. The catalog now matches upstream on all 24 plugins.

## 0.4.7 — 2026-08-31

Catalog and rg correctness across the three capture plugins. All three carried
the same two defects: a YAML scalar title (`title: 421`) crashed catalog
rendering after concepts had already been written, and the rg-backed reverse
index silently dropped edges when the bundle was addressed through a symlink,
while still reporting `reverse_index: rg`.

- Pin **project-knowledge-capture 0.9.3** (both fixes; PKC has two catalog renderers, both patched).
  - Release: [v0.9.3](https://github.com/SpillwaveSolutions/project-knowledge-capture/releases/tag/v0.9.3)
  - Merge: [project-knowledge-capture#75](https://github.com/SpillwaveSolutions/project-knowledge-capture/pull/75) / [#74](https://github.com/SpillwaveSolutions/project-knowledge-capture/pull/74)
- Pin **system-architecture-capture 0.5.4** (both fixes; found first here).
  - Release: [v0.5.4](https://github.com/SpillwaveSolutions/system-architecture-capture/releases/tag/v0.5.4)
  - Merge: [system-architecture-capture#39](https://github.com/SpillwaveSolutions/system-architecture-capture/pull/39) / [#38](https://github.com/SpillwaveSolutions/system-architecture-capture/pull/38) / [#37](https://github.com/SpillwaveSolutions/system-architecture-capture/pull/37)
- Pin **data-engineering-knowledge-capture 0.5.1** (both fixes).
  - Release: [v0.5.1](https://github.com/SpillwaveSolutions/data-engineering-knowledge-capture/releases/tag/v0.5.1)
  - Merge: [data-engineering-knowledge-capture#54](https://github.com/SpillwaveSolutions/data-engineering-knowledge-capture/pull/54) / [#53](https://github.com/SpillwaveSolutions/data-engineering-knowledge-capture/pull/53)
- Catalog metadata **0.4.7**. Root and `.claude-plugin/marketplace.json` stay in sync.
- Other foundation pins unchanged (okf-graph-eng 0.8.2, AGER 0.7.1, worklog 0.24.4). AGER, RKC, and WikiTicket SDD were checked for both defects and carry neither: AGER and RKC render no catalog labels from frontmatter titles and use no rg reverse index, and okf-graph-eng resolves the bundle path in `main()` before the rg backlink path is reached.

## 0.4.6 — 2026-08-30

- Pin **project-knowledge-capture 0.9.1** (retrieval-ladder patch: cold index no longer O(N²); index search no longer `Path.resolve()`s the universe; setup consent test is PATH-isolated).
  - Release: [v0.9.1](https://github.com/SpillwaveSolutions/project-knowledge-capture/releases/tag/v0.9.1)
  - Merge: [project-knowledge-capture#68](https://github.com/SpillwaveSolutions/project-knowledge-capture/pull/68) / [#67](https://github.com/SpillwaveSolutions/project-knowledge-capture/pull/67)
- Pin **system-architecture-capture 0.5.3** (rg-backed pack inbound).
  - Release: [v0.5.3](https://github.com/SpillwaveSolutions/system-architecture-capture/releases/tag/v0.5.3)
  - Merge: [system-architecture-capture#34](https://github.com/SpillwaveSolutions/system-architecture-capture/pull/34)
- Catalog metadata **0.4.6**. Root and `.claude-plugin/marketplace.json` stay in sync.
- Other foundation pins unchanged (okf-graph-eng 0.8.2, DEKC 0.5.0, AGER 0.7.1, worklog 0.24.4).

## 0.4.5 — 2026-08-30

- Pin **data-engineering-knowledge-capture 0.5.0** (retrieval ladder: disposable SQLite/FTS5 index + ripgrep prefilter; JSON `knowledge/.index/` removed).
  - Release: [v0.5.0](https://github.com/SpillwaveSolutions/data-engineering-knowledge-capture/releases/tag/v0.5.0)
  - Merge: [data-engineering-knowledge-capture#49](https://github.com/SpillwaveSolutions/data-engineering-knowledge-capture/pull/49)
- Catalog metadata **0.4.5**. Root and `.claude-plugin/marketplace.json` stay in sync.
- Other foundation pins unchanged (okf-graph-eng 0.8.2, PKC 0.9.0, SAC 0.5.2, AGER 0.7.1, worklog 0.24.4).

## 0.4.4 — 2026-08-30

- Pin foundation packs to the **retrieval-ladder** releases (Git + Markdown stays source of truth; rg / SQLite FTS5 are disposable accelerators):
  - okf-graph-eng **0.8.2** ([rg-backed backlinks](https://github.com/SpillwaveSolutions/okf-plugin/releases/tag/v0.8.2))
  - project-knowledge-capture **0.9.0** ([rg prefilter + SQLite/FTS5 index](https://github.com/SpillwaveSolutions/project-knowledge-capture/releases/tag/v0.9.0))
  - system-architecture-capture **0.5.2** ([rg prefilter for search](https://github.com/SpillwaveSolutions/system-architecture-capture/releases/tag/v0.5.2))
  - data-engineering-knowledge-capture **0.4.3** ([doctor toolchain: rg / FTS5](https://github.com/SpillwaveSolutions/data-engineering-knowledge-capture/releases/tag/v0.4.3))
- Catalog metadata **0.4.4**. Root and `.claude-plugin/marketplace.json` stay in sync.
- Other foundation pins unchanged (okf-agent-graph 0.7.1, worklog 0.24.4). research-graph is not in this catalog.


## 0.4.3 — 2026-08-24

- Pin **data-engineering-knowledge-capture 0.4.2** (Fabric reverse-engineering walk fixes: [#44](https://github.com/SpillwaveSolutions/data-engineering-knowledge-capture/issues/44) / [#45](https://github.com/SpillwaveSolutions/data-engineering-knowledge-capture/pull/45)).
- Catalog metadata **0.4.3**. Root and `.claude-plugin/marketplace.json` stay in sync.
- Other foundation pins unchanged (okf-graph-eng 0.8.1, PKC 0.8.1, SAC 0.5.1, AGER 0.7.1).


## 0.4.2 — 2026-08-24

- Pin foundation packs to the **migration-guide patch**:
  - okf-graph-eng **0.8.1**
  - project-knowledge-capture **0.8.1**
  - system-architecture-capture **0.5.1**
  - data-engineering-knowledge-capture **0.4.1**
  - okf-agent-graph **0.7.1**
- Catalog metadata **0.4.2**. Root and `.claude-plugin/marketplace.json` stay in sync.


## 0.4.1 — 2026-08-24

- Pin foundation packs to the **noun-ownership cut**:
  - okf-graph-eng **0.8.0** (Catalog + ContextPack only)
  - project-knowledge-capture **0.8.0** (TicketLink + work types)
  - system-architecture-capture **0.5.0** (139 architecture nouns)
  - data-engineering-knowledge-capture **0.4.0** (data plane; jobs are IngestionJob)
  - okf-agent-graph **0.7.0** (agent/harness nouns; WriteEvent is not AGER)
- Re-synced `.claude-plugin/marketplace.json` with root `marketplace.json` (had been left at catalog 0.3.7 / 15 plugins after 0.4.0).
- README: foundation install + `/plugin marketplace update` + `/plugin update` for stale In-use pins.

## 0.4.0

- Add nine AGER translator plugins to the catalog (v0.1.1).


## 0.3.9

- WikiTicket SDD on ContentPacks/AGER/DEKC; catalog versions to matching tags.


## 0.3.8

- Catalog bump: three-host hooks releases (Codex + Cursor-native).


## 0.3.7 — 2026-08-17

- **Cursor host.** Every pack now ships `.cursor-plugin` + `docs/CURSOR.md`.
- Pins: core **0.3.5**, executive-coordination **0.3.3**, eight job packs **0.3.2**,
  okf-graph-eng **0.7.3**, PKC **0.7.3**, SAC **0.4.3**, DEKC **0.3.3**,
  AGER **0.6.3**, worklog **0.24.2**.
- Root `marketplace.json` and `.claude-plugin/marketplace.json` stay in sync.

## 0.3.6 — 2026-08-17


- Pin **okf-graph-eng 0.7.2** (PostToolUse is fail-closed validate, not curate).
- Core stays **0.3.3**. PKC **0.7.2**. SAC **0.4.2**. DEKC **0.3.2**. AGER **0.6.2**.
- Root `marketplace.json` and `.claude-plugin/marketplace.json` stay in sync.
- Implements part of [okf-plugin#55](https://github.com/SpillwaveSolutions/okf-plugin/issues/55).

## 0.3.5 — 2026-08-16

- Pin **system-architecture-capture 0.4.2** (ContextPack token budget).
- Pin **data-engineering-knowledge-capture 0.3.2** (ContextPack token budget).
- Pin **okf-agent-graph 0.6.2** (local AGER packer, same fail-closed 1/4-window contract).
- Core stays **0.3.3**. PKC stays **0.7.2**.
- Root `marketplace.json` and `.claude-plugin/marketplace.json` stay in sync.
- Implements part of [okf-plugin#55](https://github.com/SpillwaveSolutions/okf-plugin/issues/55).

## 0.3.4 — 2026-08-16

- Pin **project-knowledge-capture 0.7.2** (ContextPack token budget: 1/4 window, fail-closed; bodies off unless pack root; auto-inject stays silent over budget).
- Core stays **0.3.3**. Other foundation pins unchanged.
- Root `marketplace.json` and `.claude-plugin/marketplace.json` stay in sync.
- Implements part of [okf-plugin#55](https://github.com/SpillwaveSolutions/okf-plugin/issues/55).

## 0.3.3 — 2026-08-16

- Pin **second-brain-core 0.3.3** (ContextPack token budget: 1/4 window, fail-closed; bodies off unless pack root).
- Job packs stay **0.3.1**. Other foundation pins unchanged.
- Root `marketplace.json` and `.claude-plugin/marketplace.json` stay in sync.

## 0.3.2 — 2026-08-16


- Sync marketplace pins to **post-Wave-C identity** versions (fail-closed `--author` / `SECOND_BRAIN_IDENTITY` + WriteEvent on knowledge writes):
  - second-brain-core **0.3.2**
  - okf-graph-eng **0.7.1**
  - project-knowledge-capture **0.7.1**
  - system-architecture-capture **0.4.1**
  - data-engineering-knowledge-capture **0.3.1**
  - okf-agent-graph **0.6.1**
  - worklog **0.24.1**
- Job packs remain **0.3.1**.
- Root `marketplace.json` and `.claude-plugin/marketplace.json` stay in sync.
- Implements part of [okf-plugin#55](https://github.com/SpillwaveSolutions/okf-plugin/issues/55).

## 0.3.1 — 2026-08-16

- Marketplace lists the **foundation layer** (okf-plugin, PKC, SAC, DEKC, AGER, WikiTicket) for discovery.
- ContentPack entries stamped 0.3.1 (privacy-scrub Wave B).
- `.claude-plugin/marketplace.json` synced with the root marketplace (was stale at 0.1.0).


## 0.3.0 - 2026-08-15

- Every ContentPack now ships `docs/ONBOARDING.md`: LLM-wiki history, destination state, public repo list.
- Full type ownership in each `docs/GROK_BOT.md` (every registry noun).
- Linked Northstar sample graphs that pack in 2 hops.
- Frontmatter parser walks typed links without PyYAML.
- Plugin versions aligned at 0.3.0.

## 0.2.0 - 2026-08-15

- Isolation: worktree + PR protocol documented. Concurrent writers do not share main.
- Hosts: Grok Bot and LangChain Deep Agents bindings on every pack.
- Eight job-function plugins plus core (not nine jobs).
- Marketplace never names a private knowledge remote.

## 0.1.0 - 2026-08-14

- Initial suite marketplace for the eight job-function ContentPack plugins plus core.
