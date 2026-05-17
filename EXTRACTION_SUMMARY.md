# ECC Extraction & Adaptation Summary

## What Was Done

Full extraction of `everything-claude-code` (ECC) assets adapted for OpenCode + Qwen 3.6 Plus.

## Extraction Statistics

| Category | Count | Source | Target |
|----------|-------|--------|--------|
| Skills | 55 | `~/.claude/skills/ecc/` | `my-agent/skills/` |
| Commands | 68 | `~/.claude/commands/` | `my-agent/commands/` |
| Rules | 89 | `~/.claude/rules/ecc/` | `my-agent/rules/` |
| Scripts | 101 | `~/.claude/scripts/` | `my-agent/scripts/` |
| Hooks | 2 | `~/.claude/hooks/` | `my-agent/hooks/` |
| **Total Files** | **315** | | |

## Key Adaptations Made

### 1. Model Configuration
- All references to Claude models (Sonnet, Opus, Haiku) replaced with `qwen-3.6-plus`
- Agent definitions updated to use Qwen 3.6 Plus as primary model

### 2. Tool Name Mapping
Skills and commands reference Claude Code tools. Use this mapping for OpenCode:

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

### 3. Origin Tags
All skill files updated with `origin: ECC (adapted for OpenCode + Qwen 3.6 Plus)`

### 4. Workspace Configuration
- Created `SKILL.md` — Master skill with asset inventory and session startup protocol
- Created `AGENTS.md` — Agent configuration with operating principles and tool definitions

## Directory Structure

```
my-agent/
├── SKILL.md                    # Master skill (session startup)
├── AGENTS.md                   # Agent configuration
├── EXTRACTION_SUMMARY.md       # This file
├── skills/                     # 55 skills
│   ├── tdd-workflow/
│   ├── coding-standards/
│   ├── verification-loop/
│   ├── frontend-patterns/
│   ├── backend-patterns/
│   ├── api-design/
│   ├── [50 more skills...]
│   └── continuous-learning-v2/
│       ├── agents/
│       ├── hooks/
│       └── scripts/
├── commands/                   # 68 commands
│   ├── plan.md
│   ├── code-review.md
│   ├── quality-gate.md
│   └── [65 more commands...]
├── rules/                      # 89 rules
│   ├── common/                 # Universal rules (10 files)
│   ├── python/                 # Python-specific rules
│   ├── golang/                 # Go-specific rules
│   ├── rust/                   # Rust-specific rules
│   ├── java/                   # Java-specific rules
│   ├── kotlin/                 # Kotlin-specific rules
│   ├── typescript/             # TypeScript-specific rules
│   ├── cpp/                    # C++-specific rules
│   ├── csharp/                 # C#-specific rules
│   ├── dart/                   # Dart-specific rules
│   ├── php/                    # PHP-specific rules
│   ├── perl/                   # Perl-specific rules
│   ├── swift/                  # Swift-specific rules
│   ├── web/                    # Web-specific rules
│   └── zh/                     # Chinese language rules
├── agents/                     # Agent definitions
│   └── observer.md             # Background pattern detection
├── hooks/                      # Session lifecycle hooks
│   ├── hooks.json              # Hook configuration
│   └── README.md
└── scripts/                    # Supporting scripts (101 files)
    ├── hooks/                  # Hook implementations
    └── lib/                    # Shared libraries
```

## Skill Categories

### Universal Skills (apply to all projects)
- `tdd-workflow` — Test-driven development
- `coding-standards` — Code quality conventions
- `verification-loop` — Build/test/lint cycle
- `systematic-debugging` — Debugging methodology
- `brainstorming` — Creative planning
- `writing-plans` — Implementation planning
- `council` — Decision making
- `strategic-compact` — Context management

### Language-Specific Skills
- **Python**: `python-patterns`, `python-testing`, `django-*`
- **Go**: `golang-patterns`, `golang-testing`
- **Rust**: `rust-patterns`, `rust-testing`
- **Java**: `java-coding-standards`, `springboot-*`
- **Kotlin**: `kotlin-patterns`, `kotlin-testing`, `kotlin-coroutines-flows`, `kotlin-ktor-patterns`, `kotlin-exposed-patterns`
- **TypeScript/JavaScript**: `frontend-patterns`, `backend-patterns`, `nestjs-patterns`
- **C++**: `cpp-coding-standards`, `cpp-testing`
- **C#**: `dotnet-patterns`, `csharp-testing`
- **Dart/Flutter**: `dart-flutter-patterns`
- **PHP**: `laravel-patterns`, `laravel-tdd`, `laravel-verification`
- **Perl**: `perl-patterns`, `perl-testing`
- **Android**: `android-clean-architecture`, `compose-multiplatform-patterns`

### Specialized Skills
- `api-design` — REST API patterns
- `e2e-testing` — Playwright E2E testing
- `mcp-server-patterns` — MCP server development
- `agent-introspection-debugging` — AI agent debugging
- `continuous-learning`, `continuous-learning-v2` — Session pattern extraction
- `eval-harness` — Eval-driven development
- `code-tour` — Codebase tours
- `frontend-slides` — HTML presentations
- `hookify-rules` — Hook rule creation
- `plankton-code-quality` — Write-time quality

## Command Categories

### Core Commands
- `/plan` — Implementation planning
- `/code-review` — Code review (local or PR)
- `/quality-gate` — Verification cycle
- `/build-fix` — Fix build errors
- `/refactor-clean` — Clean refactoring
- `/feature-dev` — Feature development
- `/checkpoint` — Git checkpoints

### Language-Specific Commands
- `/go-*`, `/rust-*`, `/kotlin-*`, `/cpp-*`, `/flutter-*`
- `/python-review`, `/gradle-build`

### Session Management
- `/save-session`, `/resume-session`, `/sessions`
- `/learn`, `/learn-eval`, `/evolve`, `/prune`

### PRP Commands (PR Production)
- `/prp-plan`, `/prp-implement`, `/prp-prd`, `/prp-pr`, `/prp-commit`

## Hook Configuration

The `hooks/hooks.json` file configures automatic checks:

### PreToolUse Hooks
- Bash preflight dispatcher
- Doc file warnings
- Config protection (block linter/formatter config changes)
- MCP health checks
- Fact-forcing gate (demand investigation before edits)
- Continuous learning observation

### PostToolUse Hooks
- Quality gate checks after edits
- Design quality checks for frontend
- Console.log warnings
- Session activity tracking
- Observation capture for learning

### Stop Hooks
- Batch format + typecheck
- Console.log detection
- Session persistence
- Session evaluation
- Cost tracking
- Desktop notifications

## Next Steps

1. **Test the setup**: Open a session in the my-agent workspace and verify skills load correctly
2. **Customize hooks**: Adjust `hooks/hooks.json` to enable/disable specific checks based on your needs
3. **Add project-specific rules**: Create rules in `rules/` for your specific project conventions
4. **Configure model settings**: Update `AGENTS.md` if you want to use different models for different tasks
5. **Set up CI/CD**: Use the verification skills and commands in your CI/CD pipeline

## Notes

- All assets are copied from ECC and adapted for OpenCode + Qwen 3.6 Plus
- Skills are model-agnostic unless they specify a model in frontmatter
- Commands work with any project type — they auto-detect the language/framework
- Rules are organized by language/domain for easy activation
- Hooks run automatically — no manual intervention needed
- Scripts provide supporting infrastructure for hooks and session management

## Source Repository

- **Original**: https://github.com/affaan-m/everything-claude-code
- **License**: Check original repository for licensing terms
- **Adaptation**: Modified for OpenCode compatibility with Qwen 3.6 Plus
