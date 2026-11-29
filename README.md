<div align="center">

<h1><img src="docs/screens/rewind-logo.svg" alt="Rewind logo" width="38" height="38" align="center" /> Rewind</h1>

**Off is not undo.**

An AI agent that helps developers roll back a feature flag without breaking their users. It rehearses the rollback in an isolated environment, finds why it fails, proves a fix, and applies it only after you approve.

**[Watch the Demo Video](https://youtu.be/7aUtMzTrbQQ)** ? **[Try the Browser Replay](https://kittu181707.github.io/rewind/)** ? [![Open in Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/kittu181707/rewind?quickstart=1)

</div>

---

## The Problem

Rolling back a feature means turning its feature flag off, and that is where new problems can start. After "off", something may break, and it is hard to tell what went wrong.

The old code may not understand data the new version saved. A targeting rule may still send some users to the new version. The old path may depend on a setting that was switched off at launch. These failures show up only for certain users and saved states, often with no clear error.

To find the cause, a developer has to recreate those users and data in a test environment, flip the flag, click through every kind of user, search through flag settings, try a fix and check everyone again. Doing that by hand takes a lot of time, so a rollback often goes untested until the day it is needed. Off is not undo.

## Rewind

Rewind is an AI agent that rehearses the rollback before it matters. You ask in plain words, for example "roll back checkout_v2". Rewind then:

1. Rehearses the rollback on an isolated copy with saved test data.
2. Checks what every test user actually gets.
3. Finds why it breaks and tests up to three fixes that only change Flagsmith settings.
4. Shows you the exact changes and applies them to staging only after you approve.

**How it helps developers**

- **Before a risky release:** rehearse the "off" switch so you know the safety net works.
- **When a rollback breaks:** you get a tested fix and the exact changes to make, not guesses in production.
- **You stay in control:** two approvals, and the AI can only change Flagsmith settings. A fixed checker it cannot edit decides whether a fix passes.
- **Evidence:** every run leaves a report and entries in the Flagsmith audit log.

## Demo

**[Watch the demo video](https://youtu.be/7aUtMzTrbQQ)** or **[try the browser replay](https://kittu181707.github.io/rewind/)**.

**Try it with no keys:** open the [browser replay](https://kittu181707.github.io/rewind/), or with Python 3.12 run `python -m pip install -e .` then `rewind ui --replay`, or use Codespaces: [![Open in Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/kittu181707/rewind?quickstart=1)

My demo shop has an old and a new checkout behind one flag. Three runs:

- **Saved data the old version can't read.** After a plain rollback, VIP carts saved by the new checkout return HTTP 500. Rewind finds a compatibility flag was off and turns it on.
- **A targeting override that survives the rollback.** The default is off, but a VIP override keeps VIP users on the new checkout with no error. Rewind finds the override and removes it.
- **No safe fix.** If nothing that only changes Flagsmith settings works, Rewind says so and leaves staging untouched.

<p align="center">
  <img src="docs/screens/approval-2.png" alt="Approval 2 in Rewind: the problem, the diagnosis, who sees what before and after, and the exact writes to staging" width="900" />
</p>

## Architecture

```mermaid
flowchart LR
  Dev([Developer])

  subgraph Rewind
    UI[Web UI or CLI]
    ORCH[Orchestrator]
    AI[AI agent<br/>reads code and flag state,<br/>proposes one fix]
    VER[Fixed verifier<br/>checks every test user]
    OPS[Flagsmith CLI wrapper<br/>allowlisted writes, no shell]
  end

  subgraph Flagsmith
    REH[(rehearsal<br/>environment)]
    STG[(demo-target<br/>environment)]
    AUD[Audit log]
  end

  subgraph Demo shop
    SR[Rehearsal copy]
    SS[Staging copy]
  end

  Dev -->|"1. roll back checkout_v2"| UI
  UI --> ORCH
  ORCH -->|"2. Approval 1: rehearse"| Dev
  ORCH <-->|"3. evidence in, one fix out"| AI
  ORCH --> OPS
  OPS -->|"4. read state, set default, set or delete override"| REH
  ORCH --> VER
  VER -->|"5. every test user runs the journey"| SR
  SR -->|"remote flag evaluation"| REH
  ORCH -->|"6. Approval 2: exact writes"| Dev
  OPS -->|"7. only after Approval 2"| STG
  VER -->|"8. verify again"| SS
  SS -->|"remote flag evaluation"| STG
  REH -.-> AUD
  STG -.-> AUD
```

| Rewind does on its own | You decide |
| --- | --- |
| Reads allowlisted source, Flagsmith state, and journey results | **Approval 1:** Approve running the isolated rehearsal |
| Rehearses the rollback and tests up to 3 Flagsmith setting fixes | **Approval 2:** Approve the exact staging writes and snapshot |
| Runs drift checks and refuses if no configuration fix verifies | Any code or database migration outside Flagsmith |

The AI can read allowlisted source files, Flagsmith settings, and test results, and propose changes from an allowlisted set of flags, scopes, and operations. It cannot edit application code, carts, user traits, or the verifier.

### How Rewind uses Flagsmith

| Feature | Role in Rewind |
| --- | --- |
| **Environments** | Keeps `rehearsal` and `demo-target` isolated with distinct SDK keys and fixture databases. |
| **Identities & traits** | Evaluates effective flags per test user without mutating traits to hide failures. |
| **Defaults & segment overrides** | Tests compatibility flags (`cart_compat_reader`) and removes overrides (`vip_users`) that block rollbacks. |
| **[CLI & audit log](docs/how-rewind-uses-flagsmith.md)** | Reads snapshots and applies approved writes with allowlisted argument lists. |

I used the Flagsmith CLI instead of the MCP server because every write is an allowlisted argument list run without a shell.

## Run it live

1. Clone the repository, install Rewind, and copy the environment template.

   ```bash
   git clone https://github.com/kittu181707/rewind
   cd rewind
   python3.12 -m venv .venv
   source .venv/bin/activate
   pip install -e '.[dev]'
   cp .env.example .env
   ```

2. Install the [Flagsmith CLI v2](https://docs.flagsmith.com/integrating-with-flagsmith/CLI#installation). Run `flagsmith login` or set `FLAGSMITH_API_KEY` in your shell.
3. Open a project in the Flagsmith dashboard. The free plan works. These are the same objects the demo uses.
   - In **Environments**, create `rehearsal` and `demo-target`.
   - In **Features**, use **Create Feature** to add two Boolean flags, `checkout_v2` and `cart_compat_reader`.
   - In **Segments**, create `vip_users` and add one trait rule: `is_vip` equals `true`.

   Set `FLAGSMITH_PROJECT` in your shell to your project's name or ID so the CLI selects it.

4. In **Environment Settings**, copy each environment's client-side SDK key into `.env`. Use `FLAGSMITH_ENV_KEY_REHEARSAL` for `rehearsal` and `FLAGSMITH_ENV_KEY_TARGET` for `demo-target`. Add `GROQ_API_KEY` to the same file.

| Variable | Purpose |
| --- | --- |
| `GROQ_API_KEY` | Groq key for `openai/gpt-oss-120b` diagnosis |
| `FLAGSMITH_ENV_KEY_REHEARSAL` | Client SDK key for `rehearsal` |
| `FLAGSMITH_ENV_KEY_TARGET` | Client SDK key for `demo-target` (staging) |
| `FLAGSMITH_API_KEY` | Optional CLI management key (in place of `flagsmith login`) |
| `APP_VARIANT` | Optional (`no_compat` reproduces the Refusal case) |

```bash
flagsmith environment list
rewind seed --case a
rewind ui --config examples/demo-shop/rewind.config.yaml
```

Open the launcher file in your browser using the path printed by the command, then enter `roll back checkout_v2` (terminal alternative: `rewind do "roll back checkout_v2" --config examples/demo-shop/rewind.config.yaml`).

## Results

I tested Rewind on one demo shop with three test users, a rehearsal environment and a staging environment, using `openai/gpt-oss-120b` and Flagsmith Cloud.

| Scenario | Automated runs (scripted approvals) | Run time | Outcome |
| --- | --- | --- | --- |
| Saved data the old version can't read | 3 | 78.2?86.1 s | Verified fix on the first attempt every time |
| Targeting override survives rollback | 3 | 98.1?124.9 s | Verified fix on the first attempt every time |
| No safe fix exists | 3 | 85.2?107.4 s | Refused after three rejected proposals; staging untouched |

Offline test suite: **146 passed**. Full tables, checksums and the exact diagnoses are in [docs/validation.md](docs/validation.md).

## Docs

- [Connect your own app](docs/connect-your-app.md)
- [How Rewind uses Flagsmith](docs/how-rewind-uses-flagsmith.md)
- [Validation and checksums](docs/validation.md)
- Sample reports: [Case A](https://kittu181707.github.io/rewind/report-case-a.html) ? [Case B](https://kittu181707.github.io/rewind/report-case-b.html) ? [No fix](https://kittu181707.github.io/rewind/report-refusal.html)

Built with Python 3.12, FastAPI, the Flagsmith CLI and Python SDK, and Groq `openai/gpt-oss-120b`. [MIT License](LICENSE)
