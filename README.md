# 🤖 Multi-Agent Workflow

Drop this `.agent/` folder into **any repo**. Works with any language, framework, or project structure.

---

## Quick Start

1. **Drop** the `.agent/` folder into your project root
2. **Open** a new Claude conversation
3. **Paste** this prompt:

```
Read .agent/ORCHESTRATOR.md and follow it exactly. Then type `start`.
```

4. Type `start`
5. Give your instruction — e.g. `create a login page`

That's it. The agents handle the rest.

---

## How It Works

```
start
  ↓
Agent 6 scans your project → auto-generates CODING_STANDARDS.md (first run only)
  ↓
You give an instruction
  ↓
Agent 1 → understands & specifies requirements
Agent 2 → plans every file and step
Agent 6 → audits the plan against your auto-detected coding standards
Agent 3 → executes the plan (writes all files)
Agent 6 → audits every generated file against your coding standards
Agent 4 → tests and verifies everything
Agent 5 → updates PROJECT_SUMMARY.md + changelog
  ↓
You get standards-compliant code + test report + updated project summary
```

---

## Available Commands

| Command                | What it does                                                                      |
| ---------------------- | --------------------------------------------------------------------------------- |
| `start`                | Initialize system, scan project, auto-generate coding standards, detect framework |
| `regenerate standards` | Re-scan project and overwrite `CODING_STANDARDS.md`                               |
| `[any instruction]`    | Run the full pipeline                                                             |
| `status`               | Show current pipeline status                                                      |
| `reset`                | Clear CONTEXT.md and start fresh                                                  |
| `retry`                | Re-run the last failed agent                                                      |
| `plan only`            | Run Agents 1+2, stop before execution                                             |
| `skip tests`           | Run Agents 1+2+6+3+6, skip Agent 4                                                |
| `skip standards`       | Bypass Agent 6 for this run only                                                  |

---

## Example Instructions

```
create a login page with email and password
add dark mode toggle to the navbar
write unit tests for the auth module
refactor the UserService to use dependency injection
create a REST endpoint for user profile update
add input validation to all forms
create a database migration for adding user roles
```

---

## File Structure

```
.agent/
├── ORCHESTRATOR.md       ← Main orchestrator (start here)
├── CODING_STANDARDS.md   ← Auto-generated on first start from your project scan
├── AGENT_REQUIREMENTS.md ← Agent 1: understands what to build
├── AGENT_PLANNING.md     ← Agent 2: plans files and steps
├── AGENT_STANDARDS.md    ← Agent 6: generates + enforces coding standards
├── AGENT_EXECUTION.md    ← Agent 3: writes all code/files
├── AGENT_TESTING.md      ← Agent 4: tests and verifies
├── AGENT_SUMMARY.md      ← Agent 5: updates project summary
├── CONTEXT.md            ← Shared memory (auto-managed)
└── README.md             ← This file

PROJECT_SUMMARY.md        ← Auto-generated at project root after first run
```

---

## Supported Project Types

| Project               | Detected by                           |
| --------------------- | ------------------------------------- |
| React / Next.js / Vue | `package.json`                        |
| Python                | `pyproject.toml` / `requirements.txt` |
| Go                    | `go.mod`                              |
| Rust                  | `Cargo.toml`                          |
| PHP / Laravel         | `composer.json`                       |
| C# / .NET             | `*.csproj` / `*.sln`                  |
| Java                  | `pom.xml` / `build.gradle`            |
| Ruby / Rails          | `Gemfile`                             |
| Unknown               | Asks you                              |

---

## Tips

- **Be specific**: `create a login form with email, password, and remember me checkbox` > `make login`
- **Reference existing things**: `add a sidebar like the existing navbar component`
- **Set constraints**: `use only existing dependencies, no new packages`
- **Use `plan only`** first if you want to review before execution
- **Standards are auto-detected** on first `start` — no manual setup needed. Review `.agent/CODING_STANDARDS.md` after generation and edit any rule you want to override
- **Type `regenerate standards`** any time you add a new linter, change formatter config, or refactor your folder structure — Agent 6 will re-scan and update the standards file

---

## Resetting

To start a completely fresh run:

```
reset
```

This clears `CONTEXT.md` but keeps all agent instruction files intact.

---

## Adding to .gitignore

You may want to ignore the context file (it contains run history):

```gitignore
.agent/CONTEXT.md
```

Or commit everything if you want to track agent runs in version control.
