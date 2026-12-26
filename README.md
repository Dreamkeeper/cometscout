# CometScout Jobs

[CometScout Jobs](https://cometscout.com/jobs/) is the new name of this job search project. Existing installs keep the same commands, data and update channel. [CometScout](https://cometscout.com/) is a separate project for managing attention across AI agents.

[![test](https://github.com/Dreamkeeper/cometscout/actions/workflows/test.yml/badge.svg)](https://github.com/Dreamkeeper/cometscout/actions/workflows/test.yml) [![rehearse](https://github.com/Dreamkeeper/cometscout/actions/workflows/rehearse.yml/badge.svg)](https://github.com/Dreamkeeper/cometscout/actions/workflows/rehearse.yml)

> CometScout Jobs was called jobpilot until October 2026. The old names (the `jobpilot` command, `JOBPILOT_*` variables, the `jobpilot` systemd units, `jobpilot-*` backups and exports, the `X-Jobpilot` header) still work for a release or two; `node cli.mjs doctor` says what to rename, and `node cli.mjs timer` replaces the old units.

A self-hosted job search pipeline that runs every evening on your own server and ends with something you can act on: **up to two roles worth applying to, each with a CV tailored from your own checked wording and draft answers for its application form.**

It is built by a product manager for his own search (seven applications in four days once it was running) and uses the Claude or ChatGPT subscription you already have. Your data never leaves your server except for the model calls.

## How it works

```
sources  ─►  gates  ─►  inbox  ─►  decode  ─►  picks  ─►  application pack  ─►  Telegram
(job boards,  (language,           (your profile,  (best 2 a day,  (tailored CV PDF,
 alerts,       permit, place,       fit verdict,    dead links and  cover letter if the
 feeds)        company, industry)   fact check)     closed roles    form asks, drafted
                                                    skipped)        form answers, lint)
                                         ▲
Gmail outcomes ─► applications ──────────┘  (rejections, interviews and offers close roles for the picks)
```

- **Sources** (all optional): public Greenhouse, Ashby, Lever, Personio and Gem boards of your target companies (no login); RealtimeJobs API (your token); LinkedIn and hh.ru job-alert emails, read from your Gmail with read-only access, each job's full text taken from the public job page; Hirify saved filters (your own session); the findings of your own career-ops scans; any outside tool that drops job files into a folder (drop-dir, e.g. OpenClaw).
- **Gates:** hard rules every source applies before a job costs a model call: posting language, work permit and citizenship, on-site countries, remote scope, sponsorship refusals, excluded companies, agencies and industries. A missing or unclear field never rejects a job; it is flagged for the decoder. Duplicates are caught across company aliases and against roles you already applied to.
- **Decode:** each job is judged against `profile/profile.md`: your experience, what you want, location and work permit, hard gates, and scope guards (what you must never claim). Verdicts: strong fit, investable stretch, long shot (with the reason it was held), weak fit, gate.
- **Picks:** the best two open roles of the last two weeks, different companies, remote first, links checked, roles you are already in process for excluded.
- **Outcomes:** with Gmail connected, answers to your applications (received, rejection, interview, test task, offer) are recognised and recorded, so a role you are already in process for never comes back as a pick.
- **Reports:** your applications as a [job-pipeline-tracker](https://github.com/Dreamkeeper/job-pipeline-tracker) file, a monthly scorecard of which source earns its price, a health ping and a Telegram alert when a run fails, labels in English or Russian.
- **Application pack:** the CV is assembled only from `profile/cv-library.json`, text you approved. The model selects and orders; it may write only the tagline and summary, and both are checked against your fact rules. The finished CV, cover letter and answers are checked against your [lint rules](#lint-rules); a CV that would still carry a banned claim is not sent. The application form is read automatically for Ashby, Greenhouse and Lever, and every non-personal question gets a draft in your voice (`profile/voice.md`). Sections and company blocks are kept whole across the page break whenever two pages have room (the pack says so when they do not). A "check before sending" list names every decision that is yours (salary, location, gaps).

## Quick start

On a Debian or Ubuntu VPS, as your normal user:

```bash
git clone --branch v0.2.1 --depth 1 https://github.com/Dreamkeeper/cometscout.git && cd cometscout
bash deploy/install.sh
```

Then open the folder in **Claude Code** or **Codex** and say **"set me up"** (step by step, from a fresh server: see [Install guides](#install-guides)). The agent follows `AGENTS.md`: it interviews you for the profile, turns your CV into the library (you approve every line), connects a first source, and shows you a real decoded job and its tailored CV in the same sitting. Telegram delivery and the daily timer come after.

Try it before onboarding: with no `profile/`, CometScout Jobs runs on the fictional example profile in `profile.example/`.

## Commands

```bash
node cli.mjs doctor                       # what is set up, what is missing
node cli.mjs run                          # the evening run (the timer calls this)
node cli.mjs sources | decode | picks | pack
node cli.mjs sources --only <name> [--dry-run ...]   # one source with its own arguments, e.g. --only linkedin_alerts --dry-run
node cli.mjs onboarding-state [--json]    # the "set me up" steps, done or not, and the next one
node cli.mjs settings set <key> <json-value> [--dry-run]   # change one setting, checked like doctor, with the diff
node cli.mjs applied <company> [role]     # you applied: picks move on
node cli.mjs status <company> screen|interview|offer|accepted|rejected|skipped|closed [role] [--note "..."]
node cli.mjs list
node cli.mjs interview <company> <YYYY-MM-DD> [HH:MM] [role] [--round "..."]   # a booked interview: prep mode starts before it
node cli.mjs timer [HH:MM] [--dry-run]    # reinstall the daily timer from settings.json (schedule.time, timezone), and the bot with Telegram on;
                                          # it never starts a run itself and prints the next run time (--dry-run: only that)
node cli.mjs bot                          # the Telegram bot: /schedule, /time, /interview, /help (the timer installs it as a service)
node cli.mjs reset --yes                  # clear data/ (e.g. after trying the example profile); keeps the install's own state
node cli.mjs lint <file.docx> [--json]    # check a file against your lint rules
node cli.mjs install-module coach | transcribe [args]   # an optional module's installer, see below
node cli.mjs tracker-export [--out <file>] [--dry-run]   # applications as a job-pipeline-tracker import file
node cli.mjs sources-report [--send]      # which source earns its price
node cli.mjs notify <text>                # one Telegram message (the failure alert uses it)
node cli.mjs export [--out <file.zip>] [--data-only] | export --csv <file.csv>
node cli.mjs import --from <file.zip> [--dry-run] [--on-conflict keep|theirs|both] [--data-only]
node cli.mjs export-secrets --out <file> | import-secrets --from <file>
node cli.mjs backup [--label <text>] | backups | restore <backup> [--dry-run]
node cli.mjs serve [--port 8787]          # the workspace in your browser (preview), see below
node cli.mjs mcp [--scope read|operate|admin]   # the MCP server for Claude Code, Claude Desktop or Codex, see below
node cli.mjs coach-handoff [--out <file>] # your profile, CV, voice and applications for the interview coach, see below
node cli.mjs transcribe <file> | --queue | --bench <file>   # interview recordings to text on this server (optional module), see below
node cli.mjs update [--to vX.Y.Z] | --check | --tonight | --skip vX.Y.Z   # updates, see below
node cli.mjs update --refresh-home                                       # the home's docs and the scripts they name, from the installed release
node cli.mjs rollback [--to vX.Y.Z] [--restore-data]                     # back to the previous version
node cli.mjs evals sample | sets | decode | pack | voice                  # evals against your own labels, see below
```

## Workspace (preview)

A web screen for the daily routine: today's picks, the decode, the pack, then applied, skip or later. It is a first probe of the workspace (see `ROADMAP.md`, M5): one screen, no sign-in yet.

```bash
npm install                  # once: preact and htm, the two browser libraries (deploy/install.sh does this)
node cli.mjs serve           # then open http://127.0.0.1:8787
```

- **It listens on 127.0.0.1 only.** Nobody else can reach it, and a page on another site cannot use it either (requests must name the server's own address, and every write needs a header a browser form cannot send). On a VPS, forward the port from your computer: `ssh -L 8787:127.0.0.1:8787 <your-vps>`, then open `http://127.0.0.1:8787` locally. `--host` with any other address is refused until sign-in exists; `--unsafe-no-auth` overrides that and warns on every start. A wildcard address (`0.0.0.0`, `::`) is refused even then: bind the address you will open. `--port` picks another port.
- **Left:** today's picks first (the ones the evening run chose; "Picks of Oct 1" when the latest picks are older, for example after a failed run), then every other role the picks could still choose, grouped by verdict. Search, and filters for source, verdict, "has pack" and "hide later" (the filters are remembered in this browser, the search text is not).
- **Middle:** the job: company, role, location, source, band, verdict and priority, the next step, why, fit signals, gaps, why held, fact check, your history with the company, and the job text (folded).
- **Right:** the pack: "Check before sending" (flags and lint) first, then the form answers with a copy button each, the cover letter, the CV PDF (half the pane; "Larger preview" grows it), the files and the apply link. An older pack (a `<date>--<company>` folder, or one without `pack.json`) is shown from its `answers.md`, and the pane says so instead of claiming nothing was flagged.
- **Settings and interviews:** Settings (top bar) sets the digest days, the time and the prep window. Record interview (in the job's header) records a booked interview with its date, time and round. During prep mode the list opens with the interview and the day's prep step.
- **Transcribe** (top bar, when the transcription module is on): upload a recording (streamed to the server's disk, up to `max_upload_mb`) and see the queue: waiting, transcribing, failed, and the latest transcripts with their `.md`, `.srt` and `.json` files. See [Transcription](#transcription-optional).
- **Actions:** Applied, Skip (with a reason: too senior, too junior, wrong domain, location or visa, language, company, already in contact, other), Later (1, 3 or 7 days) and Open job link. After an action the next job opens. Applied and Skip write the same record as `node cli.mjs status` (the event says `source: "workspace"`); Later adds a `later` event and keeps the job out of the picks and, with "hide later", out of the list until that day. A note is at most 500 characters, on the command line too. While the evening run (or a decode, pack, import, backup or restore) holds the run lock, actions answer "CometScout Jobs is busy, try again in a minute" and nothing is written. Every write carries the header `X-CometScout: 1` (the old header name is still accepted).
- **Keyboard** (desktop): `j` / `k` next and previous, `a` applied, `s` skip (then `1` to `8` for the reason), `l` later (then `1`, `3` or `7`), `o` open the job link, `/` search, `?` help, `Esc` closes a dialog. Dialogs take the focus and keep `Tab` inside.
- On a phone (or any window under 1100 px) it is one column: the list, then the job with tabs Job and Pack and the actions fixed at the bottom. Light and dark follow your system; labels follow `locale`.

To see it before you have data of your own, write the demo data (invented jobs and packs for the example profile) into an empty folder and point the server at it:

```bash
node tools/workspace-demo.mjs --out /tmp/cometscout-demo
COMETSCOUT_DATA=/tmp/cometscout-demo node cli.mjs serve
```

![The Today screen on the desktop](docs/screenshots/workspace-today-desktop.png)

## Use it from an AI client (MCP)

`node cli.mjs mcp` is an MCP server: the AI client you already talk to (Claude Code, Claude Desktop, Codex) can read CometScout Jobs's state, explain what is missing, record what happened to a role and change settings, with the same checks as the command line and the workspace. It speaks MCP over stdio (revision 2026-07-28, and the older handshake revisions 2025-11-25, 2025-06-18 and 2025-03-26), so on a VPS the client starts it through SSH. Nothing else listens on a port.

The commands below assume `cometscout` is on the server's PATH (run `npm link` once in the CometScout Jobs folder) and that `ssh <host>` logs in with a key, without a password prompt. Otherwise use `ssh <host> node /home/you/cometscout/cli.mjs mcp` (an SSH command does not always load your shell profile, so `ssh <host> cometscout help` is a quick check). On the same computer, drop the `ssh <host>` part.

**Claude Code:**

```bash
claude mcp add cometscout -- ssh <host> cometscout mcp
claude mcp add cometscout-admin -- ssh <host> cometscout mcp --scope admin   # for setup and settings changes
```

**Claude Desktop** (Settings, Developer, Edit config: `claude_desktop_config.json`):

```json
{ "mcpServers": { "cometscout": { "command": "ssh", "args": ["-o", "BatchMode=yes", "<host>", "cometscout", "mcp"] } } }
```

**Codex:** `codex mcp add cometscout -- ssh <host> cometscout mcp`, or in `~/.codex/config.toml`:

```toml
[mcp_servers.cometscout]
command = "ssh"
args = ["-o", "BatchMode=yes", "<host>", "cometscout", "mcp"]
```

**Scopes.** `--scope read|operate|admin` (default `operate`) decides which tools exist; `mcp.scope` in `settings.json` can lower it, never raise it (the lower of the two wins).

| Scope | Tools |
|---|---|
| `read` | `status`, `doctor`, `run_log`, `settings_get`, `settings_schema`, `onboarding_state`, `today`, `jobs_search`, `job_get`, `applications_list`, `secrets_status` |
| `operate` | the above, plus `set_status` and `record_interview` (the same writes as `cli.mjs status` and `cli.mjs interview`) and `add_job` (a link CometScout Jobs fetches itself, or pasted text, into the inbox like the drop-dir source) |
| `admin` | the above, plus `settings_set` and `secrets_form` |

Resources: `cometscout://settings/schema`, `cometscout://digest/latest`, `cometscout://doctor`, `cometscout://onboarding`. Prompts: `setup` (the onboarding, one step at a time), `tune-gates` (recent rejections and picks, with gate or title changes proposed as dry runs), `weekly-review` (applications, outcomes and picks of the week).

- **Settings.** `settings_set` takes a dotted path and a value and is a dry run unless `dry_run` is `false`: it checks the whole resulting `settings.json` like `doctor` and returns a unified diff. The write goes through the same writer as the workspace and the bot, so your layout, other keys and line endings stay, and a new `schedule.time` or `timezone` reinstalls the timer. Unknown keys and secret-looking keys are refused, and so are keys that name a program, a path, a hook or where code comes from (`llm.bin`, `hooks`, `sources.drop_dir.dir`, `update.repo`, `health.ping_url` and the like; `settings_schema` marks them): edit those by hand over SSH. Also locked: every key that names an environment variable (`sources.rtj.token_env`, `sources.hirify.cookie_env`, `delivery.telegram.token_env`, `delivery.telegram.chat_id_env`: any key ending in `_env`), because a client that could point one at `NODE_OPTIONS` or at another feature's secret could load code on the next run or send your Gmail secret to a job board; and `workspace.url`, because the secrets link is built from it. Key names `__proto__`, `constructor` and `prototype` are refused anywhere in a path or a value.
- **Secrets never pass through it.** `secrets_status` says which secrets each enabled feature needs and whether each is set, never the value. `secrets_form` returns a one-time link to the workspace (`/secrets?t=...`): open the tunnel (`ssh -L 8787:127.0.0.1:8787 <host>`), open the link in your own browser within 15 minutes and type the value; the workspace writes it to `.env` (mode 600) and the link stops working. The workspace has to be running for that (`node cli.mjs serve`; the tool says when it is not). The link is built from `127.0.0.1` and the workspace port; when you wrote `workspace.url` into `settings.json` yourself, the link uses it and the loopback form is given next to it.
- **The secrets a link can set** are a fixed list, the names CometScout Jobs reads: `RTJ_API_TOKEN`, `HIRIFY_COOKIE`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `GMAIL_CLIENT_ID`, `GMAIL_CLIENT_SECRET` (`GMAIL_REFRESH_TOKEN` is written by `node tools/gmail-auth.mjs`). The list never comes from settings. A `*_env` name of your own (edited over SSH) works, but its value goes into `.env` by hand; a `*_env` setting that names another feature's secret or the model CLI's login variable is ignored (the feature has no secret and `doctor` says why).
- **`.env` holds secrets only.** Names that change how a program starts, where traffic goes or which certificates are trusted (`NODE_*`, `PATH`, `HOME`, `SHELL`, `LD_*`, `DYLD_*`, `PYTHON*`, `PERL*`, `RUBY*`, `BASH_ENV`, `ENV`, `IFS`, the `*_PROXY` variables, `SSL_CERT_*`, `REQUESTS_CA_BUNDLE`, `CURL_CA_BUNDLE`, `GIT` and `GIT_*`, `SOFFICE`, `npm_config_*`, `XDG_*`, `DBUS_*` and a few Windows ones, in any case) and CometScout Jobs's own `COMETSCOUT_*` variables are never written to `.env` by CometScout Jobs and never loaded from it: `doctor` lists such lines so you can remove them. Set a `COMETSCOUT_` variable in the environment of the command instead.
- **Never exposed:** secrets and `.env`, a shell, arbitrary files (only CometScout Jobs's own queue, settings and state are read), and nothing outside the scope you chose.
- **Run lock.** While the evening run (or a decode, pack, import, backup or restore) holds the lock, every write is refused with "CometScout Jobs is busy" and nothing is written.
- **Audit log.** Every call to a tool that can write adds one line to `data/state/mcp-log.jsonl`: the time, the tool, its arguments with secret-looking values removed and long text cut, and what happened.
- The server logs to stderr only; stdout carries protocol messages and nothing else.

## Evals

Numbers instead of impressions: how often a "worth applying" verdict matches what you would have said, how many good roles it hides, and whether a new prompt writes better packs than the old one. Your labels stay in your own `data/evals/`; the repository holds only synthetic fixtures. Export and backups include `data/evals`.

| Eval | What it answers |
|---|---|
| `evals decode` | Do the verdicts match your labels? A confusion table (surfaced, meaning strong fit or investable stretch, against your yes or no), surfaced precision and recall with their counts, the good roles it missed and the noise it surfaced (each with your reason), gate rejects you would have wanted, fact-flag counts. |
| `evals decode --compare` | Is system B better than system A on the same labelled jobs? Both tables, the jobs where they disagree, which one your label agreed with, the paired counts and an exact McNemar p-value. |
| `evals decode --repeat` | How stable are the verdicts? The same jobs decoded N times: per job and in total, how many verdicts and apply priorities changed from one run to the next. Needs no labels. |
| `evals pack` | Which of two sets of packs for the same jobs is better? A blind model judge, each pair judged twice with the order swapped. |
| `evals voice` | Do the generated cover letters and answers sound like you? |

**1. Make a label set.** About 70 jobs, drawn evenly across the verdicts (worth applying, held, weak, gate rejects, unreadable), so rare verdicts are in it too. The same seed gives the same sample.

```bash
node cli.mjs evals sample --set week-41 [--size 70] [--from 2026-09-01] [--to 2026-10-01] [--seed 1] [--include <queue file>]
```

This writes `data/evals/week-41/sample.json`: the jobs' text as the decoder saw it, frozen now. No verdict is stored; the evals read it from the queue later.

**2. Label it, in one focused sitting.** `node cli.mjs serve`, then open `http://127.0.0.1:8787/label?set=week-41`. One job at a time with its title, company, location and description, never the verdict, gates or decoder notes. Answer "should I have seen this as worth applying to?": Yes, No or Unsure, with a one-line reason (optional for Yes and No, required for Unsure: which fact is missing). Keys: `Y`, `N`, `U`, `Enter` saves and goes on, the arrows move. You can go back and change a label, and the screen opens where you stopped. If `profile/eval-rubric.md` exists (your own criteria; the onboarding can draft it from your profile, see `profile.example/eval-rubric.md`), it is shown next to the job. It works on a phone, but a computer and one sitting give better labels. Every save appends a line to `labels.jsonl`, and the latest line per job wins.

**3. Run the evals.**

```bash
node cli.mjs evals decode --set week-41                          # the verdicts already in the queue
node cli.mjs evals decode --set week-41 --system replay          # decode the sampled jobs again now, with today's prompt
node cli.mjs evals decode --set week-41 --system replay --compare queue
node cli.mjs evals decode --set week-41 --system file:other.json # verdicts from any other pipeline: { "<queue file>": "<verdict>" }
node cli.mjs evals decode --set week-41 --repeat 3              # decode the set 3 times (default 2): how many verdicts change
node cli.mjs evals pack --a <packs folder> --b <packs folder> [--judge-model opus]
node cli.mjs evals voice --dir data/packs
```

- `replay` is a dry run: nothing in the queue changes, the verdicts go to `data/evals/<set>/replay-<date>.json` (which `file:` can read back), and each job's history with the company is cut at the job's own date, so no later rejection or decode leaks into the prompt. That date is the day the job was found (`found` in its front matter, else the date its file name starts with), not the day it was decoded and not the day of the replay: a decode made on the found day or later is left out. The job's own old decode block is never part of the text the model sees. A job with no date is skipped (its history cannot be cut). The files in `decoder.context_files` cannot be cut by date; the replay says so, and `--no-context` leaves them out. A job the decoder gave up on (`failed`) counts as having no verdict, not as "not surfaced".
- `--repeat [N]` runs the replay N times (2 to 20, default 2) on the same jobs and compares the runs: per job the verdict and apply priority of each run, how many times each changed, and in total the verdict changes, the priority changes, the jobs that moved across the surfaced line and what all the runs cost. It writes `repeat-<date>-<time>-x<N>.md` and `.json` next to the set (the time keeps a second repeat on the same day from writing over the first) and nothing else. Use it before trusting a single run's verdicts, and again after a prompt change: a verdict that flips between runs on the same text is noise, not a judgement. Each run costs one model call per job: before the first call it prints `N runs x M jobs = K model calls`, with the cost at the last known average decode cost when one is known, and over 200 calls it stops unless you add `--yes`.
- Labels travel with export and backups (`data/evals`). To bring labels from another install, import with `--on-conflict both` and append the copied `labels.jsonl` lines to yours: the newest line per job wins, so nothing is lost.
- Reports are written next to the set as `report-<date>-<system>[-vs-<other>].md` and `.json`. Unsure labels stay out of the rates and are counted on their own. The sample is stratified, so the rates describe the sample, not your whole queue.
- `evals pack` pairs pack folders by name without the date (`<date>--company--role`). A pair counts only when both orders pick the same pack; otherwise it is "inconsistent" (the order decided, not the content). A pack whose CV, cover letter or answers break a banned lint rule loses without a judge call. The report lists wins, ties, inconsistent pairs and the judge's reasons, then the lint failures. Written to `data/evals/pack-report-<date>.md`.
- `evals voice` needs `profile/voice.md` or your own writing in `profile/voice-samples/*.md`. Each cover letter and answer of 15 words or more gets a score from 1 to 5 and the phrases that sound least like you; the report has the mean, the distribution, the worst five and the lint phrases counted in the same texts. Written to `data/evals/voice-report-<date>.md`.
- Model calls use your own Claude Code or Codex subscription, like decode and pack.

**Do not tune the prompt on the labels you report on.** If you change the prompt until one set looks good, its numbers say more about that set than about the prompt. Keep a second, held-out set and quote its numbers.

## Configuration

| File | What | Committed? |
|---|---|---|
| `settings.json` | model provider (`claude` or `codex`) and models, sources and their filters, picks, Telegram | no |
| `.env` | tokens: `RTJ_API_TOKEN`, `HIRIFY_COOKIE`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `GMAIL_*` (written by `tools/gmail-auth.mjs`) | no |
| `profile/` | `profile.md`, `cv-library.json`, `fact-rules.json`, `lint-rules.json`, `voice.md`, `cover-letter-template.md` | no |
| `data/` | the queue, digests, packs, state | no |

Models: decoding uses `llm.model` (a mid-size model is enough), packs use `llm.pack_model` (use the strongest you have). On smaller plans, lower `decoder.cap` or use a smaller model.

**Your name.** `candidate_name` is null by default: the digest and the packs then take your name from `profile/profile.md`, from a `Name: ...` line or else its first heading (`# Sam Example`, without what is in parentheses). Set it only to write another form of your name. `doctor` says so when `settings.json` still has the example person's name, or when `data/` holds decodes made with the example profile before `profile/` existed (`node cli.mjs reset --yes` clears them; it keeps `data/state/schema.json`, `update.json` and `runs.jsonl`, which describe the install).

**Job boards (`sources.ats_boards`).** `companies` lists `{ "name": "Acme", "ats": "<system>", "board": "<board>" }`. The systems: `greenhouse` (`boards.greenhouse.io/<board>`), `ashby` (`jobs.ashbyhq.com/<board>`), `lever` (`jobs.lever.co/<board>`), `personio` (`<board>.jobs.personio.de`, then `.com`; or the whole host as `board`; its public XML feed has no remote field, so an office or keyword such as "Remote" or "Home office" marks a job remote) and `gem` (`jobs.gem.com/<board>`, its public job board API). A company on any other system: put its job links in the [drop folder](#external-producers-drop-dir). `title_include`, `title_exclude` and `location_include` filter by whole words; `max_per_run` (default 30) is shared out one job per company in turn.

The `cometscout` command is the same as `node cli.mjs`: run `npm link` once in this folder to put it on the PATH.

`COMETSCOUT_HOME`, `COMETSCOUT_DATA` and `COMETSCOUT_SETTINGS` point CometScout Jobs at another folder, data directory or settings file (handy for trials and evals). `node cli.mjs timer` keeps a `COMETSCOUT_HOME` that is set: the units run `cli.mjs` from the code folder with that home.

### Companies, duplicates and statuses

**Company aliases.** When one employer goes by several names (a brand and its parent, a short name), list them together in `queue.aliases`:

```json
"queue": { "aliases": [["Acme Robotics", "Acme"], ["Northwind Labs", "Northwind", "NWL Group"]] }
```

A company belongs to a family when one of the family's names occurs in it as whole words ("Acme Robotics Inc." is in the Acme family; "Motorola" is never in a family named "Ola"). Names shorter than 3 characters only match the whole company name. Two companies are the same employer when their families share a name, or when one name is contained in the other as whole words ("Ridgeway" and "Ridgeway Labs", either way round). The contained name must be at least 4 characters and not a single generic word (labs, group, inc, corp, holdings, technologies, systems, gmbh, ltd, llc, ооо, ао), so "Labs" is not "Ridgeway Labs". An empty or "Unknown" company never matches anything. The aliases are used by the duplicate check, the decoder's history and the picks. The outcomes source uses a stricter match: the names are equal, in one family, or one is the other plus extra words.

**Duplicates.** A new job is skipped when its link was queued before, or when the same company posted the exact same title within `queue.dedupe_days` (default 60) in an overlapping location. On top of that, a job that repeats one of your applications (`data/state/applications.json`, any status) is skipped: same employer (aliases included) and role titles sharing more than half of the shorter title's words. Words of two letters and generic words do not count: seniority, job words (manager, engineer, developer and the like), filler, and words nearly every title in a product search has (product, owner, продукта, продукту). So "Senior Product Manager, Growth" and "Product Manager, Hardware" are two roles, as are "Software Engineer, Backend" and "Software Engineer, Mobile"; "Senior PM, Robotics" and "Product Manager, Robotics" are one. Add your own generic words with `queue.role_stopwords` (`["platform"]`). A job you only decoded does not count this way, so a second, different opening at that company still reaches you. Placeholder companies ("Confidential (Hirify)") and unknown companies are matched by link only.

**Statuses.** `applied`, `screen` (a recruiter screen), `interview`, `offer` (an open offer), `accepted` (an offer you took and now work in, while you keep looking), `rejected`, `skipped`, `closed`; outcomes from Gmail may also record events. Only you set `accepted`: an email never sets it, and an offer or any other email never moves an accepted application to another status (its event is still recorded). A job you hold is not an open process: the coach hand-off lists it under "Jobs I hold", not as in progress. A role with any of these statuses (or `withdrawn`), or with any recorded event, never becomes a pick again, nor does another opening for the same role at the same employer. Here "the same role" is looser than for duplicates: titles sharing at least half the shorter title's words of three letters or more, generic words included. A record whose role has no such words (no role, or just "PM") closes every pick at that employer; `node cli.mjs applied` and `status` say so when you record one.

`data/state/applications.json` is your own record, so CometScout Jobs never guesses around a broken one: when it is not valid JSON, `node cli.mjs run` and `sources` stop before any source runs, each source stops before it marks anything seen, the decoder (`decode`, `picks`) stops before it decodes or picks anything, and `applied` and `status` refuse to write. Fix the file (a trailing comma is the usual cause) and run again.

### Decoder

`decoder.prompt_file` (optional) replaces the built-in `decoder/prompt.md` with your own prompt: an absolute path, or a path relative to the profile folder. It uses the same `{{NAME}}` and `{{PROFILE}}` placeholders. `node cli.mjs doctor` shows which prompt is in use, and both doctor and the decoder stop with a clear message when the file is missing.

The decoder tells the model what happened before with the company (your applications and their events, past decodes), matching the company through the aliases.

Fact rules in `profile/fact-rules.json` are checked against the rationale, the action, the hold reason, the fit signals and the gaps. Each rule reports its first match. A rule with `"guard": true` ignores a match that is denied or that describes the employer's opening rather than you: a negation word (never, not, no, nor, without, wasn't, isn't) in the 50 characters before it, or an employer word right after it (hire, mandate, role, req, seat, or a colon). So with a guarded rule for "first PM", "was never the first PM" and "the first PM hire" do not flag, and "as the first PM there" does:

```json
{ "id": "first-pm", "pattern": "\\bthe first PM\\b", "why": "The candidate was never a company's first PM.", "guard": true }
```

### Picks

Every evening the best open roles from the last `picks.window_days` (14) are picked, `picks.per_day` (2) of them, one per employer (aliases count), each shown at most `picks.max_shown` (3) times. The ranking weighs the decoder's priority most, then the work shape (fully remote, then remote with office days, then on-site), then the board's `band` when a source gives one (1 best to 4; unknown counts as 2.5), then age and how often the job was shown. A job with no company (or "Unknown") is never a pick, and a link that is closed or archived (Greenhouse and Lever 404, Ashby, LinkedIn "no longer accepting", archived hh.ru and Hirify vacancies) is skipped; when the page cannot be checked (a network error, 403, 429) the job stays.

```json
"picks": {
  "per_day": 2, "window_days": 14, "max_shown": 3,
  "exclude_location_regex": "",
  "exclude_onsite_location_regex": "",
  "shape_bonus": [{ "location_regex": "barcelona|spain", "rank": 1 }]
}
```

- `exclude_location_regex`: never pick a job whose location matches, remote or not.
- `exclude_onsite_location_regex`: never pick a job whose location matches unless it is fully remote (a fully remote job from that country stays). A location carrying `remote_scope:` (queue files imported from other tools, such as "Madrid, ES (remote_scope: geo_restricted, regions: Europe)") counts as remote for any value but `none`.
- `shape_bonus`: the first entry whose `location_regex` matches sets the shape rank of a job that is not fully remote (fully remote is 0, remote with office days 1.5, on-site 2), so an office in a city you like can rank with remote roles.

### Digest days and interview prep

The evening run starts every day at `schedule.time` in `timezone`, and sends its digest on `schedule.days` (ISO weekdays, 1 = Monday). Change both in the workspace (Settings) or in the Telegram bot (`/schedule`, `/time`); a time change reinstalls the timer. An older `run_time` still works as the time, and `doctor` suggests moving it.

Installing or changing the timer never starts a run by itself: the next run is the next scheduled time, and `node cli.mjs timer` prints it (`--dry-run` prints it and changes nothing). Once an evening run has happened, the timer is persistent (the first run adds it to a timer installed before it): a run missed while the server was off is caught up when it starts again. A reinstall resets the timer's own record of its last run to the moment of the install, so a new or earlier time never counts as missed; this also means a run missed before a reinstall (the server was off at 18:00, and you ran `node cli.mjs timer` or changed the time afterwards) is not caught up. Start it by hand then: `node cli.mjs run`. When `timezone` is empty or unknown, the timer runs on the server's clock, and `timer` says "server time".

```json
"schedule": { "days": [1, 2, 3, 4, 5], "time": "18:00" },
"picks": { "prep": { "days_before": 2, "max": 1, "verdicts": ["strong-fit"], "max_priority": 1, "fresh_days": 2 } }
```

- **Off days** (not in `schedule.days`): sources and decode still run, so nothing piles up, but nothing is sent (no digest, no outcomes report in Telegram) and no picks are shown or counted. The digest is still written to `data/digests/`, with a first line saying it was an off day. The first digest after off days opens with one line: which days were held back, how many roles were decoded and how many are worth applying to (they are in the picks pool). Failure and backup alerts still go out.
- **Prep mode:** when an interview is 1 to `days_before` days ahead, or later today (an interview with no time counts as later today), the digest opens with the interview (company, round, day, time, "tomorrow") and the day's prep step: 2 or more days out, research and likely concerns; the day before, practice or a mock; the day itself, a short confidence plan and a warm-up answer. With the interview coach enabled it names the coach command (`prep <company>`, `practice` or `mock`, `hype`). Then at most `max` pick, and only a `strong-fit` with apply priority 1 decoded in the last `fresh_days` days (today and yesterday); otherwise "N roles wait until after the interview". Roles that wait keep their showings. Today's new finds are listed one line each, for after the interview. `days_before: 0` turns prep mode off. The workspace's Today screen shows the same lines.
- **Cost:** each decode records what its model call cost (`cost_usd` in the decode block, as the Claude Code CLI reports it; Codex reports none, so 0). The digest ends with one line: decodes, packs and the total for the run. In the evening run the packs are built after the digest is sent, so the Telegram digest counts the decodes and the run adds the full line to the digest in `data/digests/`. `data/state/runs.jsonl` keeps the same numbers per run (`cost`), which the MCP server's `run_log` reads.
- **Where interview dates come from:** an `interview` event with an `event_date` today or later, and `event_time` (HH:MM, your time zone) when known. Outcomes from Gmail fill both when the email states them; `node cli.mjs interview <company> <YYYY-MM-DD> [HH:MM] [role words] [--round "..."]`, the workspace's Record interview button and the bot's `/interview` record one by hand (and set the status to `interview` unless it is already `offer` or `accepted`).

### Telegram bot

`node cli.mjs bot` long-polls Telegram and answers only the chat in `TELEGRAM_CHAT_ID`; anyone else gets no answer. `node cli.mjs timer` installs it as a systemd user service (`cometscout-bot.service`) when Telegram delivery is on.

- `/schedule`: digest days, time and the prep window, with buttons to switch each day on or off and to set prep days (0, 1, 2, 3).
- `/time HH:MM`: the digest time (the timer is reinstalled).
- `/interview <company> <YYYY-MM-DD> [HH:MM] [role words]`: the same as the command; put a company name with spaces in quotes.
- `/update`: the installed and the newest version, with Update now, Tonight and Skip when a newer one is out (see Updates).
- `/help`: the commands.
- An audio file, voice message or video: saved to the transcription inbox when the transcription module is on (up to 20 MB, the Bot API limit; for a bigger file the bot names the other ways in). See [Transcription](#transcription-optional).

The bot and the workspace save through the same writer: it checks the values like `doctor`, changes only those keys in `settings.json` (your other keys and layout stay), and reinstalls the timer only when the time changed (on a host without systemd it says to run `node cli.mjs timer`).

### Gates

Gates are hard rules every source applies before a job is queued, so a job you could never take costs no model call. They live in `settings.gates`; every key is optional, and a missing key means no check. With no `gates` block at all, sources work exactly as before. The example file turns some gates on (languages, work authorization, on-site countries, remote regions, sponsorship phrases); edit them to fit you.

```json
"gates": {
  "user": { "citizenships": [], "work_authorization": ["ES"] },
  "languages": ["en", "es"],
  "onsite_countries": ["ES"],
  "remote": { "accept_worldwide": true, "accept_regions": ["Europe*", "EU", "EEA", "EMEA"] },
  "sponsorship_refusal_phrases": ["without sponsorship", "no visa sponsorship", "must be authorized to work in"],
  "must_reside_phrases": [],
  "headcount": { "demote_over": null, "reject_over": null, "demote_unless": ["remote_worldwide", "remote_region", "sponsorship"] },
  "companies": { "exclude": [], "agencies": [] },
  "industries": { "exclude": [], "exclude_combos": [] }
}
```

Checks run in this order, and the first one that rejects wins:

1. **company:** the company is in `companies.exclude` or `companies.agencies`.
2. **industry:** an industry, the company or the title matches `industries.exclude`; or the job's industry tags match every term of one entry in `industries.exclude_combos` (e.g. `[["gaming", "mobile"]]` rejects a mobile-gaming studio but not a gaming-hardware maker or a mobile app).
3. **language:** the posting is in none of your `languages`, or it needs another language at B2 or higher (a lower level is only flagged). Codes compare by language only, so `en-US` counts as `en`; names and 3-letter codes (`English`, `eng`, `spa`, `ger`) count as the 2-letter code.
4. **legal:** your citizenship is not accepted, or a work permit is required (or sponsorship refused) for an on-site job outside `user.work_authorization`. When the source says sponsorship is available, this is a flag, not a reject. For jobs that are not on-site only (remote, or attendance unknown) it is a flag too.
5. **geo:** an on-site or hybrid job with no country in `onsite_countries`, or a job that excludes a country you can work in.
6. **remote:** a remote job limited to regions you did not accept, worldwide remote when `accept_worldwide` is false, or a `must_reside_phrases` hit. A region is accepted when it matches `accept_regions` or names a country in `work_authorization` or `onsite_countries` ("Spain", "the Netherlands", "España", "ES"). A job that also has an office or hybrid location in one of those countries passes with a flag; so does one with a location there whose attendance is not listed (flagged "attendance unknown"), but a remote-only location there does not count. Without `accept_regions`, or when the job lists no regions, a region limit is only flagged. Region text with an exclusion ("Worldwide except US", "кроме") is always flagged for you to check and never rejects by itself.
7. **headcount:** off unless you set it (`null` means no limit). More people than `reject_over`, or more than `reject_keywords_over.min` with one of its keywords in the industries or title, rejects. Over `demote_over`, the job is held back (demoted) unless one of `demote_unless` holds.

Names match as whole words, case-insensitive, in any script; end a term with `*` to match word prefixes (`Europe*` matches "European Union"). A field a source does not know (RealtimeJobs gives the most, ATS boards and LinkedIn give the least) never rejects a job. Each source logs how many jobs each gate stopped, and flags on a queued job go into its `gate_flags` field. Demoted jobs are not lost: each one is added once to `data/state/demoted.jsonl` (date, source, company, role, url, gate, reason), so you can look them over before lowering the bar. `node cli.mjs doctor` shows which gates are on and warns about unknown keys.

### hh.ru alerts

For hh.ru users: with `sources.hh_alerts.enabled`, every run reads your hh.ru saved-search emails ("Вакансии по подписке") and resume-match emails ("Подходящие вакансии") from Gmail (read-only, the same access as LinkedIn alerts: run `node tools/gmail-auth.mjs` once), takes the vacancy numbers from them and reads each public vacancy page, without logging in to hh.ru. The links in those emails carry a login key; CometScout Jobs never opens, logs or stores them, it only opens `https://hh.ru/vacancy/<number>` and does not follow redirects. Jobs are queued with `source: "hh"`, the city and work format as the location, the salary, experience and employment type, and the alert names in `notes`.

```json
"hh_alerts": {
  "enabled": true, "sender": "noreply@hh.ru",
  "first_run_hours": 72, "overlap_hours": 24, "max_lookback_hours": 168,
  "max_fetch": 40, "delay_ms": 3000,
  "title_include": ["менеджер продукта", "продакт*", "product manager", "product owner"],
  "title_exclude": ["стажер", "стажёр", "intern", "junior"],
  "must_reside_phrases": ["находиться на территории РФ", "находиться в РФ", "проживать в России", "проживающий в России", "проживающих в России"],
  "abroad_signals": ["из любой страны", "релокант*"],
  "tax_residency_phrases": ["налоговый резидент*"],
  "city_countries": { "Лимасол": "CY" }
}
```

- `title_include` and `title_exclude` take Russian and English terms (whole words; end a term with `*` for word prefixes). An empty `title_include` lets every title through. In the example above, `"продакт*"` keeps "Продакт-менеджер" and "продакт менеджер".
- `must_reside_phrases`: for a remote job, phrases that mean you must live in a given country. A hit rejects the job (gate `geo-remote`). Useful when you live abroad and many remote jobs need you to be in Russia; the example file leaves it empty.
- How phrases match (all the lists here): whole words, case-insensitive, with no other folding. "ё" and "е" are different letters, so list both spellings ("стажер", "стажёр"). Word endings are not folded either, so "проживать в России" does not match "проживающий в России": list each form you want caught. A `*` matches a word prefix only at the very end of a term ("продакт*", "налоговый резидент*"); inside a phrase it is an ordinary character.
- `abroad_signals`: phrases that suggest working from abroad is fine. When the list is not empty, every remote job gets a flag: the signals found, or "confirm working from your country is allowed" when there are none.
- `tax_residency_phrases`: a hit adds a flag (a tax residency requirement is worth checking before you apply).
- `city_countries`: extra city to country pairs. The city and country come from the vacancy page itself when it has them; otherwise the city is read from the address and looked up in a built-in table of major Russian and nearby cities, then in `city_countries`. The country is what the on-site gate checks, so an on-site job in Moscow is rejected when RU is not in your `gates.onsite_countries`. A city that is not known leaves the country empty, which never rejects.

The shared gates then apply as for every source. A posting written mostly in Cyrillic counts as Russian for the language gate, so add `"ru"` to `gates.languages` if you use that gate (`doctor` warns when it is missing). Pages are read one at a time, at least 2 seconds apart (`delay_ms`, default 3), at most `max_fetch` per run. A 403 alone means the vacancy is hidden from visitors who are not logged in; two 403s in a row or a 429 mean hh.ru is slowing CometScout Jobs down, so the run stops. Archived and removed vacancies are skipped. A page without a title or description is not marked seen but tried again on later runs (3 times at most); three such pages in a row stop the run (hh.ru probably changed its page layout). Vacancies left over for any of these reasons, or past `max_fetch`, are kept in `data/state/hh-alerts.json` and tried first on the next run. Try it with `node cli.mjs sources --only hh_alerts --dry-run` (writes nothing) or look further back with `--hours 168`. `--ids 123456789,987654321` only looks: it reads those vacancies (no Gmail, even ones seen before), prints what would happen to each, and writes no job files, does not mark them seen and leaves the state file alone.

### Outcomes from Gmail

With `sources.outcomes.enabled`, every run reads recent emails (read-only, the same Gmail access as LinkedIn alerts) and looks for answers to your applications: received, rejection, interview, test task, offer. Job alerts, newsletters and job-board notices ("your application was viewed", "похожие вакансии", resume statistics) are skipped without a model call (by subject; job boards such as hh.ru also send real invitations and rejections, so their senders are not skipped). Each remaining email is classified by the model (the body decides, not the subject) and matched to an application by company and role. When both the email and the application name a role, they must share a word other than generic ones (senior, lead, manager, engineer, developer, старший, менеджер and the like); a company where you have exactly one application is the exception, except for a rejection that names a different role, which goes to the unmatched list. A match adds an event to `data/state/applications.json` and updates the status (rejected, interview, offer); an older email never overrides a status recorded later, and no email changes an `accepted` application. A later interview, test task or offer email reopens a rejected or closed application only when it names the same role or the company has just that one application; the report then says "reopened" and the application gets a `reopened` event. When the email gives a date for the event (an interview day, a deadline), it is kept as `event_date` on the event. Each recorded outcome runs the `outcome` hook.

Every run writes a report to `data/digests/outcomes-YYYY-MM-DD.md` (appended when there are several runs a day): the recorded outcomes, and the emails it could not match, each with a link to the email, so you can record them with `node cli.mjs status <company> <status> --manual`. With Telegram on, the same report is sent there too; `--no-telegram` skips that, the file is written either way.

```json
"outcomes": { "enabled": true, "query": "newer_than:3d -category:promotions -category:social", "max_emails": 50, "overlap_hours": 24, "account_index": 0, "model": null }
```

`model: null` uses `llm.model`. Each email is read once (by Gmail id). After the first run the search starts at the last run minus `overlap_hours` and `newer_than:` is dropped, so a few days without a run lose nothing. `max_emails` caps the emails sent to the model per run; the rest are picked up by the next run, oldest first. `account_index` is the `N` in `mail.google.com/mail/u/N/` for the links (0 unless you read this mailbox as a second Google account). Try it with `node cli.mjs sources --only outcomes --dry-run` (classifies and prints, writes nothing); backfill with `--since YYYY-MM-DD`; `--no-telegram` writes the report file only. Company aliases come from `queue.aliases` (see [Companies, duplicates and statuses](#companies-duplicates-and-statuses)); here a company matches only when the names are equal, in one family, or one is the other plus extra words.

### Lint rules

`profile/lint-rules.json` (optional) is your memory of what must never be written. Every time you correct a fact in a CV, a cover letter or an answer, add a rule for it, so the same claim never comes back. See `profile.example/lint-rules.json`:

```json
{
  "banned_claims": [ { "id": "first-pm", "pattern": "\\bfirst (product )?(pm|product manager)\\b", "why": "Not the first PM at either company." } ],
  "warn_claims":   [ { "id": "fluff", "pattern": "\\b(passionate|synergy)\\b", "why": "Empty words." } ],
  "limits": { "bullet_max_words": 70, "summary_max_words": 190 }
}
```

Every key is optional. Patterns are JavaScript regular expressions with the flags `giu` (case-insensitive, Unicode). `\b` only knows Latin letters; for Cyrillic write `(?<!\p{L})слово(?!\p{L})`. `node cli.mjs doctor` names a pattern that does not compile (it is skipped) and any pattern that puts `\b` next to a Cyrillic letter (it is left as written).

Each pack is checked: the rendered CV, the cover letter and every form answer (your `fact-rules.json` still runs too; a hit is reported once).

- A **banned claim** in the model's CV tagline or summary brings back your vetted tagline and summary (`CV lint: first-pm in model text, vetted summary used`).
- A banned claim that is still in the CV after that is in your own vetted text, so **the pack for that job is refused**: no PDF, no pack, one short Telegram line (company, role, rule ids, "fix profile/cv-library.json"), and the log says `CV still breaks <ids> after the vetted fallback; fix profile/cv-library.json`. The run goes on and does not fail; the refusal is listed in the run's closing line and in `run_done` (`refused`). It is remembered in `data/state/packs.json`, so later runs skip that job without a model call until `cv-library.json` or `lint-rules.json` changes.
- Banned claims in the cover letter or an answer go under "Check before sending", and so do **warnings** in text the model wrote (the cover letter, the answers, the CV tagline and summary). Warnings and **limits** (a bullet or a summary paragraph over the word limit) on your vetted CV text are reported once by `node cli.mjs doctor`, not in every pack. `answers.md` ends with the CV's full lint report, and `pack.json` keeps every hit under `lint` (paragraphs counted from 1).
- `node cli.mjs doctor` checks every tagline, summary, company blurb, bullet, AI-work item, skill and award in the library: a banned claim fails the check, warnings and limits are listed. You find a problem there before a run does.

Check any file by hand: `node cli.mjs lint <file.docx|document.xml|file.txt> [--rules lint-rules.json] [--json]` (exits 1 on a banned hit).

### Hooks

Hooks let your own scripts react to the pipeline without changing CometScout Jobs, for example to copy decodes into your notes or update a tracker:

```json
"hooks": {
  "decoded": "node ~/my-scripts/to-notes.mjs",
  "picks": ["node ~/my-scripts/calendar.mjs", "node ~/my-scripts/notify.mjs"],
  "timeout_sec": 60
}
```

Events: `before_run`, `job_written`, `decoded`, `picks`, `pack_built`, `outcome`, `run_done`. Each command gets the event as JSON on stdin (`{ "event", "at", ...details }`) and `COMETSCOUT_EVENT` in its environment; for now every `COMETSCOUT_` variable is also set under its old name, so hook scripts from before the rename keep working. A hook that fails or runs too long is logged and never stops the run.

`decoded` carries `file`, `dir`, `company`, `role`, `url`, `source`, `verdict`, `gate`, `confidence`, `apply_priority`, `action` and `fact_flags`: every fact rule the verdict tripped, as `[{ "id", "why", "excerpt" }]` (the excerpt is the matched text, at most 80 characters).

`run_done` carries `date`, `seconds`, `decoder_exit`, `pack_exit`, `sources_failed`: every source that exited non-zero in this run, as `[{ "source": "rtj", "exit": 2 }]` (empty when all went well), and `refused`: the packs this run refused because vetted CV text breaks a [lint rule](#lint-rules), as `[{ "file", "company", "role", "rules": ["id"] }]` (listed in the closing line too, never a failure). The same sources are named in the run's log (`cometscout: source rtj failed (exit 2)`, and a closing `run finished; failed source(s): ...` line), so a dead source is never silent. Only exit 3 (a source that needs you, such as an expired login) makes the run itself exit non-zero. `node cli.mjs doctor` lists configured hooks and flags unknown event names.

The `outcome` event carries: `key` (the application), `company`, `role`, `type` (rejection, interview, test_task, offer, application_received), `status` and `previous_status`, `reopened` (true when a rejected or closed application was reopened), the event fields `date` (the email's day), `round` and `event_date` (when given), `note` (the evidence sentence), `source` (`gmail`) and `gmail_id`, plus `thread_id`, `email_date` (the email's Date header as received, or the time Gmail received it when there is none), `from`, `subject` and `evidence` (the same sentence as `note`).

### External producers (drop-dir)

Another program that finds jobs (a web-searching agent, a scan over some other pipeline, a script you wrote) can hand them to CometScout Jobs by dropping files into a folder, without CometScout Jobs knowing anything about where they came from. Enable it with:

```json
"sources": {
  "drop_dir": {
    "enabled": true,
    "dir": "~/cometscout-drop",
    "settle_sec": 60,
    "move_processed_to": "~/cometscout-drop/processed",
    "max_fetches_per_run": 40
  }
}
```

`~` is your home folder. The default folder (`~/cometscout-drop`, also when `dir` is not set) is created on the first run that needs it; a folder you name yourself must exist, and `doctor` says when it does not (a typo would otherwise make an empty folder nobody fills). CometScout Jobs checks `dir` on every run (`node cli.mjs sources` or the evening run) and accepts two kinds of file. A file is only touched once it has been sitting for `settle_sec` seconds, so a writer that is still appending to it is left alone. Only `*.md` and `*.queue.json` files are read; dotfiles and anything else (desktop.ini, editor swap files, sync clients' temp files) are ignored.

1. **A job file in CometScout Jobs's own format**: front matter (`company`, `role`, `url`, `source`, `location`, ...) followed by the job text, the same shape CometScout Jobs itself writes to `data/inbox`. It is queued with the normal dedupe rules, then moved to `processed/`. A file missing `company` or `role` is moved to `failed/` with a `.reason.txt` beside it rather than queued half-wrong.
2. **A `*.queue.json` file**: `{ "candidates": [{ "title": "...", "url": "...", "company": "optional", "location": "optional", "source_key": "optional" }] }`, the shape a search-style tool naturally produces (a page title and a link). For each candidate, CometScout Jobs fetches the full job text itself (from the ATS API when the link is a known Greenhouse, Ashby, Lever, Workable or Recruitee posting, otherwise the page), works out the company from whichever of `company`, the page title, the fetch, or the link's board slug is the most specific, and skips search-result pages and jobs it cannot identify. Jobs are queued with `source: "drop:<source_key or file name>"`. Closed postings and links that redirect to a listing page or the home page are skipped too. The queue file is only moved to `processed/` once every candidate in it has a final answer. A page that could not be fetched (a rate limit, a server error, a network hiccup) keeps the file in place and is tried again on the next run, up to 3 runs; a 401, 403 or 451 is final at once. A job that stays unreadable is still queued without text when its company and role are known (open the link to read it), and reported as unreadable otherwise, so no file waits forever. A company only guessed from the title's punctuation ("Co - Title") does not count as known there. A queue file that is not valid JSON goes to `failed/`. CometScout Jobs fetches pages slowly (1.5 seconds apart), at most `max_fetches_per_run` pages per run (default 40; calls to a known ATS API do not count), only over http or https, and never from this machine or a private network. Jobs past that limit stay in their file and are fetched on the next run. Files saved with a UTF-8 byte order mark (common with Windows tools) are read normally.

### Hirify

[Hirify](https://hirify.me) collects remote and relocation jobs with structured fields: work format, the countries a remote job accepts or excludes, office locations, language requirements. CometScout Jobs reads your saved filters through Hirify's API with your own logged-in session, so you need a Hirify account.

```json
"hirify": {
  "enabled": true,
  "cookie_env": "HIRIFY_COOKIE",
  "filters": [{ "name": "product remote", "query": "search=product%20manager&work_format=remote" }],
  "max_pages_per_filter": 3, "max_age_days": 14, "delay_ms": 1500,
  "title_exclude": ["intern", "junior"]
}
```

`query` is the part of the address after `?` when a saved filter is open on hirify.me (pasting the whole address works too). Each filter is read for up to `max_pages_per_filter` pages; jobs older than `max_age_days` (by the date they were posted or reopened) are skipped, and requests are spaced `delay_ms` apart.

**The session cookie.** Log in to hirify.me in your browser, open the developer tools (F12), go to the Network tab, reload the page, click any request to `api.hirify.me` and copy the whole value of its `Cookie` request header. Put it in `.env` yourself, on one line, in quotes:

```
HIRIFY_COOKIE="paste the value here"
```

Never paste it into a chat. The cookie expires (when you log out, or after some weeks). When Hirify refreshes it, CometScout Jobs keeps the new values in `data/state/hirify-cookies.json` (readable only by you) and uses them next time. When the session stops working, the source prints "refresh HIRIFY_COOKIE", sends a Telegram alert if delivery is on, and exits with code 3; `node cli.mjs run` and `node cli.mjs sources` then finish with exit code 3 as well, so the failure shows. A dead session shows up as a 401, 403 or 419, a login page (HTML) instead of JSON, no logged-in user, or a first page where every company is hidden (`***`, `•••` or `%...%`). Copy a fresh cookie into `.env` and run again. `node cli.mjs doctor` checks that the variable is set.

Requests look like the site's own (a normal browser User-Agent, with Origin and Referer set to hirify.me), so Hirify's edge does not refuse them. If Hirify still answers 429 (too many requests), the run stops at once with exit code 4: nothing is lost and the vacancy in hand is not marked seen. A `Retry-After` of up to two minutes is waited out and the request tried once more; a longer one is remembered, and runs before that time do not call Hirify at all.

Each new vacancy gets one detail call, unless the list already says it is a scam or archived; scams (marked by Hirify) and archived vacancies are skipped. A company Hirify still hides with a working session is queued as "Confidential (Hirify)" with a flag; a hidden apply link is replaced by the vacancy's Hirify page, also with a flag. The gates apply to the rest: the posting language and `language_requirements` (language gate), office locations (geo), allowed locations (remote regions; country names count, so "Spain" or "spain" is accepted when you may work in Spain, and Hirify's snake_case names such as `united_kingdom` and `european_union` are read as words), excluded locations (a job that excludes a country you can work in is rejected), tags and a "(Domain)" at the end of the title (industries). Remote counts as worldwide when there are no allowed locations, when they are only worldwide words (`anywhere`, `worldwide`, `global`, `everywhere`), or when Hirify's `remote_type` is `global`. A field that is missing or written in a form CometScout Jobs does not know is flagged, never a reason to reject. The vacancy ids CometScout Jobs has handled are kept in `data/state/hirify.json` for 120 days; a vacancy that could not be read, or was demoted, is tried again on the next run. Try it with `node cli.mjs sources --only hirify --dry-run` (writes nothing).

### career-ops

If you also run [career-ops](https://github.com/career-ops-hq/career-ops), CometScout Jobs can pick up what its scans find, so those jobs get decoded and picked like any other. CometScout Jobs only reads two files in your career-ops checkout and never writes into that folder.

```json
"sources": {
  "career_ops": {
    "enabled": true,
    "path": "/home/youruser/career-ops",
    "include_evaluated": false,
    "max_per_run": 30
  }
}
```

`pipeline_file` and `scan_history_file` (optional, relative to `path` or absolute) name the two files when they are not `data/pipeline.md` and `data/scan-history.tsv`. Both are read in the format career-ops writes:

- **Pipeline** (required). Rows look like `- [ ] <url> | <company> | <title> | <location> | <compensation>`; only the link is required, and the trailing cells are there when the board gave them. Any row may also carry labeled segments: `posted: YYYY-MM-DD`, `trust: 60 flag,flag`, `note: ...` and `rank: 4.1/5 ...`. A labeled segment is never read as a company, role or location; all of them go into the job's notes, `posted:` also sets the posting date, and `trust:` also becomes a flag. Every `[ ]` row is a candidate. Rows marked `[!]` (career-ops could not read them), `[x] #-- | <url> | skipped (...)` (dropped by its pre-screen) and struck-through `[x] ~~...~~` rows (expired) are left out. Other `[x]` rows were already evaluated by career-ops; they are taken only with `include_evaluated: true`, and the career-ops number and score (`3.8/5`, `**8.5/10**`) go into the notes. A row with any other mark is listed in the log and not taken.
- **Scan history** (optional). The tab-separated file with a header row (`url`, `first_seen`, `portal`, `title`, `company`, `status`, `location`, ... up to 12 columns; older files without a header or with 7 columns work too). When a link has several rows, the last one counts. A link whose last status is `added` and that is not in the pipeline is a candidate; `skipped_expired`, `skipped_location` and every other status are left out.

Before anything is fetched, a link you already have in `data/state/applications.json` (the same link, or the same company and role) is skipped, and the [gates](#gates) run on the company, role and location career-ops wrote, so an excluded company or an on-site job in the wrong country costs nothing. CometScout Jobs then fetches the full text (from the ATS API for Greenhouse, Ashby, Lever, Workable and Recruitee links, otherwise the page), checks applications and the gates again on what the posting says, and queues the job with `source: "career-ops"`, the location and the compensation (as salary). Closed postings are skipped. The company is the one career-ops wrote, else the one the posting names, else the board in the link; it is never guessed from the title. A job with no company anywhere is queued as "Unknown" with a flag, so the decoder sees it.

`max_per_run` caps the jobs handled per run, shared out one per company in turn (the company as written, else the board in the link); the rest wait for the next run. Every link is remembered in `data/state/career-ops.json`, so nothing is fetched twice. A gate reject is remembered too, but one made before the fetch is checked again on every run without any network, so changing `gates` brings it back. A link that could not be fetched (a rate limit, a server error, a network hiccup) is tried again on the next run, up to 3 runs; a 401, 403 or 451 is final at once. A job given up on is still queued without text when its company and role are known. Try it with `node cli.mjs sources --only career_ops --dry-run` (fetches and logs, writes nothing). `node cli.mjs doctor` checks that the folder has the pipeline file and that CometScout Jobs can read it.

### Tracker export

`node cli.mjs tracker-export` writes your applications as the import file of [job-pipeline-tracker](https://github.com/Dreamkeeper/job-pipeline-tracker), which re-imports it whenever `exportedAt` changes:

```json
"tracker_export": { "enabled": false, "out": "tracker/pipeline.json" }
```

`out` is relative to the data folder (`data/`, or `COMETSCOUT_DATA` when set), so the default lands in `data/tracker/pipeline.json`; an absolute path is used as it is. `--out <file>` on the command line is relative to the folder you run it from.

Every entry in `data/state/applications.json` that is an application is a row: one with an `applied` event or an `applied` date, or with a status that means you applied (not `skipped`, `closed` or `withdrawn`). A role closed or withdrawn before you applied is not exported. `stage` comes from the status (Applied, Screen, Interview, Offer, Rejected, Withdrawn; `accepted` is Offer, since the tracker has no hired stage; `withdrawn` and `closed` are Withdrawn); `furthestStage` is the furthest of Applied, Screen, Interview and Offer that the status and events reached, so a rejection after an interview keeps Interview. `dateApplied` is the first `applied` event, else the entry's `applied` date, else its earliest dated event, else `updated`. `lastActivity` is the latest event or update up to today (a booked interview counts from its day on). `notes` "Rejected <date>", "Accepted <date>", "Closed <date>" or "Last update <date>", never a date after today. `source` and `link` come from the job's queue file. The file is written (to a temporary file, then renamed) only when its `contentHash` changes, so the app does not re-import the same data; the command says `wrote <file>` or `unchanged (N applications: Applied 3, ...)`. Every row is checked first (known stages, a company and a role, dates as YYYY-MM-DD); a bad row stops the export and is shown. An entry with no date up to today is left out and listed (`skipped, no date up to today: ...`); it does not stop the export. `--dry-run` prints the rows as JSON on stdout (so it can be piped, e.g. to `jq`) and the notes and summary on stderr, and writes nothing. With `enabled`, `node cli.mjs run` exports at the end; a failure there is logged and does not fail the run.

Corrections go in `data/state/tracker-overrides.json`. `company` matches the company (with your `queue.aliases` once company alias families are in), `role` is an optional substring of the role; `drop` leaves the row out, any other field replaces the row's value, and `note` is a comment for you that is never copied. An override applies to every row it matches, so add `role` to narrow it to one. An override that matches nothing is reported.

```json
{ "overrides": [ { "company": "Acme", "role": "designer", "drop": true }, { "company": "Northwind", "stage": "Interview", "notes": "Second round booked" } ] }
```

### Source scorecard

`node cli.mjs sources-report` answers "which source earns its price" and writes `data/reports/source-scorecard.md`. Per source, over the last `window_days`: jobs queued; worth applying (decoded strong-fit or investable-stretch); only here (worth applying, and no other source sighted the same company and role within 7 days either side); picks shown. All time, from `applications.json`: applied, and past the application stage (screen, interview or offer; an accepted offer counts as an offer). Then the price a month and the price per only-here role.

```json
"sources_report": {
  "enabled": false, "window_days": 30,
  "prices": {
    "rtj": { "price_month": 10, "currency": "USD", "renews": "2026-12-01", "decision": "under review" },
    "some-premium-plan": { "feed": false, "price_month": 20, "currency": "EUR" }
  }
}
```

Price keys are source names as the job files carry them (`rtj`, `linkedin`, `hh`, `hirify`, `ats:greenhouse` ...). A source with a `:` and no price of its own uses the price of the part before it, so `openclaw` prices `openclaw:web-search`. `feed: false` is a paid service that is not a job feed; it is listed under the table. To know which jobs two sources found, every job a source hands over, a duplicate too, is logged to `data/state/sightings.jsonl` (kept 120 days; `node cli.mjs run` drops older lines before its sources start). `--send` also sends a short version to Telegram (one line per source) once a month (on the first digest day of its first week) and when a `renews` date is 7 days away or less, once each time. With `enabled`, `node cli.mjs run` does that after the digest.

### Running unattended: health ping and failure alert

Set `health.ping_url` to a [healthchecks.io](https://healthchecks.io) style URL and every `node cli.mjs run` ends with a GET to it, or to `<url>/<exit code>` when the run exits non-zero, so a run that fails or never happens (a dead timer, a server that is off) is noticed. It waits 10 seconds at most and never fails the run. Treat the URL as a secret: CometScout Jobs never logs it. `doctor` shows whether it is set.

```json
"health": { "ping_url": "" }
```

The daily timer also installs a failure alert: the run unit has `OnFailure=cometscout-failure@%n.service` (template in `deploy/cometscout-failure@.service`), which runs `node cli.mjs notify "cometscout: cometscout.service failed, see journalctl --user -u cometscout.service"`. `notify` sends one Telegram message; with Telegram off it only logs the text. Re-run `node cli.mjs timer` to add the alert to an existing install. On an install from before the rename it also stops, disables and removes the old units (the timer first; a run in progress is left to finish) and says so.

### Export, import and backups

One archive format serves downloading your data, nightly backups, moving to a new server and restoring: a ZIP you can open with a double click on any computer and read your own files.

**What is in it.** `manifest.json` (format `cometscout-export` version 2, the CometScout Jobs version, the data schema, when and on which machine it was made, and a SHA-256 hash of every file), `data/` (`inbox`, `decoded`, `rejected`, `digests`, `packs`, `state`, `evals`, `transcripts`), `profile/` and `settings.json`. **What is never in it:** `.env`, saved login sessions (`data/state/hirify-cookies.json`), the run lock, temporary files, `backups/`, `data/runs`, `data/reports` and `data/tracker` (the next run rebuilds them), `data/audio` (recordings for the transcription module: large, and kept only for a while), and `data/imported` (copies from `--on-conflict both`). The example profile and example settings are not exported.

```bash
node cli.mjs export                        # cometscout-export-<date>-v<version>.zip in the current folder
node cli.mjs export --out my-data.zip      # or --out <folder> for the same layout unpacked
node cli.mjs export --data-only            # without profile/ and settings.json
node cli.mjs export --csv applications.csv # your applications as a spreadsheet (not an archive)
```

The CSV has Company, Role, Status, Applied, Last activity, Source, Link and Notes, one row per entry in `applications.json`. It is UTF-8 with a BOM, so Excel shows Cyrillic and other scripts correctly; a cell that starts with `=`, `+`, `-` or `@` gets a leading `'` so a spreadsheet never runs it as a formula.

**Import** reads a v2 zip or folder, and the older v1 format (a folder or a `.tar.gz`, read with the system `tar`). A zip is unpacked into `backups/` in the CometScout Jobs home (on the same disk as your data, not `/tmp`, which is memory on some systems) and that folder is removed afterwards. Every file's hash is checked before anything is written; a damaged archive, an unsafe file name, or an archive made by a newer CometScout Jobs (a newer format or data schema) is refused and nothing changes. On Windows, a file whose name Windows does not allow (a `?` or `:` from a Linux machine, say) is listed as left out with the reason, and the rest is imported. `--dry-run` prints the plan: new files, identical files, conflicts (a file you have with other content) and files left out.

```bash
node cli.mjs import --from my-data.zip --dry-run
node cli.mjs import --from my-data.zip --on-conflict keep     # or theirs, or both
```

- `keep` leaves your file as it is. Without `--on-conflict`, data conflicts are kept this way.
- `theirs` replaces your file with the archived one. The files it replaces are first saved to `backups/` (a partial backup labelled `pre-import`).
- `both` keeps yours and writes the archived copy to `data/imported/<its path in the archive>` (for example `data/imported/data/state/applications.json`), never into the queue folders, for you to compare. A name already taken there gets `-2`, `-3` and so on. Delete `data/imported` when you are done; it is not exported.
- A conflict in `profile/` or `settings.json` always needs an explicit `--on-conflict`; until you give one, nothing is imported. `--data-only` leaves profile and settings alone.

**Zips made by other tools.** If you unpack an export and zip it again yourself, the file names must survive. 7-Zip, PowerShell `Compress-Archive` and `Expand-Archive` (5.1 and 7) and `node cli.mjs export` keep non-Latin names (Cyrillic, Japanese). Windows Explorer and `tar.exe` write names in the machine's old code page (CP866 on a Russian Windows) and can mangle them for other tools. CometScout Jobs reads such names in this Windows machine's code page; on another machine, set `backup.zip_codepage` (for example `866`). Windows PowerShell 5.1 `Compress-Archive` writes `\` instead of `/` in names; CometScout Jobs reads those as folders too. With `tar.exe`, name the top-level entries (`tar -a -cf out.zip manifest.json data profile settings.json`): `-C folder .` stores every name under `./`, and the archive is then not recognised as an export.

**Secrets** travel separately and encrypted (scrypt and AES-256-GCM): `.env` and the saved Hirify session. The passphrase is asked in the terminal (twice on export) or read from `COMETSCOUT_SECRETS_PASSPHRASE`, never from an argument. A wrong passphrase fails without writing anything. On import, a secret file you already have with other content is replaced only with `--force`, and the old one is kept as `<name>.replaced-<date>`.

```bash
node cli.mjs export-secrets --out cometscout-secrets.enc
node cli.mjs import-secrets --from cometscout-secrets.enc [--dry-run] [--force]
```

**Moving to a new server** in three commands (install CometScout Jobs there first with `deploy/install.sh`):

```bash
node cli.mjs export --out cometscout.zip                           # on the old server
scp cometscout.zip cometscout-secrets.enc new-server:cometscout/   # after export-secrets, if you use tokens
node cli.mjs import --from cometscout.zip                           # on the new server, then import-secrets
```

**Backups.** `node cli.mjs run` makes one after every evening run (not while you try CometScout Jobs on the example profile), and `node cli.mjs backup` makes one now. They go to `backups/` in the CometScout Jobs home as `cometscout-backup-<date>-<time>-v<version>.zip` (the same format as an export, complete: data, profile and settings). A failed nightly backup is logged and sent to Telegram as an alert; it never fails the run. After each backup old ones are pruned: the newest backup of each of the last 7 days, 4 weeks and 6 months that have one is kept, and the newest three are never removed. `--label <text>` adds a label to the name (updates use `pre-update-...`, restores `pre-restore`); a labelled backup is removed only after 90 days. Backups named before the rename are listed, restored and pruned too, each name on its own, so the newest backups of either name are never removed.

```json
"backup": { "nightly": true, "copy_to": "", "zip_codepage": null }
```

`copy_to` copies every new backup offsite: a folder (a Syncthing folder, a mounted disk), or a command with `{file}` in it, such as `"rclone copy {file} remote:cometscout"` or `"rsync -a {file} backup-host:cometscout/"`. A failed copy is logged and never stops anything. `doctor` shows the age of the last backup (a warning after 2 days while `nightly` is on) and the free disk space (a warning below three times the last backup).

**Restoring.**

```bash
node cli.mjs backups                                    # date, version, size, label, file name
node cli.mjs restore <file name> --dry-run              # what would change
node cli.mjs restore <file name>
```

`restore` takes a name from `backups` or the path of any CometScout Jobs export (a zip, a folder or a v1 `.tar.gz`). It unpacks and checks the archive once, then backs up the current state (label `pre-restore`), then imports with `--on-conflict theirs`: every file in the archive comes back as it was. Files made after the backup that are not in it stay, and one line says how many (`N file(s) here are not in the backup`). It refuses to start while a run is in progress. To undo a restore, restore the `pre-restore` backup it made.

### Updates

Updates are notify only: nothing installs without your tap or command, and there is no setting that would. Every update makes a backup first, checks itself with the new code and goes back on its own when anything fails.

**How you hear about a new version.** After each evening run CometScout Jobs asks GitHub's releases API (no token) for the newest release on your channel and keeps the answer in `data/state/update.json`. When a newer version is out and you have not skipped it, Telegram gets one message: the version, its first highlights, and a line when it changes behaviour, with three buttons: **Update now**, **Tonight after the run** and **Skip this version**. When the bot is not running, the message also lists the commands to type. The workspace shows the same banner with the same three buttons, and the bot's `/update` shows the installed and the newest version any time. Each version is announced once, and not on an off day. A failed check is logged once a day and never fails the run.

```json
"update": { "channel": "stable", "check": true }
```

`channel` is `stable` (releases only) or `edge` (pre-releases too, such as `v0.3.0-beta.1`). `check: false` stops the check after the run; `node cli.mjs update --check` still asks.

```bash
node cli.mjs update --check                # ask GitHub now
node cli.mjs update                        # install the newest version on your channel
node cli.mjs update --to v0.2.0            # or a given one
node cli.mjs update --tonight [v0.2.0]     # install it after tonight's run
node cli.mjs update --skip v0.2.0          # never offer this version again
```

**What an update does.**

1. Checks before it changes anything: no run in progress, the Node version the release needs, free disk space of at least three times the last backup, no local edits to the code in `app/current`, the release exists, and the downloaded source zip matches the sha256 in its release notes.
2. Backs up everything (`backups/cometscout-backup-...--pre-update-v0.1.0-to-v0.2.0.zip`).
3. Installs the new version next to the old one, in `app/releases/v0.2.0/`, with its own `npm ci --omit=dev`.
4. Runs the new version's data migrations (`data/state/schema.json` records which ran).
5. Points `app/current` at the new version and reinstalls the systemd units (they run `app/current/cli.mjs`).
6. Checks with the new code: `doctor`, the workspace starts and answers, one decoded job is decoded again with a canned model answer (no model call, nothing written), and picks.

When any step fails, it points `app/current` back, restores the backup exactly (files the migration added are removed too), reinstalls the units and tells you on Telegram which step failed. The failed release folder stays in `app/releases` for a look. When it works, the workspace shows **What is new** once (highlights, New, Changed, and Action needed with a button that opens the setting it names; a changed default says "new default X; your value Y is kept" with keep or accept), Telegram gets a three-line summary, and only the current release and two before it are kept. **Update now** from the bot or the workspace runs outside them (`systemd-run --user`), because the update restarts the bot.

**Where the code lives.** The CometScout Jobs home (`settings.json`, `profile/`, `.env`, `data/`, `backups/`) stays where it is. Each version's code is in `app/releases/v<version>/`, and `app/current` points at the active one. `deploy/install.sh` sets this up. An install made before this (a git clone used as the home) converts once with `node cli.mjs update --adopt`: it copies the code into `app/releases`, points `app/current` at it and reinstalls the units; nothing in your data moves, and running it again changes nothing. After that, `node cli.mjs ...` in the home runs the active release.

**The home's own files.** The home is a git clone, so it also holds the code of the version you first installed. Every adopt, update and rollback brings the files you and your agent read up to the installed release: `AGENTS.md`, `CLAUDE.md`, `README.md`, `README-rus.md`, `INSTALL.md`, `settings.example.json` and `profile.example/`. The scripts these docs tell you to run from the home (`deploy/install.sh`, the module installers in `deploy/modules/`, `tools/gmail-auth.mjs`, `tools/workspace-demo.mjs`) become small wrappers that run `app/current`'s copy. Your own edits are never lost: an edited `AGENTS.md`, `CLAUDE.md` or `settings.example.json` (and `settings.example.json` while there is no `settings.json`, since it is then your settings) stays as it is, the release's version goes next to it as `<name>.new`, and `doctor` warns until the two agree; any other edited file is saved to `app/replaced/<time>/` before it is replaced. Nothing is deleted. The clone's other code (`lib/`, `sources/`, `decoder/` and the rest) stays where it is, unused: `node cli.mjs` in the home loads it only to hand every command to `app/current`, so it is left alone rather than moved. `node cli.mjs update --refresh-home` does the same refresh at any time; `doctor` says when it is needed (an update made by a version from before this refresh).

**Rolling back.**

```bash
node cli.mjs rollback                      # the code goes back to the version the last update came from
node cli.mjs rollback --to v0.1.0          # or a given installed version
node cli.mjs rollback --restore-data       # also restore the backup made before the update (asks first)
```

A plain rollback switches the code back and reinstalls the units; your data stays as it is, which is safe because of the promise below. `--restore-data` first lists what you would lose since the pre-update backup (new or changed files by folder, application events by company) and stops; run it again with `--yes` to go ahead. It then backs up the current state, restores the pre-update backup, switches the code and prints the command that brings the newer items back from that fresh backup (`node cli.mjs import --from <it> --on-conflict keep --data-only`). Both refuse while a run is in progress.

**The promise: expand, then contract.** A release only adds files and fields the previous release ignores. Removing or renaming waits for the release after. So the previous version always runs on the newer data, and switching the code back is always safe.

### Interview coach (optional)

For interviews, CometScout Jobs sets up [Interview Coach](https://github.com/noamseg/interview-coach-skill), an open-source Claude Code skill by Noam Segal (MIT license): company research and prep, practice and mock interviews with scoring, transcript analysis, and offer negotiation. It is a separate project: it is installed from its own repository and never copied into this one. The onboarding offers it as an optional step.

```bash
node cli.mjs install-module coach         # install, or move to the commit this CometScout Jobs pins (deploy/modules/coach.sh; on Windows coach.ps1)
node cli.mjs coach-handoff                # write materials/cometscout-handoff.md in the coach's folder (--out <file> for another place)
cd ../interview-coach && claude           # then say: kickoff, and give it materials/cometscout-handoff.md
```

- **Where it goes:** a folder next to the CometScout Jobs home (`../interview-coach`), or `modules.coach.path`. The installer puts it at one upstream commit that CometScout Jobs pins (`COACH_COMMIT` in `lib/coach.mjs`, raised by a CometScout Jobs release after a look at what changed upstream), never at the branch head, because the coach's files are instructions your AI agent follows. It fetches only that commit, and moves an existing checkout to it only when the folder's `origin` is `modules.coach.repo`; a checkout already at the pinned commit is left alone, and one at any other commit, newer or older, is moved to the pin. Another `modules.coach.repo` (your own fork, or the same repository under its SSH address) follows its branch head (`git pull --ff-only`); what the coach writes there (`coaching_state.md`, `materials/`) is never deleted. git runs without prompts, so a private or mistyped address fails at once. The installer creates `CLAUDE.md` as a copy of the coach's `SKILL.md`, as the coach's README asks, and never overwrites an existing one (it says when `SKILL.md` has changed).
- **Settings:** `"modules": { "coach": { "enabled": false, "path": null, "repo": "https://github.com/noamseg/interview-coach-skill.git" } }`. With `enabled`, `doctor` shows the installed commit and whether `claude` is on the PATH.
- **The hand-off holds** your `profile/profile.md` as written (scope guards labelled "never claim"), the CV library as a plain resume (taglines, summaries, every role and bullet, skills, education, awards; no contact line), `profile/voice.md`, and where you stand: the jobs you hold (status `accepted`, with the day you accepted), what is coming up (interviews and test tasks with a date ahead, and anything dated today or later, soonest first, then applications at screen, interview or offer, with the round when one is recorded; a job you hold shows only an interview date ahead, noted as a possible probation review), then your applications with status and last event. Scope guards also include the reasons from `profile/fact-rules.json`, each said once.
- **When it is written:** `node cli.mjs coach-handoff` writes it now, into the coach's `materials/` folder, which the coach's git ignores. With `modules.coach.enabled`, the evening run writes a fresh one too (no network; a coach that is not installed is one log line and never fails the run).
- **It leaves out** the contact line, `.env`, tokens and cookies, job postings, application packs, your status notes and the notes taken from emails. If a value from `.env` would end up in the file, nothing is written.

### Transcription (optional)

Turns your interview recordings into text on your own server, so the interview coach can score them (`analyze`). It uses [faster-whisper](https://github.com/SYSTRAN/faster-whisper) (MIT license) on the server's CPU, in a Python environment of its own; nothing in CometScout Jobs itself needs Python for it.

```bash
node cli.mjs install-module transcribe             # Python 3.11 to 3.14 venv with the pinned faster-whisper (deploy/modules/transcribe.sh; on Windows transcribe.ps1)
node cli.mjs transcribe --bench sample.m4a --models small,large-v3-turbo   # pick the model for this machine
node cli.mjs transcribe call.m4a                   # one file now
node cli.mjs transcribe --queue                    # everything in the inbox, oldest first
```

- **Private:** the audio never leaves the server. The only download is the model, once, from Hugging Face, by the first job (the default large-v3-turbo about 1.6 GB; small about 0.5 GB, medium about 1.5 GB, large-v3 about 3 GB), into the module's folder (with the GigaAM extra for Russian, also GigaAM's model from Sber's model server, see below). Plan for the model plus about 1 GB of free disk; `doctor` checks it.
- **Speakers:** with the speakers extra, every line says who spoke, and your own lines are labelled "Me" (see [Speakers](#speakers-optional) below). Without it the transcript says "speakers not separated"; the coach can still analyze it.
- **Getting audio in:** copy files into the inbox (`data/audio/inbox` by default; scp, rsync or Syncthing), upload them in the workspace (the Transcribe button, up to `max_upload_mb`), or send an audio file or voice message to the Telegram bot (bots can download only up to 20 MB, so for a bigger file the bot answers with the other ways). With the module enabled, `node cli.mjs timer` installs `cometscout-transcribe.path`, so a file landing in the inbox starts the queue. Files still being copied (changed in the last 30 seconds) are waited for; dot files (rsync and Syncthing temporary files) are skipped.
- **Output:** `data/transcripts/<date>--<name>/` holds `transcript.md` (language, length, model, how long each stage took and the whole job with its peak memory, a timestamp on every paragraph; its real-time factor counts the whole job, model loads included, while `--bench` counts the transcription alone), `transcript.srt` and `segments.json`. A file from the inbox then moves to `data/audio/done/` and is deleted after `keep_audio_days` (0 deletes it at once); a file you name elsewhere is left where it is. With Telegram on, you get a short "Transcript ready" message with `transcript.md` attached (`telegram_attach`, on by default; a file over the 50 MB a bot can send, or with the setting off, gets the message alone). Transcripts are in exports and backups (`data/transcripts`); the audio is not.
- **For the coach:** with the interview coach enabled, `transcript.md` is also copied to the coach's `materials/transcripts/`, and the next `coach-handoff` lists it as ready for analyze. In the coach: say `analyze` and give it the file.
- **Load:** one job at a time on the whole machine (its own lock, separate from the evening run's), under `nice` and `ionice`, with `threads` CPU threads, so the rest of CometScout Jobs stays responsive.
- **Failure:** the audio stays in the inbox with a `<name>.failed` note, and you get one alert. Delete the note to try again. A file stamped in the future by a wrong clock counts as ready, not as still being copied. With the module enabled but not installed, the queue alerts once, leaves the audio waiting and exits normally; once the module is installed, the next run transcribes it.
- **Installed versions:** the installer pins faster-whisper and its compiled libraries (CTranslate2, PyAV, tokenizers, ONNX Runtime and a few more) in `deploy/modules/transcribe/constraints.txt`, one set with wheels for Python 3.11 to 3.14 on Linux (x86_64, aarch64) and Windows (Python 3.10 is end of life; on Ubuntu 22.04, whose default it is, set `PYTHON` to a Python 3.11 or newer). Running it again switches an existing environment to these versions; an environment made with Python 3.10 has to be removed first, and `doctor` says so.
- **Speed and accuracy:** run `--bench` on a short recording of your own; it prints, per model, the load time, the transcription time, the real-time factor (processing time divided by the audio's length), what an hour of audio takes and the peak memory. As a guide, on a laptop CPU (AMD Ryzen 7 7840U), int8, 3 minutes of read speech per language with known text (LibriSpeech for English, a Russian LibriVox reading of verse, which is harder than conversation):

  | Model | Threads | English: word error rate, real-time factor | Russian: word error rate, real-time factor | Peak memory |
  |---|---|---|---|---|
  | small | 2 / 4 | 2.1%, 0.30 / 0.22 | 20.1%, 0.43 / 0.32 | 0.7 GB |
  | medium | 2 / 4 | 1.7%, 0.92 / 0.70 | 12.2%, 1.36 / 0.94 | 1.8 GB |
  | **large-v3-turbo** (default) | 2 / 4 | 3.5%, 0.73 / 0.48 | 7.6%, 0.68 / 0.47 | 1.9 GB |
  | large-v3 | 2 / 4 | 1.9%, 2.9 / 2.2 | 6.5%, 2.1 / 1.4 | 3.3 to 4.8 GB |
  | *4-vCPU server, AMD EPYC 9575F (2026-10-15, Russian speech, speed only)* | | | | |
  | small | 2 or 4 | not measured | real-time factor 0.12 to 0.16 | under 2.1 GB |
  | large-v3-turbo | 2 / 4 | not measured | real-time factor 0.24 to 0.26 / 0.17 to 0.18 | under 2.1 GB |
  | GigaAM v3_e2e_rnnt | 2 or 4 | not measured | real-time factor 0.05 to 0.07 | under 2.1 GB |
  | GigaAM + Whisper large-v3-turbo, merged | 2 / 4 | not measured | real-time factor 0.33 / 0.22 | under 2.1 GB |

  `large-v3-turbo` is the default: the fewest errors in Russian at half the time of `medium`, and under real time with 2 threads in both languages. `small` is fine for clear English and too weak for Russian. Whether a server is faster or slower than this laptop depends on the host (the 4-vCPU server above was faster): run `--bench` there before relying on the numbers, and raise `threads` to 3 or 4 if nothing else runs at that hour.
- **Memory:** the engines run one after another, each in its own process, and the merge holds only their words, so a job's peak is that of its largest stage, not their sum; the number of threads does not change it. Measured on the laptop below (Windows 11, 2026-10-15) on Russian recordings of 3, 6 and 59 minutes:

  | Stage | 3 or 6 min, 2 or 4 threads | 59 min, 4 threads |
  |---|---|---|
  | Whisper large-v3-turbo (with word times) | 1.9 GB | 1.9 GB (4.2 GB before Whisper got long audio in 10-minute windows) |
  | GigaAM v3_e2e_rnnt | 1.6 to 1.7 GB | 2.4 GB |
  | Speaker separation | 0.3 GB | 1.3 GB |

  What made Whisper reach 4.2 GB on an hour is faster-whisper computing the features of all the audio it is given at once (2.6 GB more for an hour, 0.2 GB for 10 minutes), so Whisper now gets a long recording in windows of about 10 minutes, each cut at the quietest half second near the cut; the text was the same length (6,474 words against 6,434 on the hour). GigaAM and the speaker separation still hold the whole decoded file and grow with its length. The 4-vCPU server's 1.7 to 2.1 GB were short recordings.
- **Settings:** `"modules": { "transcribe": { "enabled": false, "path": null, "model": "large-v3-turbo", "compute_type": "int8", "threads": 2, "nice": 10, "language": null, "inbox": "data/audio/inbox", "keep_audio_days": 30, "max_upload_mb": 500, "telegram_attach": true } }`. `path: null` is a folder named `cometscout-transcribe` next to the home; `language: null` detects the language, `"ru"` or `"en"` fixes it; an inbox path starting with `data/` is inside the data folder. `doctor` shows the environment, the faster-whisper version, whether the model is downloaded (and its size), free disk, and `ffmpeg` (optional: faster-whisper decodes audio with its own bundled FFmpeg libraries). Settings for Russian recordings (`engines`, `language_floor`, `language_fallback`, `vad`, `keep_cyrillic`, `glossary`) are below.

#### Russian recordings: GigaAM, the merge and the glossary

Whisper is good across languages, but in long Russian conversations it sometimes flips a meaning ("I see it" for "I don't see it"), invents words and leaves long stretches without punctuation. [GigaAM](https://github.com/salute-developers/GigaAM) v3 (Sber, MIT license) is clearly better on Russian and several times faster on the CPU, but it garbles the English words that job interviews are full of ("roadmap", "B2B SaaS", "Zigbee", product and company names). The two engines make different errors, so for Russian CometScout Jobs runs both and merges them:

```bash
node cli.mjs install-module transcribe --with-gigaam    # the GigaAM extra
node cli.mjs transcribe --bench sample.m4a --engines whisper,gigaam,gigaam+whisper --reference sample.txt
```

- **The extra:** PyTorch built for the CPU only, from the PyTorch CPU index (never the CUDA wheels; about 115 MB to download on Windows and 150 to 190 MB on Linux, about 0.5 GB in the environment), torchaudio, and GigaAM 0.2.0 pinned to its GitHub commit (it is not on PyPI). It needs Python 3.11 to 3.14 (PyTorch has CPU wheels for those); `doctor` says when the extra is missing or the module's Python is outside that range. GigaAM's model (`v3_e2e_rnnt`, about 0.45 GB) is downloaded from Sber's model server by the first Russian job, into the module's `models/gigaam`. Without the extra, Russian recordings use Whisper alone and the transcript says so; if GigaAM fails on a file, the job goes on with Whisper alone (and the other way round).
- **Which engine:** `engines` maps a language to `whisper`, `gigaam` or `gigaam+whisper` (default `{ "ru": "gigaam+whisper", "default": "whisper" }`). When `language` is not fixed, the Whisper run first detects the language on the first 30 seconds of speech (the Silero VAD skips silence and hold music; about 5 to 10 seconds of work on 2 threads; the transcript shows it with its probability) and then, in the same process and with the model already loaded, transcribes, unless the language goes to GigaAM alone; GigaAM runs after it for Russian. A detection less sure than `language_floor` (default 0.6) follows `language_fallback`: `"auto"` (the default) gives Whisper alone, which detects the language on its own over the file, and a language code such as `"ru"` uses that language and its engine; the transcript says so. When every language uses the same engine, there is no detection step.
- **Long audio without an account:** GigaAM's own long-audio mode uses pyannote, whose models need a Hugging Face account. CometScout Jobs does not: it finds speech with the Silero VAD that faster-whisper already ships (`vad: "silero"`, the only value for now) with settings tuned for cutting (`vad_options`, default `{ "threshold": 0.4, "min_silence_duration_ms": 400, "speech_pad_ms": 250 }`; faster-whisper's own defaults wait for 2 seconds of silence and leave segments so long they would be cut inside speech), groups the speech into pieces of 15 to 22 seconds (never more than 25) cut at pauses, never across a pause longer than 3 seconds (on a real meeting a piece stretched across a 17-second pause came back without the speech after it), looks again for short pauses inside a segment that is still too long, and moves each piece's word times back to the file's time. Only speech with no pause at all is cut inside a word; `--bench` says how many such cuts there were.
- **What the merge does:** GigaAM's Russian text and punctuation are the base. A word changes to Whisper's only where Whisper heard a Latin-script term, an abbreviation or a number at the same moment and GigaAM's word is a transliteration or garble of it ("роадмап" becomes "roadmap", "айти-отдел" becomes "IT-отдел", a code typed with Cyrillic look-alike letters such as "Е27" becomes Latin). A word of 3 letters or fewer changes only when Whisper is at least 85% sure and its word is not a common Russian word in Latin letters ("Нет" never becomes "Net"). Numbers become digits only when the values match exactly and are 10 or more ("двадцать пять" becomes 25, "семь" stays, "двадцать пять тысяч" becomes "25 тысяч" when Whisper wrote it that way), and an ordinal keeps its suffix ("25-го"); number words are matched as whole words, so "однако" or "ставка" are never read as numbers. A changed word keeps GigaAM's times, so subtitle lines never overlap. Russian brands stay in Cyrillic (Сбер, Яндекс, Алиса and their case forms; add more with `keep_cyrillic`). Subtitle lines follow GigaAM's sentences and pauses (2 to 8 seconds, never more than about 12).
- **The glossary settles a disagreement:** where the engines heard a word differently and one variant is a glossary term (Cyrillic or Latin, in any case form), that variant wins: GigaAM's word stays when it is the term and Whisper's Latin word is not, and Whisper's Russian word replaces GigaAM's when only Whisper's is the term ("диммеры" against a mishearing of it, when "диммер" is in the glossary; listed as a change). Without a glossary match the rules above apply. A word that mixes Latin and Cyrillic letters is never put in, and a word the merge doubled (the same word twice in a row where GigaAM heard it once) is dropped.
- **What it does not do:** apart from a glossary term, it never swaps one Russian word for another. Where the two engines heard a Russian word differently, Whisper was confident (or the glossary knows Whisper's word), and Whisper was at least 90% sure or the two words are close, the word is listed (never when GigaAM's word is itself a glossary word) under "Check these words" at the end of `transcript.md` with its time, for you or the coach to fix; the text keeps GigaAM's word. Speakers are separated by the speakers extra (below).
- **The glossary:** before each job CometScout Jobs builds a list of your own words from data it already has: company names (and their aliases from `queue.aliases`) from your applications and the queue files of the last 90 days, product and technology names from `profile/cv-library.json` and `profile/profile.md` (names inside sentences, Latin-script terms in Russian text, acronyms), plus `profile/glossary.txt` (one term per line; `KPI = кейпиай` adds how it is said; `#` starts a comment) and `glossary` in the settings. Your own terms come first, then the most frequent and most recent, at most 200. Whisper gets the first 50 as hints (faster-whisper's `hotwords`, which share its prompt), and after the merge a GigaAM word or two-word span that sounds like any term in the list (a high similarity, stricter for short words, never a common Russian word) takes the term's spelling. So does a Latin word Whisper put in during the merge, matched on its own spelling and on what GigaAM heard there (GigaAM's "Акара" under Whisper's "Takara" gives "Aqara" when Aqara is a term). Terms found in your data are names, not vocabulary: only brand and product names, Latin-script words, words with capitals or digits and multi-word names are taken, never a common English or Russian word (so "Products" or "Hardware" from a CV, or "Matter" from profile.md, is not a term unless you write it into `glossary.txt`), and such a term needs a strong match on a whole word: it never replaces one part of a hyphenated word ("продакт-менеджер"), a common word, or a Russian loanword of a common English word ("продакт"). A Russian word in free text is often inflected ("в Лунабанке"), so a term found there joins its base form when your text has that too, a form with no ending counts as a base form, and any other form stays a hint for Whisper only; a Russian term never replaces a word that differs from it only in the ending. Terms in `glossary.txt` and the settings are always used as written. The list used is saved as `glossary-used.txt` next to the transcript (hint-only terms are marked), and the header gives both counts. It is built and used on the server only.
- **Output:** the header of `transcript.md` names the engines, the detected language and its probability, the glossary's size, the number of changes and words to check, and how long each stage took (Whisper, GigaAM, the merge, the speakers) with the total and the peak memory. A stretch of 20 seconds or more with no text where the sound is well above the recording's noise floor (at least 30% of it 10 dB or more above the quietest tenth of the recording) is listed as "Possibly missed speech" with its times: speech too quiet or too far from the microphone for the voice detection, or loud noise; listen there. At the end, "Check these words" lists the disagreements (time, GigaAM's word, Whisper's word) and "Changes made" lists every change (time, before, after, and whether it came from Whisper or the glossary). In `segments.json` every word says where it came from (`gigaam`, `whisper` or `glossary`). The SRT, the coach's copy and the Telegram attachment are the merged text.
- **Speed and accuracy:** measured with `--bench --engines` on the same laptop (AMD Ryzen 7 7840U, Windows 11, Python 3.14, int8 for Whisper), on public read speech with known text: 3 minutes of Russian LibriSpeech (a LibriVox reading of verse, so no English terms or digits for the merge to fix) and 3 minutes of English LibriSpeech. Whisper here runs with word times, which the merge needs and which cost about a quarter more time:

  | Engine | Russian: word error rate | Russian: 1 h of audio takes, 2 / 4 threads | Peak memory |
  |---|---|---|---|
  | Whisper large-v3-turbo (with word times) | 8.9% | 50 / 32 min | 1.9 GB |
  | GigaAM v3_e2e_rnnt | 4.4% | 10 / 7 min | 1.6 GB |
  | GigaAM + Whisper, merged | 4.4% | 61 / 40 min | 1.9 GB |

  English, Whisper alone: 3.9%, 42 / 29 min per hour of audio. The merge adds Whisper's time to GigaAM's, so a Russian hour takes about as long as Whisper alone (on this sample it made no change, since verse has no English terms, and listed 8 words to check); its gain is on interviews full of English terms. For speed over those terms, `"engines": { "ru": "gigaam" }` runs GigaAM alone (about 10 minutes per hour on 2 threads) with the glossary still applied.

#### Speakers (optional)

A transcript without speakers is hard to coach from: the coach scores your answers, so it has to know which lines are yours and which are the interviewer's questions. With the speakers extra, every line of the transcript says who spoke, and with one short sample of your own voice your lines are labelled "Me".

```bash
node cli.mjs install-module transcribe --with-speakers   # sherpa-onnx and two small models
node cli.mjs transcribe --rename 2026-10-07--final-round "Speaker 2=Interviewer"
node cli.mjs transcribe --bench-speakers            # how well it separates speakers on this machine (English and Russian)
```

- **The extra:** [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) 1.13.8 (Apache-2.0, about 15 MB, with its own ONNX runtime; wheels for Python 3.11 to 3.14 on Linux x86_64, aarch64 and Windows x64) and two models from k2-fsa's GitHub releases, each with a pinned URL and sha256 (a file with another hash is deleted and refused). No Hugging Face account and no terms to accept. Then set `modules.transcribe.speakers.enabled` to `true`.
  | Model | What it does | Size | Licence |
  |---|---|---|---|
  | `sherpa-onnx-pyannote-segmentation-3-0` | finds who speaks when | 7 MB | MIT (pyannote segmentation-3.0, converted by k2-fsa) |
  | `3dspeaker` (default) | tells voices apart | 28 MB | Apache-2.0 (3D-Speaker CAM++, Chinese and English) |
  | `titanet-small` | the same, another model (`embedding: "titanet-small"`) | 40 MB | CC-BY-4.0 (NVIDIA NeMo TitaNet-small) |
- **How it works:** after the transcription, the whole file is separated into speaker turns once. Every word goes to the speaker whose turn overlaps it. A word that turns of two speakers both overlap (on a boundary, or where two people talk at once) goes to the turn holding its middle, even when another speaker's turn overlaps it more; the larger overlap decides only between turns that both hold the middle, or when none does. Lines and subtitle cues break where the speaker changes. Speakers are numbered in the order they first speak ("Speaker 1", "Speaker 2"); a word keeps one speaker even where two people talk at once, and a paragraph where two speakers overlap for more than about a second is marked "(overlapping speech)".
- **"Me":** record 20 to 60 seconds of yourself speaking alone (any language, a quiet room, the microphone you use for calls) and save it as `profile/my-voice.wav` (`me_sample`; any format the transcriber reads). Each speaker's longest turns that nobody talks over are compared with it, and the closest speaker is labelled "Me" when the similarity is at least `me_threshold` (calibrated on the bench below). Without a match you can name yourself: renaming a speaker "Me" (or "Я", in any case) makes that speaker you, exactly as a match does. Never two speakers. The sample is embedded once and kept by its hash in the module's `speakers/` folder; it stays on the server, like the audio.
- **Names:** `speakers.json` next to a transcript maps labels to names. `node cli.mjs transcribe --rename <transcript folder> "Speaker 2=Interviewer"` (the left side can also be the name shown now; an empty name goes back to the label), or the names form under a transcript in the workspace's Transcribe dialog, writes `transcript.md` and `transcript.srt` again from `segments.json` (which then marks the speaker who is you with `"me": true`), and the coach's copy too. Two speakers never get the same name, compared without case, and "Me" and "Я" count as one name, so a transcript never has two of you.
- **Output:** `transcript.md` paragraphs start with the speaker (`**Me:** [00:12:05] ...`, `**Speaker 2:** ...`); the header gives the number of speakers found, whether "Me" was identified and with what similarity (or why not), how long the separation took, and how many speakers with too little speech were merged into the nearest voice. SRT cues start with the speaker. In `segments.json` every word and segment has a `speaker`, and `diarization` holds the turns, the speakers and the overlaps. When the extra is missing or the separation fails, the transcript is still written, and its header says why it has no speakers.
- **For the coach:** the hand-off says which transcripts have speakers and that the lines marked "Me" are the candidate's answers, so `analyze` can score them directly; for a transcript where your voice was not identified, it tells the coach to ask which speaker you are.
- **Settings:** `"speakers": { "enabled": false, "embedding": "3dspeaker", "num_speakers": null, "min_speakers": 1, "max_speakers": 4, "threshold": null, "me_sample": "profile/my-voice.wav", "me_threshold": null }` inside `modules.transcribe`. `num_speakers` is an exact count: set it to 2 when you know a call is one-to-one, and the clustering always gives two. With `num_speakers` null the count is found by the clustering threshold, then checked against the range: more than `max_speakers` is clustered again down to `max_speakers`; fewer than `min_speakers` is clustered again up to `min_speakers` only when two or more voices were found. One voice found always stays one speaker, so a voice memo of yourself alone is never split in two (that is why `min_speakers` is 1 by default; raise it only when every recording has at least that many people). Then a speaker with less than 60 seconds of speech and less than 3% of all the speech is merged into the speaker whose voice is closest (a cough, a laugh or a line said away from the microphone, split off as a voice of its own), never below `min_speakers` and never with `num_speakers`; the header says how many were merged. On 2 real recordings (2026-10-15: a meeting of 3 people and a call of 2) this took the count from 4 to 3 and from 4 to 2. `threshold` is the clustering threshold (null: 0.9 for `3dspeaker`, 0.7 for `titanet-small`, from the bench; sherpa-onnx's own 0.5 split one voice into two or three in most two-speaker calls; lower finds more speakers). `me_threshold` null is 0.6 for `3dspeaker` and 0.58 for `titanet-small`. `doctor` shows the extra, both models with their sha256, and the voice sample with its length (WAV files only).
- **Cost:** about 25 to 30 minutes of CPU time per hour of audio on 4 threads (the bench below), on top of the transcription; the separation of a 1-minute call took 11 seconds of wall time on the laptop below. The models take about 35 MB of disk.
- **Limits:** similar voices (two people of the same sex and age on the same line) get mixed up more often; more than four speakers and long stretches of overlapping speech are hard for it; a bad line or a speakerphone in a room makes everything worse. The bench below is read speech mixed on purpose, not real calls: treat its numbers as a guide, and check the names before you send a transcript to the coach.
- **The bench:** `--bench-speakers [--embeddings 3dspeaker,titanet-small] [--lang en,ru] [--mixes 8] [--num-speakers 2] [--threshold 0.7]` builds synthetic two-speaker calls from public read speech with known speakers (LibriSpeech test-clean and Russian LibriSpeech, both CC BY 4.0, read through the Hugging Face datasets server with no account, kept in the module's `bench-speakers/` folder and never in the repository): turns of 3 to 20 seconds, short pauses, a few short overlaps, two different speakers per call; the reference is the speech inside each utterance, without its pauses longer than 0.5 s. It reports the diarization error rate (missed speech, false alarm, speaker confusion; 0.25 s collar), how often "Me" was found from other utterances of one speaker, how often a speaker who is not in the call was taken for "Me", and the CPU time per audio hour.

Measured on a laptop (AMD Ryzen 7 7840U, 16 logical cores, Windows 11, Python 3.14, sherpa-onnx 1.13.8, 4 threads) on 16 synthetic calls per language (23 minutes of audio each), with the count found between 1 and 4 and the model's clustering threshold (0.9):

  | Model | Language | DER | missed | false alarm | confusion | 2 speakers found | "Me" found | false "Me" | CPU per audio hour |
  |---|---|---|---|---|---|---|---|---|---|
  | **3dspeaker** (default) | English | 3.7% | 0.5% | 1.2% | 2.1% | 14/16 | 16/16 | 0/16 | 30 min |
  | **3dspeaker** (default) | Russian | 12.1% | 6.2% | 0.4% | 5.6% | 16/16 | 16/16 | 0/16 | 27 min |

  The reference counts only the speech inside each utterance: a frame-energy gate on the clean source audio splits an utterance at pauses longer than the diarizer's own `min_duration_off` (0.5 s), so a pause between lines of verse is no longer counted as missed speech. The Russian audiobook has many such pauses, which is most of why its DER fell from 19.2% (the whole utterance as the reference) to 12.1%; confusion, the number to compare between models, is 5.6%. "Me" was found in every call, and a sample of a speaker who was not in the call was never taken for "Me": the lowest true similarity was 0.76 (English) and 0.91 (Russian), the highest stranger 0.41 and 0.42, so the default `me_threshold` of 0.6 sits in the middle.

  The model was chosen on the earlier reference (each utterance whole, the count between 2 and 4): 3D-Speaker against TitaNet-small had 3.7% against 4.3% DER in English and 19.2% against 21.0% in Russian, less confusion in both (2.0% against 2.5%, 4.8% against 6.5%), and a wider gap between the true "Me" and a stranger (TitaNet-small: lowest true 0.69, highest stranger 0.46, so its `me_threshold` is 0.58). With sherpa-onnx's own clustering threshold (0.5), the same calls had 8 to 10% DER in English and 27% in Russian, with three or four speakers found in most two-speaker calls.

### Language of the messages

`"locale": "ru"` in `settings.json` writes CometScout Jobs's own labels in Russian: the digest, the picks block, verdict names, the pack messages in Telegram, the scorecard's Telegram text and the workspace. The default is `"en"`. What the model writes (reasons, actions, form answers, cover letters) is not translated.

### Tests

`npm test` runs the unit tests (no network, no model calls).

## Status

v0.1, first testers. Working today:

- Sources: Greenhouse, Ashby, Lever, Personio and Gem boards, RealtimeJobs, LinkedIn and hh.ru job alerts through Gmail, Hirify, career-ops, drop-dir for outside tools.
- Shared gates for every source, company aliases, duplicates caught against your own applications.
- Decode with your profile, history with each company and a fact check; daily picks that skip closed roles and dead links.
- Application packs (Claude or Codex) with lint rules from your profile.
- Outcomes from Gmail, tracker export, source scorecard, health ping, failure alert, English and Russian labels.
- Installer, `doctor`, daily timer, hooks, export and import.

The pipeline it replaces ran one person's search for three months; CometScout Jobs reached parity with it on that data (identical tracker rows, gate replay and outcome checks within the agreed thresholds) before the next steps below.

## Roadmap

Planned, in order (details and task briefs in [ROADMAP.md](ROADMAP.md) and `docs/tasks/`):

1. **Evals (tooling done, see [Evals](#evals)).** Decoder verdicts scored against human labels, blind A/B judging of CVs and form answers, a check that answers sound like you. Next: the maintainer's own numbers from a labelled set, and a side-by-side diff of two systems on the same days. Quality is proven before anyone relies on it.
2. **Workspace (in progress).** A web app served by CometScout Jobs itself, so nobody needs a Claude Code session after setup:
   - fullscreen and dense on the desktop (picks, decode and pack side by side, keyboard shortcuts), installable on the phone with offline access and notifications;
   - the same app opens as a Telegram Mini App; one bot in a private chat brings picks with Apply / Skip / Later buttons, outcome cards and alerts;
   - screens for the pack editor, your pipeline, sources, settings and gates ("wrong pick: why?" turns into a suggested setting), and a guided onboarding that replaces the setup session.
   - First pieces built: the "Today" screen, a settings dialog and the first bot commands (`/schedule`, `/time`, `/interview`).
3. **Backups, export and updates (in progress).** One ZIP export you can open and read (your data, profile and settings), import with a preview and conflict choices, nightly backups with restore, an encrypted export for secrets. Updates are notify only: release notes in the bot and the app, one tap to update, a backup first, automatic rollback if anything fails, and a manual rollback.
4. **Optional modules,** installed from their own projects: an interview coach (the install and hand-off are done, see [Interview coach](#interview-coach-optional)), meeting transcription (on the server's CPU, done, see [Transcription](#transcription-optional); a GPU worker stays an option), OpenClaw and career-ops.
5. **Later:** a hosted option for people who do not want to run a server, after the self-hosted version has been through testers.

## Install guides

- **English:** step by step on a Debian server, from a fresh machine to the first tailored CV: [INSTALL.md](INSTALL.md).
- **По-русски:** установка на Debian шаг за шагом: [README-rus.md](README-rus.md).

## License

MIT, see [LICENSE](LICENSE).
