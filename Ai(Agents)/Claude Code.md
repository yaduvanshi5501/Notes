# Claude Code - Complete Revision Handbook

> Personal knowledge base for Claude Code and AI-assisted software development.
> Built from my class notes (`campux_claude.txt`) plus additional topics.

## How to read this document

| Label                  | Meaning                                                                                                                   |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **[ADDITIONAL TOPIC]** | Not in my original notes; added to fill a knowledge gap.                                                                  |
| **Official behavior**  | Documented Claude Code behavior (as far as I know it).                                                                    |
| **Recommendation**     | Best practice or personal advice, not a product rule.                                                                     |
| **Not verified**       | Could not be confirmed against live official documentation when this handbook was written. Re-check before relying on it. |
| **Corrected**          | My original note was wrong or outdated; the corrected version is given.                                                   |

> **Verification status (important).** When this handbook was generated, live access to the official documentation was not available. Everything here comes from my notes plus general knowledge of Claude Code. Items that depend on exact names, flags, numbers, or version-specific behavior are tagged **Not verified**. Claude Code changes quickly, so check `https://code.claude.com/docs` for the exact current details. Typing `/help` inside Claude Code also lists the commands of your installed version.

---

## Table of Contents

- [Part 1: Claude Code Fundamentals](#part-1-claude-code-fundamentals)
- [Part 2: CLI, Models, and Sessions](#part-2-cli-models-and-sessions)
- [Part 3: Context and Memory Management](#part-3-context-and-memory-management)
- [Part 4: CLAUDE.md and Configuration](#part-4-claudemd-and-configuration)
- [Part 5: Planning and Development Workflows](#part-5-planning-and-development-workflows)
- [Part 6: Commands and Skills](#part-6-commands-and-skills)
- [Part 7: Subagents and Agent Architecture](#part-7-subagents-and-agent-architecture)
- [Part 8: MCP and External Integrations](#part-8-mcp-and-external-integrations)
- [Part 9: Hooks and Automation](#part-9-hooks-and-automation)
- [Part 10: Plugins and Marketplaces](#part-10-plugins-and-marketplaces)
- [Part 11: Advanced Claude Code Features](#part-11-advanced-claude-code-features)
- [Part 12: Real-World Development Workflows](#part-12-real-world-development-workflows)
- [Part 13: Best Practices and Common Mistakes](#part-13-best-practices-and-common-mistakes)
- [Part 14: Important Commands Reference](#part-14-important-commands-reference)
- [Part 15: Quick Revision Cheat Sheet](#part-15-quick-revision-cheat-sheet)
- [Part 16: Additional Topics and Knowledge Gaps](#part-16-additional-topics-and-knowledge-gaps)

---

# Part 1: Claude Code Fundamentals

## 1.1 Introduction to Claude and Claude Code

### 1. What is it?

- **Claude** is a family of large language models (LLMs) made by Anthropic. An LLM predicts and generates text (and code) from the text it is given.
- **Claude Code** is Anthropic's AI coding assistant that runs in your terminal (also as desktop app, web app, and IDE extensions for VS Code and JetBrains). It uses Claude models, but it can also **act**: read your files, edit code, run shell commands, run tests, and use Git.

### 2. Why is it needed?

A plain chat model can only talk. It cannot see your project or run your tests. Claude Code gives the model a controlled way to work _inside_ your codebase.

### 3. How does it work?

Claude Code = **Claude model (the brain)** + **harness (the body and safety rails)**. The harness reads files, runs commands, asks permission, and keeps the conversation history (see 1.2).

### 4. When should we use it?

Onboarding to unknown code, implementing features, fixing bugs, writing tests, refactoring, reviewing code, Git/PR work.

### 5. How to use it?

```bash
cd my-project
claude            # start an interactive session in this folder
```

### 6. Practical example

```text
> What does this project do?
> What tech stack does this project use?
> Explain the project structure to me.
```

These **3 questions** from my notes are the standard way to start on any new codebase. Claude explores the files and answers.

### 7. Important points

- Claude Code works in the **current working directory**; start it at the project root.
- Claude's replies are generated, so always review code and diffs.

### 8. Quick revision

- Claude = model; Claude Code = agentic coding tool built on it.
- It can read, edit, run commands, use Git.
- Always start a new project with the 3 questions.

## 1.2 Claude Code Architecture and the Coding Harness

### 1. What is it?

A **harness** (original meaning: straps used to control a powerful animal) is the software that turns a raw LLM into a reliable engineering assistant. A raw LLM is stateless, non-deterministic, disconnected from the real world, and cannot act safely on its own.

### 2. Why is it needed?

Raw model power is only useful when controlled through a structured interface.

### 3. How does it work?

The Claude Code harness is responsible for:

- Reading your filesystem
- Displaying terminal output
- Managing conversation history
- Tracking context-window usage
- Sending API requests to Anthropic
- Parsing the model's tool calls
- Asking you for permission before running commands
- Executing approved commands
- Memory management (CLAUDE.md, auto memory)
- Slash commands
- Spawning subagents
- Extensibility through MCP, plugins, hooks, skills

### 4. Session lifecycle

A **session lifecycle** is the full life of one session: launch -> (prompts, tool calls, compaction) -> exit. **Hooks** (Part 9) are scripts the harness runs at specific points of this lifecycle.

### 5. Important points

- The model _proposes_ actions; the **harness executes** them. That is why permissions and hooks can intercept actions.

### 6. Quick revision

- Harness = the software around the LLM.
- Model decides; harness acts and protects.
- Hooks, permissions, memory, subagents, MCP are all harness features.

## 1.3 The Agent Loop and Tool Calling

### 1. What is it?

The **agent loop** is the repeated cycle Claude Code follows until a task is finished. **Tool calling** is how the model requests an action: instead of free text it emits a structured request such as "run Bash with command `pytest`".

### 2. How does it work?

```text
You give a prompt
   -> Claude thinks and decides on a tool call (Read / Edit / Bash / Grep / ...)
   -> Harness checks permissions (and PreToolUse hooks)
   -> Tool runs (if allowed); result goes back to Claude
   -> Claude reads the result, decides next step
   -> repeat until Claude gives a final answer
```

Typical built-in tools (names are approximate; **Not verified** for the full current list): `Read`, `Write`, `Edit`, `Glob`, `Grep`, `Bash`, `WebFetch`, `WebSearch`, a subagent tool (`Agent`/`Task`), and todo-tracking tools.

### 3. Practical example

Prompt: "Fix the failing test in `tests/test_login.py`."

1. `Bash: pytest tests/test_login.py` -> sees failure.
2. `Read: app/auth.py` -> finds bug.
3. `Edit: app/auth.py` -> you approve the diff.
4. `Bash: pytest` -> passes -> Claude summarizes.

### 4. Important points

- Every request sends the **entire conversation history again** (see Part 3), so long loops cost more tokens.
- A **PreToolUse hook** can block a step; a **permission rule** can auto-allow or deny it.

### 5. Quick revision

- Loop: think -> tool call -> permission check -> result -> repeat.
- Tools are the only way the model touches the real world.

## 1.4 Installation and Basic Usage **[ADDITIONAL TOPIC]**

### 1. How to install (Not verified: exact commands change; check docs)

```bash
# Native installer (recommended by Anthropic at time of writing)
curl -fsSL https://claude.ai/install.sh | bash      # macOS / Linux / WSL
irm https://claude.ai/install.ps1 | iex             # Windows PowerShell

# npm (older method; may be deprecated in favour of the native installer)
npm install -g @anthropic-ai/claude-code

claude --version
claude doctor     # health check (Not verified for all versions)
```

Authentication: first run opens a login flow (Claude subscription or Anthropic Console/API account). `/logout` logs out.

### 2. Basic usage

```bash
claude                      # interactive session
claude "explain this repo"  # start with an initial prompt
claude -p "list TODOs"      # non-interactive (print) mode, then exit
```

Inside a session: type prompts, use `/` for commands, `@file` to reference files, `!cmd` for a quick shell command (**Not verified** for `!` in all versions), `Shift+Tab` to cycle permission modes, `Esc` to interrupt.

### 3. Quick revision

- Install with the native installer; run `claude` in the project folder.
- `claude -p` = scripting mode.

## 1.5 Claude vs Claude Code vs Claude API

| Aspect               | Claude (chat app)                       | Claude Code                                          | Claude API                                                                    |
| -------------------- | --------------------------------------- | ---------------------------------------------------- | ----------------------------------------------------------------------------- |
| Purpose              | General conversation, writing, analysis | Agentic coding in your repo                          | Build your own AI apps                                                        |
| How it works         | Web/desktop/mobile chat                 | Harness + model; tools act on your machine           | You send HTTP/SDK requests to the Messages API and handle tool calls yourself |
| Can edit your files? | No (unless connected to tools)          | Yes (with permission)                                | Only if _you_ implement tools                                                 |
| When to use          | Brainstorming, Q&A                      | Daily development work                               | Product features (chatbot, summarizer)                                        |
| Billing              | Subscription                            | Subscription or API credits                          | Pay per token                                                                 |
| Example              | "Explain REST vs GraphQL"               | "Add a /health endpoint to my Flask app and test it" | A Spring Boot service calling Claude to classify tickets                      |

**Recommendation:** If you need an AI _inside your product_, use the API (or Agent SDK). If you need an AI _to help you build_, use Claude Code.

---

# Part 2: CLI, Models, and Sessions

## 2.1 Claude Code CLI Commands

| Command                           | Purpose                                            | Notes                                                                                                                 |
| --------------------------------- | -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `claude`                          | Start interactive session                          |                                                                                                                       |
| `claude "prompt"`                 | Start with an initial prompt                       |                                                                                                                       |
| `claude -p "prompt"`              | Print/headless mode; run once and exit             | Good for scripts and CI                                                                                               |
| `claude -c` / `--continue`        | Continue the most recent session in this directory |                                                                                                                       |
| `claude -r` / `--resume`          | Resume a past session (picker, or give an ID/name) | **Corrected:** my note said `claude -r` "resumes last conversation". `-c` continues the latest; `-r` lets you choose. |
| `claude --model <alias>`          | Choose the model for the session                   | aliases like `opus`, `sonnet`, `haiku`                                                                                |
| `claude --permission-mode <mode>` | Start in a permission mode                         | **Not verified** for the full list                                                                                    |
| `claude --add-dir <path>`         | Give access to an extra directory                  |                                                                                                                       |
| `claude mcp add ...`              | Add an MCP server                                  | Part 8                                                                                                                |
| `claude plugin ...` / `/plugin`   | Manage plugins                                     | Part 10                                                                                                               |
| `claude update`                   | Update Claude Code                                 | **Not verified**                                                                                                      |

## 2.2 Slash Commands

### 1. What is it?

**Slash commands** are shortcuts typed inside a session starting with `/`. They trigger a predefined action instantly, with no need to write a full prompt.

- **Built-in** commands ship with Claude Code.
- **Custom** commands/skills are ones you create (Part 6).

### 2. Commands from my notes (with corrections)

| Command           | Purpose                                                                                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `/resume`         | Switch to / resume another session                                                                                                                           |
| `/exit`           | Exit the session                                                                                                                                             |
| `/btw`            | Ask a quick side question; the question and answer are **not kept in context** (press space to dismiss). **Not verified** for exact behavior in all versions |
| `/export file.md` | Export the conversation to a file                                                                                                                            |
| `/logout`         | Log out of your account                                                                                                                                      |
| `/model`          | Switch model                                                                                                                                                 |
| `/usage`          | Check plan usage/limits. **Corrected:** my note wrote `/usages`; the command is believed to be `/usage` (**Not verified**)                                   |
| `/extra-usage`    | Top up / raise usage limit (**Not verified**)                                                                                                                |
| `/stats`          | Usage statistics (**Not verified**)                                                                                                                          |
| `/insights`       | Usage-pattern insights (**Not verified**)                                                                                                                    |
| `/config`         | Modify settings                                                                                                                                              |
| `/permissions`    | Manage tool permissions                                                                                                                                      |
| `/theme`          | Change theme                                                                                                                                                 |
| `/voice`          | Enable voice mode (**Not verified**)                                                                                                                         |
| `/init`           | Generate a CLAUDE.md                                                                                                                                         |
| `/compact`        | Summarize conversation to free context                                                                                                                       |
| `/clear`          | Start a fresh conversation (empty context)                                                                                                                   |
| `/memory`         | View/edit CLAUDE.md and auto memory                                                                                                                          |
| `/effort`         | Adjust how much effort/thinking Claude spends (**Not verified** for levels)                                                                                  |
| `/ultraplan`      | Cloud-based planning (see 5.1)                                                                                                                               |

### 3. **[ADDITIONAL TOPIC]** Other useful commands (verify with `/help`)

`/help`, `/context` (see context usage), `/cost` (token cost for API users), `/rewind` (undo to a checkpoint), `/agents` (manage subagents), `/hooks` (view hooks), `/mcp` (manage MCP servers), `/plugin`, `/review`, `/security-review`, `/doctor`, `/status`, `/add-dir`, `/terminal-setup`, `/vim`, `/install-github-app`, `/rename`. All **Not verified** individually; they existed in versions I know of.

### 4. Quick revision

- `/` = built-in or custom shortcut; `@` = reference a file.
- `/btw` for side questions; `/export` to save chats; `/model` to switch models.

## 2.3 Sessions and Session Management

### 1. What is it?

A **session** is one conversation with Claude Code, from running `claude` to `/exit`. It has a unique ID and holds the full message history, all file reads, all tool results, and the working directory.

### 2. How does it work?

- Sessions are saved automatically under `~/.claude/projects/` and can be resumed later, even after closing the terminal.
- `claude -c` continues the last one; `claude -r` / `/resume` lets you pick one.

### 3. Tricks to manage sessions (from my notes)

1. **One session = one task.**
2. Name your session early (e.g., `/rename` - **Not verified**).
3. **Commit frequently** within a session.
4. Use `/btw` for quick questions.
5. **Export** a session (`/export`) before a big refactor.

### 4. Practical example

```bash
claude                      # Monday: build login feature
/exit
claude -r                   # Tuesday: pick that session and continue
```

### 5. Quick revision

- Session = one conversation with history; auto-saved; resumable.
- New task -> new session (or `/clear`).

## 2.4 Claude Models: Opus, Sonnet, Haiku

### 1. What is it?

Claude comes in tiers trading capability against speed and cost.

| Model      | Strength                              | Cost/Speed             | Use it for                                                          |
| ---------- | ------------------------------------- | ---------------------- | ------------------------------------------------------------------- |
| **Opus**   | Most powerful reasoning               | Most expensive, slower | Architecture, planning, complex bugs                                |
| **Sonnet** | Best balance (default for most users) | Medium                 | Everyday coding and implementation                                  |
| **Haiku**  | Fastest                               | Cheapest               | Simple, repetitive, exploratory tasks; test writing; classification |

### 2. Switching

`/model` in a session, or `claude --model opus`. Version names change over time (the Claude 5 family at the time of writing); use aliases to stay current.

### 3. Power-user pattern (Recommendation)

**Opus for planning, Sonnet for implementation.** Think and decide architecture with Opus, then switch to Sonnet when the thinking is done and you only need reliable code generation. An alias called `opusplan` may automate this (**Not verified**).

### 4. Quick revision

- Opus = power, Sonnet = default balance, Haiku = speed/cheap.
- Plan with Opus, build with Sonnet.

## 2.5 Referencing Files with `@`

Typing `@` opens file autocomplete. Use it to point Claude at the exact files to read or change, e.g. `Refactor @app/services/user_service.py to use a repository`. This keeps prompts focused and saves context.

---

# Part 3: Context and Memory Management

## 3.1 Context Windows and Token Management

### 1. What is it?

- A **token** is a chunk of text (roughly 3-4 characters of English; code often uses more).
- The **context window** is the amount of information (in tokens) the model can see at once: its **working memory**.
- **Context** (the concept) is everything needed to understand a task: codebase, PRD/spec, JIRA/GitHub issues, Slack messages, earlier AI chats, Git history/PRs.

### 2. Why does it matter?

- It affects **cost** (more tokens = more cost).
- It shapes **workflow** (how you structure sessions).
- **Response quality degrades as the window fills.**

### 3. How does it work? (from my notes)

- Claude Code's standard window was **200k tokens** in my notes. **Not verified/version-dependent:** some models offer a larger (e.g., 1M) window.
- Each new session starts with a **fresh** context window.
- Tokens are consumed by both your messages and Claude's replies (my note said replies use ~6x more; treat as an approximate observation, **Not verified**).
- **Every request re-sends the entire conversation history.**
- **Subagents** have their own isolated windows and return only a **summary**.

Approximate budget layout from my notes (illustrative; exact numbers vary by version, **Not verified**):

| Part                 | Approx. size                                      |
| -------------------- | ------------------------------------------------- |
| System prompt        | ~6k                                               |
| Tool schemas         | ~8k                                               |
| CLAUDE.md            | small but persistent                              |
| Conversation history | grows (up to ~45% in the example)                 |
| Tool results         | grows                                             |
| Skills + MCP         | varies (skill descriptions, MCP tool definitions) |
| Auto-compact buffer  | ~33k reserved (not usable by you)                 |
| Free space           | ~150k                                             |

Use `/context` to see your actual breakdown.

### 4. Stages as context fills (from my notes)

1. Quality degrades.
2. **Auto-compaction** triggers (roughly 75-92% full).
3. **Repeated compaction** can cause corruption (details get lost in summaries of summaries).
4. Hard stop.

### 5. How to handle it (human actions)

1. **`/compact`** - summarize manually, _proactively_ (press `Ctrl+O` to see the summary).
2. **Use a subagent** for the next exploratory task (its work stays out of main context).
3. **`/clear`** or start a **new session** between unrelated tasks.

### 6. Good practices

1. One session per feature.
2. `/compact` proactively, not reactively.
3. Write focused, specific prompts.
4. Use subagents for isolated or exploratory work.
5. Keep irrelevant files out of context. **Corrected:** my note said `.claudeignore`. That is **not** a documented Claude Code feature (**Not verified**). Use `permissions.deny` rules in `settings.json` (e.g., `Read(./node_modules/**)`) and keep CLAUDE.md lean.

### 7. Practical example

```text
> /context                         # check usage: 70% full
> /compact Focus on the auth changes and failing tests
```

Giving `/compact` a focus instruction tells the summarizer what to preserve (**Not verified** in all versions, but widely used).

### 8. Quick revision

- Context window = working memory; everything is re-sent every turn.
- Quality drops as it fills; compact early, clear between tasks.
- Subagents protect the main context.

## 3.2 Context Compaction

### 1. What is it?

**Compaction** replaces the long conversation history with a shorter AI-written summary, freeing space.

### 2. Auto vs manual

|         | Auto-compaction                     | Manual `/compact`              |
| ------- | ----------------------------------- | ------------------------------ |
| Trigger | Automatically near the limit        | You decide                     |
| Control | None                                | You can add focus instructions |
| Risk    | May happen mid-task, losing details | Done at a clean point          |

### 3. Important points

- Repeated compaction loses detail. Put durable facts into **CLAUDE.md** or files (specs, task lists) so they survive.
- Commit work and keep a `TASKS.md` so a new session can pick up easily.

## 3.3 Context Window vs Persistent Memory

| Aspect       | Context window                                         | Persistent memory (CLAUDE.md / auto memory) |
| ------------ | ------------------------------------------------------ | ------------------------------------------- |
| Purpose      | Working memory for the current session                 | Knowledge that survives across sessions     |
| How it works | Holds all messages and tool results; re-sent each turn | Files loaded into the start of each session |
| Lifetime     | Ends with the session (or `/clear`)                    | Permanent until edited                      |
| Capacity     | Limited (tokens)                                       | Keep small (CLAUDE.md under ~200 lines)     |
| Use for      | Current task details                                   | Project rules, conventions, commands        |
| Example      | The stack trace you pasted today                       | "Use pytest; routes live in `routers/`"     |

Key idea: **LLMs do not remember previous sessions.** Memory files are how continuity is faked reliably.

---

# Part 4: CLAUDE.md and Configuration

## 4.1 CLAUDE.md and Persistent Instructions

### 1. What is it?

`CLAUDE.md` is a project-level instruction file Claude Code reads automatically. Think of it as a **persistent system prompt for your project**.

### 2. Why is it needed?

1. LLMs have no memory between sessions.
2. Claude Code cannot remember previous sessions.
3. You would have to repeat instructions every session.
4. Repeating is cumbersome and error-prone.
5. It leads to inconsistent code generation.

You put project structure, coding conventions, build/test commands, and tool choices in CLAUDE.md once.

### 3. How does it work?

At session start Claude Code loads CLAUDE.md files into context (so they cost tokens every session; keep them short).

**Discovery:** starting from the current directory, Claude Code walks **upward** toward the root, reading `CLAUDE.md` (and `CLAUDE.local.md`) at each level, plus the global `~/.claude/CLAUDE.md`. Files in subdirectories are loaded when Claude works with files in them (**Not verified** whether lazily or at start in your version).

### 4. Types / locations

| Type              | Location                                                             | Shared?              | Purpose                                                                                                                                   |
| ----------------- | -------------------------------------------------------------------- | -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Project root      | `./CLAUDE.md`                                                        | Yes (commit to Git)  | Main project standards, architecture, workflows                                                                                           |
| Project `.claude` | `./.claude/CLAUDE.md`                                                | Yes                  | Extra project instructions next to commands/agents/hooks                                                                                  |
| Local personal    | `./CLAUDE.local.md`                                                  | No (auto-gitignored) | Personal notes for this project. **Not verified:** newer docs may prefer imports from `~/.claude/` instead; check whether still supported |
| Global            | `~/.claude/CLAUDE.md` (Windows: `C:\Users\<user>\.claude\CLAUDE.md`) | No                   | Personal preferences for all projects                                                                                                     |
| Subdirectory      | `./frontend/CLAUDE.md`, `./backend/CLAUDE.md`                        | Yes                  | Rules for one area of a large repo                                                                                                        |

Precedence (my notes): most specific wins: current directory > parent directories > project root > `CLAUDE.local.md` > global. **Not verified:** official wording differs slightly (all files are loaded together; more specific ones are treated as more relevant). Do not rely on exact override order; avoid contradictory rules.

Rule of thumb:

- Project-wide -> `./CLAUDE.md`
- Personal for this project -> `./CLAUDE.local.md`
- Personal for all projects -> `~/.claude/CLAUDE.md`
- Folder-specific -> `./some/folder/CLAUDE.md`

### 5. Creating it

1. Manually.
2. `/init` - an internal agent scans high-signal files first (`package.json`, `requirements.txt`, `pom.xml`, `Makefile`, `README.md`), reads the directory tree, infers tech stack, layout and naming conventions, and writes `CLAUDE.md` to the project root.
   - The result is roughly **30% useful**; the remaining **70%** (workflows, constraints, what to avoid, deployment targets, naming conventions) you must write.
   - Best for: onboarding to code you did not write, large repos, learning the format, quick prototypes.

### 6. What goes inside

1. **Project context** - short description.
2. **Architecture** - where things live (routes in `routers/`, business logic in `services/`, schemas in `schemas/`, persistence in `repository/`).
3. **Code style** - conventions.
4. **Preferred libraries** - constraints on tools/frameworks.
5. **Commands** - exact run/test/lint commands.
6. **Critical rules** - warnings, edge cases, things to avoid.

### 7. Practical example (Flask project)

```markdown
# Spendly - Personal Expense Tracker

Lightweight Flask + SQLite web app to track personal expenses.

## Architecture

- Routes: `app/routers/`
- Business logic: `app/services/`
- Schemas: `app/schemas/`
- DB access: `app/repository/` (never call SQLite from routes)

## Commands

- Run: `flask --app app run --debug`
- Test: `pytest -q`
- Lint: `ruff check . && black --check .`

## Code style

- Python 3.12, type hints on all public functions, snake_case.
- Use pytest (not unittest). Test files: `tests/test_<module>.py`.

## Critical rules

- NEVER modify `spendly.db` or files in `migrations/` directly.
- Amounts are stored in INR paise (integers), never floats.
- Do not add new dependencies without asking.
```

A Spring Boot equivalent would list `./mvnw test`, package layout (`controller`, `service`, `repository`), and "use constructor injection, never field `@Autowired`".

### 8. Good practices

- Start with `/init`, then **prune aggressively**; commit it to Git.
- Only universally applicable content.
- Use emphasis (IMPORTANT, NEVER) sparingly; if everything is important, nothing is.
- Keep it **under ~200 lines**: as instruction count rises, instruction-following quality drops.
- Test each line: _"Would removing this cause Claude to make mistakes?"_ If not, cut it.
- Treat as a living document; **correct once, then codify**; audit periodically because instructions drift.

### 9. If CLAUDE.md grows beyond 200 lines

1. **Split into `.claude/rules/` files** (e.g. `code-style.md`, `testing.md`, `security.md`, `api-conventions.md`). Easier to maintain, find, and fewer merge conflicts. Rules can optionally be scoped to file paths via frontmatter (**Not verified**; syntax e.g. `paths:`).
2. **`@` imports** to reference docs:
   ```markdown
   ## API Conventions

   See @docs/api-guidelines.md

   ## Git Workflow

   See @docs/contributing.md
   ```
3. **Subdirectory CLAUDE.md** files.
4. Build it organically, not upfront.

### 10. Quick revision

- CLAUDE.md = human-written persistent project instructions, loaded every session.
- `/init` gives ~30%; you write the rest.
- Short, specific, committed; split with rules/imports/subdirectories.

## 4.2 Auto Memory

### 1. What is it?

**Auto memory** is a persistent directory where **Claude itself** records learnings, patterns and insights as it works. Example: it discovers "this application uses INR instead of USD" and saves it, so next session it already knows.

### 2. How does it work?

- Stored in `~/.claude/projects/<project>/memory/`.
- `MEMORY.md` is the index; **only the first ~200 lines load automatically** at session start (my notes; size limits **Not verified**). Detail lives in separate topic files.
- You can ask Claude to update it ("remember that we use INR").
- `/memory` opens access to project memory (CLAUDE.md), user memory (global CLAUDE.md), and auto memory.

### 3. CLAUDE.md vs Auto Memory

| Aspect   | CLAUDE.md                                | Auto memory (MEMORY.md)                     |
| -------- | ---------------------------------------- | ------------------------------------------- |
| Author   | Human                                    | Claude                                      |
| Scope    | Project (shareable via Git)              | Per user, per project, local machine        |
| Purpose  | Rules and standards you define           | Learnings Claude discovers                  |
| Location | Project root / `.claude/` / `~/.claude/` | `~/.claude/projects/<project>/memory/`      |
| Use when | Team conventions, commands               | Preferences and facts picked up during work |
| Example  | "Run tests with `pytest -q`"             | "User prefers short answers; DB uses INR"   |

One-line summary: **CLAUDE.md = human-defined project memory; MEMORY.md = Claude-generated project memory.** Together they give continuity without repeated prompting.

## 4.3 The `.claude` Directory Structure

### 1. What is it?

The `.claude` folder is Claude Code's **configuration directory** ("toolbox"). It stores skills, custom slash commands, subagents, settings, rules, and more.

### 2. Two levels

|                  | Project-level `<project>/.claude/`        | User/global `~/.claude/`                           |
| ---------------- | ----------------------------------------- | -------------------------------------------------- |
| Scope            | One project                               | Every project on this machine                      |
| Shared with team | Yes (commit to Git)                       | No                                                 |
| Windows path     | `<project>\.claude\`                      | `C:\Users\<username>\.claude\`                     |
| Use for          | Team commands, workflows, settings, rules | Personal commands, preferences, reusable workflows |

Rule: if everyone on the project should use it -> `<project>/.claude/`. If only you, across projects -> `~/.claude/`.

### 3. Typical contents (corrected and expanded)

```text
my-app/
├── CLAUDE.md
├── .mcp.json                  # project MCP servers
├── .claude/
│   ├── settings.json          # shared settings, permissions, hooks (commit)
│   ├── settings.local.json    # personal overrides (gitignored)
│   ├── rules/                 # split instructions
│   ├── skills/<name>/SKILL.md # skills (modern)
│   ├── commands/              # legacy custom commands (still work)
│   ├── agents/                # custom subagents
│   └── hooks/                 # hook scripts
└── src/
```

Global `~/.claude/` has the same kinds of folders plus session data (`projects/`) and auto memory.

## 4.4 Settings and Permissions

### 1. What is it?

`settings.json` controls behavior: permissions, model, environment variables, hooks. Edit via `/config` (simple options) or by editing the file.

### 2. Scopes (precedence high -> low; **Not verified** for exact enterprise details)

1. Managed/enterprise policy
2. `.claude/settings.local.json` (personal, gitignored)
3. `.claude/settings.json` (project, shared)
4. `~/.claude/settings.json` (user)

### 3. Permissions

Before running a tool Claude asks you. You can pre-decide with rules:

```json
{
  "permissions": {
    "allow": ["Bash(pytest:*)", "Bash(git status)", "Bash(git diff:*)"],
    "ask": ["Bash(git push:*)"],
    "deny": ["Read(./.env)", "Read(./secrets/**)", "Bash(rm -rf:*)"]
  }
}
```

- `allow` runs without asking; `ask` always prompts; `deny` is blocked.
- Rule format: `Tool(pattern)`. Exact pattern syntax (`:*` prefix match vs `*`) has changed between versions (**Not verified**; check `/permissions`).
- **Deny rules are how you protect secrets and noise** (replaces the non-existent `.claudeignore`).

### 4. Permission modes (**Not verified** for the full current list)

| Mode              | Behavior                                                                |
| ----------------- | ----------------------------------------------------------------------- |
| default           | Asks before edits/commands                                              |
| acceptEdits       | Auto-accepts file edits, still asks for commands                        |
| plan              | Read-only planning; no edits                                            |
| auto              | An automated check approves/denies actions (newer feature)              |
| bypassPermissions | Skips prompts. **Dangerous**; only in sandboxed/disposable environments |

`Shift+Tab` cycles through modes during a session.

### 5. Quick revision

- `settings.json` (shared) vs `settings.local.json` (personal).
- allow / ask / deny rules; use deny for secrets.
- Never use bypass mode on a machine with important data.

---

# Part 5: Planning and Development Workflows

## 5.1 Plan Mode and Extended Thinking

### 1. What is it?

**Plan mode** makes Claude research and propose a plan **without changing files**. You review it, then approve execution.

### 2. Why?

Bigger tasks go wrong when started without thinking. A plan catches design problems when they are cheap to fix.

### 3. Four levers (from my notes)

1. **Model selection** - switch to Opus for planning.
2. **Extended thinking** - lets Claude reason longer before answering. Enable in `/config` (Thinking mode = true; space to toggle, Enter to confirm). **Not verified** for current UI.
3. **Effort level** - `/effort` (low/medium/high...) controls how eager Claude is to spend tokens.
4. **Ultraplan** - `/ultraplan <prompt>`: a cloud-based planning feature that drafts structured plans while your terminal stays free; you review/iterate/execute in a web interface. **Not verified.**

### 4. How to use

- Press `Shift+Tab` until plan mode is shown (or start `claude --permission-mode plan`).
- Give the goal; Claude explores and writes a plan; approve to exit plan mode and implement.

### 5. Plan Mode vs Normal Mode

| Aspect       | Plan mode                               | Normal mode                                   |
| ------------ | --------------------------------------- | --------------------------------------------- |
| Purpose      | Think and design                        | Execute changes                               |
| Edits files? | No                                      | Yes (with permission)                         |
| Use when     | New feature, refactor, unclear scope    | Small clear tasks, implementing approved plan |
| Example      | "Plan adding JWT auth to the Flask API" | "Rename `get_usr` to `get_user` everywhere"   |

## 5.2 Prompt Engineering for Claude Code **[ADDITIONAL TOPIC]**

Recommendations (not product rules):

- **Be specific:** "Add input validation to `POST /expenses` in `@app/routers/expenses.py`: amount > 0, category required; return 422 with JSON errors; add pytest cases."
- **Give a way to verify:** "Run `pytest tests/test_expenses.py` and fix failures."
- **State constraints:** libraries, style, files not to touch.
- **Point to examples:** "Follow the pattern in `@app/routers/users.py`."
- **One task per prompt**, one feature per session.
- Ask Claude to **explain before editing** on risky changes.
- Weak prompt: "build me a user auth system" -> triggers many open questions (framework? JWT or sessions? password rules? 3 failed attempts?). Strong prompt answers them upfront (or use a spec).

## 5.3 Vibe Coding vs Spec-Driven Development

### 1. What are they?

- **Vibe coding:** building by chatting fast and experimentally with AI, without upfront planning. You get code fast, but maybe not the right code, then loop on corrections.
- **Spec-driven development (SDD):** write a detailed specification _before_ code. The spec is the single source of truth; everything flows from it.

### 2. Comparison

| Aspect                   | Vibe Coding                            | Spec-Driven Development                        |
| ------------------------ | -------------------------------------- | ---------------------------------------------- |
| Starting point           | Rough idea                             | Written specification                          |
| Who decides requirements | AI infers                              | You define                                     |
| Control                  | Low (AI leads)                         | High (you lead)                                |
| Speed to first result    | Very fast                              | Slower upfront, faster overall                 |
| Code quality             | Unpredictable                          | Consistent, traceable                          |
| Works for                | Prototypes, exploration, side projects | Production systems, teams, complex apps        |
| Failure mode             | Spaghetti code you don't understand    | Over-specified, rigid when requirements change |
| Debugging                | "Ask AI to fix it"                     | Compare against spec to find drift             |
| Need to understand code? | Not really                             | Yes, you own the spec                          |

## 5.4 Specification, Design, and Task Documents

Workflow: **Spec -> Review -> Design -> Review -> Tasks -> Build -> Validate**

### Spec document (usually written by a product manager) - the WHAT

1. Problem statement 2. Functional requirements 3. API contracts (inputs, outputs, data shapes) 4. Constraints 5. Edge cases and error handling 6. Acceptance criteria

### Design document (written by engineering) - the HOW

1. Objective 2. Tech stack 3. High-level architecture 4. Data model 5. Core design decisions 6. Core functional flows 7. Development plan

**Why two documents?** The spec stays valid even if the tech stack changes later; only the design doc needs rewriting.

### Task document

Checklist split by area: 1. Database & models 2. Backend (FastAPI/Flask/Spring Boot) 3. Frontend (React) 4. Integration.

### Practical example: login feature

`specs/login.md`

```markdown
# Spec: User Login

## Problem

Users cannot access their expense data securely.

## Functional requirements

- FR1: User logs in with email + password.
- FR2: After 3 failed attempts the account locks for 15 minutes.

## API contract

POST /api/login {"email": str, "password": str}
200 {"token": str} | 401 {"error": "invalid_credentials"} | 423 {"error": "locked"}

## Constraints

Password >= 8 chars; store hashed (bcrypt).

## Acceptance criteria

- Given 3 wrong passwords, the 4th attempt returns 423 even with the correct password.
```

Then prompt: "Read @specs/login.md and write `design/login.md` (stack: Flask, SQLite). Do not code yet." -> review -> "Create `tasks/login.md` from the design" -> "Implement task 1 only, then run tests." -> validate against acceptance criteria. Each stage ends with **your review**.

## 5.5 Git and GitHub Workflow

Flow from my notes: **commit changes -> push to GitHub -> create and merge PR -> delete branch -> switch to main -> pull**.

```bash
git switch -c feature/login
git add -A && git commit -m "feat: add login endpoint"
git push -u origin feature/login
gh pr create --fill          # GitHub CLI
gh pr merge --squash --delete-branch
git switch main && git pull
```

Claude Code can run these (ask: "commit these changes with a good message and open a PR"). Review the commit message and diff before approving. Commit frequently within a session so you can roll back.

---

# Part 6: Commands and Skills

## 6.1 Custom Slash Commands

### 1. What is it?

Saved prompts invoked as `/command_name`, used for repeatable workflows. Each is a Markdown file; **one file = one command; filename = command name** (`review.md` -> `/review`).

### 2. Scopes

- **Project:** `.claude/commands/` (that project only, shareable).
- **User:** `~/.claude/commands/` (all projects).

### 3. Steps to create

```bash
mkdir -p .claude/commands
```

`.claude/commands/review.md`

```markdown
---
description: Review code changes for bugs and improvements
---

Review the current code changes (use `git diff`) and provide:

- Logic issues
- Potential bugs
- Performance concerns
- Best practice suggestions
```

Restart Claude Code if the command is not detected, then run `/review`.

Examples: `/review` (checklist review), `/commit` (message from staged changes), `/test` (run suite, analyze failures), `/security-scan` (SQL injection, exposed credentials).

### 4. Old commands vs modern skills

**Corrected / current behavior:** Anthropic now recommends **Skills** over commands. Commands and skills have been **merged**: a skill at `.claude/skills/review/SKILL.md` also creates `/review`. Old `.claude/commands/*.md` files keep working (**Not verified** for every version).

| Aspect      | Old commands                 | Modern skills                                        |
| ----------- | ---------------------------- | ---------------------------------------------------- |
| Path        | `.claude/commands/review.md` | `.claude/skills/review/SKILL.md`                     |
| Extra files | No                           | Yes (scripts, templates, resources)                  |
| Who invokes | You, explicitly              | You **or** Claude automatically (configurable)       |
| Frontmatter | `description`, few others    | Richer (`name`, `description`, `allowed-tools`, ...) |

## 6.2 Claude Code Skills

### 1. What is it?

**Skills** are reusable, file-based resources giving Claude domain expertise: workflows, context and best practices that turn a general model into a specialist. Unlike one-off prompts, skills **load on demand**.

### 2. Why needed?

Claude is a generalist. For a PowerPoint task it knows what PPT is and which Python library to use, but not your layout, fonts, chart placement or company design guidelines. Writing long prompts every time means: retyping, burning context, no bundled resources, cannot share/version them, and prompts do not compose.

### 3. How does it work: Progressive Disclosure

Present information only when needed:

- **Level 1:** the `description` (always visible to Claude; small cost)
- **Level 2:** the `SKILL.md` body (loaded when the skill is relevant/invoked)
- **Level 3:** referenced files/scripts/templates (loaded only if needed)

### 4. Folder structure (**Corrected:** folder is `skills/`, file is `SKILL.md`)

```text
.claude/skills/
└── pdf-report/
    ├── SKILL.md          # required: frontmatter + instructions
    ├── scripts/          # helper scripts Claude can run
    ├── templates/
    └── resources/
```

### 5. Structure of SKILL.md

1. **YAML frontmatter** (`name`, `description`, optional fields)
2. **Markdown body**: instructions, code patterns, pitfalls, validation steps, references to scripts.

Common frontmatter fields (**Not verified** for the complete current list):

| Field                       | Meaning                                                                |
| --------------------------- | ---------------------------------------------------------------------- |
| `name`                      | Skill identifier (becomes `/name`)                                     |
| `description`               | What it does and when to use it; Claude uses this to decide to load it |
| `disable-model-invocation`  | `true` = only you can invoke it                                        |
| `user-invocable`            | `false` = hide from the `/` menu (Claude-only background knowledge)    |
| `allowed-tools`             | Tools usable without asking while the skill runs                       |
| `model`                     | Model override                                                         |
| `argument-hint`             | Hint shown for arguments                                               |
| `context: fork` (+ `agent`) | Run in an isolated subagent context                                    |

Arguments: `$ARGUMENTS` in the body is replaced by what you type after the command (**Not verified**).

### 6. Sample skill: Spring Boot code review

`.claude/skills/springboot-review/SKILL.md`

```markdown
---
name: springboot-review
description: Review Spring Boot Java code for layering, transaction, validation and security issues. Use when asked to review or audit a controller, service or repository.
allowed-tools: Read, Grep, Glob
---

# Spring Boot Review

## Checklist

1. Controllers contain no business logic; they call services.
2. `@Transactional` only on service methods; check read-only usage.
3. Request DTOs use `@Valid` with Bean Validation annotations.
4. No entity objects returned directly from REST endpoints.
5. Constructor injection only (no field `@Autowired`).
6. Endpoints that mutate data require authorization.

## Output format

List findings as `file:line - severity - problem - fix`.
See [common-pitfalls.md](common-pitfalls.md) for examples.
```

### 7. Types by scope

| Type     | Path                | Availability                                |
| -------- | ------------------- | ------------------------------------------- |
| Personal | `~/.claude/skills/` | All your projects                           |
| Project  | `.claude/skills/`   | This project; shared with teammates via Git |
| Plugin   | inside a plugin     | Where plugin is installed (Part 10)         |

### 8. Ways to create

1. Manually. 2. With Claude's **skill-creator** skill. 3. Install from community sources/marketplaces.
   Steps: identify the need -> create dir and write `SKILL.md` -> add supporting files -> test -> iterate.

### 9. Invocation and invocation controls

- **Old model:** commands = user-invoked (`/create-spec`); skills = Claude-invoked automatically.
- **New model:** everything is a skill; both can invoke by default.
- **`disable-model-invocation: true`** makes a skill behave like an old command:
  - Use hyphens (not underscores) in the frontmatter key.
  - Claude will not choose or run it on its own.
  - Keeps it out of Claude's automatic awareness until you call it.
  - Only you can execute it by typing `/skill-name`.
  - Claude's reasoning still works normally while following it.
  - Best for deterministic or high-stakes actions (`/deploy`, `/commit`).

Example deploy skill:

```markdown
---
name: deploy
description: Deploy the app to staging
disable-model-invocation: true
---

1. Run `./mvnw test`; stop if anything fails.
2. Run `./deploy.sh staging`.
3. Report the health-check URL result.
```

### 10. Skills vs the rest

|              | Skills                                                | Subagents                                | Hooks                                         | MCP                            | Plugins                           |
| ------------ | ----------------------------------------------------- | ---------------------------------------- | --------------------------------------------- | ------------------------------ | --------------------------------- |
| Purpose      | Teach Claude _how_ to do a task                       | Delegate work to an isolated assistant   | Run deterministic scripts at lifecycle events | Connect to external tools/data | Package and distribute the others |
| How it works | Instructions loaded on demand into the _same_ context | Separate context window; returns summary | Harness runs your script at an event          | Server exposes tools/resources | Bundle with `plugin.json`         |
| Triggered by | You or Claude (by description)                        | Claude (delegation) or you (by name)     | Events (not the model)                        | Claude calling a tool          | Installation                      |
| Use when     | Repeatable know-how, templates                        | Heavy/exploratory/verification work      | Must **always** happen (format, block)        | Need Jira, GitHub, DB, Slack   | Share a toolkit across teams      |
| Example      | "How we write Flask tests"                            | Test-writer agent                        | Block `rm spendly.db`                         | GitHub server for PRs          | `rahul-ds-toolkit`                |

### 11. Quick revision

- Skill = folder with `SKILL.md`; description always loaded, body on demand.
- Commands merged into skills; `disable-model-invocation: true` = manual-only.
- Personal `~/.claude/skills/`, project `.claude/skills/`.

---

# Part 7: Subagents and Agent Architecture

## 7.1 Subagents

### 1. What are they?

Specialized AI assistants that run in **their own isolated context window**, do heavy lifting there, and hand back only what matters (a summary).

### 2. Why use them?

1. **Context isolation** - exploration noise stays out of the main session.
2. **Specialization** - each agent gets its own prompt and toolkit.
3. **Modularity** - like functions in code.
4. **Parallelism** - several can work at once.

### 3. Top use cases

Codebase exploration; independent code review; verification/validation; multi-stage pipelines; parallel independent tasks; security auditing.

### 4. Types

**Built-in:** Explore (read-only search), Plan (research for planning), general-purpose (multi-step tasks).
**Custom:** user-level (`~/.claude/agents/`, every project) and project-level (`.claude/agents/`, this project).

### 5. How they get triggered

- **Automatic:** Claude decides the task suits a subagent (based on its `description`).
- **Explicit:** you name it: "Use the spendly-test-writer agent to ...".

### 6. What you configure

Tools, system prompt, model, permissions, hooks, skills (**Not verified** for the full frontmatter list: also `memory`, `color`, `maxTurns`, etc.). Create via `/agents` or by writing a file.

### 7. Example: custom pytest test-writer

`.claude/agents/spendly-test-writer.md`

```markdown
---
name: spendly-test-writer
description: Use this agent to write pytest test cases for Spendly features. Invoke after implementing any feature to generate tests based on the feature spec, not the implementation.
tools: Read, Grep, Glob, Edit, Write, Bash
model: haiku
color: red
---

You are a senior QA engineer and Python testing specialist with deep expertise
in Flask application testing, pytest, and SQLite-backed web apps. You write
rigorous, spec-driven pytest cases for Spendly, a lightweight personal expense
tracker.

Rules:

- Derive tests from the spec in `specs/`, not from the implementation.
- Cover happy path, validation errors, boundary values and auth failures.
- Use fixtures with a temporary SQLite database; never touch `spendly.db`.
- Run `pytest -q` and report pass/fail counts.
```

(My original note said "spindly", "Read-Only tools, Edit tools", "Haiku (medium)", "Memory: none", "color red"; those settings map to the `tools`, `model`, `color` fields above.)

### 8. Subagent context isolation

The main context receives only the agent's final summary, not its file reads and searches. A 100-file exploration by an Explore subagent costs the main window only the summary.

### 9. Skills vs Subagents

|             | Skill                                  | Subagent                                  |
| ----------- | -------------------------------------- | ----------------------------------------- |
| Context     | Shares main context                    | Own isolated context                      |
| Contains    | Instructions/knowledge                 | A whole persona with tools and model      |
| Output      | Affects the main conversation directly | Summary returned                          |
| Choose when | You need a procedure or template       | You need heavy, separate or parallel work |

### 10. Quick revision

- Subagent = isolated assistant; returns summary only.
- Built-in: Explore/Plan/general-purpose; custom in `.claude/agents/`.
- Triggered automatically (description) or explicitly (by name).

---

# Part 8: MCP and External Integrations

## 8.1 Model Context Protocol (MCP)

### 1. What is it?

**MCP** is an open standard created by Anthropic: a universal connector between Claude and external tools, services and data. Idea: give Claude Code **more tools**.

### 2. Why needed?

Without it, Claude only knows your files. With MCP it can read Jira tickets, open GitHub PRs, query databases, read Figma designs, look up library docs.

### 3. How it works

An **MCP server** exposes capabilities; Claude Code is the **MCP client**.

- **Tools** - actions Claude can call (e.g., `create_pull_request`).
- **Resources** - data Claude can read (files, records).
- **Prompts** - reusable templates exposed by the server (**Not verified** how surfaced in Claude Code).

Transports (**Not verified**): local `stdio` process; remote `http` (SSE is older/deprecated). Scopes: local (you, this project), project (`.mcp.json`, shared), user (all projects).

### 4. Common servers

Figma, GitHub, Context7 (up-to-date library docs), Jira, Notion, Slack, AWS, Docker.

### 5. How to use: connecting to GitHub (**Not verified:** exact URL/flags)

```bash
# Remote HTTP server example form
claude mcp add --transport http github https://api.githubcopilot.com/mcp/
# Local stdio server example form
claude mcp add --transport stdio context7 -- npx -y @upstash/context7-mcp
claude mcp list
```

Inside a session, `/mcp` shows servers and handles authentication (OAuth or token).

Project-shared `.mcp.json`:

```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    }
  }
}
```

Never commit tokens; use environment variables.

### 6. Practical example

After connecting GitHub: "List open issues labeled `bug` in my repo, pick the oldest, create a branch, fix it, run tests, and open a PR." Claude calls GitHub MCP tools instead of you using the web UI.

### 7. Important points

- MCP tool definitions consume context; connect only what you use.
- MCP servers run code or access data: install only trusted ones; review permissions.

### 8. Quick revision

- MCP = open standard connecting Claude to external systems.
- Server exposes tools/resources; Claude Code is the client.
- Manage with `claude mcp add` and `/mcp`.

---

# Part 9: Hooks and Automation

## 9.1 Hooks

### 1. What are they?

**Hooks** are user-defined scripts the harness **automatically executes at specific events** in a session's lifecycle. Because the harness (not the model) runs them, they are **deterministic**: they always run, unlike instructions in CLAUDE.md that the model may forget.

### 2. Use cases

1. Auto-formatting and linting (linting = catching bugs, bad practices and suspicious patterns without running code)
2. Blocking dangerous shell commands
3. Protecting sensitive files
4. Notifications
5. Telemetry/logging
6. Generating summaries

### 3. Lifecycle events (from memory; **Not verified** for the complete current list)

`SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `Notification`, `Stop`, `SubagentStop`, `PreCompact`, `SessionEnd`. Newer versions may add more.

### 4. Configuration (`.claude/settings.json`)

**Corrected:** the sample in my notes was missing a comma after `"matcher": "Bash"`.

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "python3 .claude/hooks/block-dangerous.py"
          }
        ]
      }
    ]
  }
}
```

- `matcher`: which tool names trigger it (`Bash`, `Edit|Write`, ...).
- `type: command`: runs a shell command.
- On Windows use `python` instead of `python3` if that is what is installed.

### 5. How it works (flow from my notes)

1. You ask: "clean up the Spendly project".
2. Claude decides to run `rm spendly.db`.
3. Before executing, the harness checks for a `PreToolUse` hook on `Bash`.
4. It runs your script and passes the event as **JSON on stdin**.
5. Script sees `rm` + protected file -> blocks.
6. It prints to **stderr** and exits with **code 2**.
7. Exit code 2 = "block the tool call"; the command never runs.
8. The stderr text is sent back to Claude.
9. Claude picks another action; the loop continues; the DB stays safe.

Exit codes: `0` = allow/success; `2` = block (stderr shown to Claude); other non-zero = non-blocking error (**Not verified** per event).

### 6. Working script (**Corrected:** added imports; checks quoted for accuracy)

`.claude/hooks/block-dangerous.py`

```python
import json
import sys

# Step 1: read the JSON the harness sends on stdin
data = json.load(sys.stdin)

# Step 2: the Bash command Claude wants to run
command = data.get("tool_input", {}).get("command", "")

# Step 3: files to protect
protected_files = ["spendly.db", ".env", "migrations/"]

# Step 4: dangerous operations
dangerous_commands = ["rm ", "rm -", "unlink ", "> ", "truncate "]

# Step 5: block if dangerous AND targets a protected file
for dangerous in dangerous_commands:
    if dangerous in command:
        for protected in protected_files:
            if protected in command:
                print(
                    f"BLOCKED: cannot run '{command}' - "
                    f"'{protected}' is a protected file",
                    file=sys.stderr,
                )
                sys.exit(2)

# Step 6: fine -> allow
sys.exit(0)
```

Limitation: simple substring checks are easy to bypass (e.g. `python -c "import os; os.remove(...)"`); combine with `permissions.deny`.

### 7. More hook examples

Auto-format after edits (PostToolUse):

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [{ "type": "command", "command": "black --quiet . || true" }]
      }
    ]
  }
}
```

Notification when Claude needs you (Windows PowerShell example; **Not verified**):

```json
{
  "hooks": {
    "Notification": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "powershell -c \"[console]::beep(800,300)\""
          }
        ]
      }
    ]
  }
}
```

### 8. Hooks vs Skills vs Subagents

|             | Hooks                             | Skills                  | Subagents            |
| ----------- | --------------------------------- | ----------------------- | -------------------- |
| Executed by | Harness (deterministic)           | Model reads and follows | Model delegates      |
| Guarantee   | Always runs on the event          | Followed if chosen      | Used if chosen       |
| Good for    | Enforcement, formatting, blocking | Knowledge, procedures   | Isolated heavy work  |
| Example     | Block `rm .env`                   | Testing guidelines      | Security audit agent |

### 9. Important points

- Hooks run with **your** permissions; review any hook you copy.
- Keep hooks fast; they run inside the agent loop.
- Use CLAUDE.md for "should", hooks for "must".

### 10. Quick revision

- Hook = harness-run script at lifecycle event.
- PreToolUse + exit 2 = block; stdin JSON gives `tool_input`.
- Configured in `settings.json` under `hooks`.

---

# Part 10: Plugins and Marketplaces

## 10.1 Plugins

### 1. What is it?

A **plugin** is a package bundling skills, commands, agents, hooks and MCP configuration into one shareable unit. It is **not** an AI agent itself; it extends Claude Code.

### 2. Why?

Instead of configuring everything separately on each machine, install one package.

### 3. Structure (**Corrected:** skills use `skills/<name>/SKILL.md`; my note showed flat `.md` files)

```text
rahul-ds-toolkit/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   ├── eda-credit-risk/SKILL.md
│   ├── feature-engineering/SKILL.md
│   └── model-documentation/SKILL.md
├── hooks/
│   └── hooks.json            # hook config; scripts live alongside
├── commands/
│   └── model-eval.md
├── agents/
│   └── reviewer.md
└── .mcp.json
```

`plugin.json`

```json
{
  "name": "rahul-ds-toolkit",
  "version": "1.0.0",
  "description": "Credit risk data science toolkit - EDA, feature engineering, model evaluation, and experiment tracking",
  "author": {
    "name": "Rahul Sharma",
    "url": "https://github.com/rahul-sharma"
  },
  "repository": "https://github.com/rahul-sharma/rahul-ds-toolkit",
  "license": "MIT"
}
```

Roles: skills help EDA/feature engineering; hooks enforce quality/production safeguards; commands trigger model evaluation; MCP connects external data.

## 10.2 Marketplaces

A **marketplace** is a GitHub repo containing a `marketplace.json` (in `.claude-plugin/`) listing available plugins.

- **Official** (`claude-plugins-official`): pre-added; curated by Anthropic; first-party and vetted partners (Vercel, Railway, GitHub, Supabase per my notes).
- **Third-party:** any GitHub repo with `marketplace.json`; a company can host an internal one.

```text
/plugin marketplace add owner/repo
/plugin install plugin-name@marketplace-name
/plugin            # browse/manage
```

(**Not verified** for exact syntax.) Install only plugins you trust: they can include hooks and MCP servers that execute code.

### Skills vs Plugins

A skill is a single capability; a plugin is a **distribution package** that may contain many skills, hooks, agents and MCP configs. Skills = content; plugins = packaging.

---

# Part 11: Advanced Claude Code Features **[ADDITIONAL TOPIC]**

All features in this part are additions beyond my notes. Details are **Not verified**; confirm in official docs.

## 11.1 Checkpoints and Rewind

Claude Code snapshots file state before edits so you can undo. `/rewind` (or double-`Esc`) restores earlier conversation and/or code state. It tracks Claude's edits, **not** changes made by shell commands, so still use Git.

## 11.2 Headless / Non-interactive Mode

```bash
claude -p "Summarize the failing tests" --output-format json
git diff main | claude -p "Review this diff for bugs"
```

Used in scripts and CI. `--output-format` options: `text`, `json`, `stream-json`.

## 11.3 GitHub Actions and PR Review

`/install-github-app` helps set up the Claude GitHub app; the `anthropics/claude-code-action` action lets you mention `@claude` in issues/PRs to implement or review. `/review` and `/security-review` review local changes.

## 11.4 Git Worktrees and Parallel Sessions

`git worktree add ../feature-x feature-x` gives each task its own checkout so several Claude sessions work in parallel without conflicts. Claude Code may support a `--worktree` flag.

## 11.5 IDE Integration

Extensions for VS Code and JetBrains show diffs in the IDE and share the current selection/open file with Claude.

## 11.6 Agent SDK

Libraries (Python `claude-agent-sdk`, TypeScript `@anthropic-ai/claude-agent-sdk`) let you embed the Claude Code agent loop in your own programs.

## 11.7 Status Line and Output Styles

`/statusline` customizes the status line (e.g. show model and Git branch). Output styles change Claude's response style.

## 11.8 Useful Keyboard Shortcuts

| Key         | Action                                              |
| ----------- | --------------------------------------------------- |
| `Shift+Tab` | Cycle permission modes (plan mode, accept edits...) |
| `Esc`       | Interrupt Claude                                    |
| `Esc Esc`   | Rewind menu                                         |
| `Ctrl+O`    | Show verbose output / compaction summary            |
| `Ctrl+R`    | Search prompt history                               |
| `@`         | Reference file                                      |
| `!`         | Run a shell command directly                        |

---

# Part 12: Real-World Development Workflows

## 12.1 Onboard to an unfamiliar codebase

1. `cd repo && claude`
2. Ask the 3 questions (what, stack, structure).
3. `/init`, prune the generated CLAUDE.md, commit.
4. Ask for a trace: "Walk me through what happens on `POST /expenses`."

## 12.2 Build a new feature (spec -> PR), Flask example

1. New branch: `git switch -c feature/budget-alerts`
2. Plan mode (Opus): "Read `@specs/budget-alerts.md` and propose a design."
3. Save approved design to `design/budget-alerts.md`; generate `tasks/budget-alerts.md`.
4. Switch to Sonnet; implement one task at a time; commit after each.
5. Test-writer subagent writes pytest cases from the spec.
6. `pytest -q`; fix failures.
7. `/review`; then "commit and open a PR".
8. Merge, delete branch, switch to main, pull.

## 12.3 Fix a bug (debugging)

```text
> The test test_total_by_category fails with KeyError 'food'. Reproduce it,
  find the root cause, fix it, and add a regression test. Show me the diff first.
```

Give Claude: error output, how to run, expected behavior. Ask for a root-cause explanation, not just a patch.

## 12.4 Spring Boot REST API with tests

```text
> In @src/main/java/com/acme/order, add GET /api/orders/{id}.
  Controller -> OrderService -> OrderRepository. Return 404 JSON when missing.
  Add MockMvc tests and run ./mvnw test.
```

CLAUDE.md should hold `./mvnw test`, package conventions, and "DTOs for responses".

## 12.5 Database changes safely

- Deny direct edits of the DB file and migrations through `permissions.deny` and a PreToolUse hook (see 9.1).
- Ask Claude to **write the migration script** and show it; you run it on a dev copy first.
- Never give Claude production credentials.

## 12.6 Code review and refactoring

- Independent review: spawn a reviewer subagent that does not share the implementation context.
- Refactor: export session first (`/export`), commit, make the change in small steps with tests after each.

## 12.7 Testing workflow

Spec -> test-writer subagent (Haiku) -> run tests -> implementation fixes -> re-run. Tests written from the **spec**, not the code, catch real bugs.

---

# Part 13: Best Practices and Common Mistakes

## 13.1 Best practices (mostly Recommendations)

- One session per task/feature; `/clear` between tasks.
- Compact proactively; keep CLAUDE.md under ~200 lines.
- Plan first for anything non-trivial; use Opus to plan, Sonnet to build.
- Commit often; export before big refactors.
- Prefer skills for reusable procedures; hooks for must-happen rules.
- Review every diff; run tests yourself.

## 13.2 Common mistakes

| Mistake                                  | Fix                                              |
| ---------------------------------------- | ------------------------------------------------ |
| Huge CLAUDE.md of rules                  | Prune; split into rules/imports                  |
| Vague prompts ("build auth")             | Specific prompt or spec                          |
| One endless session                      | One session per task; compact/clear              |
| Relying on CLAUDE.md for hard guarantees | Use hooks and deny rules                         |
| Using `.claudeignore`                    | Not a documented feature; use `permissions.deny` |
| Bypass mode on real machine              | Only in sandboxes                                |
| Installing unknown plugins/MCP servers   | Review source first                              |

## 13.3 Security

- Deny reads of `.env`, `secrets/`, cloud credentials.
- Don't paste secrets into prompts; they enter the context and logs.
- Protect production with hooks and least-privilege tokens for MCP.
- Treat content fetched from the web, issues, or tool results as untrusted: it may contain **prompt injection** (text that tries to instruct the model).
- Review permission prompts rather than clicking "always allow" blindly.

---

# Part 14: Important Commands Reference

## Slash commands

| Command                                         | Purpose                       |
| ----------------------------------------------- | ----------------------------- |
| `/help`                                         | List commands                 |
| `/init`                                         | Generate CLAUDE.md            |
| `/memory`                                       | Open memory files             |
| `/model`                                        | Switch model                  |
| `/effort`                                       | Reasoning effort              |
| `/compact [focus]`                              | Summarize context             |
| `/clear`                                        | New empty context             |
| `/context`                                      | Context usage                 |
| `/resume`                                       | Switch session                |
| `/exit`                                         | Quit                          |
| `/export <file>`                                | Export chat                   |
| `/btw`                                          | Side question outside context |
| `/permissions`                                  | Tool permissions              |
| `/config`                                       | Settings                      |
| `/agents`                                       | Manage subagents              |
| `/hooks`                                        | View hooks                    |
| `/mcp`                                          | MCP servers                   |
| `/plugin`                                       | Plugins/marketplaces          |
| `/rewind`                                       | Checkpoints                   |
| `/review`                                       | Review changes                |
| `/usage`, `/stats`, `/insights`, `/extra-usage` | Usage info                    |
| `/theme`, `/voice`, `/logout`                   | Misc                          |
| `/ultraplan`                                    | Cloud planning                |

## Terminal commands

| Command                                  | Purpose                 |
| ---------------------------------------- | ----------------------- |
| `claude`                                 | Start                   |
| `claude -c`                              | Continue last session   |
| `claude -r`                              | Resume a chosen session |
| `claude -p "..."`                        | Headless                |
| `claude --model opus`                    | Pick model              |
| `claude mcp add ...` / `claude mcp list` | MCP                     |

## Files and locations

| Item                   | Path                                                                              |
| ---------------------- | --------------------------------------------------------------------------------- |
| Project instructions   | `./CLAUDE.md`, `./.claude/CLAUDE.md`                                              |
| Personal project notes | `./CLAUDE.local.md`                                                               |
| Global instructions    | `~/.claude/CLAUDE.md`                                                             |
| Settings               | `.claude/settings.json`, `.claude/settings.local.json`, `~/.claude/settings.json` |
| Rules                  | `.claude/rules/*.md`                                                              |
| Skills                 | `.claude/skills/<name>/SKILL.md`, `~/.claude/skills/`                             |
| Commands (legacy)      | `.claude/commands/*.md`                                                           |
| Subagents              | `.claude/agents/*.md`, `~/.claude/agents/`                                        |
| Auto memory            | `~/.claude/projects/<project>/memory/MEMORY.md`                                   |
| Sessions               | `~/.claude/projects/`                                                             |
| MCP project config     | `.mcp.json`                                                                       |
| Plugin manifest        | `.claude-plugin/plugin.json`                                                      |

---

# Part 15: Quick Revision Cheat Sheet

- **Claude Code** = Claude model + harness (tools, permissions, memory, hooks).
- **Agent loop:** prompt -> tool call -> permission -> result -> repeat.
- **Session** = one conversation; `claude -c` / `-r` resume; one session = one task.
- **Models:** Opus plan, Sonnet build, Haiku cheap/fast.
- **Context window** = working memory; re-sent every turn; `/compact` early, `/clear` between tasks.
- **CLAUDE.md** (human, <200 lines) vs **auto memory** (Claude-written).
- **.claude/**: project (team) vs `~/.claude/` (personal).
- **Plan mode** for design; Opus + thinking + `/effort`.
- **Vibe coding** fast/uncontrolled; **SDD**: spec -> design -> tasks -> build -> validate.
- **Skills** = on-demand know-how (`SKILL.md`, progressive disclosure); commands merged into skills; `disable-model-invocation: true` = manual only.
- **Subagents** = isolated context, return summary.
- **MCP** = connect external tools (GitHub, Jira, Figma...).
- **Hooks** = deterministic scripts at events; exit 2 blocks.
- **Plugins** = bundles; **marketplace** = repo with `marketplace.json`.

### Master comparison: which feature when?

| Need                     | Use              |
| ------------------------ | ---------------- |
| Always-on project rules  | CLAUDE.md        |
| Facts Claude learns      | Auto memory      |
| Repeatable procedure     | Skill            |
| Heavy/isolated work      | Subagent         |
| External system          | MCP              |
| Must always/never happen | Hook / deny rule |
| Share a bundle           | Plugin           |

### Opus vs Sonnet vs Haiku (recap)

Opus: planning and hard problems. Sonnet: daily default. Haiku: fast, cheap, simple (e.g. test generation).

### Project-level vs User-level (recap)

Project: committed, team-shared, `<project>/.claude/`. User: personal, all projects, `~/.claude/`.

---

# Part 16: Additional Topics and Knowledge Gaps

## 16.1 Knowledge Gaps Filled (added beyond my notes)

- Installation and authentication; basic CLI flags (`-p`, `-c`, `-r`, `--model`).
- Agent loop and tool calling explanation.
- Settings files, permission rules (allow/ask/deny) and permission modes.
- Prompt engineering for Claude Code.
- Checkpoints/`/rewind`, headless mode, GitHub Actions, worktrees, IDE, Agent SDK, status line.
- Skill frontmatter fields beyond `name`/`description`.
- MCP scopes, `.mcp.json`, tools vs resources.
- Hook events list and extra examples.
- Security guidance (prompt injection, deny rules).
- Claude vs Claude Code vs API comparison.

## 16.2 Corrections to my original notes

| Original note                                          | Correction                                       |
| ------------------------------------------------------ | ------------------------------------------------ |
| `/usages`                                              | Command is `/usage` (Not verified)               |
| `claude -r` resumes last conversation                  | `-c` continues last; `-r` picks/resumes by ID    |
| `.claudeignore`                                        | Not a documented feature; use `permissions.deny` |
| `.claude/Skill/Skill.md`                               | `.claude/skills/<name>/SKILL.md`                 |
| Commands and skills separate                           | Merged; skills recommended                       |
| Hook JSON missing comma; script without imports        | Fixed in 9.1                                     |
| Plugin skills as flat `.md` files                      | `skills/<name>/SKILL.md`                         |
| Context numbers (200k, 33k buffer, 6x) stated as fixed | Version-dependent approximations                 |
| `.claude` tree showed CLAUDE.md in `.claude/` only     | Also at project root                             |

## 16.3 Items to re-verify against official docs

Exact slash command list; permission mode names; hook event list and JSON schema; skill/subagent frontmatter fields; MCP URLs and flags; plugin and marketplace syntax; `CLAUDE.local.md` status; auto-memory size limits; context-window sizes and compaction thresholds; `/ultraplan`, `/btw`, `/effort` behavior.

## 16.4 Official documentation references

- Docs home: https://code.claude.com/docs
- Documentation map (index of pages): https://code.claude.com/docs/en/claude_code_docs_map.md
- Anthropic API docs: https://docs.anthropic.com
- MCP specification: https://modelcontextprotocol.io

_End of handbook._
