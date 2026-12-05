# mise — 이 PC의 도구 관리 규칙

명령·설정은 `mise help <명령>`, `mise settings ls --all --json-extended | rg -i -A4 <주제>`, 진단은 `mise doctor`로 확인한다. help에 없는 것(`[wrappers]`, hook 등)은 `curl -fsSL https://mise.jdx.dev/llms.txt | rg -i <주제>`로 찾은 페이지만 읽는다.

## 관리 주체

| 대상 | 주체 |
| --- | --- |
| 언어 런타임, 독립 CLI, AI CLI | mise (`~/.config/mise/config.toml`) |
| Rust 툴체인 설치 | rustup (mise가 호출) |
| Node 의존성·일회성 실행 | pnpm / `pnpm dlx` |
| Python 의존성·일회성 실행 | uv / `uvx` |
| Git, Docker, 컴파일러, OS 라이브러리 | APT |

## 버전

- 프로젝트 설정이 전역보다 우선한다. 프로젝트 버전 핀을 전역 `latest`에 맞춰 올리지 않는다.
- 전역 도구는 자동 갱신된다(`auto_update`, `tool_update.global_auto`). 실행 중인 프로세스는 재시작해야 새 버전이 된다.
- 삭제 전 `mise prune --tools --dry-run`을 확인한다. 설정에 없이 `mise exec <도구>@<버전>`으로만 쓰는 버전도 지워질 수 있다.

## Rust

- 전역 `rust = "stable"`과 `idiomatic_version_file_enable_tools = ["rust"]`를 **함께** 유지한다. 뒤의 설정이 빠지면 전역 stable이 프로젝트의 `rust-toolchain.toml`을 덮어쓸 수 있다.
- Nautilus Engine은 `rust-toolchain.toml`의 `channel`을 따른다. `mise.toml`에 Rust 버전을 다시 적지 않는다. nightly/Miri 핀은 저장소 `tools.toml`이 기준이다.
- Onepiece와 `cloud/`는 전역 stable을 쓴다.
- 필요한 툴체인이 `missing`이면 stable로 바꾸지 말고 그 버전을 설치한다.

## 실행 경로

- 대화형 bash는 `~/.bashrc`의 `mise activate bash`, 로그인·비대화형은 `~/.profile`의 shim을 쓴다. `~/.profile`을 `mise activate --shims`로 바꾸지 않는다(shim이 설치 경로보다 앞에 온다).
- `~/.local/bin/uv`, `uvx`는 mise shim으로 가는 symlink다.
- 도구는 이름 그대로 실행하고, 실행용 mise task를 만들지 않는다.

## 비밀 값

mise `[env]`에 넣지 않는다(activate된 셸 전체에 노출).
1. key 명령을 지원하는 도구: 도구 설정에서 `creds run <scope> -- printenv <KEY>` (예: Pi의 `~/.pi/agent/models.json`)
2. 환경 변수만 받는 도구: `[wrappers.<명령>]`에 `command = "creds"`, `args = ["run", "<scope>", "--", "<명령>"]`을 적고 `mise reshim`. 설치 파일을 절대 경로로 실행하면 적용되지 않는다.
