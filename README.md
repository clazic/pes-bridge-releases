# PES 브리지 (pes-bridge)

PES 브리지는 [PES(정책 연구보고서 작성 서비스)](https://pes.seliq.kr)와 **내 컴퓨터의 AI**(Claude Code · Codex · OpenCode)를 잇는 프로그램입니다.

PES 프로젝트의 작업 AI를 「외부 AI」로 고르면, 글쓰기 · 조사 · 채팅 답을 PES 서버가 아니라 **내 컴퓨터의 AI**가 합니다. 브리지는 컴퓨터에 조용히 떠 있다가 PES 에서 일이 생기면 알아서 처리합니다. AI 앱이나 터미널 창을 열어 둘 필요가 없습니다.

- 조사는 이 컴퓨터의 도구로 합니다: 통계 **kosis**, 공간정보 **vworld**, 통계지리 **sgis**, 법령 **korean-law**, 문서 변환 **kordoc**(HWP · HWPX · PDF · 오피스 파일을 글로), 글 검사 **humanize**(PES 「AI 티 제거」를 켠 프로젝트만, [pes-humanize-releases](https://github.com/clazic/pes-humanize-releases)), 브라우저 **ego lite**
- 입법예고(공포 전 개정안 · 국회 발의 법률안)는 PES 서버에서 찾아 읽습니다.
- 일하는 동안 PES 화면에 지금 상태가 보입니다. AI 출력이 3분 넘게 끊기면 화면이 「멈춤」으로 바뀝니다. 10분 동안 응답이 없거나 한 번 실행이 상한(라운드 2시간 · 채팅 1시간 · 다듬기 20분)을 넘으면 그 실행을 끝내고 오류로 알립니다.

이 저장소에는 설치에 필요한 파일만 있습니다.

## 원클릭 설치

### macOS

터미널(응용 프로그램 → 유틸리티 → 터미널)에 붙여 넣고 Enter 를 누릅니다.

```sh
curl -fsSL https://raw.githubusercontent.com/clazic/pes-bridge-releases/main/install.sh | zsh
```

### Windows

PowerShell(시작 → 「PowerShell」 검색)에 붙여 넣고 Enter 를 누릅니다.

```powershell
irm https://raw.githubusercontent.com/clazic/pes-bridge-releases/main/install.ps1 | iex
```

관리자 권한은 필요 없습니다. 다시 실행해도 됩니다. 없는 것만 설치하고 브리지는 최신판으로 바꿉니다.

## 업데이트

브리지는 켤 때와 30분마다 새 판이 있는지 확인하고, 일이 없을 때 스스로 바꿉니다. 새 판이 켜지지 않으면 예전 판으로 계속합니다. 로그에는 「새 판이 있어요」 · 「업데이트했어요」가 남습니다.

바로 바꾸고 싶거나, 설치 방법 자체가 바뀐 판이라면 위의 **설치 명령을 다시 실행**합니다.

스스로 업데이트를 끄려면 환경 변수 `PES_BRIDGE_NO_UPDATE=1` 을 줍니다.

**Claude Code · Codex 새 버전** — 브리지는 하루에 한 번 두 프로그램의 새 버전을 확인하고, 붙은 모든 계정에 일이 없을 때 하나씩 올립니다. 어떤 이유로 실패해도 쓰던 버전을 계속 쓸 수 있게, 쓰던 프로그램을 보관해 둔 채로 바꿉니다. 관리자 권한은 쓰지 않습니다.

| 설치한 방법 | 브리지가 하는 일 |
| --- | --- |
| npm | 새 버전을 옆 폴더에 따로 받아 확인한 뒤 자리만 바꿉니다. 받는 동안에도 일을 계속하고, 자리를 바꾸는 잠깐만 새 일을 기다리게 합니다 |
| 공식 설치기 | 쓰던 프로그램을 옆 폴더에 보관하고 `claude update` · `codex update` 를 실행합니다. 그동안 들어온 일은 끝난 뒤에 시작합니다 |
| Homebrew · WinGet · 그 밖 | 올리지 않습니다. 새 버전이 있다고 PES 에 알리기만 하니 직접 올려 주세요 |

- 새 버전이 실행되는지, 브리지가 쓰는 기능과 로그인이 그대로인지 확인하고, 아니면 보관한 프로그램을 제자리에 놓습니다. 이때 인터넷이나 npm 을 쓰지 않습니다.
- 올리는 도중에 컴퓨터나 브리지가 꺼지면, 다시 켜질 때 쓰던 버전으로 되돌리는 일부터 합니다. 되돌리기 전에는 그 AI 를 쓰지 않습니다.
- 올리지 못하면 쓰던 버전으로 계속 일하고 하루 뒤에 다시 해 봅니다. 쓸 수 없는 것으로 확인된 버전은 다시 받지 않습니다.
- 다음 컴퓨터에서는 올리지 않고 알리기만 합니다: 폴더에 쓸 권한이 없음 · 디스크에 남은 자리가 모자람(쓰던 프로그램 크기의 두 배와 500MB) · npm 설정에서 설치 스크립트(Claude Code)나 선택 의존성을 꺼 둠 · 내 설정이나 회사 관리 설정에서 업데이트를 꺼 둠 · 회사가 허용한 버전보다 높음 · 그 설정을 읽지 못함.
- 끄려면 환경변수 `PES_BRIDGE_NO_AI_UPDATE=1`. `PES_BRIDGE_NO_UPDATE=1` 로 브리지 업데이트를 끈 컴퓨터에서도 올리지 않습니다. 확인한 버전과 올리던 일은 `~/.config/pes-bridge/cli.json` 에 적어 둡니다.

## 제거

macOS:

```sh
curl -fsSL https://raw.githubusercontent.com/clazic/pes-bridge-releases/main/uninstall.sh | sh
```

Windows(PowerShell):

```powershell
irm https://raw.githubusercontent.com/clazic/pes-bridge-releases/main/uninstall.ps1 | iex
```

브리지와 자동 실행만 지웁니다. 조사 도구 · API 키 · Node.js · AI 프로그램은 그대로 둡니다. PES 연결 정보까지 지우려면 이렇게 실행합니다.

```sh
curl -fsSL https://raw.githubusercontent.com/clazic/pes-bridge-releases/main/uninstall.sh | PES_BRIDGE_PURGE=1 sh
```

```powershell
$env:PES_BRIDGE_PURGE='1'; irm https://raw.githubusercontent.com/clazic/pes-bridge-releases/main/uninstall.ps1 | iex
```

## 설치가 하는 일

| 단계 | macOS | Windows |
| --- | --- | --- |
| 1. 브리지 받기 | `~/.pes/bridge` | `%USERPROFILE%\.pes\bridge` |
| 2. 실행 환경 | Node.js 26 이상 · Python · Claude Code · Codex · OpenCode 가 없으면 `~/.pes/runtime` 에 받음 | Git · Node.js 26 이상 · Claude Code · Codex · OpenCode 가 없으면 설치 |
| 3. Claude Code 로그인 | 로그인 안 돼 있으면 로그인 창 | 같음 |
| 4. 조사 도구 | kosis · vworld · sgis · korean-law · kordoc · humanize | 같음 |
| 5. 브라우저 ego lite | 없으면 받아서 설치 | 내려받기 페이지를 엶 |
| 6. API 키 | KOSIS → VWorld → SGIS → 법령 LAW_OC 를 하나씩 물음 | 같음 |
| 7. 자동 실행 | launchd `kr.seliq.pes-bridge` (로그인하면 켜지고, 꺼지면 다시 켬) | 작업 스케줄러 「PES Bridge」 (로그인하면 창 없이 켜지고, 꺼지면 다시 켬) |

## 처음 한 번 직접 할 일

1. **AI 로그인** — 설치 중 Claude Code 로그인 창이 열리면 로그인합니다. 브리지는 이 로그인(내 구독)으로 일하고, 사용량도 이 계정에서 나갑니다. Codex · OpenCode 를 쓰려면 터미널에서 `codex login` · `opencode auth login` 을 한 번 실행합니다.
2. **PES 「허용」** — 브리지가 처음 켜지면 브라우저에 PES 「허용」 화면이 열립니다. PES 에 로그인한 계정으로 「허용」을 누르면 끝입니다.
3. **API 키** — 설치 중 하나씩 묻습니다. 발급 페이지를 열어 주고, 입력한 키는 화면에 보이지 않습니다. 없는 키는 Enter 로 건너뛰고 나중에 넣어도 됩니다.
4. **ego lite** — 앱의 첫 실행 안내를 끝냅니다. 그다음 아무 곳에도 로그인하지 않은 새 프로필을 **「PES」** 라는 이름으로 만듭니다. 브리지는 그 프로필로만 원문을 엽니다(로그인된 내 계정이 쓰이지 않게).

## 사용법

1. [pes.seliq.kr](https://pes.seliq.kr) 에서 새 프로젝트를 만들 때 「외부 AI 사용자 모드」 또는 「외부 AI 자동 모드」를 고릅니다. 이미 있는 프로젝트는 맨 위 「작업 AI」를 「외부 AI」로 바꿉니다.
2. 그다음은 PES 화면에서 평소처럼 하면 됩니다. 라운드 글쓰기, 점검 질문 답(자동 모드), 채팅 답을 이 컴퓨터의 브리지가 합니다.
3. 컴퓨터가 **켜져 있고, 잠자기 상태가 아니고, 로그인돼 있어야** 일합니다. 오래 맡길 때는 잠자기를 꺼 두세요.

같은 PES 계정으로 컴퓨터 두 대에서 브리지를 켜면 둘 다 같은 일을 받습니다. **한 대만** 켜 두세요.

### 쓸 AI 고르기

프로젝트 화면 맨 위 「작업 AI」 옆 「외부 AI 종류」에서 Claude Code · Codex · OpenCode 중에 고릅니다. 따로 고르지 않은 프로젝트는 「외부 AI」 창의 기본 AI가 맡습니다. 바꾸면 다음 일부터 적용됩니다.

고른 AI가 컴퓨터에 없으면 브리지가 받아 설치합니다. 처음 한 번 로그인은 직접 해야 합니다.

### 모델 바꾸기

PES 「외부 AI」 창에서 고릅니다.

- **단계별 모델** — 기획 · 조사 · 분석·종합 · 집필 · 검증 · 산출 단계마다 모델을 고릅니다.
- **단계별 AI** — 단계마다 다른 AI를 섞어 쓸 수 있습니다(프로젝트에 AI를 따로 고르지 않았을 때).
- **단계별 effort** — 생각 깊이를 고릅니다.
- 고르지 않은 단계는 그 AI의 기본 모델을 씁니다. 채팅 답과 「한글로 열기」 다듬기는 빠른 답을 위해 Claude Code 에서는 `sonnet` 을 씁니다.

### PES 계정 여러 개 붙이기

브리지 하나로 여러 PES 계정의 일을 함께 받을 수 있습니다. 각 계정은 자기 프로젝트만 받습니다.

```sh
node ~/.pes/bridge/worker/worker.mjs --add         # 계정 더하기 — 브라우저에서 붙일 계정으로 PES 에 로그인한 뒤 「허용」
node ~/.pes/bridge/worker/worker.mjs --list        # 붙은 계정 보기
node ~/.pes/bridge/worker/worker.mjs --remove a2   # 계정 떼기(번호 또는 이메일)
```

Windows 는 `node "$env:USERPROFILE\.pes\bridge\worker\worker.mjs" --add` 처럼 실행합니다. 켜져 있는 브리지가 30초 안에 새 계정을 붙입니다.

`--add` 는 기본 브라우저에 로그인된 PES 계정으로 연결됩니다. 다른 계정을 붙이려면 `--add --no-open` 으로 「허용」 주소만 받아, 그 계정이 로그인된 브라우저에서 엽니다. PES 는 한 사람에게 연결을 하나만 둡니다.

## 관리 명령

| 하는 일 | macOS | Windows (PowerShell) |
| --- | --- | --- |
| 로그 보기 | `tail -f ~/Library/Logs/pes-bridge.log` | `Get-Content "$env:LOCALAPPDATA\pes-bridge\worker.log" -Wait -Tail 20` |
| 다시 켜기 | `launchctl kickstart -k gui/$(id -u)/kr.seliq.pes-bridge` | `Stop-ScheduledTask "PES Bridge"; Start-ScheduledTask "PES Bridge"` |
| 끄기 | `launchctl bootout gui/$(id -u)/kr.seliq.pes-bridge` | `Stop-ScheduledTask "PES Bridge"` |
| API 키 다시 넣기 | `sh ~/.pes/bridge/worker/tools.sh keys` | `powershell -ExecutionPolicy Bypass -File "$env:USERPROFILE\.pes\bridge\worker\tools.ps1" keys` |
| 준비 상태 점검 | `node ~/.pes/bridge/worker/worker.mjs --check` | `node "$env:USERPROFILE\.pes\bridge\worker\worker.mjs" --check` |
| 도구 · 키 상태 | `sh ~/.pes/bridge/worker/tools.sh check` | `powershell -ExecutionPolicy Bypass -File "$env:USERPROFILE\.pes\bridge\worker\tools.ps1" check` |

로그에 「PES 알림에 붙었어요」가 보이면 연결된 것입니다.

응답을 기다리는 시간은 환경 변수(분)로 바꿉니다: `PES_BRIDGE_IDLE_MIN`(응답 없음, 기본 10) · `PES_BRIDGE_ROUND_MAX_MIN`(라운드 상한, 기본 120) · `PES_BRIDGE_CHAT_MAX_MIN`(채팅 답 상한, 기본 60) · `PES_BRIDGE_POLISH_MAX_MIN`(다듬기 상한, 기본 20).

## PES 로 보내는 것

### 이 컴퓨터 정보

브리지는 PES 에 연결하기 전에 컴퓨터 정보를 알립니다. PES 관리자와 본인만 봅니다.

- 보내는 것: 컴퓨터 이름, 로그인 사용자명, MAC 주소(실제 네트워크 장치만), 운영체제 · CPU 종류, 브리지 판 · Node 판, 깔린 AI, 계정 번호, 기기 ID(하드웨어 번호를 알아볼 수 없게 바꾼 값). 접속 IP 는 PES 가 봅니다.
- Max 이상 요금제와 관리자는 바로 쓸 수 있습니다. Starter · Pro 는 PES 관리자가 이 컴퓨터를 허용해야 합니다. 막혀 있으면 로그에 「이 컴퓨터는 지금 PES 를 쓸 수 없어요」가 남습니다.

### 내 자료 기억 (PES 「AI 기억」 창)

원문 읽기 · 조사 · 글쓰기는 이 컴퓨터가 하지만, **「내 자료 기억」은 PES 서버에 저장합니다.** 다른 컴퓨터나 다른 프로젝트에서도 같은 자료를 찾을 수 있게 하려는 것입니다.

- 조사하기 전에 예전에 읽은 내 자료를 먼저 찾고, 새로 읽은 원자료는 요약과 함께 저장합니다.
- 「AI 기억」 창에서 「외부 AI가 쉴 때 다듬기」를 켜면, 일이 없을 때 내 자료를 정리합니다(내 구독 사용, 하루 20개까지).
- 내 자료는 나만 씁니다.

## 안전

- **조사 도구 키**: PES 「도구」에 등록한 키를 브리지가 받아 메모리에만 둡니다. AI 와 조사 도구에는 키를 주지 않고, 브리지가 요청에 키를 끼워 기관 서버로 보냅니다. 이 컴퓨터의 조사 도구에 따로 넣은 키는 터미널에서 직접 쓸 때만 씁니다(옛 판 조사 도구는 이 컴퓨터의 키로 돌 수 있습니다).
- **연결 정보**: PES 연결 토큰은 `~/.config/pes-bridge/` 에만 둡니다.
- **AI 가 할 수 있는 일**: Claude Code 는 PES 도구, 웹 검색 · 읽기, 파일 읽기, 조사 도구 명령만 씁니다. 새 판 Claude Code 에서는 내 설정 · 훅 · CLAUDE.md 를 읽지 않고, 파일은 정해진 폴더(작업 폴더 · `~/.pes/docs` · 조사 도구 설명서) 안에서만 읽습니다. Codex · OpenCode 도 범위를 좁혀 돌리지만 막는 정도가 서로 다릅니다. 특히 Codex 의 「조사 도구 명령만」은 AI 에게 주는 규칙에 기댑니다. Windows 는 macOS 보다 막는 범위가 좁습니다.
- **ego-browser 주의**: ego-browser 는 자바스크립트를 실행합니다. 「공개 페이지 읽기만」은 AI 에게 주는 규칙이지 기술적으로 막는 것이 아닙니다. 로그인하지 않은 「PES」 프로필을 꼭 만들어 두세요.
- 받은 원문과 변환한 글은 `~/.pes/docs` 에 둡니다.

## 문제 해결

- **「키를 받지 못했어요」가 반복** — PES 「허용」을 누르지 않았거나 10분이 지났습니다. 브리지를 다시 켜면 「허용」 화면이 다시 열립니다.
- **「오류로 멈췄어요 — usage limit」** — AI 사용 한도입니다. 초기화된 뒤 다시 켜면 밀린 일을 이어서 합니다.
- **Windows 에서 kosis 등이 안 잡힘** — 새 PowerShell 창에서 다시 실행하고, 위의 「도구 · 키 상태」 명령으로 확인합니다.
- **ego-browser 를 안 씀** — ego lite 첫 실행 안내를 끝냈는지, 「PES」 프로필이 있는지 확인하고 브리지를 다시 켭니다.

## 라이선스

MIT — `LICENSE`. 설치 때 따로 내려받는 도구(조사 도구 · Node.js · AI 프로그램 · ego lite · humanize)는 각자의 라이선스를 따릅니다.
