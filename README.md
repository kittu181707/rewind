<div align="center">

<h1><img src="docs/screens/rewind-logo.svg" alt="Rewind logo" width="38" height="38" align="center" /> Rewind</h1>

**Off is not undo.**

An AI agent that helps developers roll back a feature flag without breaking their users. It rehearses the rollback in an isolated environment, finds why it fails, proves a fix, and applies it only after you approve.

**[Watch the Demo Video](https://youtu.be/7aUtMzTrbQQ)** · **[Try the Browser Replay](https://kittu181707.github.io/rewind/)** · [![Open in Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/kittu181707/rewind?quickstart=1)

</div>

---

## The Problem

When a new feature goes wrong, developers switch its feature flag off and assume the old version comes back.

Often it doesn't. The new version already saved data the old one can't read. A targeting rule still serves the new version to some users. The old path needs a setting that was switched off at launch.

Nothing tells you until customers hit it, and nobody can test the rollback first because setting that up by hand is slow. Off is not undo.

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

My demo shop has an old and a new checkout behind one flag. Three runs:

- **Saved data the old version can't read.** After a plain rollback, VIP carts saved by the new checkout return HTTP 500. Rewind finds a compatibility flag was off and turns it on.
- **A targeting override that survives the rollback.** The default is off, but a VIP override keeps VIP users on the new checkout with no error. Rewind finds the override and removes it.
- **No safe fix.** If nothing that only changes Flagsmith settings works, Rewind says so and leaves staging untouched.

Approval 1 asks to rehearse in an isolated environment with these allowed changes.

Approval 2 shows the problem, the diagnosis, who sees what before and after, and the exact writes to staging:

<p align="center">
  <img src="docs/screens/ui-case-a-gate2.jpg" alt="Approval 2: the staging approval card with the per-user flag table and exact writes." width="760" />
</p>

## Architecture

```text
Request ("roll back checkout_v2")
  │
  ▼
[Gate 1: Approve Rehearsal] ──(Decline)──▶ Stop (no writes)
  │ (Approve)
  ▼
Rehearsal Env ──▶ Plain Rollback Fails ──▶ AI Diagnosis (≤ 3 tries, allowlisted CLI)
                                               │
                                               ▼
                                        Fixed Verifier (3x /eval + all-user checkout)
                                               │
                                    ┌──────────┴──────────┐
                                (No fix)               (Verified)
                                    │                     ▼
                                    ▼          [Gate 2: Approve Staging + Drift Check]
                             Refuse Cleanly               │ (Approve)
                                                          ▼
                                               Reproduce → Apply Fix → Re-verify
```

| Rewind does on its own | You decide |
| --- | --- |
| Reads allowlisted source, Flagsmith state, and journey results | **Gate 1:** Approve running the isolated rehearsal |
| Rehearses the rollback and tests up to 3 Flagsmith setting fixes | **Gate 2:** Approve the exact staging writes and snapshot |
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

## Set Up and Try It

**Try it with no keys:** open the [browser replay](https://kittu181707.github.io/rewind/), or with Python 3.12 run `python -m pip install -e .` then `rewind ui --replay`, or use Codespaces: [![Open in Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/kittu181707/rewind?quickstart=1)

**Run it live:** Install Flagsmith CLI v2, prepare two dedicated Flagsmith environments (`rehearsal` and `demo-target`) with disposable data, and set your credentials in `.env` (see [`.env.example`](.env.example)):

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

Open the local UI URL printed by the command and enter `roll back checkout_v2` (terminal alternative: `rewind do "roll back checkout_v2" --config examples/demo-shop/rewind.config.yaml`).

## Results

I tested Rewind on one demo shop with three test users, a rehearsal environment and a staging environment, using `openai/gpt-oss-120b` and Flagsmith Cloud.

| Scenario | Automated runs (scripted approvals) | Run time | Outcome |
| --- | --- | --- | --- |
| Saved data the old version can't read | 3 | 78.2–86.1 s | Verified fix on the first attempt every time |
| Targeting override survives rollback | 3 | 98.1–124.9 s | Verified fix on the first attempt every time |
| No safe fix exists | 3 | 85.2–107.4 s | Refused after three rejected proposals; staging untouched |

Offline test suite: **146 passed**. Full tables, checksums and the exact diagnoses are in [docs/validation.md](docs/validation.md).

## Docs

- [Connect your own app](docs/connect-your-app.md)
- [How Rewind uses Flagsmith](docs/how-rewind-uses-flagsmith.md)
- [Validation and checksums](docs/validation.md)
- Sample reports: [Case A](docs/sample-report-case-a.html) · [Case B](docs/sample-report-case-b.html) · [No fix](docs/sample-report-refusal.html)

Built with Python 3.12, FastAPI, the Flagsmith CLI and Python SDK, and Groq `openai/gpt-oss-120b`. [MIT License](LICENSE)
