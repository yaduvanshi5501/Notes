# DEVIN COMPLETE REVISION NOTES

> Personal knowledge base for **Devin** (Cognition's autonomous AI software engineer) and agentic software engineering.
> Built from: your 4 personal note files, the 281-slide *DevinCoE Devin Training (Nov 2026, V102)* deck, and the *Devin Desktop (ex-Windsurf)* course notes.
> Compiled: 24 Dec 2026.

---

## 0. HOW TO USE THIS HANDBOOK

**Source tags** used throughout, so you can always trace a claim:

| Tag | Source |
|---|---|
| `[PPT D6 s130]` | Training deck (`DevinCoE … V102.pptx`): `D` = training Day, `s` = slide number. Here = Day 6, slide 130 |
| `[Notes-F]` | `Devin_foundation.txt` (your Foundations certification notes) |
| `[Notes-101]` | `Devin101.txt` (Cloud 101: DeepWiki, Ask, Sessions, Review, Devin Loop) |
| `[Notes-102]` | `Devin102.txt` (Cloud 102: Rules, Skills, Playbooks, Plugins, Prompting) |
| `[Notes-103]` | `Devin103.txt` (Cloud 103: ACU, sessions size, Insights, modes) |
| `[HTML]` | `devin-desktop-course-notes-v2026-10.html` (third-party course on Devin Desktop, formerly Windsurf) |
| `[Mine]` | **My own illustrative example or explanation, not from your sources.** Verify before using in production. |
| `⚠ UNVERIFIED` | Could not be confirmed against official docs in this build (see §3). |
| `🕰 LEGACY` | Old name/behaviour with a modern replacement. |

**Reading order for revision:** §4 (Cheat sheet) → Parts 1–13 → §Appendix (glossary, Q&A, comparisons).

---

## 1. SOURCE INVENTORY (Step 3)

| # | File | Format | Priority | Read how | Main topics |
|---|---|---|---|---|---|
| 1 | `Devin_foundation.txt` | text | P1 (personal notes) | Fully | What is Devin, autonomy spectrum, Plan→Act→Verify, driving vs delegating, local vs cloud agent, good/bad tasks, 3 tiers of work, agent org patterns, exam takeaways |
| 2 | `Devin101.txt` | text | P1 | Fully | Session, Plan/Act/Verify, Wiki vs DeepWiki, Ask vs Session, 4-part prompt, model choice (SWE/Ultra), Devin Review, "Devin Loop" |
| 3 | `Devin102.txt` | text | P1 | Fully | Context management, Rules, AGENTS.md (16 KiB), Skills (SKILL.md), Playbooks→Skills migration, Plugins, Customize page, levels, prompt formula |
| 4 | `Devin103.txt` | text | P1 | Fully | ACU drivers, one-task-one-session, T-shirt sizes, My Analytics, modes (Lite/Fast/Default/Ultra/Fusion), Session Insights |
| 5 | `DevinCoE-Devin_Training-Nov_2026-V102 (1) 1.pptx` | PowerPoint, 281 slides, 130 embedded images | P2 (official/COE training) | **Every slide text + all speaker notes** extracted; image-only slides inspected (s5, s15, s16, s21, s73, s175, s176); slides 71, 73–77 are certification/Fieldkit screenshots only | 10-day curriculum: fundamentals → modernization, security, Outposts, what's new |
| 6 | `devin-desktop-course-notes-v2026-10.html` | HTML, 6 sections | P3/P4 (third-party course, partly outdated) | Fully (text) | Windsurf/Cascade era: PRD→TODO workflow, rules, MCP store, teams features |
| 7 | `PPT.txt` | text | — | **0 bytes (empty)** | *Nothing to extract* |

### Limitations (not silently skipped)
- `PPT.txt` is **empty** — no content.
- Slides **15, 16, 21, 22, 71, 73–77** are mostly diagrams/screenshots. I read the ones that carried text (s16 efficiency chart; s21 "Devin Sessions" bullets; s175–176 pytest/UI screenshot) and summarised them. Slides 73–77 are Learn-Devin/Fieldkit screenshots (no technical content).
- Slide 5 (image) = "Agentic SDLC" infographic: *AI Create ⇄ Human Validate*, with principles: context as first-order artifact, agent-native artifacts, end-to-end SDLC agents, embedded governance, human+agent pods, fractal flow, micro-iterations, full traceability, agentic FinOps, platform & agent agnostic.
- The deck has some **unfinished/placeholder text** (e.g. "Prashant to update", "Shalini to add more repos", "Under Review – Prashant") — not content to learn.
- No handwritten-note images or PDFs exist in the folder.

### Overlap and unique topics
- **Overlaps** (compared + merged): DeepWiki/Ask Devin (101 ⇄ PPT D1), Skills/Rules/Plugins/Playbooks (102 ⇄ PPT D6), ACU/modes/Insights (103 ⇄ PPT D7), Plan→Act→Verify (Foundation ⇄ 101), prompting (101 ⇄ 102 ⇄ PPT D1/D7).
- **Unique to the PPT:** Blueprints & snapshots, Local Hands, `/handoff`, CLI, Hooks, Memory & Dreaming, plugin governance, Managed Devins, Dynamic Workflows, Oncall, DANA, Stacked PRs, Code scans, Security profiles, Guardrails, Outposts, deployment models, modernization journey, what's new.
- **Unique to personal notes:** Autonomy spectrum, driving→delegating, agent vs script, T-shirt session sizes, Wiki vs DeepWiki vs CLAUDE.md, steer vs kill-and-relaunch, "frontload don't drip-feed".
- **Unique to HTML:** Windsurf/Cascade workflow (PRD, TODO.md, Git as restore point), rebrand to Devin Desktop (2 Jun 2026), Windsurf Reviews/Knowledge Base/Deploys.
- **Gap in notes:** Cloud 102 has *no Lesson 7* (numbering jumps 6→8) — probably about something you didn't note down (candidate: knowledge/wiki). Revisit on learn.devin.ai.

---

## 2. LEGACY → MODERN MAP (very important)

Devin changes fast. Your sources mix old and new vocabulary. Use this table whenever two notes disagree.

| Old / legacy | Modern | Evidence | Notes |
|---|---|---|---|
| **Playbooks** (`!macro`, `@Playbooks`) | **Skills** (`SKILL.md`) | [Notes-102 L4], [PPT D6 s127], [PPT D10 s265] | Cutover **24 Oct 2026**: new accounts get Skills only; existing accounts migrate one at a time. Each playbook → a skill, same scope. `!dep-bump` still works ⇄ `@skills:dep-bump`. Original playbooks stay read-only. Find migrated ones at *Customize → Skills → Playbooks plugin*. |
| **Knowledge** notes | **Skills** (in a *knowledge plugin* per scope) | [PPT D10 s265] (18 Sep 2026) | "Knowledge is being retired in favour of skills." Your 102/103 notes still say "Knowledge" — read it as "Skills/Rules/Wiki". |
| **Windsurf** IDE / **Cascade** | **Devin Desktop** (Devin Local agent) | [HTML], [PPT D1 s33] | Renamed 2 Jun 2026 after Cognition acquired Windsurf (Jul 2025). OTA update, same account. |
| `.windsurf/rules`, `.windsurfrules` | `.devin/rules/*.md` | [HTML], [PPT D6 s143] | `.devin/` **wins over** legacy `.windsurf/`. `.windsurfrules` is read by Devin Review as a convention file. |
| Windsurf *Memories* (per workspace) | **Memory + Dreaming** (personal, per org) | [HTML], [PPT D6 s132] | Memory launched Oct 2026. |
| **Scheduled Sessions** | **Automations** (schedule trigger) | [PPT D6 s155] | "Now legacy: create schedules as automations." |
| **Auto-triage** (Slack watcher) | **Devin Oncall** (GA 19 Oct 2026) | [PPT D6 s162] | Existing tenants still run it; build nothing new on it. |
| *Tasks* tab | **Progress** tab | [PPT D10 s268] | 28 Oct 2026. |
| Windsurf Reviews (GitHub only) | **Devin Review** (GitHub, GitLab, Azure DevOps, Bitbucket) | [HTML] vs [PPT D1 s33] | |
| Windsurf Knowledge Base (Google Drive) | Skills / Rules / DeepWiki / MCP | [HTML] | Treat as legacy. |
| Windsurf pricing "credits" (Apr 2025) | ACU-based (Enterprise) / usage-based (self-serve) | [HTML] vs [PPT D1 s29] | Don't quote old numbers. |
| API `/v1/sessions` | Check API docs for **v1, v2, v3**; deck says "REST API v3: sessions, reviews, schedules" | [PPT D6 s154], [PPT D1 s33] | ⚠ UNVERIFIED which version is current for your tenant. |

**Naming conflicts between your own notes**

| Topic | Note A | Note B | Resolution |
|---|---|---|---|
| Ask modes | 101: *Q&A / Plan / Auto* | PPT D1: *Ask vs Agent*; Ask has *Auto, Q&A, Plan* | Same thing. Ask Devin (web) has modes **Auto, Q&A, Plan**; **Agent** is the execution mode. |
| Local modes | PPT D2 s66: CLI agent modes *Normal / Plan / Ask* + permission modes *Normal / Accept Edits / Bypass / Autonomous* | PPT D5 s115: *Code / Smart / Ask / Plan / Bypass* (slash-switch) | Two views of one harness: **agent modes** (what it does) vs **permission modes** (what it may do unprompted). Slide 115 is the more recent Day-5 list; confirm in `/help`. ⚠ UNVERIFIED exact set. |
| Model tiers | 101: *SWE vs Ultra* | 103: *Lite / Fast / Default / Ultra / Fusion*; PPT D7: *Lite / Normal / Fast / Ultra / Fusion* | "Default" (103) = "Normal" (PPT). SWE models = the SWE-1.x/SWE-2 line ("SWE-2 research preview" 21 Sep 2026). Mode names change often — check the agent picker. |
| Skill arguments | 102: `$1` or `$ARGUMENTS` | PPT D6 s124: `$ARGUMENTS` / `$0` | Use `$ARGUMENTS`; positional placeholders are 0-based in the deck, 1-based in your note. ⚠ UNVERIFIED — test it. |
| Skill location | 102: `.agents/skills/<name>/SKILL.md` | PPT: 8 recognised paths | `.agents/skills` is **recommended**; also `.devin`, `.github`, `.claude`, `.cursor`, `.codex`, `.cognition`, `.windsurf` (all under `/skills/<name>/SKILL.md`). |
| PR acceptance | 102: "~70% PR acceptance, 80–90% with context" | PPT D1: "67% merged vs 34% a year earlier (Cognition Nov 2025)" | Both **vendor-reported**. Measure your own (golden tasks, §Part 9). |
| `CLAUDE.md` | 101 compares Wiki vs CLAUDE.md | PPT: Devin reads `AGENTS.md`; Devin **Review** also reads `CLAUDE.md` | For Devin use **AGENTS.md**. |

---

## 3. VERIFICATION STATUS (Step 4)

I tried to confirm features against the official docs (docs.devin.ai) but **the environment denied outbound web access**, and I did not work around it. Therefore:

- Everything below is verified **only against your training materials** (dated Nov 2026, deck says release notes were checked 29 Oct / 2 Nov 2026).
- Items I could not cross-check (config field names, API versions, pricing, exact limits) are marked `⚠ UNVERIFIED`.
- **No pricing or ACU rates are given**, deliberately (your own Cloud 103 notes say these change; docs are the source of truth).
- **Action for you:** before quoting a feature/number, check *docs.devin.ai → Release Notes*, *Desktop changelog*, *API release notes* [PPT D10 s269]. Re-run monthly.

---

## 4. ONE-PAGE CHEAT SHEET

```
LOOP        Scope → Configure → Delegate → Verify → Compound      (FDE Operating Loop)
WORKFLOW    DeepWiki → Ask → Plan → Session(Agent) → Review → Merge   (Devin Loop)
CORE LOOP   Plan → Act → Verify
SURFACES    Cloud (VM, async, parallel) | Desktop (IDE) | CLI (terminal)   --/handoff-->  Cloud
CONTEXT     Rules/AGENTS.md = always | Skills = on demand | Hooks = enforce | Memory = personal | Plugins = distribute | MCP = tools
ENV         Blueprint (YAML) --build--> Snapshot (image).  initialize | maintenance | knowledge | clone
COST        ACU = work, not time.  Scope + specific prompt + stop condition + fewer corrections
SIZE        XS S M healthy | L XL = smell      Steer small errors, kill-and-relaunch big ones
REVIEW      Devin Review = first pass.  Humans own design, business logic, merge.
SECURITY    OF Devin (trust platform) vs BY Devin (Devin does security work)
DEPLOY      Brain always in Cognition cloud. Devbox: Enterprise Cloud | Dedicated | Assured | Outposts
RULE        If success is clearly specified AND objectively verifiable → delegate to Devin.
RULE        Devin fails the same way twice → fix the harness, not the prompt.
```

---

# PART 1 — DEVIN FUNDAMENTALS

## 1.1 What is Devin? What is Cognition?

**1. What is it?**
Devin is **Cognition's autonomous AI software engineer**. It works in its own **sandboxed cloud virtual machine** with a terminal, code editor, browser (and even a full desktop). You give it a task; it plans, writes code, runs tests, debugs its own failures, and returns a **Pull Request** for human review. [Notes-F L1], [PPT D1 s14]

*Analogy used in training:* a capable, tireless **junior engineer with their own private laptop**. [PPT D1 s14]
*Mental model from your notes:* **do not think of Devin as a tool — think of another engineer on your team.** Like a human hire it needs requirements, context, access, documentation, and review. [Notes-F]

**Cognition** is the company that makes Devin (launched **March 2024**, "the first autonomous software engineer") and **acquired Windsurf in July 2025**, so it now ships both modes: *autonomous* (Devin Cloud) and *human-in-the-loop* (Devin Desktop/CLI). [PPT D1 s13]

**2. Why do we need it?**
- The bottleneck in big codebases is **human throughput, not typing**. A Microsoft Research survey (484 devs) found coding ≈ **11%** of the work-week (meetings ≈ 12%, debugging ≈ 9%) — self-reported. Perfect autocomplete speeds only a small slice. [PPT D1 s28]
- Most backlog work is **high volume, low novelty** (API bumps, dependency upgrades, config migrations across many repos).
- Different tools remove different layers of effort: *autocomplete = type less; AI editors = change many files; autonomous agents = hand over the whole ticket.* [PPT D1 s28]
- Efficiency picture from the deck: *Human + agentic IDE ≈ ~20%* single-dev gain vs *Human + Windsurf + Devin ≈ 6–12x* (vendor claim). [PPT D1 s16 image]

**3. How does it work? — the four pillars**
| Pillar | Meaning |
|---|---|
| Autonomous execution | Works independently for hours in its own environment |
| Teammate model | Collaborates in Slack, Teams, Linear, Jira, GitHub like a team member |
| Organizational scaling | Skills and memory **compound** across the team |
| Verifiable work | Self-tests; produces **evidence** (tests, recordings, PR) |

Devin excels at *long-horizon planning, dynamic replanning, self-verification* and deep workflow integration. [PPT D1 s14]

**4. When to use / not use** → see 1.7 and 1.8.

**8. Quick revision**
- Autonomous AI engineer in its own VM; output = reviewed PR.
- Treat it as a teammate: requirements, context, access, review.
- Four pillars: autonomous, teammate, organizational scaling, verifiable.
- Made by Cognition; Windsurf is now **Devin Desktop**.

---

## 1.2 AI Coding Assistant vs AI Coding Agent — the Autonomy Spectrum

**What:** Your Foundation notes split tools into three categories along autonomy [Notes-F]; the deck calls them three *waves* [PPT D1 s13].

| Level | Wave | Examples | Where it runs | Human role | Relationship |
|---|---|---|---|---|---|
| 1. Autocomplete | Wave 1 (tab completion) | Copilot suggestions | Your IDE | Writes the code, fully responsible | Driver + assistant |
| 2. Local agents | Wave 2 (agentic IDEs) | Claude Code, Devin CLI/Desktop, Cursor | Your machine | Actively supervises, approves | Driver + co-pilot |
| 3. Cloud agents | Wave 3 (AI software engineers) | **Devin Cloud** | Remote VM | Defines work, reviews result | **Manager + engineer** |

**Why it matters — "Scripts follow instructions; agents make decisions."** [Notes-F L7]
An **agent** adds an *intelligence layer* over a script:
1. **Context retrieval** — codebase, DeepWiki, Jira, Confluence, Datadog
2. **Decision making** — which files, approach, tests
3. **Verification** — build/test/deploy readiness
4. **Communication** — PR summaries, status reports, review replies

**Single-threaded → multi-threaded development.** Without agents you finish A then B then C. With agents you supervise Agent1→A, Agent2→B, Agent3→C simultaneously. Old mindset *"I write the code"* → new mindset *"I define the work."* [Notes-F]

**Quick revision:** assistant = suggests; local agent = acts while you watch; cloud agent = acts while you're away. Agents differ from scripts by retrieving context, deciding, verifying, communicating.

---

## 1.3 Driving vs Delegating, and building trust

| | Driving (local agent) | Delegating (cloud agent) |
|---|---|---|
| You | Watch every step, approve every action | Define the objective, review later |
| Mindset | "I am still coding" | "I am assigning work" |
| Feedback | Fast, interactive | Asynchronous |
| Best for | Rapid iteration, exploration, brainstorming, single-file edits | Multi-file changes, refactors, test campaigns, migrations, maintenance |

**Trust-building:** start small — docs, small bug fixes, test additions, dependency upgrades — then grow. [Notes-F]
**Why delegation is safe:** (1) **Pull Request** gate — nothing ships without human approval; (2) **Session timeline** — every command, file change, decision and test result is inspectable. [Notes-F]

**Three tiers of work** [Notes-F L6]
- **Tier 1 humans:** product decisions, architecture, prioritisation, judgment, final approval.
- **Tier 2 cloud agents:** execution, testing, refactoring, investigation, maintenance.
- **Tier 3 local assistants:** suggestions, pair-programming, small edits, explanations.

---

## 1.4 Devin architecture and the Agent Loop

**Platform view** [PPT D1 s19] — five layers:
1. **Surfaces:** Devin Cloud (web), Slack/Teams, Linear/Jira, Devin Desktop, Devin CLI, API & MCP.
2. **Workspace:** an **isolated VM per session** — shell, browser, IDE, computer use, side chat, recordings. Ubuntu, Windows and macOS VMs, Android emulator, Outposts (your infra).
3. **Capabilities:** Ask Devin, DeepWiki, Agent sessions, Devin Review, Security 2.0, Dynamic Workflows, Session Insights, Managed Devins.
4. **Customization:** Skills, Hooks, Memory & Dreaming, AGENTS.md, Blueprints, Automations, Plugins & MCP, Secrets & Profiles.
5. **Integrations:** GitHub/GitLab/Bitbucket/Azure DevOps; Artifactory/CodeArtifact/Azure Artifacts; PagerDuty, Pylon, Databricks, MongoDB; OIDC keyless cloud auth (AWS, GCP, Vault).
6. **Engines:** *Adaptive* (best model per task), *Fusion* (lead model + sidekick), repo indexing (feeds DeepWiki/Ask), *Fast Context* (SWE-grep code retrieval).
7. **Governance:** SSO (Okta, Entra, SAML, OIDC), SCIM, RBAC + custom roles, IP access lists, customer-managed keys, ACU limits, AI guardrails, attribution filtering, SOC 2 Type II, FedRAMP (federal).

**Brain vs Devbox** [PPT D1 s20, D8 s231] — the most important architectural idea:
- **The Brain** = stateless cloud service doing planning/reasoning/model calls. **Always runs in Cognition's cloud.**
- **The Devbox** = the secure VM (shell, browser, editor) where code runs. *Where it runs depends on the deployment model.* The devbox opens a secure WebSocket (HTTPS/443) to the brain.

**The Agent loop — Plan → Act → Verify** [Notes-F], [Notes-101]
| Step | What happens | Output |
|---|---|---|
| **Plan** | Understand request, explore repo (DeepWiki), read files, define scope | Plan, task breakdown |
| **Act** | Edit files, run commands/tests, fix failures, iterate | Working code |
| **Verify** | Run tests, validate, produce evidence (recording), open PR; human reviews | Verified PR |

Key ideas: *Plan = "think before coding"*; *Act = "behaves like another engineer"*; *Verify = "AI helps, human approves"*. Verification and dynamic **re-planning** are what separate agents from autocomplete.

**Typical engagement flow (5 steps)** [PPT D1 s23]
1. Connect repo (GitHub/GitLab/Bitbucket) → 2. **Auto-index with DeepWiki** → 3. **Explore with Ask Devin** (dead code, refactor plans, business rules) → 4. **Run Devin sessions** with skills/rules/hooks/plugins → 5. **PR after validation** + Devin Review.

---

## 1.5 Devin's sandboxed environment

Each **session** receives a dedicated cloud machine, filesystem, terminal, browser and runtime. [Notes-F]

Benefits: clean, reproducible execution · no local setup issues · long-running jobs · works while you're offline · many tasks in parallel. Failures in one session do not affect others (isolation). [Notes-F]

*The environment is the equivalent of a developer's laptop:* OS, terminal, toolchain, cloned repos in `~/repos`, dependencies, credentials, project conventions (lint/test/build). Without configuration Devin still boots but "has no working machine" → burns usage on trial-and-error and trends to L/XL sessions. [PPT D4 s95] → configure it via **Blueprints** (Part 4).

---

## 1.6 Devin vs Claude Code vs Cursor vs GitHub Copilot

### Three philosophies, not three brands [PPT D1 s29]
| Tool | Design centre | You are the… |
|---|---|---|
| **GitHub Copilot** | *The Assistant* — in IDE + GitHub; completes, chats, agent mode; cloud agent turns issues into PRs | **Driver** |
| **Cursor** | *The Editor* — VS Code fork; Cursor 3 Agents Window runs parallel agents (local, worktrees, cloud VMs); Composer 2 own model | **Steerer** (fast) |
| **Devin** | *The Engineer* — own cloud VM (shell, browser, IDE, desktop), also local via Desktop/CLI; plan→code→test (video proof)→PR | **Delegator, then reviewer** |

### Local vs cloud posture [PPT D1 s17]
- **IDE-augmented:** local · synchronous · **1-to-1** (Devin Desktop, Cursor, Claude, GHCP).
- **Cloud agents:** cloud · asynchronous · **1-to-many** (Devin: "unlimited parallel capacity").

### Detailed matrix (vendor documentation, checked 11 Nov 2026 per speaker notes) [PPT D1 s33]
| Capability | **Devin** | Cursor | Claude Code | Codex (OpenAI) |
|---|---|---|---|---|
| Cloud agents | Full VM: shell, IDE, browser, desktop; computer use on Linux/Windows/macOS/Android emulator; video recordings; Managed Devins | Own VM, desktop, computer use; self-hosted workers (Ent.) | Anthropic-managed VM, GA Sep 2026; parallel sessions; self-hosted env option | Own VM per task, parallel; no computer/browser use in cloud yet |
| CLI | Yes; `&` send to cloud; `/handoff` | Primary product; `--cloud`, `--teleport` | `/plan` etc. | Yes; Codex Remote |
| PR review | **Devin Review** (grouped diffs, bug+security findings, auto-fix; GitHub/GitLab/ADO/Bitbucket) | Bug detection, custom rules, autofix | Code Review (multi-agent, GA Oct 2026, GitHub) | `@codex review` |
| Docs/planning | **DeepWiki** + Ask Devin (standout) | Plan mode | Plan mode, Ultraplan (preview) | Plan mode |
| API / event workflows | REST API v3 (sessions, reviews, schedules) + Automations (Slack, GitHub, GitLab, Linear, Jira, PagerDuty, webhooks) | Cloud Agents API, SDK | Routines (preview), Managed Agents API | SDK, Agents API |
| Models | Anthropic, OpenAI, Google, Cognition SWE-2, open-source (DeepSeek, Kimi, GLM); Adaptive router, Fusion | OpenAI, Anthropic, Gemini, Cursor models | Claude only | Local multi-model; cloud OpenAI-only |
| Deployment | Dedicated single-tenant VPC; **Outposts** self-hosted workers (brain stays in Cognition cloud) | SaaS; self-hosted workers | SaaS; self-hosted env; Bedrock/Vertex/Foundry | SaaS; self-hosted env |
| IDE | **Devin Desktop** (ex-Windsurf) full IDE + Agent Command Center; hosts other ACP agents | Full IDE | Extensions only | Integrations |
| Parallel scale | **Managed Devins** coordinator | Parallel cloud agents | Parallel sessions | Parallel tasks |

> **Honesty rule from the trainer notes:** don't say "only Devin." Cursor/Copilot/Claude Code/Codex also run cloud agents. Devin's argument is **breadth across the lifecycle in one platform** + **autonomy/parallelism/unattended**; **in-IDE flow is where Cursor/Copilot lead.** Devin does **not** support bringing third-party LLM API keys in enterprise deployments.

**Illustrative capability scores (Cognition's view, not a benchmark)** [PPT D1 s32]: Autonomy 9.4/7.5/6.5; Parallel throughput 9.2/8.0/6.0; Runs unattended 9.5/6.5/6.0; Cloud sandbox 9.5/7.5/5.0; In-IDE flow 7.5/9.2/8.8 (Devin/Cursor/Copilot).

**Quick revision:** Copilot assists, Cursor edits, Devin engineers. All three have cloud agents now. Choose by design centre; **test on your own golden tasks**.

---

## 1.7 When to use Devin

**One question:** *"Can success be objectively verified?"* → yes → Devin. no → keep a human in it. [Notes-F L5]
Quote to memorise: **"If success can be clearly specified and objectively verified, delegate it to Devin."**

Good tasks (well-defined, measurable, verifiable) [Notes-F], [PPT D1 s25]:
- Bug fixes with repro steps; dependency & framework upgrades; security remediation; CI failures; refactors; test generation; docs; code migrations (JS→TS, Angular 16→18, remove dead feature flags).
- Parallel ticket backlog (Linear/Jira); PR review; codebase Q&A; prototyping & internal tools.
- **Sizing heuristics:** "if you can do it in ~3 hours, Devin can most likely do it" [PPT D1 s25]; sweet spot ≈ **4–8 hours of junior-engineer work**, clear requirements, verifiable outcome [PPT D10 s272].
- **Wide-and-shallow scales** (many simple well-defined tasks); complex net-new features at scale do not.

**Good-task test (101):** could an engineer unfamiliar with the codebase complete it from the ticket + repo alone?

## 1.8 When NOT to use Devin
Product strategy, org decisions, politics, subjective design arguments, business prioritisation, vague requests; tasks needing tribal knowledge; unclear success criteria; requirements that change mid-task (quality drops). [Notes-F], [Notes-101]

**Gray-zone pattern:** *Agent researches → Human decides → Agent implements → Human reviews.* Example: agent analyses the auth system, human picks the solution, agent implements, human reviews the PR. [Notes-F]

## 1.9 Use cases (five families) [PPT D1 s24]
| Family | Examples |
|---|---|
| Modernization | COBOL conversion, monolith→microservices, legacy .NET/VB/WCF renewal, Unibasic→Java/.NET, **Struts→Spring Boot** |
| Upgrades & migration | Spring Boot / Angular upgrades, React→Next.js, DB migration, .NET Framework→.NET Core, SAS→Python, Rails→Java |
| Engineering | Feature delivery, defect resolution, refactoring, business-rule extraction |
| Quality & security | API/UI regression suites, test stabilisation & coverage, vulnerability remediation, unit test generation |
| Platform | Containers & CI/CD, GitHub Actions, IaC, OpenShift containerisation |

Infosys COE use-case mix (100+ POCs): modernization 47, refactoring 30, testing 13, vulnerability 4, data engineering 3, IaC 2 [PPT s7]. Cognition-reported proof points: Nubank ETL (~100k data classes; 8–12x efficiency, 20x cost savings), Fortune-500 COBOL (~73% lower cost), Litera (+40% coverage), Itaú (.NET→Java, 59 services, 6x faster). All **vendor-reported**. [PPT D1 s31, D9 s258–259]

---

# PART 2 — DEVIN PLATFORM

## 2.1 Cloud vs Local — the two ways to run Devin

[PPT D2 s56–59]
| Dimension | **Devin Cloud** | **Devin Local** (Desktop + CLI) |
|---|---|---|
| Where | Cognition-managed cloud VM | Your machine/environment |
| Setup | None — sign in | Install Desktop or CLI |
| Your code | Cloned into the cloud VM | Stays in your local working tree |
| Connectivity | Internet | Internet (hosted models) — **not offline** |
| Concurrency | Many parallel sessions, Managed Devins | Bounded by your hardware |
| Team features | Skills, Secrets, automations, session sharing | Partial (CLI lacks Playbooks/Secrets "yet") |
| Interface | Web app, Slack, GitHub | Desktop IDE or terminal |
| Best for | Async delegation, team workflows | Interactive, local-context work |

- **Choose Cloud:** long-running/parallel/async; team workflows needing Skills, Secrets, Slack or GitHub triggers.
- **Choose Local:** fast interactive iteration; need local toolchain, devices or VPN-reachable services; Desktop for GUI, CLI for scripting.
- **Data residency:** local mode is **not** a residency solution — prompts and code context still reach hosted models. Use *Customer Dedicated* or *Outposts* instead.
- **Adoption path** [PPT D2 s61]: Stage 1 Desktop/CLI (watch every step, write AGENTS.md/rules/first skills) → Stage 2 `/handoff` to Cloud (review result) → Stage 3 parallel cloud sessions (manage a fleet). *Move up when the repo builds in the blueprint, skills cover build/test, and PRs pass review without rework.*

**Ten-second surface decision** [PPT D2 s60]
- Need autonomous work? → **Cloud** ("Fix these 12 flaky tests overnight, one PR each").
- Need visual interaction? → **Desktop** ("Refactor this component with me and show the diff").
- Terminal/scripts? → **CLI** ("devin: bump lodash and run the tests").
- Default: *plan in Desktop, then `/handoff` to Cloud.*

## 2.2 Devin Desktop
AI-native IDE (formerly **Windsurf**, renamed 2 Jun 2026) with the Devin Local agent as primary agent. Supports MCP servers, memories & rules, workflows. **Agent Command Center** and **Spaces** track local and cloud sessions side-by-side; plan locally and send implementation to cloud in one click; worktree-backed sessions open instantly. Plugins installed from Customizations go to *personal* scope by default. [PPT D5 s114], [HTML]
*From the Windsurf-era course:* two UI modes (Agent-first and Editor); three-part model (LLM brain + Agent decision-maker + Tools); RAG sends only relevant code to the LLM; LLMs are non-deterministic so **verify everything**. [HTML s1]
Install: Devin Desktop bundles the Devin CLI; admins activate *Install Devin CLI* in the Command Palette. Account approved on Day 3; same account everywhere.

## 2.3 Devin CLI
```bash
# Install (macOS, Linux, WSL)                       [PPT D5 s113]
curl -fsSL https://cli.devin.ai/install.sh | bash
devin auth login            # sign in
devin                       # interactive session in current project
devin --continue            # continue last session
devin --resume              # pick a recent session
```
- **Agent modes:** Normal, Plan, Ask. **Permission modes:** Normal, Accept Edits, Bypass, Autonomous — *Bypass and Autonomous never override organization-level permissions.* [PPT D2 s66]
- **Sandbox:** `devin --sandbox --permission-mode autonomous` — OS-level sandbox, network filtered by domain allow/deny; admins can enforce in Team Settings. **Not supported on Windows sessions.**
- **Models:** `/model` to switch. *Adaptive* = Cognition router picks best model per task; *Fusion* = frontier lead + cost-efficient sidekick.
- **Cloud control:** `devin --cloud` (create/steer/resume/watch cloud sessions; `/cloud`, `/open`, `/model`, `/archive`), `devin ssh` (shell into a session VM), `devin forward` (port-forward), scp for files. **Subagents:** independent, foreground or background, each with own profile and permissions. [PPT D5 s117]
- Playbooks/Secrets not supported in CLI (as of deck).

### Five local modes — "one harness" [PPT D5 s115]
| Mode | Switch | What it may do | Use when |
|---|---|---|---|
| Code | `/code` | Read, edit, run commands; asks before risky actions | Default implementation |
| Smart | `/smart` | Chooses how far to go from the request | Mixed questions + small edits |
| Ask | `/ask` | Answers only; **no edits** | Onboarding to a repo |
| Plan | `/plan` | Produces plan to approve before any change | Multi-file/risky changes |
| Bypass | `/bypass` | No per-action prompts | Trusted, sandboxed, well-scoped only |

*Org deny/ask rules still apply in Bypass — "Bypass removes prompts, not policy."* FDE pattern: **Plan locally in `/plan` → approve → `/handoff`**.

## 2.4 Sessions & lifecycle

**Session** = *the smallest unit of work you assign to Devin* (self-contained job), triggered from a ticket/request; each runs in its own VM; sessions run in parallel and autonomously; **shouldn't be more than ~1 day's work**. [PPT D1 s21 image], [Notes-101]

**Lifecycle** [Notes-101]:
1. (optional) Ask Devin → 2. Generate a plan → 3. Start session → 4. Devin writes code → 5. runs tests → 6. improves → 7. **opens PR**.

**Collaborating during a session:** send follow-ups, redirect, **edit code yourself in Devin's IDE**, help with logins, **interactive browser takeover**. Ways to start: from an Ask plan, direct prompt, via a skill (`/skill-name`), Slack/Teams/Jira/Linear/GitHub, API, schedule/automation. Attach what's not in the repo: PDFs, CSVs, screenshots, design docs, tickets.

**Session sizing & health** (T-shirt XS/S/M/L/XL) → Part 9.

**Mid-session decisions:** *Steer* for small misunderstandings; *Kill and relaunch* when the task itself needs redefining (§9.8).

## 2.5 Parallel sessions
No practical limit on concurrent sessions [Notes-103 L2]. *Three focused sessions beat one giant session.* Parallel **cloud** sessions each get a separate VM; parallel **Desktop** sessions use worktrees on your machine. [PPT D2 s61] Parallelism **multiplies everything, including waste** — only parallelise when reviewers have capacity. [PPT D7 s194]

## 2.6 `/handoff`, Handoff plugin
```text
/handoff fix the flaky integration tests in CI    # with a task description
/handoff                                          # cloud picks up exactly where you left off
```
Carries: repo + **current git branch**, conversation context; gives a fresh VM with shell/browser/full repo. Use for parallel offload, background runs that outlive your laptop, tasks needing more than your terminal. The CLI can bring the resulting PR back. [PPT D2 s62]
**From other agents** (Claude Code, Codex, Cursor, shell scripts): open-source **Devin Handoff** plugin/skill — say "hand this off to Devin"; needs `DEVIN_API_KEY` exported. [PPT D2 s63]

## 2.7 Local Hands
A cloud session keeps its VM **and gains a second toolset running on your computer, with your approval**. [PPT D2 s64–65]
1. Devin posts a *"Local machine access requested"* card (reason + expiry).
2. You connect: **Approve in Devin Desktop** or run `devin connect <CODE>`. Each request is **single-use, expires in 10 min**.
3. Devin runs shell commands, reads/searches/edits files, copies files between your machine and the VM — **you approve each call** (Allow once / Allow for this session / Deny).
4. Ends on revoke, `Ctrl+C`, closing the approving window, or session end.
- Always asks even with bypass: credential files/private keys, privilege escalation, destructive commands, shell interpreters, secret stores, shell-profile/Git-config writes.
- Needs: a cloud session you own + CLI/Desktop signed into same account; session becomes private while connected. Org toggle: Settings > Devin (on by default for standalone orgs, **off** in enterprises). **Not available** with security-profile sessions, automations, scheduled sessions, service-user API sessions.
- **Local Hands ≠ Devin Connect** (Connect gives Devin access to *private networks*).
Use for: local checkout with uncommitted changes, device on your LAN, VPN-only tool, local build logs.

## 2.8 Models: Adaptive and Fusion
- **Adaptive:** Cognition's router chooses the best model per task. [PPT D2 s66]
- **Fusion:** a **frontier lead** does planning/hard reasoning; **cheaper sidekick agents** do mechanical steps — routing inside one harness, *not a discount model*. Good for long, repetitive work (migrations, coverage). Quote savings as vendor-reported; check current docs. [PPT D7 s197]
- Models available include Anthropic, OpenAI, Google, **Cognition SWE-2** (research preview since 21 Sep 2026) and open-source models. [PPT D1 s33, D10 s265]
- Modes: Lite / Normal(Default) / Fast / Ultra / Fusion → Part 9.
- Windsurf-era advice [HTML]: reasoning models are higher quality but slower/costlier — use for planning & hard problems, cheaper models for execution; use **Chat/Ask mode for planning** so code stays unchanged.

**Quick revision (Part 2):** Cloud = async/parallel/team; Local = interactive/your env; both need internet. `/handoff` bridges; Local Hands lends your machine to a cloud session under per-call approval. Five local modes, one harness.

---

# PART 3 — DEEPWIKI AND ASK DEVIN

## 3.1 DeepWiki

**1. What is it?**
DeepWiki is Devin's **AI-generated, auto-updating wiki of a repository**: architecture diagrams, module/class/function summaries, and direct links to source. Wikis are created **automatically when you connect repos**, and live in the Devin sidebar. [PPT D1 s35], [Notes-101]
Think: *"a senior engineer who already understands the entire codebase and explains it to you."*

**2. Why do we need it?**
Hours lost reading unfamiliar code; no single source of truth (architecture lives in heads); painful onboarding. *Example:* joining a team with a large monorepo and needing to trace authentication across `frontend/`, `backend/`, `shared/`. [PPT D1 s36] Benefit: onboarding "weeks → hours"; verify requirements before giving Devin a task.

**3. How does it work?**
Repo indexing → structured wiki. Features [Notes-101]:
- **Architecture maps** (components + connections)
- **Symbol docs** (classes/functions/APIs linked to source)
- **Codemaps** (trace a feature, e.g. "what happens when a user clicks Login?")
- **Steering** via `wiki.json` (custom instructions persist across refreshes)
- **Ask Devin** inside DeepWiki, auto-scoped to the repo
- **DeepWiki MCP** exposes it to other AI tools

Large repos can hit **built-in limits**, and default *cluster-based planning* may skip critical folders → steer it. Enterprise DeepWiki runs at *low effort* (trainer note, s33).

**5. How to use — `.devin/wiki.json`** [PPT D1 s38–39]
Four steps: create `.devin/wiki.json` in repo root → add `repo_notes` → (optionally) specify `pages` → commit & regenerate.
- `repo_notes` (array): free-text guidance, up to **10,000 characters each**.
- `pages` (array): exact page control — titles, purposes, hierarchy. **If provided, ONLY those pages are generated.**

```jsonc
// .devin/wiki.json   [Mine] — field names inside pages[] are ⚠ UNVERIFIED; only repo_notes/pages are in the deck
{
  "repo_notes": [
    { "content": "Spring Boot 3 loan service. Core logic lives in loan-core/. Ignore generated/ and legacy-batch/ (read-only). Auth is JWT via security/ package." }
  ],
  "pages": [
    { "title": "Loan Origination Flow", "purpose": "Trace POST /loans/apply from controller to repository" },
    { "title": "EMI Calculation Rules", "purpose": "Explain interest, rounding and tenure rules" }
  ]
}
```
> Check the exact schema (e.g. whether `repo_notes` items are strings or objects) in the DeepWiki docs before committing. ⚠ UNVERIFIED

**Public DeepWiki** — free at *deepwiki.com* (React, TensorFlow, LangChain, any public GitHub repo URL, no account). Gives basic docs + Q&A via **DeepWiki MCP**. Planning, session creation and advanced code search need the Devin app. [PPT D1 s37]

**6. Practical example (Day-4 lab)** [PPT D4 s90–92]: connect a sample repo (COBOL / Struts / JBoss / .NET / Angular) → read architecture diagrams → use Ask Devin → deliver a **one-page summary** (architecture, 3 key flows, main dependencies).

**7. Important points**
- DeepWiki = *how code is implemented, always current*; human **Wiki** = *why decisions were made*, can go stale. [Notes-101] Memory trick: **Wiki = human knowledge · DeepWiki = AI understanding of code**.
- Always check claims against the **cited source links**.
- Commit `wiki.json` — it's repo config, reviewed like code.

**8. Quick revision:** auto-indexed wiki · diagrams + source links · steer with `.devin/wiki.json` (`repo_notes`, `pages`) · free public version + MCP · feeds Ask Devin.

## 3.2 Ask Devin

**What:** A lightweight conversational mode for **code-grounded Q&A and planning** that does **not** launch an autonomous task. *"Talk to the codebase before asking Devin to change it."* **Completely free: no ACUs consumed**, so run as many Ask chats in parallel as you want. [PPT D1 s40–41]

**Modes** (web): **Auto** (picks best), **Q&A** (explain code), **Plan** (scope + structured plan + drafts a context-rich prompt for Agent).

**How it works — the grounding pipeline** [PPT D1 s47]
1. DeepWiki **indexes** the repo → 2. Ask **searches the wiki first** for structure → 3. **Advanced code search** finds exact files/functions → 4. **Grounded answer** with links to real source.
Scope difference [Notes-101]: **Ask reads indexed repos only**; **Session reads the live codebase** and can take attachments (PDF, CSV, design docs, Jira/Linear tickets).

**When to use:** understand unfamiliar code · onboard · plan before building · trace a flow (e.g. checkout) end-to-end · explain logs/exceptions · check impact ("what breaks if I change X?") · size up legacy/COBOL for an estimate · hand off cleanly. **Rule: Ask to understand and plan, Agent to execute.** [PPT s41]

**Quick questions to try** [PPT D1 s44, D4 s92]
- "Give me an overview of this repo: main modules, layers and how they interact."
- "Trace the login flow from the UI to the database, naming each file and function."
- "List external libraries/frameworks and which modules use each."
- "Which APIs, queues or batch jobs connect this application to other systems?"
- "Where is business logic concentrated, and what would be risky to change?"
- "Explain this repo's folder structure to a new hire in five minutes."

**Do/Avoid:** ask specific questions, name the module/error, validate critical (architecture/security) calls with an engineer. Avoid vague "explain the repo", treating Ask as execution, skipping human review. [PPT s46]

## 3.3 Ask vs Plan vs Agent — and "Ask-to-Agent"

| | **Ask / Q&A** | **Plan** | **Agent** |
|---|---|---|---|
| Changes code? | No | No | **Yes** |
| Runs tests / opens PR? | No | No | Yes |
| Cost | **Free** (no ACU) | Free | Consumes ACUs |
| Output | Cited answer | Scoped plan + drafted prompt | Working PR |
| Data scope | Indexed repo | Indexed repo | Live repo + attachments |

> ⚠ Don't confuse with **Local/CLI** modes (Ask, Plan, Code/Normal…) in §2.3 — same ideas, different surface.

**Ask-to-Agent workflow (recommended)** [PPT s43]: scope in Ask → click **"Construct a Devin Prompt"** → **"Send to Devin"**; progress shows in the same Ask thread.
**Full Devin Loop** [Notes-101]: **DeepWiki → Ask → Plan → Session → Review → Merge.** *Golden rule: Ask first, then delegate.* *Memory trick: Ask = Think, Session = Do.*

## 3.4 DeepWiki vs Ask Devin

| | DeepWiki | Ask Devin |
|---|---|---|
| Nature | Generated **documentation** (static-ish, browsable) | Interactive **Q&A and planning** |
| Output | Diagrams, pages, symbol docs, codemaps | Answers with citations; plans; prompts |
| Steering | `.devin/wiki.json` | Specific questions + context |
| Relationship | Ask **searches DeepWiki first** | Ask uses wiki + code search |
| Cost | Auto-generated | Free (no ACU) |

**DeepWiki MCP** (free): `mcp.deepwiki.com` — read a repo's wiki structure/contents and ask questions about **public** repos from any MCP client. Lab 3: compare MCP answer with Ask Devin answer. [PPT D4 s93] *(Concrete client config syntax is not in your sources — add the URL as a remote MCP server in your client's settings. ⚠ UNVERIFIED)*

---

# PART 4 — DEVIN ENVIRONMENT CONFIGURATION (Blueprints)

## 4.1 What is a Blueprint? Why?

**What:** A **YAML configuration** describing what to install and how to set up Devin's machine. Declarative, like a Dockerfile. You **author** it; a **build** runs it and produces a **snapshot**. [PPT D4 s96–101]

| Docker analogy | Devin |
|---|---|
| Dockerfile | **Blueprint** — what to install/set up |
| `docker build` | **Build** — runs blueprint, clones repos, makes snapshot; runs on save and ~every **24h** |
| Docker image | **Snapshot** — frozen bootable image; **one active snapshot per org** |

**Why:** without it Devin "boots but has no working machine" — can't build/test, rebuilds its world every session, wastes ACUs, trends L/XL. With it: configured once, inherited by every session and teammate; repos cloned + dependencies installed; correct lint/test/build commands; credentials ready. [PPT s95]

**Prerequisites** (otherwise repos won't appear): (1) connect SCM (*Settings > Connections* or *Enterprise Settings > Integrations*); (2) enterprise only: grant each org its repos (*Enterprise Settings > Repository Permissions*); (3) then configure the environment.

## 4.2 Blueprint structure — four sections
| Section | Purpose | When it runs |
|---|---|---|
| `initialize` | Install tools, runtimes, system packages | **Builds only**; baked into the snapshot |
| `maintenance` | Install/update project deps, write credential configs | During builds; **surfaced to the agent at session start — not auto-executed** |
| `knowledge` | Reference info: lint/test/build commands | **Never executed**; loaded into Devin's context at session start |
| `clone` | Override clone defaults: ref, path, submodules, LFS (**repo-level only**) | During the build's clone step |

```yaml
# ORG blueprint — shared tools  [PPT D4 s97]
initialize:
  - name: Install Python 3.12
    uses: github.com/actions/setup-python@v5
    with:
      python-version: "3.12"
  - name: Configure internal registry
    run: npm config set registry https://npm.internal/
```
```yaml
# REPO blueprint — project setup  [PPT s97]
maintenance:
  uv sync
knowledge:
  - name: lint
    contents: uv run ruff check .
  - name: test
    contents: uv run pytest
```
```yaml
# Secrets by reference — value injected as env var, never in YAML  [PPT s97]
maintenance:
  - name: Configure private registry
    run: npm config set //registry.npmjs.org/:_authToken $NPM_TOKEN
```
```yaml
# Windows platform doc via multi-document YAML  [PPT s97]
initialize:
  curl -LsSf https://astral.sh/uv/... | sh
---
runs-on: windows
initialize:
  powershell -c "irm .../install.ps1 | iex"
```
**[Mine] Spring Boot / Java example (illustrative — adapt versions to your estate):**
```yaml
# org blueprint
initialize:
  - name: JDK 21
    uses: github.com/actions/setup-java@v4
    with: { distribution: temurin, java-version: "21" }
  - name: Maven settings from attached file
    run: mkdir -p ~/.m2 && cp $FILE_SETTINGS_XML ~/.m2/settings.xml   # $FILE_* per attachment
# repo blueprint: loan-service
maintenance:
  - name: Resolve dependencies
    run: ./mvnw -B -q dependency:go-offline
knowledge:
  - name: build
    contents: ./mvnw -B verify
  - name: unit-tests
    contents: ./mvnw -B test
  - name: run
    contents: ./mvnw spring-boot:run
```

## 4.3 Hierarchy: Enterprise → Organization → Repository
| Tier | Owner | Typical content |
|---|---|---|
| **Enterprise** | Enterprise admins; all orgs/repos | Python 3.12, Node 20, security scanners, corporate CA certs, proxy |
| **Organization** | Org admins; all repos in org | Team private registry, restricted tooling, org lint config |
| **Repository** | Org admins / repo config | `npm install`, `uv sync`, knowledge items, clone overrides |

- **Additive, never overriding**: lower tiers can't undo higher; tools installed upstream are usable downstream.
- `knowledge` from all tiers is **collected together** (same-named entries coexist).
- Enterprise-wide rebuilds cascade to every org, queued behind a running build.
- **Default guidance: put shared config in the *enterprise* blueprint**; the org tier is only for things that should *not* reach every org (prevents 50 copies of one registry token).

## 4.4 Execution, snapshots, constraints [PPT s99–100]
**Snapshot creation order:** 1 Enterprise blueprint (`initialize`→`maintenance`) → 2 Org blueprint (same) → 3 **Clone all repos** (up to **10 concurrent**) → 4 Per-repo blueprints in `~/repos/<repo>` (order shown in Settings) → 5 Health check, save snapshot (becomes the org's active snapshot).

Facts: classic machine = Ubuntu 22.04 x86_64 with full desktop + browser; repos in `~/repos/<repo-name>`; typical build **5–15 min**; auto-refresh ~**24h**; steps time out after **1 hour**; **one build at a time per org**; a new trigger **cancels queued builds** (save the fix immediately when iterating); **all commands must be non-interactive** (waiting for input hangs to timeout). **All repos share one image** → shared-file conflicts are real (last writer to `~/.bashrc` wins) → put shared installs in the org blueprint.

**Repository states** in Environment settings: **Configured** (blueprint, fully set up) · **Included** (cloned, no blueprint — Devin can read code, nothing prepared) · **Available** (connected but not added; not cloned).

**Blueprint vs Snapshot:** blueprint = *recipe you edit*; snapshot = *the baked image sessions boot from* (a blueprint **produces** a snapshot). Edit the blueprint → rebuild → new snapshot.

## 4.5 Env vars, secrets, files [PPT D6 s157–158]
- Reference secrets as `$VARIABLE_NAME` — injected automatically and **scrubbed from the saved image**.
- **Scopes:** organization · enterprise (merged with org; **org wins** on name collisions; can be build-only) · repository (written to a per-repo secrets file) · personal · session.
- `$ENVRC` — write `echo "APP_ENV=dev" >> $ENVRC` to propagate variables across steps and into the session (like `$GITHUB_ENV`).
- **File attachments** (e.g. `.npmrc`, `settings.xml`) land in `~/.files/` with a `$FILE_*` variable (e.g. `$FILE_NPMRC → ~/.files/.npmrc`).
- **Site cookies**: export with the *Share your cookies* extension and add as a secret → Devin is already logged in. **TOTP**: add a One-time Password secret (don't share 2FA of personal accounts).
- Secrets are encrypted at rest and available to sessions created **after** you add them.

## 4.6 Other platforms [PPT s102]
**macOS** VMs (Xcode + iOS Simulator, TestFlight via App Store Connect API key) · **Windows** VMs (`runs-on`/`shell` fields, Git Bash/PowerShell, Chocolatey; Slack `!windows`) · **Android** emulator (adb, Computer Use, recordings). Same Blueprint→Build→Snapshot flow.

## 4.7 Troubleshooting environments
| Symptom | Likely cause | Fix |
|---|---|---|
| Repo missing from list | SCM not connected / org not granted | Settings > Connections; Enterprise Repository Permissions |
| Devin can't build/test | Repo only *Included* | Add blueprint → *Configured* |
| Build hangs | Interactive command | Make non-interactive |
| Wrong tool version | `~/.bashrc` clash across repos | Move to org blueprint |
| Time lost installing tools each session | Env not configured | **Fix the blueprint, not the prompt** [PPT s146] |
| Private registry fails | Missing secret/token | Reference `$NPM_TOKEN`-style secret |
| Browser sessions logged out | Cookies expired | Re-save browser profile (§7.9) |

Session Insights **Action Items** and **Blockers** point straight back to missing env setup (§9.9).

**Quick revision:** Blueprint(YAML) → Build → Snapshot. Four sections (init/maint/knowledge/clone). Three tiers, additive, enterprise-first. Secrets by name. Non-interactive. One active snapshot per org.

---

# PART 5 — DEVIN CUSTOMIZATION (the "harness")

## 5.1 What is a coding harness?
**The harness is everything around the model:** machine, knowledge, behaviour, guardrails. *"The harness is everything that makes the next session better than the last."* [PPT s143, s49] Core rule: **when Devin gets something wrong twice, fix the harness (skill, rule, blueprint, memory), not the prompt.** [PPT s3, s146]

**Where each setting lives** [PPT D6 s143]
| Layer | Mechanism | Where | Scope |
|---|---|---|---|
| Machine | Blueprint & snapshot | Settings > Environment | org, repo |
| Machine | Secrets | Settings > Secrets (`$VAR`) | enterprise, org, repo |
| Knowledge | DeepWiki steering | `.devin/wiki.json` | repo |
| Knowledge | AGENTS.md | repo root + subfolders | repo, folder |
| Behavior | Rules | `.devin/rules/*.md` (`trigger: always_on / glob / model_decision / manual`) | repo, personal (`~/.devin`) |
| Behavior | Skills | `.agents/skills/<name>/SKILL.md` or in a plugin | repo, plugin |
| Behavior | Memory | Memory settings | personal per org |
| Guardrails | Hooks | `.devin/hooks.v1.json` | repo, user |
| Guardrails | Review rules | `REVIEW.md` (+ AGENTS.md) | repo, folder |
| Tools | MCP servers | MCP marketplace, or `.mcp.json` in a plugin | org, personal |
| Distribution | Plugins & manifests | Customize > Plugins | personal, org, enterprise |

**Precedence:** org blueprint runs before repo blueprints; `.devin/` beats legacy `.windsurf/`; for plugins, higher authority wins.

**Make a client repo "Devin-ready" in five moves** [PPT s144]
1 Machine (blueprint, secrets, confirm snapshot) → 2 Knowledge (DeepWiki, `wiki.json`, AGENTS.md) → 3 Behaviour (rules + skills for build/test/release) → 4 Guardrails (hooks, REVIEW.md, least privilege) → 5 Distribution (plugin pinned by SHA, required for org).
**Exit check:** a fresh session can build, test and open a PR with a **one-line prompt**.
```
client-repo/
  AGENTS.md            REVIEW.md
  .devin/ wiki.json  rules/java-style.md (trigger: glob)  hooks.v1.json
  .agents/skills/ run-tests/SKILL.md  release-notes/SKILL.md
  + blueprint & secrets in Settings, team plugin pinned in Customize
```

**Context engineering — what goes where** [PPT s145]: *Always loaded* → Rules/AGENTS.md (tiny); *on demand* → Skills (only name+description until invoked = **progressive disclosure**); *learned* → Memory; *looked up* → DeepWiki/Ask; *via tools* → MCP (allowlisted). Recommended pattern: **a short rule that tells Devin which skill to use in which situation.**

**Failure modes → design fixes** [PPT s146]
| Symptom | Cause | Fix |
|---|---|---|
| Quality drops as you add requirements | Mid-task changes | Rewrite complete brief, **new session** |
| Hits usage limits | Task too large/vague | Slices + verify command each |
| Time lost installing tools | Env not configured | Fix blueprint |
| Same correction every session | Knowledge not captured | Skill/rule/Memory |
| Parallel PRs conflict | Overlapping packages | Non-conflicting packages |
| "Done" but unverifiable | No evidence defined | Name tests/recording/output up front |

## 5.2 AGENTS.md and Rules

**1. What:** **Rules** = permanent instructions Devin follows **every session** (*"if violating it would get a PR rejected, it's probably a rule"*). **AGENTS.md** is the most common place: a plain Markdown file (no required syntax), an **open, vendor-neutral standard** (Linux Foundation's Agentic AI Foundation) read by **25+ tools** (Cursor, Copilot, Codex, Windsurf, Gemini CLI, Jules, Devin…). Closest-file-wins in monorepos. [Notes-102 L2], [PPT D6 s128–129]
**2. Why:** stop repeating "don't edit generated files" in every prompt → fewer corrections, higher PR acceptance, lower ACU.
**3. How:** read automatically before work starts; injected into context. **Devin loads only the first 16 KiB of each always-on rule file** → put the most important rules first, keep it short (every rule costs context/attention). Because it's in the repo: version-controlled, PR-reviewed, travels with branches, shared with the team.
**Other places:** *Customize → Rules* tab at **personal / organization / enterprise** level (e.g. org rule: "commit messages follow Conventional Commits"); `.devin/rules/*.md` with `trigger:` (`always_on`, `glob`, `model_decision`, `manual`); CLI Rules + AGENTS.md. [Notes-102], [PPT s143]
**5. Example (Java/Spring)** `[Mine]`
```markdown
# AGENTS.md
## Role
You are a backend engineer on the loan-service (Java 21, Spring Boot 3, Maven, PostgreSQL).
## Always
- Build/test with `./mvnw -B verify`; never open a PR with failing tests.
- Use `BigDecimal` (never `double`) for money.
- Never edit `src/main/generated/**` or Flyway migrations already merged.
- Follow Conventional Commits.
## Boundaries
- Do not change public REST contracts without a note in the PR.
- No secrets in code/logs; use env vars.
## Pointers
- For endpoints use skill `add-rest-endpoint`; for releases use `release-notes`.
```
**7. Important:** keep small; don't duplicate procedures (point to skills); *rule = law (always), skill = recipe (sometimes)*; **write a rule when Devin repeats a mistake**. **8. Revision:** always-on · AGENTS.md at repo root · first 16 KiB loaded · open standard · promote repeated corrections into it.

## 5.3 Skills and SKILL.md

**1. What:** A skill is a **reusable, version-controlled procedure** — a `SKILL.md` in your repo (also personal/org/enterprise scopes) that Devin discovers and follows when relevant, **no copy-pasting prompts**. Follows the open **Agent Skills standard** (agentskills.io) → works across AI coding tools. *Like lab instructions: exact repeatable steps for one task.* [Notes-102 L3], [PPT D6 s124–125]
**2. Why:** you keep repeating "start the mock API before e2e tests" → make it a skill. Fewer ACUs, consistent results, knowledge **compounds** (in COBOL work each session refined the skill and the next ran better).
**3. How it works — progressive disclosure:** at session start Devin loads only **names + descriptions**, **not bodies**; the body loads **when invoked** (auto if the task matches the *description*, or manually). So the **description is the most important part**. Only one skill active at a time. Skills can pull live git info at run time; `allowed-tools` restricts tools (e.g. read-only analysis).

**Structure (frontmatter fields):** `name`, `description`, `argument-hint`, `allowed-tools`, `triggers` (`["user","model"]` default; `["user"]` = never auto-invoked).
```markdown
---
name: test-before-pr
description: Run lint and unit tests before opening a PR in src/checkout.
argument-hint: <area>
allowed-tools: <restrict tool use>      # optional
triggers: [user, model]                  # ["user"] => manual only
---
## Setup
1. Install dependencies
## Verify
1. Run lint and unit tests for $ARGUMENTS
2. Fix failures; re-run until green
```
**Location/discovery:** `.agents/skills/<name>/SKILL.md` (**recommended**), also `.devin`, `.github`, `.claude`, `.cursor`, `.codex`, `.cognition`, `.windsurf` (`…/skills/<name>/SKILL.md`). Indexed repos load immediately at session start; cloned repos are rescanned on disk and override.
**Invocation:** automatic; `/skill-name` or `@skills:skill-name` (+ args → `$ARGUMENTS`); plugin skills `/<plugin>:<skill>` e.g. `/java-modernization:cobol-to-java`; legacy `!macro` for migrated playbooks. **Workflows as skills:** save `workflow.py` next to `SKILL.md`.
**Three ways to create:** (1) Devin proposes one after spotting a repeated workflow, (2) *"Save what you just did as a skill"*, (3) write it yourself and commit. Inside a session: "Save this as a personal skill/rule" → **proposal card → Approve/Reject**.
**Best practices:** one workflow per skill; specific descriptions; parameterise with arguments; **fix the skill, not the prompt, when a step is missing**; measure success rate, rework rate, average ACU/run; assign owner, version history, reviewer feedback; retire stale ones; start from a real successful session and **run two Devins in parallel on the same draft** to expose weak steps. [PPT s126]
**When NOT to make one:** one-off/exploratory work; a process that changes every run; no repo-specific behaviour; secrets/approvals that must stay human-only. **Repeated improved prompt (Session Insights) ⇒ make it a skill.** [Notes-103]
**[Mine] Example for a Flask project:**
```markdown
---
name: add-flask-endpoint
description: Add a REST endpoint to the Flask API in app/api, with pytest tests. Use when asked to add or change an API route.
argument-hint: <resource-name>
---
1. Read app/api/__init__.py and one existing blueprint as the pattern.
2. Create app/api/$ARGUMENTS.py (blueprint, request validation with marshmallow, error handler).
3. Register the blueprint; add tests/test_$ARGUMENTS.py (success, validation error, 404).
4. Run `pytest -q` and `ruff check .`; paste summaries in the PR.
Forbidden: changing DB models or migrations.
```

## 5.4 Playbooks 🕰 and Playbooks vs Skills
A **Playbook** = a structured reusable prompt stored in the **Devin web app** (org-wide, attached manually or via `!macro`) — "a study plan / recipe card". Anatomy: **Outcome · Procedure (one action verb per line) · Specifications (postconditions) · Advice (corrects Devin's priors) · Forbidden actions · Required from user.** [PPT s127]
**Status:** being replaced by Skills (see §2). New accounts since **24 Oct 2026** get Skills only; migrated playbooks keep scope; macros, schedules, automations and API integrations keep working (they use the corresponding skill).

| | **Skill** | **Playbook (legacy)** |
|---|---|---|
| Lives | Git, next to code (also personal/org/enterprise via plugins) | Devin web app |
| Discovery | Auto per repo | Attached manually / `!macro` |
| Standard | Open Agent Skills standard (cross-tool) | Devin-only |
| Managed by | Plugins | Org/enterprise settings |
| Verdict | **Recommended** | Migrate |
Rule of thumb in older deck: repo-specific how-to → Skill; generic prompt across teams → Playbook. **Now: just use Skills.**

## 5.5 Memory and Dreaming (new, 5–9 Oct 2026)
Devin carries **preferences, corrections and project lessons** between sessions. [PPT D6 s132–134]
1 **Load** (checkout of your memory drive; `MEMORY.md` as context) → 2 **Learn** (edits a note on correction/preference; one-line bullets linking to the session) → 3 **Save** (commit, merge from other sessions) → 4 **Dream** (about **once a day** a background session consolidates, drops stale notes, reorganises the index).
- **Saved:** preferences, corrections + rule, decisions and reasons, repo/env gotchas. **Not saved:** session summaries, task state, cheap-to-rediscover facts, **secrets/credentials**.
- **Personal to you within each org — not shared.** Sessions started by **automations do not read/write memory.**
- Controls: *Customize → Memory*; ask Devin to remember/forget; org admins *Settings → Devin → Sessions → Memory*; enterprise default on/always on/always off. Built on the open **Agent Memory Repo** spec (Git repo, `MEMORY.md` entry).
- **Team-wide lesson? Promote it to AGENTS.md** (memory ≠ team rule).
**Memory vs Rules:** memory = personal, automatic, learned; rules = shared, curated, always on. Example: "use decimal for money" in session 1 → applied in session 4 without a reminder → promote to AGENTS.md for everyone.

## 5.6 Hooks
**What:** shell commands or LLM prompts run at **lifecycle events** to enforce policy, add context or log actions. [PPT D6 s130–131]
**Events:** `PreToolUse`, `PostToolUse`, `PermissionRequest`, `UserPromptSubmit`, `Stop`, `PostCompaction`, `SessionStart`, `SessionEnd`.
**Types:** `command` (event JSON on **stdin**) · `prompt` (LLM evaluates). `matcher` = regex on tool name.
**Exit codes:** **0 = continue · 2 = block the action · any other = logged error, doesn't block.**
**Capabilities:** block dangerous commands · inject `additionalContext` (e.g. "deploys need an approved change ticket") · side effects (notify/log, correlate via `session_id`/`prompt_id`) · rewrite tool input with `updatedInput` · dynamically grant/restrict permissions.
**Files:** `.devin/hooks.v1.json` (recommended), user config, or `.claude/` settings. Check what loaded with `/hooks`.
```json
{ "PreToolUse": [ { "matcher": "exec", "hooks": [ { "type": "command", "command": "./check.sh" } ] } ] }
```
**Rule of thumb:** *must never fail → Hook* (enforcement must not depend on the model remembering). Skills vs Hooks: skill = model *chooses* to follow a procedure; hook = harness *enforces* regardless.

## 5.7 Plugins, marketplaces, governance
**What:** a **plugin bundles skills, rules, hooks, MCP servers (and subagents)** into one installable/updatable unit. Install once in **Customize** → works in **Cloud, CLI and Desktop**. [PPT s135–137], [Notes-102 L5]
**Anatomy** (from deck):
```
acme-devin-plugins/            # marketplace repo (one Git repo, folder per plugin)
  java-modernization/
    .devin-plugin/plugin.json
    AGENTS.md
    rules/no-secrets-in-logs.md
    agents/parity-checker.md   # subagent
    skills/cobol-to-java/SKILL.md
    skills/test-before-pr/SKILL.md
    hooks.json
    .mcp.json
```
(plugin.json fields are not in your sources ⚠ UNVERIFIED.)
**Steps:** create marketplace repo (review it like code) → *Customize > Plugins > Add plugin > From repository* (org/enterprise) → **pin to a commit SHA** and list under `requiredPlugins` → invoke `/<plugin>:<skill>` → upgrade deliberately by changing the SHA after review (**never track a moving branch in production**). Sources: official Devin marketplace, Git repo, uploaded `.zip`, built-in editor.
**Scopes:** Personal (you; all devices) · Organization (org admins; org cloud sessions + CLI/Desktop for members whose primary org) · Enterprise (enterprise admins; every org).
**Governance manifest — three lists, higher authority wins:**
```json
{ "requiredPlugins": [ { "source": "github", "repo": "acme/review-tools", "sha": "3f2a9c1d8e4b..." } ],
  "optionalPlugins": [],
  "forbiddenPlugins": ["org/bad"] }
```
*required = installed for everyone in scope · optional = allow-list that endorses without installing · forbidden = deny-list; **enterprise beats org, repo and personal**.* Manifest changes apply to the **next session**; reindex after pushing.
**Customize page — six tabs:** Plugins · Skills · MCPs · Hooks · Rules · Memory. (Redesigned 23 Oct 2026 with one search across all.)
**Four levels** [Notes-102]: Repository · Personal · Organization · Enterprise → **store at the narrowest level that covers everyone who needs it**; promote a good personal skill into an org plugin or commit it to the repo.
## 5.8 Customization scopes
| Need | Level |
|---|---|
| Only this repo | Repository (AGENTS.md, `.agents/skills/`) |
| Only me | Personal |
| My team across repos | Organization |
| Whole company (security, compliance) | Enterprise |
| One-time detail (ticket, bug, file) | **Keep in the prompt** — don't make a rule/skill |

## 5.9 Decision table — choosing the lightest mechanism [PPT s138–139] (+ your comparisons)
| Mechanism | Holds | Who writes | When used |
|---|---|---|---|
| **Memory** | Personal preferences/corrections | Devin, automatically | `MEMORY.md` each session |
| **Skill** | Procedure for one task | Team, in Git | Auto or `@skills:name` |
| **Rule / AGENTS.md** | Always-on guidance, boundaries | Team | Every session (≤16 KiB) |
| **Playbook** 🕰 | Reusable prompt | Team (web app) | `!macro` / attached |
| **Hook** | Automated logic on events | Team | Fires on events |
| **Plugin** | Bundle of the above + MCP | Team/marketplace | Installed at session start |

*Five field scenarios:* "9 steps for every new endpoint" → **Skill**; "decimal not double for money, always" → **Rule**; "no session may push to main / edit `appsettings.Production.json`" → **Hook**; "12 client repos need the same skills/rules/MCPs" → **Plugin**; "I like short PR descriptions with test evidence" → **Memory**.
**Formula:** habits → Memory · procedures → Skills · always → Rules · enforcement → Hooks · distribution → Plugins. **Two questions for any repeated instruction:** *Constraint or procedure?* *Who needs it?* [Notes-102 L6] **Even if it sounds like a rule, if it only matters sometimes, make it a skill** (rules load every session).

**Related comparisons**
- **AGENTS.md vs Skills:** AGENTS.md = durable role + rules, injected every session, keep tiny; Skill = step-by-step for one task, loaded on demand.
- **Skills vs Plugins:** skill = one procedure; plugin = *package/distribution* of skills+rules+hooks+MCP with versioning and governance.
- **MCP vs Plugins:** MCP = *protocol to reach an external tool/data*; plugin = *container* that can ship MCP servers (+ skills, rules, hooks).
- **Memory vs Rules:** see §5.5.
- **Wiki vs DeepWiki vs AGENTS.md** [Notes-101]: Wiki = human project knowledge (*what/why*), DeepWiki = AI-generated code understanding (*how*), AGENTS.md = *how the AI should work here*.

---
# PART 6 — MCP AND INTEGRATIONS

## 6.1 What is MCP and why?
**Model Context Protocol (MCP)** = an **open standard** that exposes tools and context to LLMs — "a plugin system." An LLM alone can't reach external tools or real-time data; MCP servers expose **custom tools** (fetch data, send notifications, update issues). Use it whenever you find yourself copy-pasting between the agent and Jira/analytics/etc. [HTML s4]
- **MCP server** = the thing that exposes tools (GitHub, Jira, DB, Figma, Datadog…).
- **MCP client** = the AI tool that connects to servers (Devin, Devin Desktop/CLI, Claude Code, Cursor…).

## 6.2 MCP in Devin [PPT D6 s141]
1. **Devin MCP server** — official server letting *external AI tools drive Devin* (manage sessions, skills, repo docs).
2. **MCP servers & marketplace** — install from the marketplace (dozens of hosted MCP servers added Sep 2026) or add **custom STDIO, SSE or HTTP** servers; manage at **Customize → MCPs**. Plugins can ship `.mcp.json`.
3. **DeepWiki MCP** — free, `mcp.deepwiki.com`; wiki structure/contents + Q&A on **public** repos.
- **MCP OAuth** (2 Nov 2026): Devin starts OAuth from a server's 401 resource metadata.
- Lessons: connect MCP for what Devin cannot invent — e.g. **Figma** for designs, **databases**, monitoring. [PPT s272]
- **DANA** uses MCP to a **read-only** database role (§7.12).
- *Windsurf-era steps* [HTML s4]: MCP Store → install **GitHub MCP** → paste a **PAT** (classic token, `repo` scope, short expiry) → configure to review available tools → prompts like *"Create a GitHub issue for…"*, *"Work on GitHub issue #N"*; **Playwright MCP** to drive browser E2E tests.

**[Mine] generic config sketch** (the *shape* most MCP clients use; Devin's own file syntax is ⚠ UNVERIFIED — use Customize → MCPs UI):
```json
{ "mcpServers": {
    "deepwiki": { "url": "https://mcp.deepwiki.com/mcp" },
    "loan-db":  { "command": "npx", "args": ["-y", "some-postgres-mcp"], "env": { "DATABASE_URL": "$LOAN_DB_RO_URL" } }
} }
```
## 6.3 MCP security
- Use an **MCP allowlist inside a Security Profile** to restrict which servers sessions may use (managed separately from network policy). [PPT s141, s223]
- Devin-MCP **read-only** option: sessions can read Devin resources but can't create sessions or modify resources.
- **Read-only DB credentials** for data MCPs; short-lived tokens; never put tokens in prompts/code (use Secrets).
- Treat third-party MCP servers like third-party code: review, pin, allowlist.

## 6.4 Native integrations
| Integration | What you get |
|---|---|
| **GitHub** (also GitLab, Bitbucket, Azure DevOps) | Repos, branches, PRs, review comments, CI. Devin works on **its own branches**, opens PRs, answers review comments; **never pushes to main**; honours branch protection; **merging is human** [PPT D2 s69] |
| **Slack** | Tag Devin in a thread; `!ultra`, `!fast`, `!windows`, `!outpost <name>`; automations on messages/reactions; results/recordings posted back [Notes-103], [PPT] |
| **Microsoft Teams** | Same patterns; private sessions, group chats, one-tap answers, network-access approvals via cards (Sep–Oct 2026) |
| **Jira** | **Native Jira agent** (30 Sep 2026): assign/mention Devin; progress in Jira's agent panel. Also tickets as context. |
| **Linear** | Automations: issue created / label / status / assigned; `/devin` on a ticket |
| **PagerDuty, Datadog, Sentry** | Webhook/automation triggers; Oncall responders |
| Artifact stores | Artifactory, CodeArtifact, Azure Artifacts |
| Cloud auth | OIDC keyless access (AWS, GCP, Vault) |

**GitHub org handshake** [PPT s68–70]: (1) **GitHub org admin authorises** the connection; (2) **Devin Enterprise admin** grants repo permissions per Devin Org (all/selective); (3) repos appear only after grant; **Devin Org admin enables repos**; (4) members work in org's grants. Use `/devin <prompt>` or `/devin review` in a PR comment (GitHub).
**GitLab:** supported SCM (self-hosted GitLab needs IP allowlisting or a dedicated model). Details beyond that are not in your sources.

---
# PART 7 — DEVIN AUTOMATION

## 7.1 Devin API
```bash
# Create a session                         [PPT D6 s154]
curl -X POST https://api.devin.ai/v1/sessions \
  -H "Authorization: Bearer $DEVIN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Fix the flaky export test", "max_acu_limit": 5}'
# Poll status and read structured output
curl https://api.devin.ai/v1/sessions/$SESSION_ID -H "Authorization: Bearer $DEVIN_API_KEY"
```
- **Auth:** API key (create on the *API keys* page) as `Authorization: Bearer`. Keep in a secret (`DEVIN_API_KEY`). Service-user sessions can't use Local Hands.
- **Shape each run:** `max_acu_limit`, **secrets**, **skills** (older decks say playbooks), structured-output schema, repos.
- **Monitor:** poll until finished or needs input; pull **structured JSON** into pipelines. Session size/ACU visible in Insights.
- **v1/v2/v3:** deck example uses `/v1`; the comparison slide says "REST API v3: sessions, reviews, schedules". **Check API reference + API release notes; pin integrations to the version you tested.** ⚠ UNVERIFIED
- Other APIs mentioned: **Code Scans API** (start, poll, read findings; non-security needs `profile_id`), **Outposts API**, guardrail-violations API, usage/analytics.

**[Mine] Python (Flask-style CI helper) sketch:**
**Use cases:** trigger from CI; "call the API from CI to block merges Devin can't validate"; nightly batch.

## 7.2 Automations (event-driven & scheduled)
Define the trigger once; Devin starts a session each time it fires; **the event payload is appended to the prompt.** [PPT s148–155]
| Trigger | Fires on | Use |
|---|---|---|
| **Slack** | message/reaction in a channel Devin was invited to | investigate bug in #bugs |
| **GitHub** | issue comment, PR opened/updated, PR review, CI check run, push | **auto-fix CI** (private repos only) |
| **Linear** | issue created/label/status/priority/assigned | triage, implement |
| **Schedule** | recurring or one-time (cron or visual editor) | weekly summaries, dependency checks |
| **Webhook** | any system calling a unique HTTPS endpoint | PagerDuty, Datadog, Sentry |

Multiple triggers on one automation = **OR**. **Mechanics:** trigger fires → conditions checked (e.g. `/devin` prefix, "not in" Slack channels) + **invocation limits** → session starts (or messages an existing one) → result delivered (Slack, PR, JSON). Scheduled runs keep **state** via their own notes.
**Preflight checks** (30 Sep 2026): step between trigger and actions — **LLM filter** (plain-language description; skips noise) or **script** (Python/Node/Bash; can call services, keep state, start one session per new item — rolling out). ⚠ **Run now bypasses Preflight.** [PPT s156]
**Best practice:** narrow triggers (label/keyword/repo), **invocation limits**, review *Past Sessions* tab, pair automations that read **untrusted input (Slack/webhooks)** with a **network policy**, start with one trigger and a narrow prompt. Don't wire every event; no unlimited auto-retries; no set-and-forget. Automations don't remove human review.
**Ideas:** CI fails → fix and push to the same branch · Monday 9am: summarise merged PRs · `/devin` on a Linear ticket · Friday dependency PR · nightly lint-fix report · on every PR opened, review risks.
**[Mine] Automation spec (write-up, UI-driven):** *Trigger:* GitHub – check run failed on repo `loan-service`. *Preflight (LLM filter):* "Only failures in `./mvnw verify`, not flaky infra." *Prompt:* "Fix the failing test on the same branch; do not weaken assertions; run `./mvnw -B verify`; push." *Limits:* max 3 invocations/PR; ACU cap; network profile `loan-restricted`.

## 7.3 Secrets, cookies, browser authentication
See §4.5 for secrets. **Browser auth — log in once** [PPT s159]: sign in manually in Devin's **Interactive Browser** → tell Devin *"save the browser profile"* (zips cookies, localStorage, Chrome profile data) → approve the proposed org-level `initialize` blueprint step *Initialize browser profile* → new sessions start logged in. **Org-level and shared:** anyone in the org can start sessions with those logins; saved passwords excluded; re-save when cookies expire.

## 7.4 Devin Oncall (GA 19 Oct 2026)
A **responder** watches a source (Slack/Teams alert channel, PagerDuty, `#eng-bugs`) and has Devin **investigate each new event** before humans dig in. Flow: Source → Responder (once per service) → **Group** repeated events → Investigate (logs, code, recent changes) → Hand back (notes on incident/thread; optional fix PR). Give the responder the **runbook as a Skill**. **Start with notes only; earn fix PRs after ~10 good investigations.** Legacy **Auto-triage** → migrate (inventory → map → pilot a week → cut over). [PPT s161–162]
```text
#loan-alerts (PagerDuty: LoanAPI-5xx) → Responder "loan-api oncall"
 Investigate new 5xx spikes on /loans/apply. Check last 24h of deploys and logs, find the failing code path,
 post findings to the incident. If the fix is < 50 lines, open a PR and tag @loan-api-owners.
```
## 7.5 DANA — Data Analyst agent
**D**ata **ANA**lyst: Devin tuned for querying databases, analysing data, charts. Connect DB via **MCP (read-only role)** → agent picker → **Mode → Data** → ask (metric, time range, grain, filters) → get SQL + summary + chart → **check**: open the SQL, recompute one number by hand. Prompt tips: define the metric ("approved" = APPROVED or DISBURSED), explicit dates/time zone, name the table, ask for SQL, read-only creds. [PPT s163]

## 7.6 Managed Devins
A **coordinator** Devin splits a large task and delegates to **child "managed" Devins**, each in its **own isolated VM**; coordinator scopes, monitors, resolves conflicts, compiles results. Abilities: start children (prompt, skills, tags, **ACU limits**), message them, monitor ACU per child, **sleep/terminate**, schedule messages to itself. Needs permission **`UseDevinExpert`** (included in `org_member`, `org_admin`). Child sessions inherit the parent's **security profile**. [PPT D6 s164–166]
```text
Analyze our codebase for all files using the legacy REST client. Group them into independent work packages
that won't conflict, then start a parallel Devin session for each package to migrate to the new GraphQL client.
Use the "REST to GraphQL Migration" skill for each session.
```
```text
Run the test coverage report, find the 8 modules below 50% coverage, and start a parallel Devin session for
each module using our test-writing skill. Open a separate PR for each.
```
**[Mine] Java version:** "List every module in `loan-platform` still on Java 8. Group into non-conflicting packages (one Maven module each). Start one child session per package using skill `/java-modernization:java8-to-21`, each with `max ACU 8`, one PR per package. Report a table: package, PR, tests, ACUs."
**Rule:** start single-session; fan out **only after one package succeeded end to end**; review batches before launch.
## 7.7 Dynamic Workflows
A **deterministic Python script** orchestrates agents: which run, in what order, with prompts built from earlier **structured (JSON) results**. Every call is recorded → **observable and resumable** (finished agents replay). [PPT s167]
| | Managed Devins | Dynamic Workflows |
|---|---|---|
| Orchestrator | Coordinator session (judgement) | Python script (deterministic) |
| Next prompt | Written by coordinator | Built from structured results |
| Restart | Coordinator re-plans | Resumes; finished agents replay |
| Best for | Exploratory, uneven work | Repeatable fan-out, staged pipelines |
**Choose code when the shape of work is known in advance; a coordinator when it isn't.** Example prompt: *"Write and run a dynamic workflow: list every module in a lab repo, run one agent per module to find missing input validation (structured JSON out), then one agent merging into a single report and opening one PR per module."*

## 7.8 Orchestration patterns [PPT s147], [Notes-F]
**Single session** (bug fix) · **Plan → handoff** (feature with design choices) · **Fan-out/fan-in** (migrations, bulk tests) · **Event-driven** (CI failure, new ticket) · **Scheduled sweep** (weekly deps). *Each adds coordination cost — pick the simplest that fits.* Foundation notes name: single agent, **parent–child** (parent plans/splits; children get own VM + branch; failures isolated), **event-driven**, **scheduled**.

**Quick revision (Part 7):** API = create/poll/structured JSON with `max_acu_limit`; Automations = trigger+preflight+limits; Oncall = alert investigator; DANA = data; Managed Devins = judgement-based fan-out; Dynamic Workflows = script-based fan-out.

---
# PART 8 — TESTING AND CODE REVIEW

## 8.1 Devin as QA engineer [PPT D7 s173–182]
Reads code + requirements to decide what to test. Full-stack: backend unit → frontend UI scripts.
- **Functional tests in plain English** (documentation + baseline for automation): e.g. *Login scenario:* open homepage → go to Login → enter valid creds → Submit → verify redirect to dashboard.
- **Unit tests (pytest)**, e.g. Arrange/Act/Assert:
- **Selenium** WebDriver for cross-browser UI; **Playwright**: *headed* (visible, debugging) vs *headless* (CI/Docker/GitHub Actions; Devin defaults to headless in CI).
```ts
// tests/checkout.spec.ts
import { test, expect } from '@playwright/test';
test('guest can check out', async ({ page }) => {
  await page.goto('/cart');
  await page.getByRole('button', { name: 'Checkout' }).click();
  await page.getByLabel('Email').fill('guest@example.com');
  await page.getByRole('button', { name: 'Pay' }).click();
  await expect(page.getByText('Order confirmed')).toBeVisible();
});
// local: npx playwright test --headed      CI: npx playwright test
```
- **Continuous testing loop:** code push → CI runs unit/Selenium/Playwright → **on failure Devin reads the stack trace and proposes a fix PR** → human reviews with Devin Review and merges. (Shortens red-build → reviewed PR.)
- **Computer Use + recordings:** Devin opens PR → runs the app → drives GUI on its VM desktop (web, iOS Simulator, Android emulator) → **records video** (annotated, auto-zoomed, idle cut) → attach to PR/Slack. *Good recordings:* one primary flow, creds from Secrets, paired with CI results, <2 min. Not a substitute for the suite. On Outposts, recording needs `ffmpeg`, browser tools need Chrome/Chromium, Computer Use needs a display.
- **Windsurf-era testing workflow** [HTML s2]: plan tests in Chat mode first; unit + integration/component (Vitest/Jest + RTL) + E2E (Playwright); update `.gitignore` before committing test artifacts; **commit often as restore points**.
**[Mine] Java/Spring test prompt:** "In loan-service, add JUnit 5 + Mockito unit tests for `EmiCalculator` covering zero interest, rounding (HALF_UP, 2 dp) and max tenure; do not modify production code; verify with `./mvnw -B test -Dtest=EmiCalculatorTest`; paste the summary; one PR. Stop when green or blocked."

## 8.2 Devin Review [Notes-101 L5], [PPT D7 s183–188]
**Why:** as agents write more code, review is the bottleneck. Devin Review = AI reviewer on every PR that **runs your code**, is **separate from sessions** (so reviewing a Devin-authored PR is a genuine second opinion) and **reads the whole codebase**, not just the diff.
**Features:** smart diff grouping · copy/move detection · **bug catcher by confidence** · **security scanning** (CWE class + severity; blocking by default; narrative + fix) · codebase-aware chat · PR actions (merge/close/draft/auto-merge).
**Reading a review:** Findings Summary (Severe vs Non-severe) → *Read Explanation* per file → *Mark as Viewed* → *Finish Update*. **Four moves on a finding:** *Prompt for Agents* (paste into a session) · *Copy Bug* (Linear/Jira/Slack) · *Ask Devin* (challenge) · **Autofix** (off until an org admin enables).
**Auto-review triggers:** PR opened (non-draft), new commits pushed, draft→ready, enrolled user added as reviewer/assignee. **Modes:** *Auto review* (default), *On PR creation*, *Manual*. Self-enroll in *Settings > Preferences*. Most permissive mode wins if repo and user differ.
**Instruction files read:** `**/REVIEW.md`, `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `.cursorrules`, `.windsurfrules`, `.cursor/rules`, `*.mdc`, `.coderabbit.yaml`, `greptile.json` (files inside `.agents/.devin/.cursor/.github` scope to their parent dir). Add glob patterns in *Settings > Review > Review Rules*.
```markdown
# REVIEW.md
## Critical Areas
- Changes to src/auth/ need security review
- Check migrations for backward compatibility
## Conventions
- APIs need input validation + error handling
- No `any` types on public functions
## Ignore
- src/generated/** — auto-generated, skip
- Lock files unless deps changed
## Performance
- Flag DB queries inside loops (N+1)
```
**PR loop:** **Auto-Fix** (responds to review comments, fixes bugs, iterates on CI) · **bot-comment allowlist** (CI, scanners, SonarQube/Codacy, Copilot review) · `/devin <prompt>` & `/devin review` in PR comments · **Autoapprover (Beta)** — approves reviewed commit or leaves to human using rubric *intent, code quality, incident risk*; never merges but an approval can satisfy branch rules → **start narrow**. **FDE default:** Auto-Fix on, allowlist trusted bots only, Autoapprover only for a narrow audited class.
**Principle:** **Review is a first pass, never the last word.** Humans own architecture, business-critical logic, security/compliance sign-off and **the merge**.
Widening: Bitbucket Cloud/DC, composable triggers, Devin fixes its own PR's findings first; ADO/Bitbucket PR comments route back to owning session.
**Review a PR prompt:** "Review this pull request as an independent reviewer. Cite file and line for every concern, and mark anything uncertain as an assumption." [PPT s207]

## 8.3 Stacked PRs [PPT s189–192]
Split a big change into an **ordered series** that land together bottom-up (e.g. PR1 schema → PR2 service → PR3 UI). Bottom PR targets `main`; each other PR's base = head of the PR below; each shows only its own diff; merging a PR merges all below atomically; GitHub retargets. Devin stays attached (resolves conflicts quietly, watches CI per layer, tracks readiness). Direct in plain language: **split / extend / check status / unstack**. **Limits:** GitHub.com only (not GHES/GitLab/Bitbucket/ADO); **2–100 PRs**; use **stack merge**, not GitHub's normal merge. Devin stacks only when *intentionally* splitting.

## 8.4 Code scans & Security 2.0
**Code scan** = a Devin session that reads repos, reports findings, can fix via PRs. `/scan find N+1 queries in @acme/api` → setup card (type + repos + guidance) → **Start scan** → **Findings tab** (Unassigned / Assigned / PR open; *Assign to Devin* → fix PR, or *Dismiss*; pause/resume/kill). Needs **Use code scans** permission (*Manage code scans* to pause/kill). Non-security scans run unattended + Slack summary. **Incremental** scans of new commits; automations (schedule/event; "code scan agent type"); Code Scans API; SARIF export; up to **1,000 repos per scan**; *Chat with Findings*. [PPT s209–212, s268]
**Types:** Performance · Database queries · Test coverage · Dead code · Code quality · Cleanup · Telemetry · Accessibility (WCAG) · Compliance · Migration docs · Custom · **Security** (use Security 2.0). Humans review every fix PR.
**Security 2.0 (security *by* Devin):** Scan → **Prove** exploitable at runtime (cuts noise) → Fix → open PR. Interactive mode pauses for a threat-model review. [PPT s222]
## 8.5 Human review & the evidence pack
Definition of Done = **evidence**: passing tests + recording + Devin Review findings resolved + human approval. Reviewers read the **recording and the diff**, not just the summary ("evidence over assertion"). Anti-pattern: *merging because the summary sounds right.*

---

# PART 9 — ACU AND COST OPTIMIZATION

## 9.1 What is an ACU?
**ACU = Agent Compute Unit**, the unit measuring Devin work. It reflects **work done**, not session age: planning, context gathering, editing, terminal commands, browsing, tools/integrations, VM compute time, network bandwidth. [Notes-103 L1]
**Little or no ACU when:** waiting for your reply, sleeping on inactivity, waiting for tests/CI, cloning repos, basic repo setup, idle overnight.
> *Scenario A:* 20 min of work then sleeps overnight → pay only the work. *Scenario B:* 3 h of retries/rework → much higher. **Session shape > session age.**
No rates/pricing in your course by design — use official docs (self-serve plans are usage-based; Enterprise billed in ACUs under the order form). [PPT s29 notes]

## 9.2 Four cost drivers [Notes-103] ↔ four levers [PPT D7 s194]
| Drivers (notes) | Levers (deck) |
|---|---|
| 1 **Task complexity** | Thinking (how much reasoning) |
| 2 **Prompt specificity** (vague ⇒ guessing/trial-and-error) | Machine time (cloud runs a real computer) |
| 3 **Session length** | Mode (faster/smarter cost more per step) |
| 4 **Back-and-forth frequency** (every correction re-triggers searches/edits/validation) | Parallelism (multiplies everything, incl. waste) |
**Waste sources:** unscoped work (biggest), drifting long sessions, re-explaining unwritten conventions, rediscovering setup, parallel sessions nobody can review. **"Most overspend is a scoping problem wearing a cost problem's clothes."**

## 9.3 Modes (switchable mid-session via the *Agent toggle*; Slack `!ultra`, `!fast`)
| Mode | Use | Cost note |
|---|---|---|
| **Lite** | Tiny, low-risk: text/config/rename/docs | Cheapest per session |
| **Fast** | Small, well-scoped, easy to verify; urgent | ~2x speed, **several times the cost**; never for exploration |
| **Normal / Default** | Most dev work: features, refactors, normal debugging | Balanced — **should be your default** |
| **Ultra** | Hard debugging, big refactors, high-stakes, multi-service | Most expensive per unit; for what cheaper modes failed |
| **Fusion** | Long mixed work: repetitive + some hard reasoning | Frontier lead + cheap sidekicks; vendor-reported savings |
Local (CLI/Desktop) bills mainly *thinking* (no cloud machine). Mode availability depends on org: *Settings → Devin → Agent Capabilities* (admin); absent = enterprise provisioning first. **Anti-pattern: never upgrade a mode to fix a bad prompt — prompt quality first.** Use **different modes in parallel** (docs→Lite, feature→Default, prod incident→Ultra). Selection questions: tiny & low-risk → Lite; small & easy to verify → Fast; normal → Default; complex/high-stakes → Ultra.

## 9.4 Session size, one task one session [Notes-103 L2]
Every session gets **XS/S/M/L/XL** from **ACU consumption *or* message count — whichever is larger**. **Aim XS–M; L/XL = smell** (too big task, or trouble) — like a 1000-line PR.
- **Split, don't stretch:** "fix login bug" then "also logging", "add tests", "refactor auth" → 4 separate sessions (run in parallel; failure containment: only the failed one re-runs).
- **Cheap before expensive:** DeepWiki → Ask → Plan → *then* execute. *Spend pennies on planning, dollars on execution.*
- **Steer vs kill-and-relaunch:** *Steer* for one small miss ("use `UserService` not `AuthService`"). *Kill & relaunch* when scope/requirements/architecture changed or the prompt was incomplete — **5 major corrections > 1 clean relaunch** in cost.
- **Frontload, don't drip-feed:** put Context, Requirements, Constraints, Success criteria, References, Files, Skills in message #1. *Everything you say in message #8 probably belonged in message #1.*

## 9.5 Session Insights, My Analytics, Coach, Blockers
- **My Analytics** (*Settings → My Analytics*, needs *Personal Analytics* enabled by enterprise) = account-level "where did my usage go?" (cross-org). **Session Insights** (open completed session → **⋯ → Session Insights**, or session-size chip; *Generate Analysis*; **no extra cost**) = per-session "why did it cost this?"
- **4 metrics:** ACU usage (spikes ⇒ retries/dead ends/broad scope/env) · User messages (many ⇒ weak brief/drip-feed) · Session size · **Category** (wrong category ⇒ ambiguous prompt).
- **3 tabs:** **Issue Timeline** (retry loops) · **Actionable Feedback** (**Improved Prompt** + **Action Items** like missing env vars/tools/docs; *Start New Session* = kill-and-relaunch) · **Knowledge Usage** (which rules/skills/wiki helped or misled → keep, fix or delete).
- **Diagnostics:** High ACU + few messages ⇒ **scoping problem**; low ACU + many messages ⇒ **drip-feeding**; wrong category ⇒ ambiguous prompt; repeated issues ⇒ retry loop; misleading knowledge ⇒ update/delete; **repeated improved prompt ⇒ make a skill**.
- **Devin Coach** (Enterprise): checks prompts **before send**; flags *plan before implementing*, *non-work usage*, *heavyweight mode for small task* (→ switch), *unrelated follow-up* (→ new session), *parallelizable prompt* (→ child sessions). Precheck: Warning only (default) / Warning+confirmation / Off. **Coach analytics** (30-day trends; personal view in My analytics). **Blockers**: runtime issues grouped (permissions, blocked network, broken env) so one fix unblocks many sessions.
- **Usage limits:** per-user monthly ACU limits via *usage tiers* (IdP group mappings, overrides, additional requests); org ACU limits (new work blocked at limit); API `max_acu_limit`; org-group limits. **Coach guides behaviour, usage policies enforce** — use both.

## 9.6 Cost-optimised prompt (expensive vs cheap) [PPT s196]
- ❌ "Improve test coverage in the orders service and fix anything you find." (explores everything, 12 modules, no done, 3 parallel duplicates)
- ✅ "Raise line coverage of `services/orders/pricing.ts` to 80%. Do not modify production code. Use the existing style in `pricing.test.ts`. Verify with `npm test -- --coverage` and paste the summary. **Stop when 80% is reached or you are blocked.**" → a boundary + verification command + **stop condition**.
Name your **stop conditions** in the brief — without one a session keeps looking for work.

## 9.7 Common ACU wastage patterns (checklist)
☐ vague prompt ☐ many tasks in one session ☐ drip-fed requirements ☐ repeated corrections instead of relaunch ☐ bigger mode to compensate bad prompt ☐ Fast mode for exploration ☐ no snapshot/blueprint (reinstalling tools) ☐ conventions retyped (no rules/skills) ☐ L/XL sessions ignored ☐ parallel sessions with no reviewer capacity ☐ stale/misleading skills ☐ automations with no invocation limit.

## 9.8 Evaluate like an architect — golden tasks [PPT s200]
10–20 **real closed tickets** with known good solutions; re-run after every harness change; score *merged as-is / merged with edits / rejected*; revert harness changes that lower the score. **Metrics:** PR merge rate · **ACUs per merged PR** · rework rate (human commits after Devin) · cycle time · evidence completeness. Vendor context: 67% of Devin PRs merged (2025) vs 34% a year earlier — use only as context.

**Quick revision (Part 9):** ACU = work not time · scope + stop condition · one task/session · aim XS–M · steer small, relaunch big · Default mode by default · Insights/Coach/Analytics close the loop.

---
# PART 10 — SECURITY AND GOVERNANCE

## 10.1 One name, two meanings (the #1 confusion) [PPT D8 s219]
| | **Security OF Devin** | **Security BY Devin** |
|---|---|---|
| Idea | Trust the platform: make Devin safe to run in your SDLC | Devin works as a member of your security team |
| Examples | SOC 2 Type II (since 2024), encryption in transit/at rest, **code not used for training by default**, isolation, SSO, RBAC, guardrails, profiles, audit logs | Scan code for vulnerabilities, **prove exploitability**, write fix, open PR (**Security 2.0 / Security Swarm**) |
Always ask: *which one is this conversation about?*

## 10.2 AI Guardrails [PPT s221]
Enterprise feature (*Settings → Guardrails*, presets, an action each). Screens **initial messages, follow-ups and PR comments** for prompt injection, data exfiltration and policy violations **before Devin processes them**. **Four escalating actions — start soft, tighten:**
1 `log_only` (record) → 2 `warn_user` (banner) → 3 `block_message` → 4 `kill_session` (critical). Events appear in the audit log as `ai_guardrail_violation`; retrieve via the **guardrail violations API** (links to session).

## 10.3 Security profiles [PPT s223–224]
A **named, reusable bundle of restrictions** applied across sessions (child sessions inherit the parent's):
1 **Network policy** — allowlist of hostnames (wildcards) + CIDR; everything else blocked, Devin asks when blocked · 2 **MCP allowlist** (separate) · 3 **Devin MCP read-only** · 4 **Git access level** — *Read-only* (clone/fetch) vs *Full* (push branches, open PRs) · 5 **Remove GitHub CLI token** (no direct GH API calls).
**Binding order (broad → specific; most specific wins unless mandatory):** Enterprise default → Org default → Automations default → Automation → Session. At each level: *Inherit* (default) / *Pin a profile* / *No profile* (opt out, unless a mandatory one is above).
**Recommended vs Mandatory:** recommended = replaceable default; **mandatory = a floor** — opt-outs ignored; lower selections can only tighten (allowlists **intersect**, git takes the **minimum**). Permission: *Manage security profiles*. Changes reach running sessions at next wake.
**Network policy enforcement:** automation policy only **narrows** (intersected with profile). **Devin-managed VM:** Devin enforces. **Outpost worker:** Devin installs **no firewall rules**; policy is published as `spec.network_policy` and *your operator enforces it* (egress proxy / K8s NetworkPolicy / firewall). **Untrusted input (Slack/webhook) + no network policy = first thing a security review flags.**

## 10.4 Governance: least privilege, RBAC, audit [PPT s226–230]
Governance = controls to **direct, constrain, audit and attribute** everything a Devin agent does (also a real place: *Enterprise Settings → Governance*). Principles: **least privilege · auditability · scale with safety.**
- **Identity:** SSO (SAML/OIDC; Okta, Entra ID), **SCIM**, IdP group sync → auto role assignment.
- **RBAC:** built-in Enterprise Admin / Org Admin / Member; **custom roles** with fine permissions (e.g. *Manage security profiles*, *Use Devin CLI*, *Use code scans*, `UseDevinExpert`); org-level scoping; session-scoped repo access. Example: Day-4 lab uses **Read-Only role**.
- **Isolation/network:** sandbox per session; **IP access lists**; VPN support; customer-managed keys (AWS KMS).
- **Secrets:** at org/enterprise level, never in code/logs. **Audit logs** for user + agent actions; guardrail violation tracking.
- **Cost governance:** usage policies (per-user monthly ACU tiers), personal analytics, org/org-group ACU limits.
- **Attribution filtering:** screens Devin-generated code **against public repositories**, blocks matches before writing to your codebase (license/IP safety).
- **Delivery gates:** Devin follows branch protection, lint/tests/builds, PR review gates, Devin Review on every PR; **never pushes to main**; environment promotion via blueprint hierarchy; skills standardise work; AGENTS.md/rules for standards.

## 10.5 Human-in-the-loop — autonomy set gate by gate [PPT D4 s107]
| Gate | Control | Owner |
|---|---|---|
| 1 Plan | Ask/Plan mode; human approves plan before Agent | Engineer |
| 2 Act | Local/CLI prompt on writes+shell in Normal mode; credentials & destructive commands **always ask** | Engineer |
| 3 Steer | Message mid-session or take over in Devin's IDE | Engineer |
| 4 Merge | Humans review & merge; Autoapprover only by narrow rule | Reviewer |
| 5 Spend | User/org ACU limits, usage policies | Admin |
**Start strict; relax a gate only with evidence.**

## 10.6 Secure development workflow checklist `[Mine, synthesised]`
☐ Read-only git/profile for exploration sessions ☐ Network + MCP allowlists for automations on untrusted input ☐ Secrets via `$VARS`, never prompts ☐ Hook blocks pushes to main / prod config edits ☐ `REVIEW.md` flags `src/auth/` ☐ Devin Review security findings treated as blocking ☐ Security 2.0 scan scheduled ☐ Mandatory security profile at enterprise ☐ Audit-log/guardrail API reviewed ☐ Local Hands only for trusted tasks ☐ Outposts hosts dedicated & recycled.

---

# PART 11 — DEVIN DEPLOYMENT

## 11.1 Brain vs Devbox [PPT D8 s231]
**Your deployment choice changes where code executes, not where Devin's reasoning runs.** The Brain (stateless, plans, calls models) is always in Cognition's cloud; the Devbox (shell, browser, editor, repo access) location depends on the model.

## 11.2 Deployment options compared [PPT s232]
| Model | Brain | Devbox | Network | Best for |
|---|---|---|---|---|
| **Enterprise Cloud** | Cognition | Multi-tenant cloud, isolated machine/session | Public / IP allowlist | Fastest setup; public or allowlistable repos/registries |
| **Customer Dedicated** | Cognition | **Single-tenant VPC** hosted by Cognition, auto-scaling | **AWS PrivateLink or IPSec**; supports **MFA VPN**/OpenVPN | Private networks (e.g. GHES, self-hosted GitLab, Artifactory) |
| **Enterprise Assured** | Cognition | Dedicated + **customer-managed keys (CMK)** | As Dedicated | Control of encryption keys |
| **Devin Outposts** | Cognition | **Machines you operate** (VM, container, K8s, Mac mini) | Outbound HTTPS from workers | Custom hardware, execution next to internal services |
Also: **Federal/FedRAMP** option; **Dedicated SaaS** used by some Infosys clients. Enterprise Cloud suits most orgs.

## 11.3 Network requirements checklist [PPT s233]
Devbox must reach source control (GitHub/GitLab/Bitbucket/ADO), artifact stores, other dev tools; internet strongly recommended. **MFA VPNs are not compatible with Enterprise Cloud** → use Customer Dedicated. Self-hosted GHES/GitLab/Artifactory → IP allowlisting or a dedicated model. User workstations must reach `*.devinapps.com` on HTTPS/443 for IDE/Desktop viewers. **Devin does not support third-party LLM API keys.** Confirm with your account team before committing.

## 11.4 Devin Outposts [PPT s234–238]
**Planning/inference stay in Cognition cloud; execution moves to your machines.** An **outpost** = a named queue of sessions (e.g. `gpu-h200`, `dev-boxes`) appearing as a machine option beside Ubuntu/Windows; each machine serving it is a **worker**; worker opens an **outbound HTTPS** connection, claims a waiting session and runs every command/file edit/repo operation locally. **N workers = N concurrent sessions** (extras wait). **No inbound ports, public IPs or VPN tunnels needed.**
```bash
devin worker start --outpost=gpu-h200        # any machine with the Devin CLI becomes a worker
@Devin !outpost gpu-h200 profile the training loop and fix the slowest kernel     # Slack
```
Start on an outpost: *Devin Cloud → Configuration → Virtual environment → pick outpost*; Slack `!outpost <name>` (alone to list); admins can make one the org default (*Settings → Devin → Default platform*).
**Scaling:** long-lived workers (simplest) → **Outposts API** orchestrator (fresh VM/container per session) → open-source **`devin-outpost-k8s`** operator → partner platforms (Namespace macOS/Apple silicon; Modal; NVIDIA OpenShell/Brev; Daytona; E2B; Cloudflare).
**You own:** `git` on PATH (required), `ffmpeg` (recording), Chrome/Chromium (browser/Computer Use), a display e.g. Xvfb (Computer Use); provisioning, isolation, patching, monitoring; passwordless `sudo` **only** on dedicated recycled machines; limit network/filesystem before touching production. **Availability:** Pro, Max, Teams; off by default on Dedicated Tenant (account team enables) — Cognition recommends Dedicated Tenant for security-conscious customers. Moves **infra + security responsibility** to you.

## 11.5 Cloud VM vs Outpost worker
| | Cloud VM | Outpost worker |
|---|---|---|
| Machine | Cognition-managed | Yours |
| Env | Blueprint + snapshot | You install deps |
| Network policy | Devin enforces | Operator enforces |
| Default for | Most repos | Code/tools that can't leave the client, special hardware |

## 11.6 Limitations (collected)
No BYO LLM keys · MFA VPN ≠ Enterprise Cloud · Outposts = your security burden · stacked PRs GitHub.com only · Local Hands unavailable in security-profile/automation/service-user sessions · `--sandbox` not on Windows · CLI lacks Playbooks/Secrets (as of deck) · enterprise DeepWiki runs at low effort · memory not read by automations · some features beta/rolling out by plan → **check your tenant**.

---

# PART 12 — SOFTWARE MODERNIZATION WITH DEVIN (E2E journey, Day 9)

**Principle:** *Four stages, one thread — each stage produces evidence the next can trust.* A migration is **not done when code compiles; it's done when evidence says behaviour matches.** [PPT D9 s246–260]

```
Legacy ──► 1 Reverse Engineering ──► 2 Target-State Design ──► (build slice by slice) ──► 3 Validation ──► 4 Target Documentation
              as-is baseline          design pack + slice plan     Agent / Managed Devins     evidence pack      handover docs
```

## 12.1 Reverse engineering (understand first, change nothing)
**Recover:** architecture & layers/entry points · **business rules** (validations, calculations, state changes) as a reviewable **rule catalogue** · data model & flows (tables, files, **copybook layouts**) · integration points (APIs, queues, batch, file interfaces) · dependencies/EOL risk · risk hotspots.
**Workflow:** 1 **Index & map** (DeepWiki; steer large repos with `wiki.json`) → 2 **Ask targeted questions** (check citations) → 3 **Extract in parallel** (one session per work package; read-only) → 4 **Review with SMEs** → reviewed catalogue = baseline for design & validation. A **Migration docs** code scan can document end-to-end flows. Field example: ~**12,500 business rules** extracted from 15.5M LOC, SME-validated (Liberty Mutual, per Infosys COE slide).
**Prompts (seven-part style)**
```text
Business-rule catalogue: List every business rule in <module>. Change no code. Output a table with rule ID,
plain-English description, file and line, inputs and outputs. Mark anything you are unsure about as an assumption.

Flow trace: Trace <transaction> from the entry point to the database writes. Name each file and function, include batch
jobs and external calls, and give a Mermaid sequence diagram.

Dependency & risk map: List external libraries, shared includes and integration points, and which modules use each.
Rank the five riskiest areas to change and explain why, citing source files.
```
## 12.2 Target-state design
Decide target (language/framework/platform; monolith vs services; security/perf/ops goals — **architects decide and record**); **map legacy → target** per module, carry rules across rule-by-rule, flag orphan rules, note data migration/integration changes; **plan slices** (reviewable & revertible; understand first, then one module at a time; behaviour-preserving separate from behaviour change; one goal + one verify command each; migration behind a flag, never hard cutover). **Design pack:** target diagram + components · mapping matrix · slice plan with verify commands · decision log · risks/open questions. Plan in **Ask mode**, review, **send to Agent**; a skill turns a successful slice into a repeatable procedure; Managed Devins run independent slices in parallel.
**Illustrative mapping of the Day-4 lab repos** (confirm real target with architecture owner):
| Legacy | Target option | Design focus |
|---|---|---|
| COBOL (`Cobol_modernisation`) | Java services e.g. Spring Boot | copybooks→data models; batch→scheduled services; rules preserved |
| Java 11 + Struts 2.3 (`digital_wallet_legacy`) | Spring Boot on current LTS JDK | Struts actions→REST controllers; rebuild views |
| JDK 8 + JBoss (`Credit-Risk-Loan-Management`) | Current LTS JDK, container-ready | server-managed config→externalised config; packaging |
| Legacy .NET (`Legacy_DotNET_BankingLoanManagementSystem`) | ASP.NET Core | framework APIs→supported equivalents; data access review |
| Angular (`Angular-to-NextJs`) | Next.js | components/routes→pages; API contracts unchanged |

## 12.3 Specific recipes `[Mine — illustrative]`
- **Java version migration (8/11 → 17/21):** Ask: list deprecated/removed APIs used (`javax.*`→`jakarta.*`, `sun.misc`, JAXB). Plan slices per Maven module. Verify per slice: `./mvnw -B verify`. Constraint: *no behaviour change; never weaken tests*.
- **Spring Boot 2 → 3:** slices: build/BOM → `javax`→`jakarta` → Spring Security config → Actuator/props → data layer. One PR each (consider **stacked PRs**). Skill `spring-boot-3-upgrade`; fan out per service with Managed Devins.
- **Monolith → services (Strangler Fig):** Ask Devin ranks controllers/modules by complexity; extract one bounded context per slice behind a facade/flag; parity-test legacy vs new. (Real example: .NET Framework→.NET Core used Strangler Fig, DeepWiki visibility, tests per PR.)
- **Dependency upgrades:** use the *safe dependency upgrade* prompt (§13.4).
- **Refactoring:** behaviour-preserving first (pure refactor PR), behaviour change separate.
- **Documentation generation:** DeepWiki regeneration + `AGENTS.md` + skills + blueprint `knowledge`.
## 12.4 Validation — prove behaviour is preserved
Layers: **characterization tests** (capture what legacy does today; baseline) → unit/integration (pytest, Jest, JUnit) → **parity checks** (same scenarios on both; compare field-by-field) → UI/E2E (Playwright/Selenium; Computer Use recordings).
**Loop:** define scenarios from the rule catalogue (happy, edge, error) → run on both → compare & **triage** each diff (*defect / accepted change / catalogue gap*) → fix in small PRs → rerun until parity report is clean. **Evidence pack:** test results + coverage, parity report (scenario, legacy result, target result, status), recordings, Devin Review findings. **Humans sign off:** business-critical logic, security/compliance, architecture, **merge and cut-over**.

## 12.5 Target documentation
Deliverable with an owner: architecture/design (diagrams, component & API specs, data model, decision log) · operations (build/run/test commands, config with secrets by name, runbooks, limitations) · traceability (rule catalogue → components, test-to-rule mapping, migration notes, open issues). **Test:** could a new joiner build, run and change it using only these docs? Keep alive: DeepWiki + `wiki.json`, AGENTS.md/rules, skills, blueprint knowledge; **update docs in the same PR as the change.**

## 12.6 Case studies (vendor-reported; use as pattern, not promise) [PPT D9 s258–259]
Nubank (ETL monolith, 8–12x faster, 20x cheaper — repetitive subtasks, subtask ~40→~10 min) · Fortune 500 COBOL (~73% lower cost; DeepWiki + skill refined per session) · .NET Framework→Core (months→weeks; Strangler Fig) · Jenkins→GitHub Actions (years→months; ~30 min/pipeline manually) · Litera (+40% coverage, 93% faster; "team of Devins") · Linktree (5 Devins, one per repo, same day) · HIL/SIL test generation (1–2 → 10–15/day) · Crossmint (#1 contributor by PRs). Infosys: AMEX Java/Spring Boot migration; Verizon brownfield Java; Liberty Mutual rules extraction; Citizens LoanIQ; APLL 20-day reverse-engineering POC.

---

# PART 13 — BEST PRACTICES

## 13.1 Effective prompting — three framings of one idea
| Notes 101 (4-part) | Day 1 deck (6-part) | Day 7 deck (**7-part brief**) |
|---|---|---|
| Context | Goal | **Context** |
| Steps/Instructions | Context | **Goal** |
| Success criteria | Constraints | **Scope** |
| References | Done when | **Constraints** |
| | Verify | **Procedure** |
| | Output | **Verification** |
| | | **Output** |
**Use the 7-part brief.** Test it: *Could a new joiner act on it without asking you? Could someone judge success without your opinion? Is there anything you'd be annoyed to see changed — if yes, say so.* The two people skip: **Verification** (exact command) and **Output** (PR/report/catalogue). Without verification you get *confidence instead of proof.*
> **Golden rule:** 5 min writing a good prompt saves 1 h of back-and-forth. **Lean prompts + rich context layer > mega prompts.** Don't repeat always-true instructions (put them in rules/skills/wiki). One task per session.

**Weak vs strong** [PPT s204]
- ❌ *"Fix the export bug and clean up the code a bit."*
- ✅ *Context: orders service, Node API; CSV export added last sprint. Goal: cancelled orders appear in the export. Scope: services/export only. Constraints: no DB schema or public API change. Procedure: reproduce with a failing test first, then fix. Verification: `npm test -- export`, paste output before/after. Output: one PR listing what changed.*
**Prompt template (Java / Spring Boot) `[Mine]`**
```text
Context: loan-service (Java 21, Spring Boot 3, Maven). POST /loans/apply returns 500 when tenure = 0 (ticket LOAN-482).
Goal: tenure 0 returns HTTP 400 with the existing ErrorResponse JSON; valid requests unchanged.
Scope: src/main/java/.../loan/web and .../loan/service only. See DeepWiki page "Loan origination flow".
Constraints: no DB schema or public contract changes; BigDecimal for money; follow skill /run-tests.
Procedure: reproduce with a failing @WebMvcTest first, then fix, then run the full suite.
Verification: ./mvnw -B verify — paste the summary before and after.
Output: one PR "fix: reject zero tenure (LOAN-482)" with a short root-cause note. Stop when green or blocked.
```
**Bounded bug fix / dependency upgrade / independent review** prompts: see slide-207 templates — (bug) Context·Goal·Scope·Constraints·Procedure(reproduce first)·Verification·Output; (upgrade) read changelog → upgrade only that package → run full suite → fix failures one at a time; "never weaken a test to pass".
**Be opinionated** ("add composite index on `(order_id, product_id)`", not "improve DB performance"); **give references** (files to mimic, doc links, Figma via MCP).

## 13.2 Definition of Ready / Done
- **DoR** (before delegating): outcome, acceptance criteria, repo, constraints, a verification command, references, stop condition. *Anti-pattern:* "Fix the login bug" with no repro.
- **DoD** is **evidence**: tests pass · recording of the flow · Devin Review findings resolved · human approves merge. *Anti-pattern:* merging because the summary sounds right.

## 13.3 Breaking large tasks & parallelisation
**Too big if:** can't state done in one sentence · diff too large to review · spans teams · mixes *understand* with *fix* · no command proves it. **Slice:** understand first (map/rule catalogue) → one module/service at a time → behaviour-preserving separate from behaviour change → migrate behind a flag → each slice independently reviewable & **revertible** (*if it can't be reverted alone it isn't a slice, it's a risk with a branch name*). Good slice: one goal, one verify command, **15-minute reviewable diff**, no hidden contract changes, own PR + evidence. **Parallelise by independent, non-conflicting package; one session each; shared skill; review batches before launch.** Fan out only after one package succeeds end to end.

## 13.4 Verification, human review, reusable skills, harness improvement
Close the loop: tests, lint, static analysis, Devin Review give feedback Devin can act on. Humans own design, business logic, security sign-off, merge. **Harness improvement:** after a repeated mistake → rule/skill/blueprint fix; keep prompts that worked as skill material; review your **worst session of the week** and rewrite its brief; monthly release-notes review → update skills/blueprints/training.

## 13.5 Eight field lessons (18 months, Cognition 2025 review) [PPT s272]
1 **Scope up front** (mid-task changes hurt; restart with a complete brief) · 2 **Size the task** (4–8 h junior work) · 3 **Wide and shallow** scales · 4 **Be opinionated** · 5 **Give references** · 6 **Close the loop** with tests/lint/Review · 7 **Let skills compound** · 8 **Parallelise by package**. *Devin is "senior at codebase understanding, junior at execution" — manage it that way.*

## 13.6 The Top-FDE scorecard (0–2 each; 14/16 to pass) [PPT s277]
| Habit | Show… | Anti-pattern |
|---|---|---|
| Scopes before delegating | DoR + acceptance criteria per session | "Fix the login bug" |
| Configures once | Blueprint, AGENTS.md, skills checked in | Pasting setup into every prompt |
| Picks the right mode | Lite/Normal/Ultra/Fusion per task | Highest mode always |
| Parallelizes | Several scoped sessions from one plan | One giant session |
| Demands evidence | Tests, recordings, Review on each PR | Merging on summary |
| Fixes the harness | New rule/skill after repeated mistake | Re-correcting in chat |
| Packages reuse | Pinned plugin others install | Knowledge in one person's sessions |
| Measures | ACUs per merged PR, acceptance rate | No numbers in readout |

## 13.7 Common mistakes → Troubleshooting failed sessions
| Mistake / symptom | Cause | Fix |
|---|---|---|
| Vague prompt, session "explores" forever | Missing scope/stop | 7-part brief + stop condition; relaunch with *Improved Prompt* |
| L/XL session | Too big / drip-fed | Split; frontload; relaunch |
| Wrong category in Insights | Ambiguous goal | Rewrite goal |
| Retry loop in Issue Timeline | Tool/env blocker | Fix blueprint/permissions (Blockers view) |
| Tests green but wrong behaviour | Weak acceptance criteria | Define verification + recording; characterization tests |
| Same nit in every review | Not captured | REVIEW.md / rule / memory |
| Parallel PRs conflict | Overlapping packages | Regroup; stacked PRs for ordered layers |
| Devin edits generated/protected files | No rule/hook | AGENTS.md rule **+** hook for enforcement |
| Skill misfires / stale | Vague description / outdated | Tighten description; fix or delete (Knowledge Usage) |
| Can't see a mode / My Analytics | Org setting | Ask admin (Agent Capabilities / Personal Analytics) |
| Repos missing | SCM handshake incomplete | §4.1 prerequisites |
| Nothing at all ships | Expected! | Merge is human by design |

## 13.8 Windsurf-era habits that still apply [HTML]
Write a **PRD** → **TODO.md** (phases easy→hard, acceptance criteria) → one feature at a time → **commit after each step** (restore points; "reject all"/discard changes to roll back) → tests (unit, component, Playwright) → refactor reviews → deploy previews only (not production). Long chats degrade — start a new chat; keep a project-summary markdown in Git for new chats; use `@web`/docs URLs for up-to-date info; Chat/Ask mode for planning.

---

# APPENDIX A — COMPARISON TABLES (Step 8)

**A1. Devin vs Claude Code** — *Devin:* cloud-first autonomous engineer (VM, parallel Managed Devins, DeepWiki, Review, automations/Oncall, Outposts), plus Desktop/CLI. *Claude Code:* terminal-first local agent (primary product) now with cloud sessions (GA Sep 2026), Claude models only, `AGENTS.md`-compatible; Code Review GA Oct 2026. Overlap is large — decide with golden tasks. (Slide 33.)
**A2. Devin vs Cursor vs Copilot** — §1.6.
**A3. Cloud vs Local** — §2.1. **A4. Desktop vs CLI:** Desktop = IDE, visual review, Agent Command Center/Spaces, worktrees; CLI = terminal, scriptable, hooks/permissions/team settings, `devin --cloud`, `ssh`, subagents, no Playbooks/Secrets yet; **same agent harness**.
**A5. Ask vs Plan vs Agent** — §3.3.
**A6. DeepWiki vs Ask Devin** — §3.4.
**A7. Blueprint vs Snapshot** — §4.4.
**A8. AGENTS.md vs Skills** | **A9. Rules vs Skills** | **A10. Skills vs Hooks** | **A11. Skills vs Plugins** | **A12. Skills vs Playbooks** | **A13. Memory vs Rules** | **A14. MCP vs Plugins** — §5.2–5.9.
| | Rules/AGENTS.md | Skills | Hooks | Plugins | Memory |
|---|---|---|---|---|---|
| Loaded | Every session (≤16 KiB) | Name+desc always; body on demand | On lifecycle events | At session start | `MEMORY.md` each session |
| Nature | Constraint ("law") | Procedure ("recipe") | Enforcement code | Package | Learned personal notes |
| Enforced? | Advisory (model follows) | Advisory | **Hard** (exit 2 blocks) | n/a | Advisory |
| Scope | repo/personal/org/ent | repo/personal/org/ent | repo/user/plugin | personal/org/ent | personal per org |
**A15. Managed Devins vs Dynamic Workflows** — §7.7. **A16. Playbooks (macro `!x`) vs Skills (`@skills:x`, `/x`)** — same skill after migration. **A17. Steer vs Kill-and-relaunch** — §9.4. **A18. Security of vs by Devin** — §10.1. **A19. Local Hands vs Devin Connect** — §2.7. **A20. Auto-triage vs Oncall** — §7.4. **A21. Scheduled Sessions vs Automations** — §7.2.

# APPENDIX B — GLOSSARY [PPT s49]
Session (one unit of Devin work in its own VM) · **ACU** (compute unit) · **DeepWiki** · **Ask Devin** · **Blueprint** · **Snapshot** · **Skill** · **Rule/AGENTS.md** · **Hook** · **Memory** · **Plugin** · **MCP** · **Organization** (team space: members, repos, settings) · **Enterprise** (parent over orgs) · **Managed Devins** · **Devin Review** · **Devbox/Brain** · **Outpost/Worker** · **Local Hands** · **Fusion/Adaptive** · **DANA** · **FDE** (forward-deployed engineer — the role the course trains) · **DoR/DoD** · **Golden tasks**.

# APPENDIX C — 10-QUESTION SELF-TEST (course pre/post check) [PPT s9, s275]
1 *Good fit?* Clear requirements + verifiable outcome; ~4–8 h junior work. 2 *Scales?* **Wide & shallow.** 3 *Guidance placement?* Every session → small rules/AGENTS.md; some → skills. 4 *Blueprint produces?* A **snapshot**. 5 *Same mistake twice?* Fix the **harness**. 6 *50-file migration?* Independent non-conflicting packages, one child each with a shared skill (Managed Devins). 7 *Proves a UI change?* Tests + recording + Review resolved + human approval. 8 *Review = final approval?* **No** — first pass. 9 *Cap cost?* Tight scope + stop condition; right mode; `max_acu_limit`. 10 *Of vs by?* Trust platform vs Devin doing security work. **Target 8/10.**
**Foundations exam takeaways** [Notes-F]: Driving→Delegating · local=interactive, cloud=autonomous · DeepWiki understands repos · Plan→Act→Verify · PR is primary safety · Session timeline = transparency · parent-child = parallel · agents ≠ scripts · humans own judgment/architecture/strategy/approval; agents own execution/testing/maintenance/refactoring.

# APPENDIX D — ONE-LINERS (interview-ready) [Notes-101/102]
- **DeepWiki:** auto-generated, continuously updated repo documentation with architecture maps, code explanations, code-flow and Q&A.
- **Ask Devin:** repo-aware Q&A and planning with citations — no code changes; Sessions implement.
- **Context management:** teaching Devin conventions via Rules, Skills, Plugins → higher PR acceptance, lower ACU, fewer corrections.
- **Rules vs Skills:** Rules = what must always be true; Skills = how to do a task.
- **Session:** the execution environment where Devin codes, tests, and opens PRs from a clear brief.
- **Devin Loop:** DeepWiki → Ask → Plan → Session → Review → Merge.

# APPENDIX E — PRACTICE LAB LIST (derived from the course)
1 Explore a repo with DeepWiki + Ask (one-page summary) → 2 Write `wiki.json` → 3 Write a blueprint & read the snapshot build → 4 Plan in `/plan`, `/handoff`, review PR → 5 Local Hands approve/deny/revoke → 6 Write `AGENTS.md`, one `SKILL.md`, one hook, pin plugin by SHA → 7 Wire an automation with Preflight + invocation limit → 8 Run Managed Devins on a 3-package migration → 9 Compare ACUs: weak vs 7-part brief (Session Insights) → 10 Reverse-engineer a module into a rule catalogue, build parity report → 11 Create a security profile (network + MCP allowlist) → 12 Re-take the self-test at Day 30.

---
*End of handbook. Re-verify against docs.devin.ai release notes before quoting any feature, limit or number.*
