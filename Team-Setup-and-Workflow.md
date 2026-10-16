# TaxiScope NYC: Team Setup and Working Guide

**Team 5 | CS GY 6063.** Read this once from top to bottom, set up your machine (Part 2), then use Parts 4 to 8 as a reference while working.

Where to put it: copy this file into the wiki as `Developer-Setup.md` and link it from the wiki Home page. It can also live in the repo at `docs/team-setup.md`.

---

## 1. What we are building and where things live

TaxiScope NYC shows riders historical NYC taxi demand, fare ranges, and trip duration by zone and by day and hour, using NYC TLC trip data. The first epic (Explore Zone Demand & Fares) is read-only and needs no account.

| Thing | Where |
|---|---|
| Code | GitHub team repo (branches: `develop`, `main`) |
| Stories, sprint board, estimates, milestones | ZenHub (backed by the GitHub issues) |
| Design, Definition of Ready, Definition of Done, this guide | GitHub wiki |
| Design copy, decisions, progress notes for Claude | `docs/` folder in the repo |
| Instructions that Claude Code reads automatically | `CLAUDE.md` at the repo root |

**Our stack:** Python, Django, PostgreSQL, Django templates + Leaflet (no separate React app), a pandas-based Django management command for the data import, and AWS (an Integration instance and a Production instance). The reasons for each choice are in `docs/decisions.md`.

**Two environments (course requirement):**
- **Integration** is deployed from `develop`. We test here and show the Product Owner each story's acceptance criteria here.
- **Production** is deployed from `main`, tagged to match the ZenHub sprint milestone. **The sprint demo runs only on Production.**

---

## 2. One-time setup on your computer

Do these in order. Ask in the team chat if something fails; do not skip ahead.

### 2.1 Accounts and access
- [ ] A GitHub account that has been added to the team repo (write access)
- [ ] ZenHub connected to the team repo (log in with GitHub)
- [ ] Access to the team wiki and to the shared scrum sheet
- [ ] Access to the AWS account once the Scrum Master or PO sets it up (do not create your own AWS resources for the project)

### 2.2 Tools to install

| Tool | Why | Check it works |
|---|---|---|
| Git | Version control | `git --version` |
| Python 3.12 (or the version in `.python-version`/`README` once the scaffold exists) | Django | `python3 --version` |
| PostgreSQL 15 or newer, or Docker Desktop | Local database | `psql --version` or `docker --version` |
| GitHub CLI (`gh`) | Pull requests, importing stories | `gh --version`, then `gh auth login` |
| A code editor (VS Code recommended) | Editing | opens |
| Claude Code | AI coding help (Part 7) | `claude --version` |

**Windows:** use WSL2 (Ubuntu) and do everything inside it, including cloning the repo. Do not mix Windows and WSL paths.
**macOS:** Homebrew makes the installs one line each (`brew install git python@3.12 postgresql@16 gh`).
**Linux:** use your package manager.

### 2.3 Set up Git once

```
git config --global user.name "Your Name"
git config --global user.email "the email on your GitHub account"
```

Use SSH keys or `gh auth login` so pushes do not ask for a password every time.

### 2.4 Clone the repo

```
git clone git@github.com:gcivil-nyu-org/<code-repo-name>.git
cd <code-repo-name>
git checkout develop
git pull
```

(The code repo is different from the wiki repo. Ask for the exact name if you are unsure.)

### 2.5 Python environment

Everyone works in a virtual environment so versions do not clash.

```
python3 -m venv .venv
source .venv/bin/activate          # Windows (WSL): same command
pip install -r requirements.txt
```

Activate the environment (`source .venv/bin/activate`) every time you open a new terminal. Never commit `.venv/`.

### 2.6 Local database

**Option A: Docker (simplest and the same for everyone)**
```
docker run --name taxiscope-db -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=taxiscope \
  -p 5432:5432 -d postgres:16
```
Start it later with `docker start taxiscope-db`.

**Option B: PostgreSQL installed on your machine**
```
createdb taxiscope
```

### 2.7 Settings and secrets

Copy the example settings file and fill it in:

```
cp .env.example .env
```

`.env` holds your local database URL and the Django secret key. **Never commit `.env`, passwords, or AWS keys.** `.env` is in `.gitignore`; if it ever shows up in `git status`, stop and tell the team.

### 2.8 Run it

```
python manage.py migrate
python manage.py runserver
```

Open http://127.0.0.1:8000. Run the tests:

```
python manage.py test
```

> **Note:** the Django project itself is created in the first sprint (the "project scaffold" story). Until that PR is merged, steps 2.5 to 2.8 will not work yet. Do 2.1 to 2.4 now and come back when the scaffold is on `develop`. The exact commands and file names above are our agreed conventions; the scaffold PR is the final word, so if it differs, update this page.

### 2.9 Loading sample data (after the data import story is done)

The import command reads one monthly NYC TLC trip file (Parquet), cleans it, aggregates by zone, day of week, and hour, and loads the summary tables. Raw trip files are large: **never commit data files to git.** Download one month, keep it in a local `data/` folder (ignored by git), and run the import command described in `docs/` once it exists. Use the same month as the rest of the team so everyone sees the same numbers.

---

## 3. How the project is organised (quick map)

```
CLAUDE.md                 Instructions Claude Code reads automatically
docs/
  design/                 High Level Design (copy of the wiki page) and diagrams
  epic-1.md, stories/     The epic and user stories, mirrored from GitHub
  decisions.md            Decisions made and decisions still open
  progress.md             What is done, what is next, handoff notes
scripts/sync-stories.sh   Refreshes the story files from GitHub issues
```

Code folders (Django project, apps, templates, static files, tests) appear once the scaffold is merged.

**The API contract** (in the design doc) is the shared agreement between frontend and backend work: `GET /api/zones`, `GET /api/zones/:id/heatmap`, `GET /api/routes`, `GET /api/routes/windows`. All public and read-only. **Do not change an endpoint's shape without telling the team and updating the design doc and `docs/decisions.md`.**

---

## 4. The Scrum rhythm (what the course expects)

| Event or rule | What it means for you |
|---|---|
| **Daily scrum notes** | Add your row to the shared scrum sheet for each day, in the tab for the current week. A new tab each week. |
| **Product backlog** | Ordered by the Product Owner. Stories wait here until they are ready. |
| **Definition of Ready** (wiki) | A story can enter the Sprint Backlog only when it has a story line, specific criteria and tasks, a team estimate, identified dependencies, no blocking questions, and a rank from the PO. |
| **Estimates** | The *team* estimates by planning poker, not the PO or the Scrum Master. Do not change a story's points on your own. |
| **Sprint goal** | Set by the Product Owner and shown on the ZenHub milestone. |
| **Definition of Done** (wiki) | See Part 6. A story is not done until every item is true. |
| **Sprint demo** | Runs only on Production. The PO presents; the Scrum Master assists. It includes the sprint goal, a live demo, forecast points versus points closed, lessons learned with the retrospective report on screen, and the next sprint goal. |

**Rule of thumb for ZenHub:** you move your own issue to *In Progress* when you start it, to *Review* when the PR is open, and the PR merging plus the Definition of Done is what moves it to *Done*. Assign yourself to an issue before you begin so nobody else starts it.

---

## 5. Working on a story: the full loop

1. **Pick** a story from the Sprint Backlog. Assign yourself in ZenHub and move it to *In Progress*. Read the issue, `docs/stories/<story>.md`, and the design doc sections it touches.
2. **Sync and branch:**
   ```
   git checkout develop
   git pull
   git checkout -b us<N>-short-name      # example: us1-demand-map
   ```
   One story per branch and per pull request.
3. **Plan first.** Write down (or ask Claude for) a short plan: which files change, which endpoint, which tables, which tests.
4. **Write tests from the acceptance criteria**, then the code. Each acceptance criterion should be covered by at least one test.
5. **Commit small and often** with clear messages ("Add zone_hour_stats model", not "stuff").
6. **Check before you push:**
   ```
   python manage.py test
   ```
   plus any linter or formatter the team has set up (see Part 9).
7. **Push and open a PR into `develop`:**
   ```
   git push -u origin us1-demand-map
   gh pr create --base develop
   ```
   Fill in the PR template (Part 6). Link the issue (`Closes #3`).
8. **Review:** a teammate (not you) reads it, comments, and approves. Fix feedback by pushing more commits to the same branch.
9. **Merge** into `develop` (the author merges after approval). `develop` deploys to Integration.
10. **Show the PO** the acceptance criteria on Integration. If the PO accepts, update the wiki if the story changed anything documented there, add a note to `docs/progress.md`, and move the issue to *Done*.
11. **Delete the branch** after merging.

### Git rules (non-negotiable)
- **No direct pushes to `develop` or `main`. No forced pushes (`--force`) to either.** Everything goes through a reviewed PR.
- Only the sprint release goes from `develop` into `main` (Part 8).
- Keep branches short-lived. Pull `develop` often so your branch does not drift.
- If you get a merge conflict, do not guess. Resolve it carefully (or ask the other author), run the tests again, then push.

---

## 6. Pull requests and Definition of Done

### PR checklist (paste into the PR description)

```
## What and why
(one or two sentences; link the issue: Closes #__)

## How I tested it
- [ ] Unit tests added or updated for each acceptance criterion
- [ ] python manage.py test passes locally
- [ ] Tried it in the browser (screenshots below if it is a UI change)

## Checklist
- [ ] No secrets, data files, or .env committed
- [ ] API contract unchanged (or the design doc and docs/decisions.md are updated)
- [ ] Docs updated if behaviour changed
```

### Reviewing someone's PR
Check, in this order: does it meet the story's acceptance criteria; are there tests that would fail if it broke; does it match the API contract and design; is it readable; are there leftover debug lines, secrets, or large files. Leave specific comments ("this endpoint should return `Not enough data` when the count is below the minimum"). Approve only when you would be comfortable demoing it.

### Definition of Done (summary; the wiki page is the official version)
A story is done when:
- The PR was reviewed and merged into `develop`
- Unit tests and automated checks pass
- It is deployed to the Integration instance
- Every acceptance criterion has been shown to the Product Owner on Integration
- There are no known critical bugs
- The wiki is updated where the story changed documented behaviour

At the end of the sprint, `develop` is merged into `main`, tagged to match the ZenHub milestone, and deployed to Production for the demo.

---

## 7. Working with Claude Code

Claude Code is our coding assistant. It is much more useful when it has the right context and a small task.

### 7.1 Start every session the same way
1. Open the repo folder, make sure you are on your story branch, and start `claude` from the repo root.
2. Claude reads `CLAUDE.md` automatically. That file points it to the design doc, the story file, `docs/decisions.md`, and `docs/progress.md`.
3. Give it **one story** and ask for a plan first. Example:

```
I am working on US1 (#3, View Taxi Demand Map) on branch us1-demand-map.
Read docs/stories/US1.md, docs/design/High-Level-Design.md, and docs/decisions.md.
Do not write code yet. Give me a short plan: files to change, the endpoint it uses,
the tables it reads, and the tests you will write from the acceptance criteria.
Wait for my approval.
```

4. Approve or correct the plan, then ask it to write the tests, then the code, one step at a time.
5. Read the changes (`git diff`). **You are responsible for every line you commit.** Run the tests yourself.

### 7.2 Good habits
- **One story, one session, one branch, one PR.** Start a fresh session for the next story.
- Point to files by name instead of pasting large text.
- If Claude suggests a new library, a different framework, or a change to the API contract, stop and discuss with the team first. Dependencies and the API contract are team decisions.
- Never paste secrets, `.env` contents, AWS keys, or personal data into a prompt.
- Ask Claude to explain code you do not understand. You will have to explain it in review and in the demo.
- If a session gets long and Claude starts forgetting things, ask it to write a handoff note in `docs/progress.md`, then start a new session.

### 7.3 End every session with a handoff
Ask: *"Add a short entry to docs/progress.md: what changed, decisions made, tests status, and what is next."* Review the entry, commit it with your branch. The next person (or the next session) starts from that note.

### 7.4 What not to do
- Do not let Claude push to `develop` or `main`, or run `git push --force`.
- Do not let it edit `CLAUDE.md`, `docs/decisions.md`, or the design doc without you reading the change. These are shared context, so a quiet change affects everyone.
- Do not merge code you have not read or run.

---

## 8. Releases and deployment

- Merging a PR into `develop` deploys to **Integration**.
- At the end of the sprint the Scrum Master or PO opens a PR from `develop` into `main`, the team checks Integration one last time, and the merge is tagged with the release matching the ZenHub milestone (for example `v1.0` for Sprint 1). That deploys to **Production**.
- **Demo rehearsal happens on Production**, not on a laptop. Check Production at least a day before the demo.
- Deployment details (which AWS services, how deploys are triggered) are still open in `docs/decisions.md`. When they are decided, this section will be updated with exact commands.

---

## 9. Code standards

These stay short on purpose. The team will add linter and CI details once the remaining course material on testing and automation is confirmed.

- Follow PEP 8. Use the formatter and linter the team picks (proposed: `black` and `flake8`/`ruff`) and run it before every commit.
- Name things clearly: `zone_hour_stats`, not `zhs`. Functions do one thing.
- Keep views thin. Query code belongs in model or service functions that can be tested without a browser.
- Every new endpoint gets tests for: a normal request, a missing or invalid parameter, and the "too few trips" empty result.
- Never query raw trips in a request. Endpoints read the aggregate tables only.
- Do not commit data files, `.env`, `.venv/`, `__pycache__/`, or editor settings.
- Use the exact wording "Not enough data" in the UI for empty results.

---

## 10. Troubleshooting

| Problem | Try this |
|---|---|
| `command not found: python3` or wrong Python version | Install Python 3.12; on WSL use `sudo apt install python3.12 python3.12-venv` |
| `pip install` fails on a package | Make sure the virtual environment is active (`which python` should point into `.venv`); upgrade pip: `pip install -U pip` |
| `psycopg` or `psycopg2` build error | Install the PostgreSQL client libraries (`brew install libpq` or `sudo apt install libpq-dev`), or use the binary package named in `requirements.txt` |
| `could not connect to server` / `connection refused` | The database is not running. `docker start taxiscope-db` or start your local PostgreSQL service |
| `password authentication failed` | The password or URL in `.env` does not match the database you created |
| `django.db.utils.ProgrammingError: relation ... does not exist` | Run `python manage.py migrate` |
| Push rejected on `develop` or `main` | Expected: branch protection. Push your own branch and open a PR |
| Merge conflict | `git fetch`, merge or rebase `develop` into your branch, resolve file by file, run the tests, push |
| You committed `.env` or a key | Stop. Tell the team immediately. The key must be rotated even if you delete the commit |
| Tests pass locally but fail for a teammate | Usually a missing migration, a missing `.env` value, or data that only exists on your machine. Make tests create their own data |
| Claude Code ignores the project context | Make sure you started it from the repo root and that `CLAUDE.md` is there; ask it to read `CLAUDE.md` and the story file explicitly |

---

## 11. Quick reference

```
# Start of the day
git checkout develop && git pull
source .venv/bin/activate
docker start taxiscope-db            # if you use Docker for the database

# Start a story
git checkout -b us<N>-short-name

# Check your work
python manage.py test

# Share your work
git push -u origin us<N>-short-name
gh pr create --base develop

# After it is merged
git checkout develop && git pull
git branch -d us<N>-short-name
```

**Links:** team wiki (design, Definition of Ready, Definition of Done): https://github.com/gcivil-nyu-org/team5-mon-fall26/wiki

**Who to ask:** Product Owner for priority and acceptance; Scrum Master for process and ZenHub; the team chat for setup problems.
