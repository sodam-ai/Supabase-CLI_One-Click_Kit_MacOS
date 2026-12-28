# Supabase CLI 원클릭 키트 (macOS)

[English](README.en.md)

Mac에서 **Supabase CLI를 명령어를 외우지 않고 버튼으로 실습**하는 도구입니다. 브라우저에서 버튼을 누르면, 터미널에서 대상을 확인한 뒤에 실행합니다.

> **먼저 알아 두세요**
> - Supabase, Docker, Apple과 관계없는 **비공식** 도구입니다.
> - **실제 Mac에서는 아직 시험하지 않았습니다.** 코드는 Windows에서 외부 명령을 가짜로 바꿔 시험했습니다. 처음 쓸 때는 연습용 계정과 빈 프로젝트를 사용하세요.
> - 화면과 확인 단어는 **한국어**입니다.

![키트의 첫 화면. 위쪽에 상태 칸, 아래에 분류별 버튼이 있다](docs/images/01-dashboard.png)

*위 그림은 키트의 화면 코드를 Windows의 Edge로 그린 것입니다. Mac 실제 화면과 글꼴이 다를 수 있습니다.*

## 목차

- [프로젝트 소개](#프로젝트-소개)
- [주요 기능](#주요-기능)
- [쉬운 용어](#쉬운-용어)
- [사전 준비물](#사전-준비물)
- [필요 프로그램](#필요-프로그램)
- [다운로드 방법](#다운로드-방법)
- [설치 방법](#설치-방법)
- [빠른 시작](#빠른-시작)
- [실행 방법](#실행-방법)
- [설정 방법](#설정-방법)
- [사용 방법](#사용-방법)
- [작동 방법](#작동-방법)
- [명령어](#명령어)
- [테스트 빌드 배포](#테스트-빌드-배포)
- [워크플로우](#워크플로우)
- [아키텍처](#아키텍처)
- [보안과 데이터 흐름](#보안과-데이터-흐름)
- [운영 주의사항](#운영-주의사항)
- [문제 해결](#문제-해결)
- [자주 묻는 질문](#자주-묻는-질문)
- [업데이트 내용](#업데이트-내용)
- [파일과 문서 위치](#파일과-문서-위치)
- [법률 저작권 라이선스](#법률-저작권-라이선스)

## 프로젝트 소개

| 항목 | 내용 |
|---|---|
| 누구를 위한 것 | Supabase를 처음 배우는 사람, 수업을 진행하는 강사 |
| 무엇을 하나 | Supabase CLI 설치, 로그인, 프로젝트 연결, 로컬 실습, 조회, 배포, 정리를 버튼으로 실행 |
| 화면 | 내 Mac 안에서만 열리는 브라우저 화면 (버튼 59개) |
| 확인 방식 | 대부분의 작업은 터미널에 확인 단어를 입력해야 실행 |
| 가격 | 이 키트는 무료 (Apache License 2.0) |

Windows를 쓴다면 [Windows판 키트](https://github.com/sodam-ai/Supabase-CLI_One-Click_Kit)를 사용하세요. 두 키트는 구성이 다릅니다.

## 주요 기능

| 분류 | 버튼 수 | 할 수 있는 일 |
|---|---|---|
| 시작 | 2 | 설치 여부 점검, 실습 폴더 고르기 |
| 설치와 계정 | 7 | CLI 설치·업데이트·버전, 로그인·로그아웃, 프로젝트·조직 목록 |
| 프로젝트 | 4 | 폴더 초기화, 온라인 프로젝트 연결, 새 앱 준비(새 온라인 프로젝트 생성), 서비스 버전 |
| 로컬 실습 | 7 | Docker 준비, 내 컴퓨터에서 Supabase 시작·중지, DB 비교·검사 |
| 데이터베이스 | 10 | 구조 받기·저장, 데이터 저장, 마이그레이션, 타입 만들기, 보고서 |
| 함수와 저장소 | 6 | Edge Function 만들기·실행·목록, 비밀값 목록, 파일 목록·받기 |
| 인증과 도메인 | 5 | SSO·도메인 조회, 도움말 |
| 원격 변경 | 7 | DB 반영, 함수 배포, 비밀값 등록, 파일 올리기, 도메인 설정 |
| 삭제 | 5 | 로컬 DB 재설정, 백업 없이 중지, 함수·비밀값 삭제, CLI 제거 |
| 민감 정보 | 2 | 프로젝트 API 키, 로컬 연결 정보 표시 |
| 고급 | 1 | `supabase` 명령 직접 입력 |
| 설정 관리 | 2 | 사용자 설정과 npx 캐시를 휴지통으로 이동 |
| 도움말 | 1 | 오류별 해결 방법 |

## 쉬운 용어

| 용어 | 뜻 |
|---|---|
| Supabase | 데이터베이스, 로그인, 파일 저장 등을 제공하는 온라인 서비스 |
| CLI | 글자 명령으로 조작하는 프로그램 |
| 터미널 | Mac에서 글자 명령을 입력하는 창 (`응용 프로그램 > 유틸리티 > 터미널`) |
| Homebrew | Mac에 개발 도구를 설치해 주는 프로그램 |
| Python | 이 키트를 움직이는 프로그램 언어 |
| Docker Desktop | 내 컴퓨터 안에 작은 서버를 띄우는 프로그램 |
| 로컬 / 원격 | 내 컴퓨터 / 인터넷의 Supabase 서버 |
| 프로젝트 ID | 온라인 프로젝트를 구별하는 영문·숫자 값 |
| 실습 폴더 | 내 Supabase 작업 파일을 두는 폴더 |
| 스키마 | 데이터베이스의 표 구조 |
| 마이그레이션 | 구조를 바꾼 내용을 적어 둔 파일 |
| Edge Function | Supabase 서버에서 실행되는 작은 프로그램 |
| 비밀값(secret) | 함수가 쓰는 암호·키처럼 남에게 보이면 안 되는 값 |

## 사전 준비물

**필수**

- Mac (Apple Silicon 또는 Intel)
- 인터넷 연결
- 기본 브라우저
- 관리자 암호 (Homebrew를 처음 설치할 때)
- [Supabase](https://supabase.com) 계정 (온라인 기능을 쓸 때)

**선택**

- Docker Desktop (아래 "Docker가 필요한 버튼"을 쓸 때)
- Git (`git clone`으로 받을 때)

**macOS 버전 안내** (2026-12-28 확인)

- Homebrew 공식 지원: [macOS 15 이상](https://docs.brew.sh/Installation). 11~14는 지원 대상이 아니지만 동작할 수도 있다고 안내합니다.
- Docker Desktop 공식 지원: [최신 macOS와 그 이전 두 개 버전](https://docs.docker.com/desktop/setup/install/mac-install/), 메모리 4GB 이상.

## 필요 프로그램

| 프로그램 | 필수 여부 | 버전 | 공식 주소 | 비용 |
|---|---|---|---|---|
| Python | 필수 | 3.9 이상 | https://www.python.org/downloads/macos/ | 무료 |
| Homebrew | 설치·업데이트·제거 버튼에 필수 | 최신 | https://brew.sh | 무료 |
| Supabase CLI | 필수 (키트의 `설치` 버튼으로 설치) | 3.x 이상 | https://supabase.com/docs/guides/local-development/cli/getting-started | 무료 |
| Docker Desktop | 선택 | 최신 | https://docs.docker.com/desktop/setup/install/mac-install/ | 조건부 무료 ([법률](#법률-저작권-라이선스) 참고) |

- Supabase CLI는 3.x 이상이 필요합니다. 키트가 `--remote` 옵션을 사용하며, 3.4.0의 도움말에서 이 옵션을 확인했습니다.
- Supabase 문서는 OrbStack 같은 다른 컨테이너 도구도 안내하지만, **이 키트의 Docker 버튼은 Docker Desktop만 받아들입니다.**
- Supabase 서비스에는 무료 요금제와 유료 요금제가 있습니다. 2026-12-28 기준 무료 요금제는 활성 프로젝트 2개까지이고, 1주일 동안 쓰지 않으면 일시 정지됩니다. 최신 조건은 [요금 안내](https://supabase.com/pricing)를 확인하세요.

## 다운로드 방법

**방법 1. 최신 릴리스 받기 (처음이라면 이 방법)**

1. https://github.com/sodam-ai/Supabase-CLI_One-Click_Kit_MacOS/releases/latest 를 엽니다.
2. 아래쪽 **Assets**에서 `Supabase-CLI_One-Click_Kit_MacOS.zip`을 누릅니다.
3. `다운로드` 폴더의 ZIP을 더블클릭해 풉니다. (Safari는 받으면서 자동으로 풀 수 있습니다.)
4. `Supabase-CLI_One-Click_Kit_MacOS` 폴더가 생기면 정상입니다. 폴더 **통째로** 보관하세요. 파일 하나만 옮기면 열리지 않습니다.

**방법 2. Git으로 받기**

터미널에서 실행합니다.

```bash
cd ~
git clone https://github.com/sodam-ai/Supabase-CLI_One-Click_Kit_MacOS.git
```

홈 폴더에 `Supabase-CLI_One-Click_Kit_MacOS` 폴더가 생기면 정상입니다.

## 설치 방법

순서는 **Python → Homebrew → Supabase CLI → (선택) Docker Desktop**입니다.

| 단계 | 할 일 | 정상 결과 | 안 되면 |
|---|---|---|---|
| 1. Python | [python.org](https://www.python.org/downloads/macos/)에서 macOS 설치 파일을 받아 설치 | 터미널에서 `python3 --version`이 3.9 이상 | 터미널을 닫고 다시 연 뒤 확인 |
| 2. Homebrew | [brew.sh](https://brew.sh) 첫 화면의 설치 명령을 복사해 터미널에 붙여 넣기 | `brew --version`에 버전 표시 | 설치 끝에 나오는 "Next steps" 안내를 그대로 실행 |
| 3. Supabase CLI | 키트를 열고 **설치** 버튼 → 터미널에 `진행` 입력 | 터미널에 `완료` 표시 | [문제 해결](#문제-해결) |
| 4. Docker Desktop (선택) | [공식 안내](https://docs.docker.com/desktop/setup/install/mac-install/)대로 설치하고 한 번 실행 | Docker Desktop이 실행 중으로 표시 | Docker Desktop을 다시 시작 |

Homebrew로 설치한 프로그램은 Apple Silicon에서는 `/opt/homebrew` 아래에 놓입니다. Intel Mac용으로는 키트가 `/usr/local`도 함께 찾습니다.

키트 없이 직접 설치하려면:

```bash
brew install supabase/tap/supabase
supabase --version
```

## 빠른 시작

1. 키트 폴더에서 **`시작.command`**를 더블클릭합니다. (안 열리면 [문제 해결](#문제-해결))
2. 터미널 창과 브라우저 화면이 열립니다. **터미널은 닫지 마세요.**
3. **설치 경로 점검** → 상태 칸에 `brew 있음 · … · supabase 있음/없음`이 보입니다. `git`, `node`, `npm`은 참고 표시라 `없음`이어도 괜찮고, `docker`는 로컬 실습을 할 때만 필요합니다.
4. supabase가 없으면 **설치** → 터미널에 `진행` 입력.
5. **로그인** → `진행` 입력 → 화면 안내에 따라 승인.
6. Finder에서 `문서` 안에 `supabase-practice` 폴더를 만들고, **실습 폴더 선택**에서 고릅니다.
7. **폴더 초기화** → `진행`.
8. **프로젝트 연결** → 프로젝트 ID 입력 → `진행`. CLI가 DB 암호를 물으면 입력합니다.
9. **함수 목록** → `진행`. 목록(비어 있을 수 있음)이 나오면 연결 성공입니다.

> 프로젝트 ID는 **프로젝트 목록** 버튼의 결과, 또는 Supabase 대시보드 주소 `supabase.com/dashboard/project/<ID>`에서 확인합니다.

![설치, 로그인, 프로젝트, 할 일 고르기의 4단계 그림](docs/images/02-lesson.png)

*화면 아래 "그림으로 따라 하기"를 펼치면 보이는 그림입니다. 그림은 눌러도 실행되지 않습니다.*

## 실행 방법

| 방법 | 어떻게 | 언제 |
|---|---|---|
| 브라우저 화면 | `시작.command` 더블클릭 | 보통 |
| 번호 메뉴 (글자만) | `터미널.command` 더블클릭 | 브라우저가 안 열릴 때 |
| 터미널에서 직접 | 아래 명령 | 더블클릭이 막힐 때 |

```bash
cd ~/Downloads/Supabase-CLI_One-Click_Kit_MacOS
zsh 시작.command              # 브라우저 화면
zsh 시작.command --terminal   # 번호 메뉴
```

`cd` 뒤의 경로는 실제 폴더 위치에 맞게 바꾸세요. 터미널에 `cd `를 친 뒤 폴더를 창으로 끌어다 놓으면 경로가 입력됩니다.

**종료:** 작업이 끝난 뒤 터미널에서 `Control + C`를 누릅니다. 번호 메뉴에서는 `0`을 입력해도 됩니다. 브라우저만 닫으면 키트는 계속 실행됩니다.

## 설정 방법

**따로 해야 하는 설정은 없습니다.** 설정 파일도 만들 필요가 없습니다.

| 설정 | 방법 |
|---|---|
| 밝은/어두운 화면 | 화면 오른쪽 위 ☀ ☾ (브라우저에 저장) |
| 실습 폴더 | **실습 폴더 선택** 버튼 (키트를 다시 열면 다시 골라야 함) |

**실습 폴더 규칙:** 홈 폴더 안에 따로 만든 폴더여야 합니다. 홈 폴더 자체, `데스크탑`·`문서`·`다운로드` 폴더 자체, 키트 폴더(그 안팎), `라이브러리` 아래, 이름이 `.`으로 시작하는 숨김 폴더는 거절합니다. `문서/supabase-practice`처럼 한 단계 아래 폴더를 만드세요.

**선택 환경 변수** (꼭 필요하지 않음)

| 이름 | 용도 |
|---|---|
| `SUPABASE_ACCESS_TOKEN` | 로그인 대신 토큰으로 인증 |
| `SUPABASE_DB_PASSWORD` | 원격 DB 작업의 DB 암호 (로그인 암호와 다름) |
| `DOCKER_HOST`, `DOCKER_CONTEXT` | **설정되어 있으면 Docker 버튼이 멈춥니다.** `unset DOCKER_HOST DOCKER_CONTEXT` |

암호를 명령 기록에 남기지 않고 설정하려면, 같은 터미널 창에서 다음과 같이 실행합니다.

```bash
read -s SUPABASE_DB_PASSWORD     # 입력해도 화면에 안 보입니다
export SUPABASE_DB_PASSWORD
zsh 시작.command
```

## 사용 방법

### 버튼 하나를 누르면

1. 브라우저에서 버튼을 누릅니다.
2. **터미널 창으로 이동**합니다.
3. 묻는 값(프로젝트 ID, 이름 등)이 있으면 입력합니다. 빈칸으로 Enter를 누르면 취소입니다.
4. 실행할 명령과 대상을 읽고, **요청하는 확인 단어를 정확히** 입력합니다.
5. 결과는 터미널에 나오고, 브라우저 상태 칸에는 요약이 약 2초 안에 표시됩니다.

작업이 끝날 때까지 버튼은 눌리지 않습니다. 상태 칸 아래 "이번 창의 최근 작업"에 최근 10개가 남습니다.

### 12번 "새 앱 준비"를 누르기 전에

> ⚠️ **가볍게 누르지 마세요.** 확인 단어는 `진행`뿐이지만, 이 버튼이 실행하는 `supabase bootstrap`은 예제 파일을 실습 폴더에 받고, 내 계정에 **새 온라인 프로젝트를 만들고**, 그 프로젝트에 예제의 데이터베이스 구조를 올린 뒤, **서비스 키와 DB 접속 정보가 담긴 `.env` 파일**을 폴더에 저장합니다.

- 빈 실습 폴더에서만 사용하고 `.env` 파일은 공유하지 마세요.
- 새 프로젝트는 무료 요금제의 프로젝트 수에 포함되거나 요금이 생길 수 있습니다.
- 이 버튼은 실제로 시험하지 않았습니다. 질문이 보이지 않고 멈춘 것 같으면 `Control + C`로 중단하고 터미널에서 `supabase bootstrap`을 직접 실행하세요.

### 확인 단어

| 단어 | 언제 |
|---|---|
| `진행` | 대부분의 작업 |
| `확인` | 원격 변경, 삭제 작업 |
| `시작` | 로컬 Supabase 시작 |
| `열기` | Docker Desktop이 꺼져 있어 열어야 할 때 |
| `표시` | 키·연결 정보를 화면에 보일 때 |
| `제거` | CLI 제거 |
| `직접 실행` | 직접 명령 |
| `휴지통 이동` | 설정·캐시 정리 (폴더 이름을 먼저 입력) |

한글이 입력되지 않으면 입력기를 한국어로 바꾸거나 위 단어를 복사해 붙여 넣으세요.

### 만들어지는 파일

**스키마 저장, 데이터 저장, 로컬 타입 저장, 서버 타입 저장**은 실습 폴더에 `export-날짜-시각.sql` 또는 `.ts` 파일을 새로 만듭니다. 실패하면 불완전한 파일이 남을 수 있습니다. 데이터가 들어 있을 수 있으니 공개 저장소에 올리지 마세요.

### 지우기

| 지울 것 | 방법 |
|---|---|
| Supabase CLI | **CLI 제거** 버튼 → `제거` |
| 저장된 설정·로그인 파일 (`~/.supabase`) | **로그아웃** 먼저 → **사용자 설정 정리** |
| npx로 받은 Supabase 캐시 | **Supabase npx 캐시 선택 정리** |
| 키트 | 키트 폴더를 휴지통으로 |

정리 기능은 백업을 만들지 않습니다. 휴지통을 비우기 전까지는 되돌릴 수 있습니다. Homebrew, Python, Docker Desktop은 키트가 지우지 않습니다.

## 작동 방법

1. `시작.command`가 Python 3.9 이상을 찾아 `kit.py`를 실행합니다.
2. `kit.py`가 `menu.json`의 버튼 목록을 읽어 `dashboard.html`에 채웁니다.
3. 내 Mac 안에서만 접속되는 작은 웹 서버를 열고 브라우저를 띄웁니다.
4. 버튼을 누르면 번호가 서버로 전달되고, 터미널에서 확인을 받은 뒤 명령을 실행합니다.
5. 온라인 프로젝트가 대상인 작업에는 연결된 프로젝트의 `--remote=<ID>`를 붙입니다.

## 명령어

`<ID>`는 연결된 프로젝트 ID, `<값>`은 터미널에서 입력하는 값입니다.
**폴더**: 실습 폴더를 먼저 골라야 함 / **연결**: 프로젝트 연결이 먼저 필요 / **Docker**: Docker Desktop 필요

| # | 버튼 | 실제 실행 | 필요 |
|---|---|---|---|
| 1 | 설치 경로 점검 | brew, git, node, npm, python3, docker, supabase 위치 확인 | |
| 2 | 실습 폴더 선택 | Finder 폴더 선택 창 | |
| 3 | 설치 | `brew install --formula supabase/tap/supabase` | Homebrew |
| 4 | 업데이트 | `brew upgrade --formula supabase/tap/supabase` | Homebrew |
| 5 | 버전 | `supabase --version` | |
| 6 | 로그인 | `supabase login` | |
| 7 | 로그아웃 | `supabase logout` | |
| 8 | 프로젝트 목록 | `supabase projects list` | |
| 9 | 조직 목록 | `supabase orgs list` | |
| 10 | 폴더 초기화 | `supabase init` | 폴더 |
| 11 | 프로젝트 연결 | `supabase link --project-ref <값>` | 폴더 |
| 12 | 새 앱 준비 ⚠️ | `supabase bootstrap` | 폴더 |
| 13 | 서비스 버전 | `supabase services` | 폴더 |
| 14 | Docker 열고 대기 | Docker 상태 확인, 필요하면 앱 열기 (최대 3분) | Docker |
| 15 | 로컬 시작 | `supabase start` | 폴더, Docker |
| 16 | 로컬 중지 | `supabase stop` | 폴더, Docker |
| 17 | 상태 확인 | `supabase status` (성공 여부만 표시) | 폴더, Docker |
| 18 | DB 비교 | `supabase db diff` | 폴더, Docker |
| 19 | 차이 저장 | `supabase db diff -f <값>` | 폴더, Docker |
| 20 | DB 검사 | `supabase db lint` | 폴더, Docker |
| 21 | 서버 스키마 받기 | `supabase db pull --remote=<ID>` | 폴더, 연결, Docker |
| 22 | 스키마 저장 | `supabase db dump --remote=<ID>` → 파일 | 폴더, 연결, Docker |
| 23 | 데이터 저장 | `supabase db dump --data-only --remote=<ID>` → 파일 | 폴더, 연결, Docker |
| 24 | 변경 파일 생성 | `supabase migration new <값>` | 폴더 |
| 25 | 변경 목록 | `supabase migration list --remote=<ID>` | 폴더, 연결 |
| 26 | 로컬 적용 | `supabase migration up` | 폴더, Docker |
| 27 | 변경 합치기 | `supabase migration squash` | 폴더 (CLI가 Docker를 요구할 수 있음) |
| 28 | 로컬 타입 저장 | `supabase gen types typescript --local` → 파일 | 폴더, Docker |
| 29 | 서버 타입 저장 | `supabase gen types typescript --remote=<ID>` → 파일 | 폴더, 연결 |
| 30 | DB 보고서 | `supabase inspect report --remote=<ID>` | 폴더, 연결 |
| 31 | 함수 만들기 | `supabase functions new <값>` | 폴더 |
| 32 | 로컬 함수 실행 | `supabase functions serve` | 폴더, Docker |
| 33 | 함수 목록 | `supabase functions list --remote=<ID>` | 폴더, 연결 |
| 34 | 비밀값 목록 | `supabase secrets list --remote=<ID>` | 폴더, 연결 |
| 35 | 파일 목록 | `supabase storage ls <값> --experimental --remote=<ID>` | 폴더, 연결 |
| 36 | 파일 받기 | `supabase storage cp <값> <값> --experimental --remote=<ID>` | 폴더, 연결 |
| 37 | SSO 목록 | `supabase sso list --remote=<ID>` | 폴더, 연결 |
| 38 | SSO 상세 | `supabase sso info --remote=<ID>` | 폴더, 연결 |
| 39 | 도메인 정보 | `supabase domains get --remote=<ID>` | 폴더, 연결 |
| 40 | 키 관리 도움말 | `supabase projects api-keys --help` | |
| 41 | 명령 도움말 | `supabase --help` | |
| 42 | DB 반영 전 미리보기 후 적용 ⚠️ | `supabase db push --remote=<ID> --dry-run` 후 같은 명령에서 `--dry-run` 제외 | 폴더, 연결 |
| 43 | 함수 하나 배포 ⚠️ | `supabase functions deploy <값> --remote=<ID>` | 폴더, 연결 |
| 44 | 전체 함수 배포 ⚠️ | `supabase functions deploy --remote=<ID>` | 폴더, 연결 |
| 45 | 비밀값 파일 등록 ⚠️ | `supabase secrets set --env-file <값> --remote=<ID>` | 폴더, 연결 |
| 46 | 파일 올리기 ⚠️ | `supabase storage cp <값> <값> --experimental --remote=<ID>` | 폴더, 연결 |
| 47 | 도메인 생성 ⚠️ | `supabase domains create --custom-hostname <값> --remote=<ID>` | 폴더, 연결 |
| 48 | 도메인 활성화 ⚠️ | `supabase domains activate --remote=<ID>` | 폴더, 연결 |
| 49 | 로컬 DB 재설정 🗑️ | `supabase db reset --local` | 폴더, Docker |
| 50 | 백업 없이 중지 🗑️ | `supabase stop --no-backup` | 폴더, Docker |
| 51 | 함수 삭제 🗑️ | `supabase functions delete <값> --remote=<ID>` | 폴더, 연결 |
| 52 | 비밀값 제거 🗑️ | `supabase secrets unset <값> --remote=<ID>` | 폴더, 연결 |
| 53 | CLI 제거 🗑️ | `brew uninstall --formula supabase/tap/supabase` | Homebrew |
| 54 | 프로젝트 API 키 표시 🔒 | `supabase projects api-keys --remote=<값>` | |
| 55 | 로컬 연결 정보와 키 표시 🔒 | `supabase status` | 폴더, Docker |
| 56 | 직접 명령 ⚠️ | `supabase <값>` | 폴더 |
| 57 | 사용자 설정 정리 | `~/.supabase`를 휴지통으로 | |
| 58 | Supabase npx 캐시 선택 정리 | `~/.npm/_npx`의 Supabase 묶음을 휴지통으로 | |
| 59 | 오류별 해결 방법 | 오류 안내 출력 | |

⚠️ 원격 데이터 변경 / 🗑️ 삭제 / 🔒 민감 정보

18번, 19번, 20번, 26번, 28번, 32번, 49번은 로컬 Supabase가 켜져 있어야 합니다. 먼저 15번(로컬 시작)을 실행하세요.

3번과 4번, 53번은 실행 전에 `brew list`로 설치 여부를 먼저 확인합니다. Homebrew가 아닌 방법으로 설치한 CLI는 업데이트·제거 대상에 없다고 표시됩니다.

## 테스트 빌드 배포

### 빌드

빌드 과정이 없습니다. 받은 파일을 그대로 실행합니다.

### 테스트 (개발자·관리자용)

저장소에 자동 테스트 파일은 없습니다. 고친 뒤에는 키트 폴더에서 다음을 확인하세요.

```bash
python3 -m json.tool menu.json > /dev/null                               # 버튼 목록 문법
python3 -c "import ast; ast.parse(open('kit.py', encoding='utf8').read())"   # 파이썬 문법
zsh -n 시작.command && zsh -n 터미널.command                                  # 실행 파일 문법
```

아무 출력 없이 끝나면 정상입니다.

**게시 전에 확인한 것 (2026-12-28, Windows)**

| 확인 | 결과 |
|---|---|
| 59개 버튼을 가짜 외부 명령으로 실행 | 모두 통과 |
| 로컬 서버가 잘못된 요청을 거절하는지 | 통과 |
| Python 3.9 문법, `menu.json` 형식 | 통과 |

**확인하지 못한 것:** 실제 Mac 실행, `.command` 문법(zsh 없음), 실제 Supabase 계정, Docker 연동, 실제 배포.

### 배포 (내 Supabase 프로젝트에 올리기)

| 올릴 것 | 순서 |
|---|---|
| DB 구조 | 24번으로 변경 파일 생성 → 내용 작성 → 15번(로컬 시작) → 26번으로 로컬 시험 → 42번(미리보기 확인 후 `확인`) |
| 함수 | 31번으로 만들기 → 15번(로컬 시작) → 32번으로 로컬 시험 (끝낼 때 `Control + C`) → 43번 또는 44번 |
| 비밀값 | `.env` 파일 준비 → 45번 |

처음에는 반드시 **연습용 프로젝트**에 하세요. 되돌리기 기능은 없습니다.

### 키트를 나눠 줄 때 (강사용)

GitHub의 ZIP에는 실행 권한이 유지됩니다. 직접 ZIP을 만든다면 **Mac에서** 만드세요. Windows에서 압축하면 실행 권한이 빠질 수 있습니다.

## 워크플로우

### 처음 시작하는 순서

키트를 받아 첫 조회까지 가는 길입니다.

```mermaid
flowchart TD
    A["1. 키트 내려받기"] --> B["2. 시작.command 열기"]
    B --> C["3. 설치 경로 점검"]
    C --> D{"supabase가 있나요?"}
    D -- "없음" --> E["4. 설치"]
    D -- "있음" --> F["5. 로그인"]
    E --> F
    F --> G["6. 실습 폴더 선택"]
    G --> H["7. 폴더 초기화"]
    H --> I["8. 프로젝트 연결"]
    I --> J["9. 함수 목록"]
```

| 순서 | 하는 일 |
|---|---|
| 1~2 | 키트를 받고 `시작.command`를 엽니다 |
| 3~4 | CLI가 있는지 확인하고 없으면 설치합니다 |
| 5 | Supabase에 로그인합니다 |
| 6~7 | 실습 폴더를 고르고 초기화합니다 |
| 8~9 | 온라인 프로젝트를 연결하고 함수 목록으로 확인합니다 |

### 데이터를 바꾸는 작업의 안전 단계

원격 변경과 삭제 버튼은 확인을 거쳐야 실행됩니다.

```mermaid
flowchart TD
    A["원격 변경 또는 삭제 버튼"] --> B["대상과 명령을 터미널에 표시"]
    B --> C{"확인 단어가 맞나요?"}
    C -- "아니요" --> X["취소, 그 명령은 실행 안 함"]
    C -- "예" --> D["온라인 작업이면 연결 프로젝트가 바뀌지 않았는지 다시 확인"]
    D --> E["명령 실행"]
```

| 단계 | 설명 |
|---|---|
| 표시 | 실행할 명령과 대상을 보여 줍니다. 42번은 먼저 변경 예정 목록을 조회합니다 |
| 입력 | 단어가 다르면 취소합니다 |
| 재확인 | 그사이 연결 프로젝트가 바뀌었으면 중단합니다 |
| 실행 | 명령을 실행합니다 |

12번(새 앱 준비)과 56번(직접 명령)도 온라인 내용을 바꿀 수 있지만 이 그림의 "원격 변경·삭제" 분류에는 들어 있지 않습니다. 12번은 `진행`, 56번은 `직접 실행`을 묻습니다.

> Mermaid 그림은 GitHub 웹 화면에서 그림으로 보이는 것을 확인했습니다(2026-12-28). 일부 편집기나 뷰어에서는 코드 그대로 보일 수 있습니다. 그때는 GitHub 웹 페이지에서 보거나 그림 아래의 표를 읽으세요.

## 아키텍처

어떤 구성 요소가 어떻게 연결되는지 보여 줍니다.

```mermaid
flowchart TB
    U(["나"])
    subgraph MAC["내 Mac"]
        B["브라우저 화면 (dashboard.html)"]
        K["키트 프로그램 (kit.py)"]
        M["버튼 목록 (menu.json)"]
        T["터미널"]
        C["Supabase CLI"]
        H["Homebrew"]
        D["Docker Desktop (일부 기능)"]
        F["실습 폴더"]
    end
    subgraph NET["인터넷"]
        S["Supabase 서버"]
        R["Homebrew 저장소"]
    end
    U -->|"버튼 클릭"| B
    U -->|"확인 단어 입력"| T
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

| 구성 요소 | 역할 |
|---|---|
| `dashboard.html` | 버튼과 상태를 보여 주는 화면 |
| `kit.py` | 서버, 확인 절차, 명령 실행 |
| `menu.json` | 버튼 이름과 명령 |
| 터미널 | 확인 입력과 결과 출력 |
| Supabase CLI | 실제 Supabase 작업 |
| Homebrew | CLI 설치·업데이트·제거 |
| Docker Desktop | 로컬 실습과 일부 DB 작업 |

`kit.py`에는 다른 도구용 코드도 들어 있지만, 이 키트는 `menu.json`의 Supabase 버튼만 실행합니다.

## 보안과 데이터 흐름

버튼을 눌렀을 때 정보가 어디로 가는지 보여 줍니다.

```mermaid
sequenceDiagram
    participant U as 나
    participant B as 브라우저
    participant K as kit.py
    participant T as 터미널
    participant C as Supabase CLI
    participant S as Supabase 서버
    U->>B: 버튼 클릭
    B->>K: 버튼 번호와 확인값 전송
    K->>K: 주소, 출처, 확인값 검사
    K->>T: 확인 단어 요청
    U->>T: 확인 단어 입력
    K->>C: 명령 실행
    C->>S: 온라인 작업일 때 요청
    S-->>C: 결과
    C-->>T: 출력
    B->>K: 상태 확인 (약 2초마다)
    K-->>B: 상태 요약
```

| 순서 | 설명 |
|---|---|
| 1 | 브라우저는 버튼 번호만 보냅니다. 명령 글자를 보내지 않습니다 |
| 2 | 서버는 주소, 출처, 확인값을 검사합니다. 확인값은 키트를 켤 때마다 새로 만들어 끌 때까지 씁니다 |
| 3 | 터미널에서 확인 단어를 받은 뒤 실행합니다 |
| 4 | 인터넷 통신은 CLI와 Homebrew가 합니다 |
| 5 | 브라우저에는 요약만 보입니다. 목록 같은 자세한 결과는 터미널에서 봅니다 |

**지켜지는 것**

- 서버는 `127.0.0.1`(내 Mac)에서만 접속됩니다. 포트 번호는 실행할 때마다 달라집니다.
- 다른 주소·출처의 요청과 확인값이 틀린 요청은 거절합니다.
- 화면은 외부 글꼴·그림·스크립트를 불러오지 않습니다.
- 키트는 접속 기록을 남기지 않고, 자체 서버로 정보를 보내지 않습니다.

**남는 위험**

- 키트가 켜져 있는 동안 **같은 Mac의 다른 프로그램이나 사용자**는 그 주소에 접속할 수 있습니다. 함께 쓰는 Mac에서는 끝나면 `Control + C`로 종료하세요.
- 키를 표시하면 터미널 스크롤 기록에 남습니다. **15번 로컬 시작**도 터미널에 키를 출력할 수 있습니다. 화면 공유·녹화를 먼저 끄세요.
- **직접 명령**은 자동 대상 검사 없이 그대로 실행됩니다.
- Homebrew와 Supabase CLI는 각자의 정책에 따라 사용 통계를 보낼 수 있습니다.

**저장되는 것**

| 무엇 | 어디에 |
|---|---|
| 화면 밝기 선택 | 브라우저 저장소 |
| 로그인 정보 | Supabase CLI가 관리 (Mac 키체인 또는 `~/.supabase`) |
| 프로젝트 연결 정보 | 실습 폴더의 `supabase/.temp/project-ref` |
| 12번이 만드는 파일 | 실습 폴더의 예제 파일과 `.env` (서비스 키, DB 접속 정보) |
| 내보낸 파일 | 실습 폴더의 `export-*` |

## 운영 주의사항

- 운영(실서비스) 계정과 실제 고객 데이터로 연습하지 마세요.
- 삭제·원격 변경은 되돌릴 수 없을 수 있습니다. 먼저 백업하세요.
- 배포, 저장 용량, 도메인 같은 기능은 요금이 생길 수 있습니다.
- 비밀번호나 키를 이름·경로 입력란에 붙여 넣지 마세요.
- 믿을 수 없는 코드가 든 폴더를 실습 폴더로 고르지 마세요.
- `.env` 파일과 `export-*` 파일은 공개 저장소에 올리지 마세요.

## 문제 해결

| 증상 | 원인 | 해결 |
|---|---|---|
| "확인되지 않은 개발자"라며 안 열림 | Mac의 보안 확인 | 한 번 열기를 시도한 뒤 **Apple 메뉴 > 시스템 설정 > 개인정보 보호 및 보안 > 보안**에서 **그래도 열기** → 로그인 암호. 직접 받은 파일이 맞는지 먼저 확인하세요 ([Apple 안내](https://support.apple.com/ko-kr/guide/mac-help/mh40616/mac)) |
| "접근 권한이 없어" 실행 안 됨 | 실행 권한이 빠짐 | 키트 폴더에서 `chmod +x 시작.command 터미널.command` |
| "Python 3.9 이상이 필요합니다" | Python 없음 | [설치 방법](#설치-방법) 1단계 |
| 브라우저가 안 열림 | 기본 브라우저 문제 | 번호 메뉴로 바뀌면 번호를 입력해 사용. 바뀌지 않았으면 터미널에 보이는 `http://127.0.0.1:…` 주소를 브라우저에 붙여 넣거나 `터미널.command` 사용 |
| "Homebrew가 필요합니다" | Homebrew 없음 | [설치 방법](#설치-방법) 2단계 |
| "설치 메뉴를 먼저 확인하세요" | CLI를 못 찾음 | **설치** 버튼, 터미널을 다시 열기 |
| "취소했습니다" | 확인 단어가 다름 | [확인 단어](#확인-단어)를 정확히 입력 |
| "먼저 실습 폴더를 선택하세요" | 폴더 미선택 | 2번 버튼 |
| "홈 안에 별도로 만든 실습 폴더를…" | 허용되지 않는 위치 | [실습 폴더 규칙](#설정-방법) |
| "연결된 프로젝트 ID를 확인할 수 없습니다" | 연결 안 됨 | 11번 버튼 |
| 폴더 초기화가 실패하고, 터미널에 설정 파일이 이미 있다는 영어 오류 | `supabase init`을 다시 함 | 덮어쓰지 말고 11번으로 |
| "로컬 Docker 컨텍스트를 확인하세요" | Docker Desktop이 아닌 도구 | `docker context use desktop-linux` |
| "지정된 Docker 환경이 있습니다" | 환경 변수 설정됨 | `unset DOCKER_HOST DOCKER_CONTEXT` 후 다시 실행 |
| Docker가 3분 안에 준비 안 됨 | 시작이 느림 | Docker Desktop을 직접 켠 뒤 다시 |
| DB 암호 인증 실패 | DB 암호가 다름 | Supabase 대시보드의 DB 암호 확인 |
| 실패했는데 자세한 오류가 안 보임 | 버전, 프로젝트·조직 목록, 서비스 버전, 타입 저장, DB 보고서, 파일 목록·받기·올리기, SSO·도메인, 새 앱 준비는 요약만 표시 | 터미널에서 같은 명령을 직접 실행 (예: `supabase projects list`) |
| 버튼이 눌리지 않음 | 다른 작업 진행 중 | 터미널의 질문에 답하기. 32번(로컬 함수 실행)처럼 계속 도는 작업은 터미널에서 `Control + C`로 멈춥니다. 키트는 켜진 채 `중단`으로 시작하는 문구를 표시합니다 |
| "연결을 확인할 수 없습니다" | 키트가 종료됨 | `시작.command`를 다시 실행 |

화면 아래 **오류별 원인과 해결 방법**에서 영어 오류 단어로도 찾을 수 있습니다. 그 목록에는 다른 도구(Vercel 등)용 항목도 섞여 있으니 해당 없는 것은 넘기세요. 오류 원문에는 키가 들어 있을 수 있으니 통째로 공유하지 마세요.

## 자주 묻는 질문

**Q. Supabase 공식 도구인가요?**
아니요. SoDam AI Studio가 만든 비공식 도구입니다.

**Q. 무료인가요?**
키트는 무료입니다. Supabase 서비스와 Docker Desktop은 조건에 따라 유료일 수 있습니다.

**Q. Windows에서 쓸 수 있나요?**
아니요. [Windows판](https://github.com/sodam-ai/Supabase-CLI_One-Click_Kit)을 사용하세요.

**Q. Mac에서 잘 되는 것이 확인됐나요?**
아직 아닙니다. 연습 환경에서 먼저 확인하세요.

**Q. 확인 단어가 왜 한국어인가요?**
키트가 한국어 수업용으로 만들어졌기 때문입니다.

**Q. 유료 강의에서 써도 되나요?**
키트는 Apache License 2.0이라 가능합니다. 저작권·라이선스 표시를 유지하세요. Docker Desktop 등 외부 도구의 조건은 따로 확인해야 합니다.

**Q. 내 데이터를 어디론가 보내나요?**
키트 자체는 보내지 않습니다. CLI는 Supabase 서버와 통신합니다.

**Q. 브라우저를 닫았는데 터미널이 계속 켜져 있어요.**
정상입니다. 터미널에서 `Control + C`를 누르세요.

## 업데이트 내용

<details>
<summary><b>v1.0.0 · 2026-12-28 · 첫 릴리스</b></summary>

- macOS용 키트 원본 추가 (버튼 59개, 실행 파일에 실행 권한 설정)
- 40번 "키 관리 도움말" 버튼이 항상 실패하던 문제 수정
- `NOTICE`, `사용안내.txt`, `명령목록.txt`를 실제 구성에 맞게 정정
- 한국어·영어 README와 화면 그림 추가
- GitHub Releases에 내려받기용 ZIP 추가
- 문서 검수 반영: "새 앱 준비" 주의사항 추가, 확인값·문제 해결·배포 순서 설명 정정, `사용안내.txt` 정정

</details>

이 저장소의 게시 이전 변경 이력은 남아 있지 않습니다.

## 파일과 문서 위치

```text
Supabase-CLI_One-Click_Kit_MacOS/
├─ 시작.command          브라우저 화면으로 실행
├─ 터미널.command        번호 메뉴로 실행
├─ kit.py                키트 프로그램
├─ menu.json             버튼 목록
├─ dashboard.html        화면 틀 (직접 열지 말고 시작.command로 실행)
├─ 사용안내.txt          수업용 짧은 안내
├─ 명령목록.txt          버튼별 명령 목록
├─ README.md             한국어 설명서 (이 문서)
├─ README.en.md          영어 설명서
├─ LICENSE               Apache License 2.0 원문
├─ NOTICE                저작권·상표·외부 도구 고지
└─ docs/images/          설명서 그림
```

## 법률 저작권 라이선스

**라이선스:** [Apache License 2.0](LICENSE) (SPDX: `Apache-2.0`)
**저작권:** Copyright 2026 SoDam AI Studio

| 할 수 있는 것 | 지켜야 하는 것 |
|---|---|
| 사용, 복사, 수정, 재배포, 판매, 상업적 이용 | `LICENSE`와 `NOTICE` 함께 전달, 저작권 표시 유지, 고친 파일에 고쳤다는 표시 |

- 특허 사용 허락이 포함됩니다. 이 키트를 상대로 특허 소송을 걸면 그 허락은 끝납니다.
- 상표 사용 권한은 주지 않습니다.
- **보증이 없습니다.** 사용 중 생긴 데이터 손실·요금 등의 책임은 사용자에게 있습니다 (라이선스 7·8조).

**외부 도구** (키트에 포함해 배포하지 않으며, 각자의 조건이 적용됩니다)

| 도구 | 라이선스·조건 | 상업적 이용 |
|---|---|---|
| [Supabase CLI](https://github.com/supabase/cli) | MIT | 가능 |
| [Homebrew](https://github.com/Homebrew/brew) | BSD 2-Clause | 가능 |
| [Python](https://docs.python.org/3/license.html) | PSF License | 가능 |
| [Docker Desktop](https://docs.docker.com/subscription/desktop-license/) | Docker 구독 약관 (오픈소스 아님) | 직원 250명 미만이고 연 매출 1,000만 달러 미만인 소규모 기업, 개인, 교육, 비상업 오픈소스는 무료. 더 큰 조직과 정부 기관은 유료 |
| [Supabase 서비스](https://supabase.com/terms) | 서비스 약관, [요금](https://supabase.com/pricing) | 약관과 요금제에 따름 |

- "Supabase", "Docker", "Apple", "Mac", "macOS", "Python"은 각 소유자의 상표입니다.
- 키트는 개인정보를 수집하지 않습니다. 실습 데이터에 개인정보를 넣는다면 관련 법령(국내는 개인정보 보호법)을 지킬 책임은 사용자에게 있습니다.
- **확인 필요:** 'Supabase'를 이름에 넣은 키트를 유료 상품으로 판매해도 되는지는 확인하지 않았습니다. 판매하기 전에 Supabase의 상표 사용 조건을 확인하세요.
- 이 설명은 법률 자문이 아닙니다. 중요한 상업적 배포 전에는 전문가 확인을 권합니다.
