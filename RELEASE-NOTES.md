# Release Notes

## v1.13.0dev — [unreleased]

- `nf-test-expert`: new `Reference: directory inputs from archives`. A directory input shipped as a `.tar.gz` (a database or a taxdump) is unpacked in `setup` with `extract()` from `nft-compress`, not passed as a tarball, untarred by the module, or unpacked by a setup `UNTAR`. `extract()` keeps the tests free of a module dependency, so a change to `untar` no longer re-runs or re-snapshots them. `params.modules_testdata_base_path` is null in `setup` Groovy, so the test copies the env var and default from `tests/config/nf-test.config`. The review script flagged that line as a hardcoded URL in nf-core/modules#13908 and #13909, and both reviewers overturned it

## v1.12.0 — [2026/11/06]

Fixes from a second, external review of nf-core/modules#13618 and #13619:

- `nf-test-expert`:
    - the v1.11.0 "normalised line" option kept a CPU-dependent field in its example. It now picks a log line's result fields by name, so threads, batches and task splits stay out of the snapshot, and the example is no longer module-specific
    - every name in such a pattern must appear in the test's snapshot, and a separate `assert` on a value the snapshot already holds is dropped
- `nf-secretary`: an input `pattern` covers every compression the tool reads, with both forms and the GZIP term when it accepts gzipped input
- `nf-module-dev`: when the tool has a temp/scratch option that defaults to the system temp, the script points it at the task work directory before `${args}`, so `ext.args` can still override it. Node temp can be small on HPC
- `nf-module-manager`:
    - updates the PR body after each review round so it describes the final diff, and ticks the Docker and Conda boxes once CI passed on them
    - notes a pending version bump of a `setup` module only when the md5s of the outputs the tests consume change

## v1.11.0 — [2026/11/06]

Fixes from the review of the `mgnifam/computeclans` build (nf-core/modules#13619):

- `nf-module-manager`:
    - gives agents facts, paths and test-data hints, never procedures. Prompts that said "reuse these containers", "use `unstableKeys`" or "add a test with the same file twice" overrode stricter agent rules and caused most of the review findings
    - waits until every agent is idle before lint and commit, and checks on disk what an agent says about files it does not own. A resumed agent could still be writing after a later step had run
    - for a new component whose tests run another module in `setup`, notes in the PR body when that module has a pending version bump, since the snapshot may then need a refresh
    - ends by asking whether to run an independent review (e.g. `nf-core-reviewer:vagkaratzas-review`) before any push or PR. It never runs it unasked, so the plugin's own output can still be rated alone
- `nf-test-expert`:
    - creates `tests/nextflow.config` only when a test uses it; an unused config with empty `module_args` blocks was rejected in review
    - runs a test twice before trusting a log's line count, and gains a third add-back option: a line the tool always writes, with timings and paths stripped
    - fixes a test whose snapshot matches another instead of only reporting it; the same file passed twice is not a new case
    - when the test data needs an optional input, filters the data so the "input left out" test can still run
- `nf-module-dev`: checks that each `environment.yml` pin matches the version in the container tags and reports the pin read from the file. A pin copied from a sibling in another checkout shipped as 4.0.0 against 4.1.0 containers and was reported as 4.1.0

## v1.10.0 — [2026/11/06]

- `nf-test-expert`: writes the nf-core template assertion order: a bare `assert process.success` first, then `assertAll(...)` with the snapshot. It used to put `process.success` inside `assertAll` and wrongly called that the template
- `nf-test-expert`:
    - names tests `<organism> - <inputs> - <outputs/config>` (stub tests end with ` - stub`), not sentence-style names
    - keeps values that depend on `task.cpus` or memory, such as thread counts, out of snapshots, so they match CI
    - writes at least one non-stub test where the tool processes real input; a test on an empty or dummy file no longer counts as coverage
- `nf-module-dev`:
    - adds a version output for every package in `environment.yml`, including `python` and helpers such as `tabix` (`htslib`), except generic utilities such as `pip` or `bgzip`, and checks that each version command prints only the number
    - a `process_gpu` label comes with the full GPU module handling, or the label is dropped
    - assumes only `meta.id` and `meta.single_end`, as AGENTS.md says, although nf-core tools 4.2.0 lint also accepts `meta.strandedness`
- README: requires nf-core tools 4.2.0. Older versions write the container directive with `?`/`:` at column 0, which has to be fixed by hand

## v1.9.0 — [2026/10/20]

- `nf-test-expert`: runs nf-test with the Nextflow version nf-core/modules CI pins (`NXF_VER` from `.github/workflows/nf-test.yml`). The local default can differ and fail tests that pass in CI
- Marketplace: the `vagkaratzas` catalog also lists the new `nf-core-reviewer` plugin

## v1.8.0 — [2026/10/19]

- `nf-module-manager`:
    - with the optional [savvy-progress](https://github.com/JohnnyVizz/claude-kit/tree/main/plugins/savvy-progress) mod installed (Claude Code only), the plan and each agent's steps show as progress bars
    - branch guard now passes agents the worktree's absolute path as printed by `git worktree list`. Resolving `../modules-<task>` by hand could send agents to a directory that does not exist
- `nf-secretary`: VCF files now get the EDAM term `format_3016` (VCF). The format table mapped VCF to `format_3989`, which is gzip, so `meta.yml` files written from it carried the wrong format term

## v1.7.0 — [2026/10/17]

Fixes from the Barcelona 2026 hackathon's agentic module evaluation (15 runs, 13 PRs, 21 reviews):

- **Removed the session-start hook** and the `using-nf-core-module-dev` bootstrap skill. They added context to every session in every project. Routing now lives in the descriptions: `nf-module-manager` runs for new modules and whole-module updates; small changes are done directly or by the agent that owns the file
- `nf-module-manager`:
    - new Step 1b: before spawning any agent for a new module, check that the tool has a bioconda, conda-forge or PyPI release; if not, stop and report to the user, since no container can be built without one
    - new Step 3c: for an existing component, `nf-test-expert` runs the tests of the subworkflows (direct and indirect) and module tests that use it and refreshes their snapshots; `nf-module-dev` updates a calling subworkflow's `main.nf` on interface changes
    - new Step 4a: comment review of the diff against AGENTS.md `Code Comments`, sending long comments back to the owning agent
    - branch guard: one branch (and worktree) per task, with the branch and staged paths checked before every commit. The worktree branches from the freshly fetched nf-core remote (`upstream` on a fork), and its path is passed to every agent, which now takes the modules repo from its request first
- `nf-test-expert`:
    - feature-detection rule: every new test must fail without the code it covers. Its snapshot must differ from the existing tests, or a snapshotted boolean must prove the flag reached the tool, and every input branch must be covered
    - `sanitizeOutput(process.out)` in every test including stubs, `process.success` inside `assertAll` (template layout), no separate versions assertion, `setup` blocks scoped to the test that needs them
    - strict syntax in test code (`channel`, explicit closure parameters); new `Reference: callers` check (`nf-test test <component>/main.nf --related-tests --follow-dependencies`, then `--update-snapshot` on the legitimately changed ones), run after any change to an existing component, also outside the manager
- `nf-module-dev`:
    - inputs: one tuple per sample, reference data in its own `meta2` tuple, required inputs for databases the tool cannot run without
    - versions: nf-core standard `// WARN: Version information not provided by tool on CLI...` comment for hardcoded versions; template (R/Python) modules write `versions.yml` with the interpreter and every loaded package
    - stubs follow the script's input branches, cardinality and validation; output names must not clash with staged inputs; interpolated paths are quoted and `zcat -f` handles maybe-compressed input
    - reads AGENTS.md `Code Comments` (as does `nf-test-expert`)
- `nf-secretary`: one EDAM term per format the `pattern` accepts (CSV and bedGraph added to the table), every `ext.args` option of template modules documented in `description`, official links and paper DOIs

## v1.6.0 — [2026/10/14]

- `nf-module-manager`: new Step 4b — when the upstream software cannot be ported cleanly (no `--version` flag, package missing from the container/conda recipe, unpredictable output names, non-zero exit on success, …), the orchestrator now collects those limitations from the agents' handoff notes and writes an `<tool>_<subcommand>-upstream-issues.md` report for the user to send to the original authors. Each entry states the nf-core expectation, the actual behaviour, the workaround applied (with `file:line`), and the suggested upstream fix. The report is written **outside** the modules clone (session scratchpad) so it is never linted, committed, or shipped in the PR, and its absolute path is printed in the final report. Agent spawn prompts in Steps 2 and 3 now explicitly ask for these limitations, which also covers the Codex generic-worker fallback. This report is the sole carve-out from the orchestrator's no-file-write rule

- **Seqera containers only** (nf-core is moving all modules to Wave-built containers, e.g. the Barcelona 2026 container-conversion track):
    - `nf-module-dev` now builds every new module's containers itself with `nf-core modules containers create` from `environment.yml` — any conda channel and/or a pinned `pip:` section, as on the Seqera Containers site. Steps: finish `environment.yml` → `TOWER_ACCESS_TOKEN` check (anonymous Wave: 25 builds/day, 4 per module) → build → check the directive and the `meta.yml` `containers:` block (arm64 and conda-lock failures are warnings only) → up to 2 `environment.yml` fixes on a failed conda solve → smoke test of the version command and `--help` inside the image via the singularity `https://` URL. Never the `wave` CLI, whose image tags and metadata differ
    - removed the biocontainers default path (quay.io tag lookup), the "ask the user to run `containers create`" step, and the "never migrate registries" rule. Updates touch the container only when `environment.yml` changes, and then always rebuild with `--force`, which moves legacy biocontainers modules to Seqera containers as `bump-versions` does
    - placeholders are left only when there is nothing to build (no conda or PyPI package) or the Wave build keeps failing; `nf-module-manager` then stops and reports why instead of waiting for the user to fill them (old Step 2b removed)
    - `nf-secretary`: the `containers:` block is now expected on every new module; it still never runs `containers create` and preserves the block verbatim
- **Fewer questions:** all agents use the current git repository as the modules repo when it is an nf-core/modules clone or fork; `nf-test-expert` takes the profile from the request and `NXF_SINGULARITY_CACHEDIR` from the environment, asking only when neither is given; `nf-module-manager` picks the canonical name for an ambiguous tool and reports the choice
- README: requirements now list nf-core tools ≥ 4.1.0 and `TOWER_ACCESS_TOKEN`

## v1.5.0 — [2026/07/30]

Aligned with the nf-core tools v4.1.0 ruleset.

- `nf-secretary`:
    - more compact `meta.yml` input descriptions, and removed `Mandatory` (default) explicit statement.
    - documented the new top-level `containers:` block in `meta.yml` (docker / singularity / conda per `linux/amd64` + `linux/arm64`, with `build_id`, `scan_id`, `https`, `lock_file`) as **machine-generated and read-only** — preserve verbatim, never fabricate. Covers the new `has_meta_containers`, `correct_meta_containers`, `containers_section_*`, and `containers_build_id_hash` lint checks
    - boundaries now exclude the `containers:` block and `.conda-lock/*`, and forbid running `nf-core modules containers create` / `containers conda-lock` (they hit the Seqera Wave API with the user's `TOWER_ACCESS_TOKEN` and rewrite `main.nf`)
- `nf-module-dev`:
    - container rules now cover both registries explicitly — biocontainers stays the **default** (it is what `nf-core modules create` scaffolds and still the repo majority), with Seqera Wave documented as the opt-in path taken only on request or for modules already on it. On the Wave path the agent leaves placeholders and asks the **user** to run `nf-core modules containers create <tool/subcommand>`; it never builds containers itself. Explicit rule not to migrate a module between registries unprompted
    - corrected the container directive template to `workflow.containerEngine in ['singularity', 'apptainer']` (was `== 'singularity'`) and `quay.io/biocontainers/<package>:<tag>` (was bare `biocontainers/`)
    - `bump-versions` now resolves Seqera containers, so a version bump re-resolves the container rather than hand-editing it
    - added `process_low_memory` to the resource label table (now lint-accepted), plus `process_high_memory` / `process_long` rows, and a rule to set exactly one label — two valid labels trigger a `Conflicting process labels found` warning
    - added a pre-scaffold name check for the new `main_nf_module_granularity` lint rule — at most one `/` (`<tool>` or `<tool/subtool>`; `aws/s3/ls` fails)
- `nf-test-expert`: singularity pull fallback now notes that most modules ship a Seqera Wave blob URL whose cache name is an opaque hash — read it from the failing task's `.command.run` rather than deriving it

## v1.4.0 — [2026/07/10]

- Updated .md files to not duplicate rules already stated in `nf-core/modules/AGENTS.md`
- Subagents now reading the latest 5 (instead of 15) updated modules from the repo (since more rules are added through `nf-core/modules/AGENTS.md`)
- `nf-test-expert`: rewrote the assertion priority ladder — when the full snapshot is unstable, the only fallback is now `sanitizeOutput(process.out, unstableKeys: [...])` with per-channel line-count / known-line guarantees folded into the same snapshot, replacing the hand-picked per-channel snapshots and the `.exists()` file-existence check

## v1.3.0 — [2026/05/12]

### Codex packaging

- added a source-controlled `.codex-plugin/plugin.json` so Codex installs no longer depend on generating the plugin manifest at install time
- kept `.claude-plugin/marketplace.json` as the shared marketplace catalog for both Claude Code and Codex; it now includes Codex-compatible `interface`, `policy`, `category`, and Git URL source metadata
- removed the manual Codex install/uninstall scripts now that marketplace plugin installation is working
- updated install docs to prefer `codex plugin marketplace add vagkaratzas/nf-core-module-dev` plus `/plugins`
- added `.codex-plugin/plugin.json` to the version bump configuration so Claude and Codex manifests stay in sync
- added a Codex fallback path to `nf-module-manager`: when named plugin agents are unavailable, it must ask for explicit generic-worker delegation, pass each worker a self-contained prompt with the matching source agent instructions, and avoid editing files in the main session

## v1.2.0 — [2026/05/01]

Aligned with the nf-core tools v4.0.2 ruleset.

### `nf-module-dev`

- research step now requires cross-checking official docs **and** the command's `--help` output, with explicit instruction to write down every mandatory + optional input file, every flag, and every possible output (no silent omissions)
- prefer a single input tuple (`tuple val(meta), path(reads), path(reference), ...`) over multiple separate channels — split only when inputs have genuinely different cardinalities
- emitted version string MUST be bare numeric (`1.0.0`) — no `v` prefix, no tool name, no commit hash; strip with `sed`/`awk` inside the `eval`
- added meta-map naming rules (`meta`, `meta2`, `meta3`); only `meta.id` and `meta.single_end` are accepted standard keys; pass extras via `ext.args`
- added `args` / `args2` / `args3` numbering rule for piped tools, by pipe position
- explicit rule to never modify the `when:` block — conditional execution belongs in `process.ext.when` in pipeline config
- prefer compressed output formats (`*.fastq.gz` over `*.fastq`, `*.bam` over `*.sam`) and use UNIX pipes to avoid intermediate writes
- scripts longer than ~20 lines must move to `templates/<module>.<ext>` rather than inline
- stub block for gzipped outputs must use `echo "" | gzip > "${prefix}.txt.gz"` — `touch foo.txt.gz` produces an empty file that breaks downstream parsers
- forced redirection `2>|` instead of `2>` (nf-core enables noclobber)
- hardcoded `val('1.2.3')` fallback documented for tools with no `--version` flag, with required explanatory comment
- consolidated all version-emission rules into a single `## Reference: versions output` section to remove duplication between rules and example

### `nf-test-expert`

- added priority-3 assertion option `path(...).readLines().contains("<expected line>")` between line-count and bare file-existence — keeps a content-level guarantee when full snapshots are unstable
- added singularity-pull failure fallback — when image pull fails, the agent now hands the user the exact `singularity pull ... && mv ...` command (with Nextflow cache-name conventions) instead of silently retrying or working around it
- documented the `params.modules_testdata_base_path` convention for referencing shared test data; `${projectDir}` is now reserved for temporary module-local fixtures
- added empty-output rule — real (non-stub) tests must not snapshot the empty-file MD5 `d41d8cd98f00b204e9800998ecf8427e`; fix the test data or disregard that channel output completely
- explicit "stub test is mandatory" rule — every module needs at least one `options "-stub"` test as the minimum CI safety net
- documented `.github/skip_nf_test.json` (alphabetical) for legitimately unsupported profiles
- clarified that upstream-dependency tags (`mmseqs`, `mmseqs/createdb` etc. for setup-block runs) are mandatory because they cause upstream changes to re-trigger this module's CI

### `nf-secretary`

- workflow now runs `nextflow lint <main.nf>` (strict Nextflow grammar check) before `nf-core modules lint` to catch syntax issues early
- EDAM lookup procedure added — agent must check the built-in table, then grep existing repo `meta.yml` files, then search the EDAM ontology directly, before settling for `ontologies: []`
- EDAM coverage rule made explicit — every file entry, input AND output, gets ontologies populated; no skipping after the first one
- reconciled prior guidance about `--fix`-inserted `ontologies: []` — the agent now treats each as a TODO and runs the lookup procedure before leaving it empty
- added `tools` block requirements — every invoked tool listed individually, with `args_id` matching the `$args` / `$args2` / `$args3` numbering from `main.nf`
- keywords rule strengthened — must cover research domain / data type / function and MUST NOT be solely the (sub)tool name; multi-tool modules add the `multi-tool` keyword plus each component
- input-block rules expanded — tuple inputs split into separate entries, every meta map (`meta`, `meta2`, …) documented individually, each input marked Mandatory or Optional in its description, file `pattern` is Java glob syntax
- documented the `type:` whitelist (`map`, `file`, `directory`, `string`, `boolean`, `integer`, `float`, `list`) — anything else fails schema validation

## v1.1.0 — [2026/04/17]

- `nf-test-expert`: clarified that `--profile` must use the `+` prefix (e.g. `+singularity`) to append the container profile on top of the base `test` profile, not replace it
- `nf-test-expert`: agent now explicitly asks the user for `NXF_SINGULARITY_CACHEDIR` when using Singularity — no longer risks guessing a wrong default path
- `nf-test-expert`: prefer the smallest meaningful test file; sars-cov-2 data from the `modules` branch of nf-core/test-datasets is now the explicitly recommended first choice
- `nf-test-expert`: all three assertion priority options now explicitly wrap in `snapshot(...).match()`; option 3 (file existence) now also includes the versions `findAll` assertion alongside `.exists()`
- `nf-test-expert`: added explicit rule that `process.out.findAll { key, val -> key.startsWith("versions") }` is the only correct way to assert versions when `snapshot(sanitizeOutput(process.out)).match()` is not working
- `nf-module-dev`: added explicit container directive rules — look up the matching tag at `quay.io/repository/biocontainers/<package>?tab=tags` when the package is on Bioconda; in any other case leave placeholders and ask the user — never generate Wave containers
- `nf-module-manager`: hardened the no-file-editing rule — the orchestrator is now explicitly forbidden from editing any file regardless of how trivial the change; all edits must be delegated to the appropriate agent
- **Codex support**: initially added local Codex installation via `codex/install.sh` (removed in v1.3.0 after marketplace installation became the supported path).

## v1.0.0 — [2026/04/15] — Initial release

First public release of the nf-core-module-dev Claude Code plugin.

- `nf-module-dev` agent: creates and updates `main.nf` and `environment.yml`
- `nf-test-expert` agent: writes nf-tests and generates snapshots
- `nf-secretary` agent: creates and lints `meta.yml`
- `nf-module-manager` skill: end-to-end orchestration of all three agents
- Session-start bootstrap via `using-nf-core-module-dev` skill
