# Deploying the Job Radar Email Agent locally (Proton, macOS)

This is the runbook for running the agent on your own Mac against **Proton Mail Bridge**, scheduled
by **launchd**, installed as a Python app via **pipx**. It's written to be followed start-to-finish
by you today and by a future self-hoster later.

> **Why this shape?** Proton Bridge binds to `127.0.0.1`, so the agent must run on the same machine
> as Bridge (native, not in a container — see `README`/the design notes for the Docker tradeoffs).
> We use the OS-native tools: **pipx** for the app + its venv + updates, **launchd** for scheduling,
> and **`~/Library/Application Support/JobRadarAgent/`** for durable config + state.

---

## 0. What you'll end up with

| Thing | Location | Notes |
|---|---|---|
| Code | pipx venv (`~/.local/pipx/venvs/job-radar-agent`) | replaced on every `pipx upgrade` |
| CLI binary | `~/.local/bin/job-radar-agent` | on your `PATH` |
| **Secrets** | `~/Library/Application Support/JobRadarAgent/.env` (chmod 600) | **durable** — survives upgrades |
| State (spend, lock, dedup) | `~/Library/Application Support/JobRadarAgent/data/` | durable; `dedup.sqlite` remembers postings for `DEDUP_WINDOW_DAYS` |
| Schedule | `~/Library/LaunchAgents/com.jobradar.emailagent.plist` | launchd job, every 15 min |
| Logs | `~/Library/Logs/jobradar-emailagent.log` | |

---

## 1. Prerequisites

- **Proton Mail Bridge** installed and **running**, logged into your account. Note its IMAP host/port
  (default `127.0.0.1:1143`) and the **Bridge-specific password** (Bridge → Settings → the account →
  IMAP/SMTP; this is NOT your Proton login password).
- In your Proton mailbox, create a root folder with two sub-folders, e.g. `Hire Duane/Postings` and
  `Hire Duane/Unprocessed`. Over IMAP, Proton namespaces these under `Folders/`, so the root is
  `Folders/Hire Duane` — `doctor` confirms the exact names.
- A **mail filter** (Proton: Settings → Filters, a sieve rule) that files job-alert emails into
  `Postings`. The agent only reads **unread** mail in that folder; it marks processed emails read and
  moves anything it can't verify to `Unprocessed`.
- A **Job Radar account**, and an **agent API key** minted in Settings → Email Agent (or via the API).
- An **LLM API key** for your chosen provider (Anthropic / OpenAI / Google / Groq — BYOK).
- **pipx** (`brew install pipx && pipx ensurepath`) or **uv** (`uv tool install …` works the same way).
- *(optional)* Langfuse keys (tracing) and a Slack bot token + channel (notifications).

---

## 2. Install the app (pipx)

```bash
pipx install "git+https://github.com/duaneoca/job-radar-agent"
job-radar-agent version          # confirms the binary is on PATH
```

(For a local checkout instead: `pipx install /path/to/job-radar-agent`.)

---

## 3. Create the config dir + .env

```bash
HOME_DIR="$HOME/Library/Application Support/JobRadarAgent"
mkdir -p "$HOME_DIR/data"
# Grab the template from the repo (or copy from the editable checkout):
curl -fsSL https://raw.githubusercontent.com/duaneoca/job-radar-agent/main/.env.example \
  -o "$HOME_DIR/.env"
chmod 600 "$HOME_DIR/.env"
$EDITOR "$HOME_DIR/.env"
```

Fill in (`.env.example` documents every key):

```ini
EMAIL_PROVIDER=proton
EMAIL_ROOT_FOLDER=Folders/Hire Duane           # quote — it has a space
PROTON_IMAP_HOST=127.0.0.1
PROTON_IMAP_PORT=1143
PROTON_IMAP_USER=you@proton.me
PROTON_IMAP_PASSWORD=<bridge-specific-password>

LLM_PROVIDER=anthropic
LLM_MODEL=claude-haiku-4-5        # a small, fast model is plenty — it only picks links from a list
LLM_API_KEY=<your provider key>   # ideally a key used ONLY by this agent (avoids rate-limit contention)

JOBRADAR_API_URL=https://job-radar.net/api
AGENT_API_KEY=<from Job Radar → Settings → Email Agent — see §3.1>

MAX_EMAILS_PER_RUN=25            # ~2 s and ~$0.003 per email
MAX_EMAIL_AGE_DAYS=14
DAILY_SPEND_CEILING_USD=5.00     # 0 = disabled

# who may send job alerts (subdomains match); leave EMPTY to accept any sender
ALLOWED_SENDER_DOMAINS=linkedin.com,glassdoor.com,monster.com,alerts-monster.com,indeed.com,dice.com,builtin.com,trueup.io,jobot.com,jobright.ai,lensa.com
REQUIRE_SENDER_AUTH=true         # require a DMARC pass from Proton for the sender's domain
ZERO_POSTINGS_ACTION=mark_read   # or: unprocessed
DEDUP_WINDOW_DAYS=30

# optional
LANGFUSE_HOST=https://us.cloud.langfuse.com
LANGFUSE_PUBLIC_KEY=...
LANGFUSE_SECRET_KEY=...
NOTIFIER=slack
SLACK_BOT_TOKEN=xoxb-...
SLACK_USER_CHANNEL=#your-channel     # invite the bot to it
# SLACK_ADMIN_CHANNEL is optional — blank = ops/error alerts go to your user channel too.
```

### 3.1 Getting the agent API key

The agent authenticates to Job Radar with a per-user **agent key** (sent as `X-Agent-Key`). Job Radar
stores only a hash of it and shows the raw value **once**, so copy it immediately.

1. Sign in to Job Radar (the host in `JOBRADAR_API_URL`).
2. **Settings → Email Agent → Agent Keys → Generate key.**
3. Copy the key (starts with `jr_…`) into `AGENT_API_KEY` in your `.env`.

The key maps to *your* user — Job Radar derives the user from it, so the agent never sends a user id.
If a key leaks, revoke it on that same page and generate a new one. (CI/headless alternative: the
repo's `scripts/mint_agent_key.py` logs in and mints one via the API.)

> **How config is found:** the agent resolves `AGENT_HOME` (defaults to the path above on macOS), and
> reads `<AGENT_HOME>/.env`. A local `./.env` takes precedence when you run from a repo checkout, so
> development is unaffected.

### 3.2 Picking the LLM model name

Model ids are a common stumbling point — they're **lowercase, dash-separated, no provider prefix, and
the version separator is a dash not a dot**: `claude-sonnet-4-6` ✓, not `Claude Sonnet 4.6`,
`claude-sonnet-4.6`, or `anthropic/claude-sonnet-4-6`. The agent adds the provider prefix itself.

Don't guess — ask your provider what your key actually accepts:

```bash
AGENT_HOME="$HOME/Library/Application Support/JobRadarAgent" job-radar-agent models
```

It lists the exact ids (Anthropic / OpenAI / Google / Groq) and marks your current one. Copy a bare id
straight into `LLM_MODEL`.

> **Why this matters:** a wrong model id isn't a loud crash — litellm raises a per-call error that the
> agent treats as "couldn't process this email." Before the resilience fix that meant good emails were
> *misfiled to Unprocessed*; now they're left to retry, but the run still does no useful work until the
> id is right. `models` (discover) + `doctor`'s live LLM ping (verify, below) make a bad id impossible
> to carry into a real run.

---

## 4. Preflight

```bash
AGENT_HOME="$HOME/Library/Application Support/JobRadarAgent" job-radar-agent doctor
```

It checks: Bridge login, the folders exist, **LLM reachable** (a live 1-token call — catches a wrong
model id or bad key, not just "key present"), Job Radar reachable + key valid, and **Langfuse reachable**
(a live `auth_check`, with the resolved host shown so you can confirm the region). **Fix any ✗ before
scheduling.**

---

## 5. First real run (supervised), then schedule

First, a **dry run with a per-email report** (reads mail and calls the LLM, but marks, moves and
writes nothing), run from a checkout of this repo:

```bash
cd ~ && AGENT_HOME="$HOME/Library/Application Support/JobRadarAgent" MAX_EMAILS_PER_RUN=10 \
  /path/to/job-radar-agent/.venv/bin/python /path/to/job-radar-agent/scripts/run_local.py
```

Each line shows the outcome (`processed`, `duplicates_only`, `no_postings`, `needs_review`), how many
postings would be written, and the attempts used. Then one **small, supervised** real run:

```bash
AGENT_HOME="$HOME/Library/Application Support/JobRadarAgent" \
  MAX_EMAILS_PER_RUN=5 job-radar-agent run --once
```

Watch: the 5 emails become read (they stay in `Postings`), rows appear in the Job Radar inbox, and
anything unverifiable lands in `Unprocessed`.

Then install the schedule:

```bash
# Edit the plist's paths if your username/pipx-bin differ, then:
cp deploy/local/com.jobradar.emailagent.plist ~/Library/LaunchAgents/
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.jobradar.emailagent.plist
launchctl print gui/$(id -u)/com.jobradar.emailagent | grep -E "state|last exit"   # status
```

It runs at load and every 15 minutes thereafter.

---

## 6. Operating it

```bash
# tail logs
tail -f ~/Library/Logs/jobradar-emailagent.log

# run one pass right now (force)
launchctl kickstart -k gui/$(id -u)/com.jobradar.emailagent

# list valid model ids for your provider+key (then set LLM_MODEL)
job-radar-agent models

# status
launchctl print gui/$(id -u)/com.jobradar.emailagent

# stop / start (unload / reload)
launchctl bootout  gui/$(id -u)/com.jobradar.emailagent
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.jobradar.emailagent.plist
```

- **Engineering view:** Langfuse (per-email traces, cost, latency).
- **Business view:** Job Radar inbox + your Slack pings.

---

## 7. Updating

```bash
pipx upgrade job-radar-agent
```

That swaps **only the code** — your `.env`, spend history, and schedule are untouched. Because each
run is a fresh `--once` process, the next 15-min fire uses the new code automatically; no reload
needed unless the plist itself changed.

---

## 8. Uninstall

```bash
launchctl bootout gui/$(id -u)/com.jobradar.emailagent
rm ~/Library/LaunchAgents/com.jobradar.emailagent.plist
pipx uninstall job-radar-agent
# secrets/state remain until you remove them:
# rm -rf "$HOME/Library/Application Support/JobRadarAgent"
```

---

## 9. Troubleshooting

- **doctor: "email provider login" ✗** — Bridge isn't running, wrong port, or wrong Bridge password.
  Confirm Bridge is up and the IMAP password matches Bridge → Settings.
- **doctor: folder ✗** — create the missing folder/label in Proton (the agent never creates folders).
- **"LLM reachable" ✗ (NotFoundError / "model … was not found")** — wrong `LLM_MODEL`. Run
  `job-radar-agent models` for the exact ids; remember dashes-not-dots and no provider prefix
  (`claude-sonnet-4-6`, not `claude-sonnet-4.6` or `anthropic/…`). See §3.2.
- **"Job Radar reachable" ✗** — check `JOBRADAR_API_URL` and that the agent key is valid/not revoked.
- **Run fails with `403 … Email agent disabled`** — the agent is switched off in Job Radar → Settings →
  Email Agent. The run stops before reading mail or calling the LLM, so nothing is spent.
- **Emails land in `Unprocessed` with "not on the allow-list" / "DMARC"** — a new job site (add its
  domain to `ALLOWED_SENDER_DOMAINS`) or a spoofed sender (leave it there).
- **Emails land in `Unprocessed` after 3 attempts** — the model's picks kept failing verification,
  usually a new email layout. The Langfuse trace shows the link list and each attempt.
- **A run takes a long time** — normally ~2 s per email. A stall is bounded by the 30 s IMAP and
  `LLM_TIMEOUT_SECONDS` limits; a stuck run fails fast and releases the lock.
- **Runs seem skipped** — overlapping runs are guarded by a lockfile; if a previous run is still going
  the next fire is skipped (by design). A crashed run's stale lock is auto-reclaimed next fire.
- **Laptop asleep** — the agent only runs while the Mac is awake; missed runs just mean a slightly
  larger queue next time (the age cap + per-run cap keep it bounded).
- **Cost** — `DAILY_SPEND_CEILING_USD` caps daily LLM spend per the BYOK key; a run that would exceed
  it is skipped/halted. Watch the first day during a backlog drain.

---

## 10. Testing against staging first (optional)

The default `JOBRADAR_API_URL` is production (`https://job-radar.net/api`). If you'd rather shake
things out without writing to your real inbox, point it at `https://staging.job-radar.net/api` (using
an agent key minted on the staging instance), run a few supervised cycles, then flip back to
production and `launchctl kickstart` once to confirm. No code change either way.

---

## Notes for a future self-hoster
- **Gmail is the cloud path, not a local one** — Gmail users connect their account in Job Radar and
  are processed by the in-cluster agent. This local runbook is specifically for **Proton (Bridge)**.
- **Linux** (Proton on a headless box): same pipx model, but replace launchd with a **systemd user
  timer** (or cron) running `job-radar-agent run --once`; config dir is `~/.config/job-radar-agent/`
  (XDG). Headless Proton Bridge also needs a keyring (`pass`) — see the design notes.
- Security posture: `SECURITY.md`. Threat model + go-live checklist: `READINESS.md`.
