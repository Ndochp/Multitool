# Multitool Constitution (1C:Enterprise Toolkit)

## Core Principles

### I. Metadata-Only-Through-Tools (NON-NEGOTIABLE)

XML-метаданные конфигурации NEVER are edited directly by hand. All metadata operations
(create/modify objects, registers, catalogs, web services, forms) MUST go through Unica MCP
tools, repo skills, or an explicit request to the user describing the required attributes.
The 1C platform is never launched directly: every operation (tests, compilation, config load/update)
runs through vrunner (`vrunner.bat`, config `autumn-properties.json`) or `unica_run`.
Rationale: hand-edited XML breaks registration order, UUIDs and object references; direct platform
launches bypass the reproducible toolchain the repo depends on.

### II. Top-Down Decomposition, Hexagonal Architecture, DDD

New functionality is decomposed into small functions and written top-down: high-level steps are
defined first, each step implemented as a separate function, unfinished steps marked with comments.
Code responsibilities are separated by hexagonal architecture principles; functionality is grouped
by subsystems following DDD. Core capabilities (e.g. metric storage core) stay independent from
concrete/detailed consumers (e.g. test metric providers) — detailed parts are separated from core
metadata so the core can ship on its own.

### III. Registered Tests Before Launch (NON-NEGOTIABLE)

Every YAxUnit test MUST be registered in the test module's `ИсполняемыеСценарии()` — an unregistered
test silently does not run (symptom: new names absent from the junit report). Before any YAxUnit run,
run a syntax check first: `vrunner validate syntax-check` (or Unica `unica_check`) — an undetected
module defect raises a modal window and hangs the test session forever. Test infrastructure lives in
`tests/cfe/test`, config `tools/yaxunit.json`, reports in `build/out/yaxunit/`.

### IV. 1C Source Conventions

All source files are UTF-8. Code follows 1C standards (available via skills/MCP). Known platform
pitfalls are mandatory knowledge: no global `Массив.Сортировать()` (sort manually); `Формат` template
tokens are case-sensitive (day `д`/`дд`, year `гггг`); assigning a reference-type object to a typed
reference attribute/property saves an empty value — assign `Элемент.Ссылка`. LSP diagnostics follow
`.bsl-language-server.json`.

### V. Git Workflow Discipline

Work is committed to a feature branch always upon completion — without waiting for an explicit user
request. New feature branches are created only on user instruction. Merging to master happens only on
an explicit user command; what goes into master is the user's separate decision.

## Additional Constraints

- Platform: 1С:Предприятие 8.3 (OneScript / BSL), template Vanessa-bootstrap (`vrunner` toolchain),
  source format XML metadata + `.bsl` in `src/`, build output `build/`, test IB `build/ib`.
- Live vrunner settings: `autumn-properties.json` at repo root; `env.json` and `tools/vrunner.json`
  are 2.x-era legacy, ignored by vrunner 3.0.
- 1C identifiers are case-insensitive; never conclude "symbol not found" from a case-sensitive grep —
  verify against platform syntax help (e.g. `СокрЛП` is a standard global function).
- In `ВыполнитьПакет()` result arrays, indexing from the END is the preferred, robust style; do not
  flag it as fragile in reviews.
- Analyzer claims about the `Знач` modifier (АПК:1412 and analogs) may be false positives; not
  rewriting methods "to satisfy the rule" without an explicit reason.

## Development Workflow

1. Syntax check: `vrunner validate syntax-check` before any test run; Unica `unica_check` for node validation.
2. Load config: `vrunner cf load --ibcmd src/cf` (always with `--ibcmd`); test extension: `vrunner cfe load tests/cfe/test`;
   Unica push is the declarative equivalent (preview `dryRun: true` first).
3. Run tests: `vrunner test yaxunit --yaxunit-config tools/yaxunit.json`; MCP `test_yaxunit` runs in
   background with taskId — poll `task_status`/`task_result`.
4. Diagnose missing tests via `vrunner cfe decompile --extension-name test <каталог>` (compare module
   from IB with source).
5. Unica MCP tools are preferred for all configuration operations (view, search, apply, check, diff).

## Governance

This constitution supersedes ad-hoc practices for feature work in this repository; AGENTS.md remains
the runtime development guidance. Amendments require a versioned edit of this file with a Sync Impact
Report, semantic versioning (MAJOR: principle removal/redefinition; MINOR: new/expanded principle;
PATCH: wording), and user approval for principle-level changes. Every feature implementation MUST
verify compliance with principles I and III before completion. Complexity beyond these principles
must be justified in the feature plan.

**Version**: 1.0.0 | **Ratified**: 2026-12-18 | **Last Amended**: 2026-12-18