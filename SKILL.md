---
name: my-agent
description: Master skill for my-agent — session startup protocol, asset inventory, and operational guidance for OpenCode + Qwen 3.6 Plus.
origin: ECC (adapted for OpenCode + Qwen 3.6 Plus)
model: qwen-3.6-plus
---

# My Agent — OpenCode + Qwen 3.6 Plus

This workspace contains a full extraction from `everything-claude-code` (ECC), adapted for OpenCode with Qwen 3.6 Plus as the primary model.

## Asset Inventory

### Skills (56 total)
Located in `skills/`. Each skill has a `SKILL.md` with YAML frontmatter.

**Universal skills:**
- `tdd-workflow` — Test-driven development with 80%+ coverage
- `coding-standards` — Cross-project coding conventions
- `verification-loop` — Build/test/lint verification cycle
- `systematic-debugging` — Structured debugging workflow
- `brainstorming` — Creative work planning
- `writing-plans` — Multi-step task planning
- `council` — Multi-voice decision making
- `strategic-compact` — Context compaction guidance

**Language-specific skills:**
- `python-patterns`, `python-testing`
- `golang-patterns`, `golang-testing`
- `rust-patterns`, `rust-testing`
- `java-coding-standards`, `springboot-patterns`, `springboot-tdd`, `springboot-verification`
- `kotlin-patterns`, `kotlin-testing`, `kotlin-coroutines-flows`, `kotlin-ktor-patterns`, `kotlin-exposed-patterns`
- `typescript` patterns via `frontend-patterns`, `backend-patterns`, `nestjs-patterns`
- `cpp-coding-standards`, `cpp-testing`
- `csharp-testing`, `dotnet-patterns`
- `dart-flutter-patterns`
- `php` patterns via `laravel-patterns`, `laravel-tdd`, `laravel-verification`
- `django-patterns`, `django-tdd`, `django-verification`
- `perl-patterns`, `perl-testing`
- `android-clean-architecture`, `compose-multiplatform-patterns`

**Specialized skills:**
- `api-design` — REST API patterns
- `e2e-testing` — Playwright E2E testing
- `mcp-server-patterns` — MCP server development
- `agent-introspection-debugging` — AI agent failure debugging
- `continuous-learning`, `continuous-learning-v2` — Session pattern extraction
- `eval-harness` — Eval-driven development
- `code-tour` — Codebase tour creation
- `frontend-slides` — HTML presentation creation
- `hookify-rules` — Hook rule creation
- `plankton-code-quality` — Write-time code quality

### Commands (67 total)
Located in `commands/`. Activate via `/command-name`.

**Core commands:**
- `/plan` — Implementation planning (waits for confirmation)
- `/code-review` — Local or PR code review
- `/quality-gate` — Build/lint/test verification
- `/build-fix` — Fix build errors
- `/refactor-clean` — Clean refactoring
- `/feature-dev` — Feature development workflow
- `/checkpoint` — Create git checkpoint

**Language-specific commands:**
- `/go-build`, `/go-test`, `/go-review`
- `/rust-build`, `/rust-test`, `/rust-review`
- `/kotlin-build`, `/kotlin-test`, `/kotlin-review`
- `/cpp-build`, `/cpp-test`, `/cpp-review`
- `/flutter-build`, `/flutter-test`, `/flutter-review`
- `/python-review`
- `/gradle-build`

**Session management:**
- `/save-session`, `/resume-session`, `/sessions`
- `/learn`, `/learn-eval`, `/evolve`
- `/prune`, `/auto-update`

**PRP (PR Production) commands:**
- `/prp-plan`, `/prp-implement`, `/prp-prd`, `/prp-pr`, `/prp-commit`

### Rules (80+ total)
Located in `rules/`. Organized by language/domain.

**Common rules (apply to all projects):**
- `common/coding-style.md` — Immutability, KISS, DRY, YAGNI
- `common/testing.md` — Testing standards
- `common/security.md` — Security practices
- `common/git-workflow.md` — Git conventions
- `common/development-workflow.md` — Development process
- `common/patterns.md` — Universal patterns
- `common/performance.md` — Performance guidelines
- `common/hooks.md` — Hook usage
- `common/code-review.md` — Review standards
- `common/agents.md` — Agent usage guidelines

**Language-specific rules:**
- `python/`, `golang/`, `rust/`, `java/`, `kotlin/`, `typescript/`
- `cpp/`, `csharp/`, `dart/`, `php/`, `perl/`, `swift/`
- `web/` — Frontend-specific rules

### Agents (1 + extensible)
Located in `agents/`.

- `observer.md` — Background pattern detection agent (from continuous-learning-v2)

### Hooks
Located in `hooks/hooks.json`. Configured for:
- **PreToolUse**: Bash dispatch, doc warnings, config protection, MCP health, fact-forcing, continuous learning
- **PreCompact**: State saving before compaction
- **SessionStart**: Context loading, package manager detection
- **PostToolUse**: Quality gates, design checks, console warnings, activity tracking, observation capture
- **PostToolUseFailure**: MCP health recovery
- **Stop**: Format+typecheck batch, console.log check, session persistence, evaluation, cost tracking, desktop notifications
- **SessionEnd**: Lifecycle marker

### Scripts
Located in `scripts/`. Supporting infrastructure for hooks, session management, and tooling.

## Tool Name Mapping

When skills reference Claude Code tools, use these OpenCode equivalents:

| Claude Code | OpenCode |
|-------------|----------|
| `Read` | `read` |
| `Grep` | `grep` |
| `Glob` | `glob` |
| `Edit` | `edit` |
| `Write` | `write` |
| `Bash` | `bash` |
| `TodoWrite` | `todowrite` |
| `Task` | `task` |
| `Skill` | `skill` |

## Model Configuration

- **Primary model**: `qwen-3.6-plus`
- All agent definitions should reference this model
- Skills are model-agnostic unless they specify a model in frontmatter

## Session Startup Protocol

1. **Load this skill** to understand available assets
2. **Detect project type** from config files (`package.json`, `Cargo.toml`, `go.mod`, etc.)
3. **Activate relevant language-specific skills** based on project type
4. **Run SessionStart hooks** for context loading
5. **Begin work** using the appropriate skills and commands

## Usage Guidelines

- Use `/plan` before implementing features or making significant changes
- Use `tdd-workflow` skill when writing new code
- Use `verification-loop` before claiming work is complete
- Use `coding-standards` for code quality guidance
- Use `code-review` command for reviewing changes
- Activate language-specific skills/rules based on project context
- Hooks run automatically — no manual intervention needed
