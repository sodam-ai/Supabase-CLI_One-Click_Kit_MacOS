# Supabase CLI One-Click Kit (macOS)

[한국어](README.md)

A tool for **practicing the Supabase CLI on a Mac with buttons instead of memorised commands**. You click a button in the browser, check the target in Terminal, and only then does it run.

> **Read this first**
> - This is an **unofficial** tool. It is not affiliated with Supabase, Docker or Apple.
> - **It has not been tested on a real Mac yet.** The code was tested on Windows with external commands replaced by fakes. For your first run, use a practice account and an empty project.
> - The screen and the confirmation words are in **Korean**. This guide shows each Korean word you need to see or type.

![First screen of the kit: a status box at the top and buttons grouped by category below](docs/images/01-dashboard.png)

*This picture was drawn from the kit's screen code with Edge on Windows. Fonts on a real Mac may look different.*

## Contents

- [About the project](#about-the-project)
- [Main features](#main-features)
- [Plain-language terms](#plain-language-terms)
- [What you need](#what-you-need)
- [Required programs](#required-programs)
- [Download](#download)
- [Installation](#installation)
- [Quick start](#quick-start)
- [How to run](#how-to-run)
- [Settings](#settings)
- [How to use](#how-to-use)
- [How it works](#how-it-works)
- [Commands](#commands)
- [Test build deploy](#test-build-deploy)
- [Workflow](#workflow)
- [Architecture](#architecture)
- [Security and data flow](#security-and-data-flow)
- [Operating cautions](#operating-cautions)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Update history](#update-history)
- [Files and documents](#files-and-documents)
- [Legal copyright license](#legal-copyright-license)

## About the project

| Item | Details |
|---|---|
| Who it is for | People learning Supabase for the first time, and instructors teaching a class |
| What it does | Runs Supabase CLI install, login, project linking, local practice, queries, deployment and cleanup from buttons |
| Screen | A browser page that opens only inside your own Mac (59 buttons) |
| Confirmation | Most tasks run only after you type a confirmation word in Terminal |
| Price | This kit is free (Apache License 2.0) |

On Windows, use the [Windows kit](https://github.com/sodam-ai/Supabase-CLI_One-Click_Kit). The two kits are built differently.

## Main features

The Korean group name shown on screen is in the first column.

| Group | Buttons | What you can do |
|---|---|---|
| 시작 (Start) | 2 | Check what is installed, choose a practice folder |
| 설치와 계정 (Install and account) | 7 | Install, update and version of the CLI, log in and out, list projects and organizations |
| 프로젝트 (Project) | 4 | Initialize a folder, link an online project, prepare a new app (creates a new online project), service versions |
| 로컬 실습 (Local practice) | 7 | Prepare Docker, start and stop Supabase on your computer, compare and check the database |
| 데이터베이스 (Database) | 10 | Pull and save the structure, save data, migrations, generate types, report |
| 함수와 저장소 (Functions and storage) | 6 | Create, run and list Edge Functions, list secrets, list and download files |
| 인증과 도메인 (Auth and domains) | 5 | SSO and domain lookups, help |
| 원격 변경 (Remote changes) | 7 | Apply database changes, deploy functions, register secrets, upload files, set up domains |
| 삭제 (Delete) | 5 | Reset the local database, stop without backup, delete functions and secrets, remove the CLI |
| 민감 정보 (Sensitive) | 2 | Show project API keys and local connection details |
| 고급 (Advanced) | 1 | Type a `supabase` command yourself |
| 설정 관리 (Settings cleanup) | 2 | Move user settings and npx cache to the Trash |
| 도움말 (Help) | 1 | Fixes by error type |

## Plain-language terms

| Term | Meaning |
|---|---|
| Supabase | An online service that provides a database, login, file storage and more |
| CLI | A program you control by typing commands |
| Terminal | The Mac window where you type commands (`Applications > Utilities > Terminal`) |
| Homebrew | A program that installs developer tools on a Mac |
| Python | The programming language that runs this kit |
| Docker Desktop | A program that runs small servers inside your computer |
| Local / remote | Your computer / Supabase servers on the internet |
| Project ID | The letters and numbers that identify an online project |
| Practice folder | The folder that holds your Supabase work files |
| Schema | The table structure of a database |
| Migration | A file that records a change to the structure |
| Edge Function | A small program that runs on Supabase servers |
| Secret | A password or key used by a function that others must not see |

## What you need

**Required**

- A Mac (Apple Silicon or Intel)
- An internet connection
- A default web browser
- Your administrator password (when installing Homebrew for the first time)
- A [Supabase](https://supabase.com) account (for online features)

**Optional**

- Docker Desktop (for the buttons marked "Docker" below)
- Git (if you download with `git clone`)

**About macOS versions** (checked 2026-12-28)

- Homebrew officially supports [macOS 15 or later](https://docs.brew.sh/Installation). It says 11 to 14 are unsupported but may work.
- Docker Desktop officially supports [the current macOS release and the two before it](https://docs.docker.com/desktop/setup/install/mac-install/), with at least 4 GB of RAM.

## Required programs

| Program | Required? | Version | Official page | Cost |
|---|---|---|---|---|
| Python | Required | 3.9 or later | https://www.python.org/downloads/macos/ | Free |
| Homebrew | Required for the install, update and remove buttons | Latest | https://brew.sh | Free |
| Supabase CLI | Required (install with the kit's `설치` button) | 3.x or later | https://supabase.com/docs/guides/local-development/cli/getting-started | Free |
| Docker Desktop | Optional | Latest | https://docs.docker.com/desktop/setup/install/mac-install/ | Free with conditions (see [Legal](#legal-copyright-license)) |

- Supabase CLI 3.x or later is needed. The kit uses the `--remote` option, which was confirmed in the help output of 3.4.0.
- Supabase's documentation also mentions other container tools such as OrbStack, but **the Docker buttons of this kit accept Docker Desktop only.**
- The Supabase service has free and paid plans. As of 2026-12-28 the free plan allows 2 active projects and pauses a project after 1 week without use. Check the current terms on the [pricing page](https://supabase.com/pricing).

## Download

**Method 1. Latest release (use this if you are new)**

1. Open https://github.com/sodam-ai/Supabase-CLI_One-Click_Kit_MacOS/releases/latest
2. Under **Assets** at the bottom, click `Supabase-CLI_One-Click_Kit_MacOS.zip`.
3. Double-click the ZIP in your `Downloads` folder. (Safari may unzip it while downloading.)
4. A folder named `Supabase-CLI_One-Click_Kit_MacOS` means it worked. Keep the **whole** folder. A single file moved out of it will not work.

**Method 2. Git**

Run in Terminal.

```bash
cd ~
git clone https://github.com/sodam-ai/Supabase-CLI_One-Click_Kit_MacOS.git
```

A `Supabase-CLI_One-Click_Kit_MacOS` folder in your home folder means it worked.

## Installation

The order is **Python → Homebrew → Supabase CLI → (optional) Docker Desktop**.

| Step | What to do | Normal result | If it fails |
|---|---|---|---|
| 1. Python | Download and run the macOS installer from [python.org](https://www.python.org/downloads/macos/) | `python3 --version` in Terminal shows 3.9 or later | Close Terminal, open it again and check |
| 2. Homebrew | Copy the install command from the front page of [brew.sh](https://brew.sh) and paste it into Terminal | `brew --version` shows a version | Run the "Next steps" lines printed at the end of the install |
| 3. Supabase CLI | Open the kit, click **설치** (Install), type `진행` in Terminal | Terminal shows `완료` (done) | [Troubleshooting](#troubleshooting) |
| 4. Docker Desktop (optional) | Install as in the [official guide](https://docs.docker.com/desktop/setup/install/mac-install/) and run it once | Docker Desktop shows it is running | Restart Docker Desktop |

Programs installed with Homebrew are placed under `/opt/homebrew` on Apple Silicon. For Intel Macs the kit also looks in `/usr/local`.

To install without the kit:

```bash
brew install supabase/tap/supabase
supabase --version
```

## Quick start

1. Double-click **`시작.command`** ("start") in the kit folder. (If it will not open, see [Troubleshooting](#troubleshooting).)
2. A Terminal window and a browser page open. **Do not close Terminal.**
3. **설치 경로 점검** (Check install paths) → the status box shows `brew 있음 · … · supabase 있음/없음` (`있음` = found, `없음` = not found). `git`, `node` and `npm` are shown for information only, so `없음` is fine for them. `docker` is needed only for local practice.
4. If supabase is missing, **설치** (Install) → type `진행`.
5. **로그인** (Log in) → type `진행` → approve as the screen tells you.
6. In Finder, make a folder named `supabase-practice` inside `Documents`, then choose it with **실습 폴더 선택** (Choose practice folder).
7. **폴더 초기화** (Initialize folder) → `진행`.
8. **프로젝트 연결** (Link project) → enter the project ID → `진행`. Enter the database password if the CLI asks.
9. **함수 목록** (List functions) → `진행`. If a list appears (it may be empty), the link works.

> Find the project ID with the **프로젝트 목록** (List projects) button, or in the dashboard address `supabase.com/dashboard/project/<ID>`.

![Four-step picture: install, log in, project, choose a task](docs/images/02-lesson.png)

*This appears when you expand "그림으로 따라 하기" (follow the pictures) at the bottom of the screen. Clicking the pictures does nothing.*

## How to run

| Method | How | When |
|---|---|---|
| Browser screen | Double-click `시작.command` | Normally |
| Number menu (text only) | Double-click `터미널.command` ("terminal") | When the browser does not open |
| Directly from Terminal | Commands below | When double-click is blocked |

```bash
cd ~/Downloads/Supabase-CLI_One-Click_Kit_MacOS
zsh 시작.command              # browser screen
zsh 시작.command --terminal   # number menu
```

Change the path after `cd` to where your folder is. You can type `cd ` in Terminal and drag the folder onto the window to fill in the path.

**To quit:** after a task finishes, press `Control + C` in Terminal. In the number menu you can also enter `0`. Closing only the browser leaves the kit running.

## Settings

**Nothing has to be set up.** You do not need to create any settings file.

| Setting | How |
|---|---|
| Light / dark screen | ☀ ☾ at the top right (remembered by the browser) |
| Practice folder | **실습 폴더 선택** button (choose again after reopening the kit) |

**Practice folder rules:** it must be a separate folder inside your home folder. The kit refuses the home folder itself, the `Desktop`, `Documents` and `Downloads` folders themselves, the kit folder (inside or around it), anything under `Library`, and hidden folders whose name starts with `.`. Make a folder one level down, such as `Documents/supabase-practice`.

**Optional environment variables** (not required)

| Name | Purpose |
|---|---|
| `SUPABASE_ACCESS_TOKEN` | Authenticate with a token instead of logging in |
| `SUPABASE_DB_PASSWORD` | Database password for remote database tasks (different from your login password) |
| `DOCKER_HOST`, `DOCKER_CONTEXT` | **If set, the Docker buttons stop.** `unset DOCKER_HOST DOCKER_CONTEXT` |

To set a password without leaving it in your command history, run this in the same Terminal window.

```bash
read -s SUPABASE_DB_PASSWORD     # what you type is not shown
export SUPABASE_DB_PASSWORD
zsh 시작.command
```

## How to use

### What happens when you click a button

1. Click a button in the browser.
2. **Switch to the Terminal window.**
3. If a value is requested (project ID, name and so on), type it. Pressing Enter with nothing cancels.
4. Read the command and target, then type **exactly the confirmation word** requested.
5. The result appears in Terminal, and a summary shows in the browser status box within about 2 seconds.

Buttons cannot be clicked until the task ends. "이번 창의 최근 작업" (recent tasks) under the status box keeps the last 10.

### Before you click button 12 "새 앱 준비" (prepare new app)

> ⚠️ **Do not click it casually.** It only asks for `진행`, but the `supabase bootstrap` command it runs downloads sample files into the practice folder, **creates a new online project** in your account, pushes the sample database structure to it, and saves a **`.env` file containing the service key and database connection details** in the folder.

- Use it only in an empty practice folder and never share the `.env` file.
- The new project may count against the free plan project limit or cost money.
- This button has not been tested for real. If no question appears and it seems stuck, stop with `Control + C` and run `supabase bootstrap` in Terminal yourself.

### Confirmation words

| Word | Meaning | When |
|---|---|---|
| `진행` | proceed | Most tasks |
| `확인` | confirm | Remote changes and deletions |
| `시작` | start | Starting local Supabase |
| `열기` | open | Docker Desktop is off and must be opened |
| `표시` | show | Showing keys or connection details |
| `제거` | remove | Removing the CLI |
| `직접 실행` | run directly | Direct command |
| `휴지통 이동` | move to Trash | Settings or cache cleanup (type the folder name first) |

If you cannot type Korean, copy the word above and paste it.

### Files that get created

**스키마 저장** (save schema), **데이터 저장** (save data), **로컬 타입 저장** and **서버 타입 저장** (save local / server types) create a new `export-date-time.sql` or `.ts` file in the practice folder. A failed run can leave an incomplete file. The files may contain data, so do not upload them to a public repository.

### Removing things

| What to remove | How |
|---|---|
| Supabase CLI | **CLI 제거** button → `제거` |
| Saved settings and login files (`~/.supabase`) | **로그아웃** (log out) first → **사용자 설정 정리** |
| Supabase cache downloaded by npx | **Supabase npx 캐시 선택 정리** |
| The kit | Move the kit folder to the Trash |

Cleanup does not make a backup. You can restore until you empty the Trash. The kit does not remove Homebrew, Python or Docker Desktop.

## How it works

1. `시작.command` finds Python 3.9 or later and runs `kit.py`.
2. `kit.py` reads the button list in `menu.json` and fills it into `dashboard.html`.
3. It opens a small web server reachable only from inside your Mac and starts the browser.
4. When you click, the button number goes to the server, and the command runs after you confirm in Terminal.
5. For tasks that target an online project, it adds `--remote=<ID>` of the linked project.

## Commands

`<ID>` is the linked project ID and `<value>` is what you type in Terminal.
**Folder**: choose a practice folder first / **Link**: link a project first / **Docker**: Docker Desktop required

| # | Button (on screen) | What actually runs | Needs |
|---|---|---|---|
| 1 | 설치 경로 점검 (check install paths) | Looks for brew, git, node, npm, python3, docker, supabase | |
| 2 | 실습 폴더 선택 (choose folder) | Finder folder chooser | |
| 3 | 설치 (install) | `brew install --formula supabase/tap/supabase` | Homebrew |
| 4 | 업데이트 (update) | `brew upgrade --formula supabase/tap/supabase` | Homebrew |
| 5 | 버전 (version) | `supabase --version` | |
| 6 | 로그인 (log in) | `supabase login` | |
| 7 | 로그아웃 (log out) | `supabase logout` | |
| 8 | 프로젝트 목록 (list projects) | `supabase projects list` | |
| 9 | 조직 목록 (list organizations) | `supabase orgs list` | |
| 10 | 폴더 초기화 (initialize folder) | `supabase init` | Folder |
| 11 | 프로젝트 연결 (link project) | `supabase link --project-ref <value>` | Folder |
| 12 | 새 앱 준비 (prepare new app) ⚠️ | `supabase bootstrap` | Folder |
| 13 | 서비스 버전 (service versions) | `supabase services` | Folder |
| 14 | Docker 열고 대기 (open Docker and wait) | Checks Docker, opens the app if needed (up to 3 minutes) | Docker |
| 15 | 로컬 시작 (start local) | `supabase start` | Folder, Docker |
| 16 | 로컬 중지 (stop local) | `supabase stop` | Folder, Docker |
| 17 | 상태 확인 (check status) | `supabase status` (shows success only) | Folder, Docker |
| 18 | DB 비교 (compare database) | `supabase db diff` | Folder, Docker |
| 19 | 차이 저장 (save difference) | `supabase db diff -f <value>` | Folder, Docker |
| 20 | DB 검사 (check database) | `supabase db lint` | Folder, Docker |
| 21 | 서버 스키마 받기 (pull server schema) | `supabase db pull --remote=<ID>` | Folder, Link, Docker |
| 22 | 스키마 저장 (save schema) | `supabase db dump --remote=<ID>` → file | Folder, Link, Docker |
| 23 | 데이터 저장 (save data) | `supabase db dump --data-only --remote=<ID>` → file | Folder, Link, Docker |
| 24 | 변경 파일 생성 (new migration file) | `supabase migration new <value>` | Folder |
| 25 | 변경 목록 (list migrations) | `supabase migration list --remote=<ID>` | Folder, Link |
| 26 | 로컬 적용 (apply locally) | `supabase migration up` | Folder, Docker |
| 27 | 변경 합치기 (squash migrations) | `supabase migration squash` | Folder (the CLI may require Docker) |
| 28 | 로컬 타입 저장 (save local types) | `supabase gen types typescript --local` → file | Folder, Docker |
| 29 | 서버 타입 저장 (save server types) | `supabase gen types typescript --remote=<ID>` → file | Folder, Link |
| 30 | DB 보고서 (database report) | `supabase inspect report --remote=<ID>` | Folder, Link |
| 31 | 함수 만들기 (create function) | `supabase functions new <value>` | Folder |
| 32 | 로컬 함수 실행 (run functions locally) | `supabase functions serve` | Folder, Docker |
| 33 | 함수 목록 (list functions) | `supabase functions list --remote=<ID>` | Folder, Link |
| 34 | 비밀값 목록 (list secrets) | `supabase secrets list --remote=<ID>` | Folder, Link |
| 35 | 파일 목록 (list files) | `supabase storage ls <value> --experimental --remote=<ID>` | Folder, Link |
| 36 | 파일 받기 (download file) | `supabase storage cp <value> <value> --experimental --remote=<ID>` | Folder, Link |
| 37 | SSO 목록 (list SSO) | `supabase sso list --remote=<ID>` | Folder, Link |
| 38 | SSO 상세 (SSO details) | `supabase sso info --remote=<ID>` | Folder, Link |
| 39 | 도메인 정보 (domain info) | `supabase domains get --remote=<ID>` | Folder, Link |
| 40 | 키 관리 도움말 (key help) | `supabase projects api-keys --help` | |
| 41 | 명령 도움말 (command help) | `supabase --help` | |
| 42 | DB 반영 전 미리보기 후 적용 (preview, then push database) ⚠️ | `supabase db push --remote=<ID> --dry-run`, then the same without `--dry-run` | Folder, Link |
| 43 | 함수 하나 배포 (deploy one function) ⚠️ | `supabase functions deploy <value> --remote=<ID>` | Folder, Link |
| 44 | 전체 함수 배포 (deploy all functions) ⚠️ | `supabase functions deploy --remote=<ID>` | Folder, Link |
| 45 | 비밀값 파일 등록 (register secrets file) ⚠️ | `supabase secrets set --env-file <value> --remote=<ID>` | Folder, Link |
| 46 | 파일 올리기 (upload file) ⚠️ | `supabase storage cp <value> <value> --experimental --remote=<ID>` | Folder, Link |
| 47 | 도메인 생성 (create domain) ⚠️ | `supabase domains create --custom-hostname <value> --remote=<ID>` | Folder, Link |
| 48 | 도메인 활성화 (activate domain) ⚠️ | `supabase domains activate --remote=<ID>` | Folder, Link |
| 49 | 로컬 DB 재설정 (reset local database) 🗑️ | `supabase db reset --local` | Folder, Docker |
| 50 | 백업 없이 중지 (stop without backup) 🗑️ | `supabase stop --no-backup` | Folder, Docker |
| 51 | 함수 삭제 (delete function) 🗑️ | `supabase functions delete <value> --remote=<ID>` | Folder, Link |
| 52 | 비밀값 제거 (remove secret) 🗑️ | `supabase secrets unset <value> --remote=<ID>` | Folder, Link |
| 53 | CLI 제거 (remove CLI) 🗑️ | `brew uninstall --formula supabase/tap/supabase` | Homebrew |
| 54 | 프로젝트 API 키 표시 (show project API keys) 🔒 | `supabase projects api-keys --remote=<value>` | |
| 55 | 로컬 연결 정보와 키 표시 (show local details and keys) 🔒 | `supabase status` | Folder, Docker |
| 56 | 직접 명령 (direct command) ⚠️ | `supabase <value>` | Folder |
| 57 | 사용자 설정 정리 (clean user settings) | Moves `~/.supabase` to the Trash | |
| 58 | Supabase npx 캐시 선택 정리 (clean npx cache) | Moves Supabase bundles in `~/.npm/_npx` to the Trash | |
| 59 | 오류별 해결 방법 (fixes by error) | Prints error guidance | |

⚠️ changes remote data / 🗑️ deletes / 🔒 sensitive

Buttons 18, 19, 20, 26, 28, 32 and 49 need local Supabase to be running. Run button 15 (start local) first.

Buttons 3, 4 and 53 first check with `brew list` whether the CLI is installed. A CLI installed some other way than Homebrew shows up as not there for update and removal.

## Test build deploy

### Build

There is no build step. The downloaded files run as they are.

### Test (developers and administrators)

The repository has no automated test files. After a change, run these in the kit folder.

```bash
python3 -m json.tool menu.json > /dev/null                               # button list syntax
python3 -c "import ast; ast.parse(open('kit.py', encoding='utf8').read())"   # Python syntax
zsh -n 시작.command && zsh -n 터미널.command                                  # launcher syntax
```

No output means everything is fine.

**Checked before publishing (2026-12-28, on Windows)**

| Check | Result |
|---|---|
| All 59 buttons run with fake external commands | All passed |
| Local server rejects bad requests | Passed |
| Python 3.9 grammar, `menu.json` format | Passed |

**Not checked:** running on a real Mac, `.command` syntax (no zsh available), a real Supabase account, Docker integration, a real deployment.

### Deploy (to your Supabase project)

| What | Order |
|---|---|
| Database structure | Button 24 creates a migration file → write it → button 15 (start local) → button 26 tests locally → button 42 (check the preview, then type `확인`) |
| Functions | Button 31 creates → button 15 (start local) → button 32 tests locally (end it with `Control + C`) → button 43 or 44 |
| Secrets | Prepare a `.env` file → button 45 |

The first time, always use a **practice project**. There is no undo.

### Handing the kit to others (instructors)

A ZIP from GitHub keeps the execute permission. If you make your own ZIP, make it **on a Mac**. Compressing on Windows can drop the permission.

## Workflow

### First-time order

The path from downloading the kit to your first lookup.

```mermaid
flowchart TD
    A["1. Download the kit"] --> B["2. Open 시작.command"]
    B --> C["3. Check install paths"]
    C --> D{"Is supabase there?"}
    D -- "No" --> E["4. Install"]
    D -- "Yes" --> F["5. Log in"]
    E --> F
    F --> G["6. Choose practice folder"]
    G --> H["7. Initialize folder"]
    H --> I["8. Link project"]
    I --> J["9. List functions"]
```

| Step | What you do |
|---|---|
| 1–2 | Get the kit and open `시작.command` |
| 3–4 | Check for the CLI and install it if missing |
| 5 | Log in to Supabase |
| 6–7 | Choose and initialize the practice folder |
| 8–9 | Link an online project and confirm with the function list |

### Safety steps for tasks that change data

Remote change and delete buttons run only after confirmation.

```mermaid
flowchart TD
    A["Remote change or delete button"] --> B["Target and command shown in Terminal"]
    B --> C{"Is the word correct?"}
    C -- "No" --> X["Cancelled, that command does not run"]
    C -- "Yes" --> D["For online tasks, check again that the linked project is unchanged"]
    D --> E["Command runs"]
```

| Step | Explanation |
|---|---|
| Show | The command and target are shown. Button 42 first lists the pending changes |
| Type | A different word cancels |
| Recheck | It stops if the linked project changed in the meantime |
| Run | The command runs |

Button 12 (prepare new app) and button 56 (direct command) can also change online content, but they are not in the "remote change or delete" groups of this diagram. Button 12 asks for `진행` and button 56 for `직접 실행`.

> The Mermaid diagrams were confirmed to display as pictures on the GitHub website (2026-12-28). Some editors and viewers show them as code. In that case view the page on GitHub or read the table below each diagram.

## Architecture

How the parts connect.

```mermaid
flowchart TB
    U(["Me"])
    subgraph MAC["My Mac"]
        B["Browser screen (dashboard.html)"]
        K["Kit program (kit.py)"]
        M["Button list (menu.json)"]
        T["Terminal"]
        C["Supabase CLI"]
        H["Homebrew"]
        D["Docker Desktop (some features)"]
        F["Practice folder"]
    end
    subgraph NET["Internet"]
        S["Supabase servers"]
        R["Homebrew repositories"]
    end
    U -->|"click a button"| B
    U -->|"type confirmation word"| T
    B <-->|"127.0.0.1"| K
    M --> K
    K <--> T
    K --> C
    K --> H
    K --> D
    C --> D
    C <--> F
    C <--> S
    H <--> R
```

| Part | Role |
|---|---|
| `dashboard.html` | Screen with buttons and status |
| `kit.py` | Server, confirmation steps, command execution |
| `menu.json` | Button names and commands |
| Terminal | Confirmation input and result output |
| Supabase CLI | The actual Supabase work |
| Homebrew | Install, update and remove the CLI |
| Docker Desktop | Local practice and some database tasks |

`kit.py` also contains code for other tools, but this kit runs only the Supabase buttons in `menu.json`.

## Security and data flow

Where information goes when you click a button.

```mermaid
sequenceDiagram
    participant U as Me
    participant B as Browser
    participant K as kit.py
    participant T as Terminal
    participant C as Supabase CLI
    participant S as Supabase servers
    U->>B: Click a button
    B->>K: Send button number and check value
    K->>K: Check address, origin and check value
    K->>T: Ask for confirmation word
    U->>T: Type confirmation word
    K->>C: Run command
    C->>S: Request (online tasks)
    S-->>C: Result
    C-->>T: Output
    B->>K: Ask for status (about every 2 seconds)
    K-->>B: Status summary
```

| Step | Explanation |
|---|---|
| 1 | The browser sends only the button number, never command text |
| 2 | The server checks the address, the origin and a check value. The value is made fresh each time the kit starts and used until it quits |
| 3 | It runs only after the confirmation word arrives in Terminal |
| 4 | Internet traffic is done by the CLI and Homebrew |
| 5 | The browser shows a summary only. Detailed results such as lists are in Terminal |

**What is protected**

- The server is reachable only at `127.0.0.1` (your Mac). The port number changes on every run.
- Requests with another address or origin, or a wrong check value, are rejected.
- The screen loads no outside fonts, images or scripts.
- The kit keeps no access log and sends nothing to a server of its own.

**Remaining risks**

- While the kit is running, **other programs or users on the same Mac** can reach that address. On a shared Mac, quit with `Control + C` when done.
- Displayed keys stay in the Terminal scroll history. **Button 15 (start local)** can also print keys in Terminal. Turn off screen sharing and recording first.
- A **direct command** runs as typed, without the automatic target checks.
- Homebrew and the Supabase CLI may send usage statistics under their own policies.

**What is stored**

| What | Where |
|---|---|
| Light / dark choice | Browser storage |
| Login information | Managed by the Supabase CLI (Mac Keychain or `~/.supabase`) |
| Project link | `supabase/.temp/project-ref` in the practice folder |
| Files made by button 12 | Sample files and `.env` (service key, database connection details) in the practice folder |
| Exported files | `export-*` in the practice folder |

## Operating cautions

- Do not practice with a production account or real customer data.
- Deletions and remote changes may not be reversible. Back up first.
- Deployment, storage, domains and similar features can cost money.
- Do not paste passwords or keys into name or path fields.
- Do not choose a folder containing untrusted code as your practice folder.
- Do not upload `.env` or `export-*` files to a public repository.

## Troubleshooting

Korean messages are shown as they appear on screen.

| Symptom | Cause | Fix |
|---|---|---|
| Will not open, "unidentified developer" | Mac security check | Try to open once, then **Apple menu > System Settings > Privacy & Security > Security** → **Open Anyway** → login password. First make sure you downloaded the file yourself ([Apple guide](https://support.apple.com/guide/mac-help/mh40616/mac)) |
| Will not run, no access privileges | Execute permission missing | In the kit folder: `chmod +x 시작.command 터미널.command` |
| "Python 3.9 이상이 필요합니다" | No Python | [Installation](#installation) step 1 |
| Browser does not open | Default browser problem | If it switches to the number menu, enter numbers. If not, paste the `http://127.0.0.1:…` address shown in Terminal into a browser, or use `터미널.command` |
| "Homebrew가 필요합니다" | No Homebrew | [Installation](#installation) step 2 |
| "설치 메뉴를 먼저 확인하세요" | CLI not found | **설치** button, reopen Terminal |
| "취소했습니다" (cancelled) | Wrong confirmation word | Type the [confirmation word](#confirmation-words) exactly |
| "먼저 실습 폴더를 선택하세요" | No folder chosen | Button 2 |
| "홈 안에 별도로 만든 실습 폴더를…" | Folder not allowed | [Practice folder rules](#settings) |
| "연결된 프로젝트 ID를 확인할 수 없습니다" | Not linked | Button 11 |
| Initialize folder fails and Terminal says in English that the config file already exists | `supabase init` run again | Do not overwrite, go to button 11 |
| "로컬 Docker 컨텍스트를 확인하세요" | A tool other than Docker Desktop | `docker context use desktop-linux` |
| "지정된 Docker 환경이 있습니다" | Environment variable set | `unset DOCKER_HOST DOCKER_CONTEXT` and run again |
| Docker not ready within 3 minutes | Slow start | Start Docker Desktop yourself and try again |
| Database password authentication failed | Wrong database password | Check it in the Supabase dashboard |
| It failed but no detail is shown | Version, project and organization lists, service versions, type saving, DB report, storage list, download and upload, SSO and domain actions, and new app show a summary only | Run the same command in Terminal (for example `supabase projects list`) |
| Buttons cannot be clicked | Another task is running | Answer the question in Terminal. Stop long-running tasks such as button 32 (run functions locally) with `Control + C` in Terminal. The kit stays open and shows a message starting with `중단` (stopped) |
| "연결을 확인할 수 없습니다" | The kit has quit | Run `시작.command` again |

You can also search by English error words under **오류별 원인과 해결 방법** (causes and fixes by error) at the bottom of the screen. That list also contains entries for other tools (such as Vercel), so skip the ones that do not apply. Raw error text can contain keys, so do not share it whole.

## FAQ

**Q. Is this an official Supabase tool?**
No. It is an unofficial tool made by SoDam AI Studio.

**Q. Is it free?**
The kit is free. The Supabase service and Docker Desktop can cost money depending on conditions.

**Q. Can I use it on Windows?**
No. Use the [Windows kit](https://github.com/sodam-ai/Supabase-CLI_One-Click_Kit).

**Q. Is it confirmed to work on a Mac?**
Not yet. Try it in a practice setting first.

**Q. Why are the confirmation words Korean?**
The kit was made for classes taught in Korean.

**Q. May I use it in a paid course?**
The kit is under Apache License 2.0, so yes. Keep the copyright and license notices. Check the terms of outside tools such as Docker Desktop separately.

**Q. Does it send my data anywhere?**
The kit itself does not. The CLI talks to Supabase servers.

**Q. I closed the browser but Terminal is still running.**
That is normal. Press `Control + C` in Terminal.

## Update history

<details>
<summary><b>v1.0.0 · 2026-12-28 · First release</b></summary>

- Added the original macOS kit (59 buttons, execute permission set on the launchers)
- Fixed button 40 "키 관리 도움말" (key help), which always failed
- Corrected `NOTICE`, `사용안내.txt` and `명령목록.txt` to match the actual contents
- Added the Korean and English README and screen pictures
- Added a download ZIP on GitHub Releases
- Applied a documentation review: added the cautions for "새 앱 준비" (prepare new app), corrected the check value, troubleshooting and deployment order descriptions, and corrected `사용안내.txt`

</details>

No change history from before publishing is kept in this repository.

## Files and documents

```text
Supabase-CLI_One-Click_Kit_MacOS/
├─ 시작.command          run with the browser screen
├─ 터미널.command        run with the number menu
├─ kit.py                kit program
├─ menu.json             button list
├─ dashboard.html        screen template (do not open directly, use 시작.command)
├─ 사용안내.txt          short class guide (Korean)
├─ 명령목록.txt          command list per button (Korean)
├─ README.md             Korean manual
├─ README.en.md          English manual (this document)
├─ LICENSE               full text of Apache License 2.0
├─ NOTICE                copyright, trademark and third-party notices
└─ docs/images/          pictures for the manuals
```

## Legal copyright license

**License:** [Apache License 2.0](LICENSE) (SPDX: `Apache-2.0`)
**Copyright:** Copyright 2026 SoDam AI Studio

| You may | You must |
|---|---|
| Use, copy, modify, redistribute, sell and use commercially | Pass on `LICENSE` and `NOTICE`, keep copyright notices, mark files you changed |

- A patent license is included. It ends if you bring a patent lawsuit over this kit.
- No right to use trademarks is granted.
- **There is no warranty.** You are responsible for data loss, charges and other results of use (License sections 7 and 8).

**Outside tools** (not bundled or distributed with the kit; each has its own terms)

| Tool | License or terms | Commercial use |
|---|---|---|
| [Supabase CLI](https://github.com/supabase/cli) | MIT | Allowed |
| [Homebrew](https://github.com/Homebrew/brew) | BSD 2-Clause | Allowed |
| [Python](https://docs.python.org/3/license.html) | PSF License | Allowed |
| [Docker Desktop](https://docs.docker.com/subscription/desktop-license/) | Docker subscription agreement (not open source) | Free for small businesses with fewer than 250 employees and under US $10 million annual revenue, personal use, education and non-commercial open source. Larger organizations and government entities pay |
| [Supabase service](https://supabase.com/terms) | Terms of service, [pricing](https://supabase.com/pricing) | As the terms and plan allow |

- "Supabase", "Docker", "Apple", "Mac", "macOS" and "Python" are trademarks of their owners.
- The kit collects no personal information. If you put personal information into practice data, you are responsible for following the laws that apply (in Korea, the Personal Information Protection Act).
- **Needs checking:** whether a kit with 'Supabase' in its name may be sold as a paid product has not been verified. Check Supabase's trademark terms before selling it.
- This description is not legal advice. Get professional review before important commercial distribution.
