<div align="center">

<img src="docs/screens/rewind-logo.svg" alt="Rewind logo" width="68" height="68" />

# Rewind

**Off is not undo.**

An AI agent that helps developers roll back a feature flag without breaking their users. It rehearses the rollback in an isolated environment, finds why it fails, proves a fix, and applies it only after you approve.

**[Watch the Demo Video](https://youtu.be/7aUtMzTrbQQ)** · **[Try the Browser Replay](https://kittu181707.github.io/rewind/)** · [![Open in Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/kittu181707/rewind?quickstart=1)

</div>

---

## The Problem

Turning a feature flag off is supposed to be the safe move, but it can still hurt customers. I reproduced two failures in a demo shop:

1. **Saved-state crash (Case A):** The old checkout cannot read cart data saved by `checkout_v2`, so VIP customers hit **HTTP 500** right after a plain rollback.
2. **Silent targeting leak (Case B):** A `vip_users` segment override keeps VIP users on `checkout_v2` even after the environment default is switched `OFF`, with no error logged.

Flagsmith's own guides ([rollback strategy](https://www.flagsmith.com/blog/rollback-strategy) and [automatic rollback](https://www.flagsmith.com/blog/automatic-rollback)) recommend rehearsing rollbacks in staging. I built Rewind to automate that rehearsal and verification loop before staging is touched.

---

## How Rewind Works

You enter a plain request such as `roll back checkout_v2`. Rewind never touches staging first. It runs a two-gate workflow separated by an isolated rehearsal environment and a fixed verifier the AI cannot edit:

### Gate 1: Isolated Rehearsal & Diagnosis

With your first approval, Rewind snapshots Flagsmith, resets a disposable test database, saves test-user carts on the new path, and switches `checkout_v2` off in `rehearsal`.

<p align="center">
  <img src="docs/screens/ui-case-a-gate1.jpg" alt="Approval 1: the rehearsal approval card in a live Case A run." width="760" />
</p>

If any user fails checkout or stays on the wrong version, the AI reads allowlisted source files and Flagsmith state, then tests up to **3 configuration-only fixes** against the fixed verifier (3 consecutive matching `/eval` reads + full checkout pass for every user).

### Gate 2: Exact Staging Plan & Drift Check

Once a fix passes rehearsal, Rewind shows the diagnosis, the per-user before/after flag table, the exact Flagsmith writes, and the starting snapshot hash. Before applying anything to `demo-target`, it re-snapshots staging to reject any external drift.

<p align="center">
  <img src="docs/screens/ui-case-a-gate2.jpg" alt="Approval 2: the staging approval card with the per-user flag table and exact writes." width="760" />
</p>

If none of the 3 attempts passes the verifier, Rewind refuses cleanly and leaves staging untouched.

---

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

---

## How Rewind Uses Flagsmith

| Feature | Role in Rewind |
| --- | --- |
| **Environments** | Keeps `rehearsal` and `demo-target` isolated with distinct SDK keys and fixture databases. |
| **Identities & traits** | Evaluates effective flags per test user without mutating traits to hide failures. |
| **Defaults & segment overrides** | Tests compatibility flags (`cart_compat_reader`) and removes overrides (`vip_users`) that block rollbacks. |
| **[CLI & audit log](docs/how-rewind-uses-flagsmith.md)** | Reads snapshots and applies approved writes with allowlisted argument lists. |

I used the Flagsmith CLI instead of the MCP server because every write is an allowlisted argument list run without a shell.

---

## Try It (No Keys Required)

- **Browser:** Open the **[captured browser replay](https://kittu181707.github.io/rewind/)** to step through **Case A** (HTTP 500 on saved carts), **Case B** (silent VIP override), and **Refusal** (staging untouched).
- **Local:** With Python 3.12, run `python -m pip install -e .` and `rewind ui --replay`.
- **Cloud:** [![Open in Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/kittu181707/rewind?quickstart=1)

---

## Run It Live

Install Flagsmith CLI v2, prepare two dedicated Flagsmith environments (`rehearsal` and `demo-target`) with disposable data, and set your credentials in `.env` (see [`.env.example`](.env.example)):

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

---

## Documentation & Verification

- [Connect your own app](docs/connect-your-app.md): config schema, app endpoints, and journey JSON contract
- [How Rewind uses Flagsmith](docs/how-rewind-uses-flagsmith.md): command allowlist and remote evaluation details
- [Validation & checksums](docs/validation.md): live Case A, Case B, and Refusal runs (`openai/gpt-oss-120b` + Flagsmith Cloud, scripted approvals; interactive human-approved run pending)
- Sample reports: [Case A](docs/sample-report-case-a.html) · [Case B](docs/sample-report-case-b.html) · [Refusal](docs/sample-report-refusal.html)

## Built With & License

Python 3.12 · FastAPI · Flagsmith CLI & Python SDK · Groq (`openai/gpt-oss-120b`) · [MIT License](LICENSE)
