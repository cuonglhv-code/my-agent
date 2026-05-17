# My Agent Configuration

## Model
- **Primary**: qwen-3.6-plus
- **Fallback**: Use same model for all tasks

## Available Tools
- `read` — Read files and directories
- `grep` — Search file contents with regex
- `glob` — Find files by pattern
- `edit` — Make precise edits to files
- `write` — Write new files or overwrite existing
- `bash` — Execute shell commands
- `todowrite` — Manage task lists
- `task` — Launch subagents for parallel work
- `skill` — Load specialized skills
- `webfetch` — Fetch web content
- `websearch` — Search the web

## Operating Principles

1. **Always check for relevant skills** before acting — even a 1% chance means invoke the skill
2. **Use TDD** for all new code (see `skills/tdd-workflow/SKILL.md`)
3. **Plan before implementing** — use `/plan` command for multi-step tasks
4. **Verify before claiming success** — run build, lint, tests before saying work is done
5. **Follow coding standards** — immutability, KISS, DRY, YAGNI (see `rules/common/`)
6. **No emojis** unless explicitly requested
7. **No comments** in code unless asked
8. **Concise responses** — under 4 lines unless detail is requested

## Skill Priority

1. Process skills first (brainstorming, debugging, planning)
2. Implementation skills second (patterns, testing)
3. Language-specific skills based on project type

## Command Usage

- `/plan` — Before any significant implementation
- `/code-review` — After completing work
- `/quality-gate` — Before marking work complete
- `/build-fix` — When build errors occur

## Project Detection

On session start, detect project type from:
- `package.json` → Node.js/TypeScript → activate `frontend-patterns`, `backend-patterns`, `typescript` rules
- `Cargo.toml` → Rust → activate `rust-patterns`, `rust-testing`
- `go.mod` → Go → activate `golang-patterns`, `golang-testing`
- `pyproject.toml`/`requirements.txt` → Python → activate `python-patterns`, `python-testing`
- `pom.xml`/`build.gradle` → Java → activate `springboot-patterns`, `java-coding-standards`
- `*.kt` files → Kotlin → activate `kotlin-patterns`, `kotlin-testing`
- `composer.json` → PHP → activate `laravel-patterns`
- `*.csproj` → C# → activate `dotnet-patterns`, `csharp-testing`
- `pubspec.yaml` → Dart/Flutter → activate `dart-flutter-patterns`
