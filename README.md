# 🖥 claude-wpf-agents

> **WPF (.NET 8+ / CommunityToolkit.Mvvm) 개발을 위한 Claude Code 멀티 에이전트 팩**
> 계획 → 승인 → 구현 → 5인 독립 검토 → 합의 → 기록. MVVM 위반과 UI 스레드 사고를 코드가 머지되기 전에 잡습니다.

![Claude Code](https://img.shields.io/badge/Claude%20Code-Agents-d97757?logo=anthropic&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8+-512BD4?logo=dotnet&logoColor=white)
![WPF](https://img.shields.io/badge/WPF-MVVM--first-0078D4)
![CommunityToolkit](https://img.shields.io/badge/CommunityToolkit-Mvvm-7952B3)
![Figma](https://img.shields.io/badge/MCP-Figma%20Dev%20Mode-F24E1E?logo=figma&logoColor=white)
![Language](https://img.shields.io/badge/output-한국어-blue)
![License](https://img.shields.io/badge/license-MIT-green)

---

## ✨ 왜 만들었나

WPF 는 "돌아가긴 하는" 코드를 쓰기 너무 쉽습니다. 코드비하인드에 비즈니스 로직을 밀어 넣고,
백그라운드 스레드에서 컨트롤을 만지고, 이벤트 구독을 해제하지 않아도 — 당장은 돌아갑니다.
청구서는 유지보수와 메모리 릭으로 나중에 날아옵니다.

이 팩은 **MVVM 원칙을 에이전트 차원에서 강제**하고, LLM 특유의 "그럴듯한 추측"을
**5인 독립 검토 + 합의 프로토콜**로 걸러냅니다.

## 🧠 에이전트 파이프라인

```mermaid
flowchart LR
    U([사용자<br>/work 요청]) --> P[계획 수립<br>+ 사용자 승인]
    P --> A["🛠 wpf-executor<br>구현 (MVVM-first)"]
    A --> R1["🔍 wpf-reviewer ×5<br>독립 병렬 검토"]
    R1 --> C["⚖️ wpf-reporter<br>5인 판정 취합·합의 판단"]
    C -->|수정 필요| A
    C -->|합의: 통과| L[📝 worklog 기록]
    L -->|사용자 승인 시| G["🚀 git-manager<br>커밋·푸시"]
```

| 에이전트 | 역할 | 권한 |
|---|---|---|
| [`wpf-executor`](.claude/agents/wpf-executor.md) | MVVM-first 구현. 소스 제너레이터(`[ObservableProperty]`/`[RelayCommand]`), Host 빌더 DI, Freezable 최적화 내장 | 읽기/쓰기 |
| [`dev-executor`](.claude/agents/dev-executor.md) | 범용 구현 (WinForms 등 비-WPF C# 코드) | 읽기/쓰기 |
| [`wpf-reviewer`](.claude/agents/wpf-reviewer.md) | MVVM 위반·스레딩·릭·가상화 성능 검토. **5인 독립 병렬** 실행 | **읽기 전용** |
| [`wpf-reporter`](.claude/agents/wpf-reporter.md) | 5인 판정 취합 + WPF 특화 타당성 판단, 종합 보고서 작성 | 보고서만 쓰기 |
| [`git-manager`](.claude/agents/git-manager.md) | 사용자 명시 승인 후에만 커밋·푸시. `--force` 원천 금지 | 코드 수정 불가 |

### 🗳 5인 검토 합의 프로토콜 — 다수결이 아니다

동일한 지시·동일한 파일로 **5개의 리뷰어 인스턴스를 병렬 실행**하고, 취합 에이전트가 판정합니다.

- 5인 전원 `통과` → 통과
- **1인이라도 근거 있는 `심각` 지적** → 수정. 다수결이 아니라 *근거의 타당성*으로 판단
- 근거 없는 지적은 `근거 부족` 으로 필터링 — 예: "코드비하인드 사용" 지적이라도
  CustomControl 내부·순수 뷰 관심사면 정당한 사용으로 기각
- 리뷰어끼리는 서로의 결과를 절대 모름 — 독립성이 합의의 전제

## 🎯 검토 체크리스트 (하이라이트)

`wpf-reviewer` 가 매 사이클 확인하는 것들:

- **MVVM**: ViewModel 의 UI 타입 접근 금지 (`MessageBox` 포함), `ICollectionView` 노출 금지,
  INPC/ICommand 수기 보일러플레이트 금지 (소스 제너레이터 강제)
- **스레딩**: 백그라운드 스레드의 컨트롤 접근, `async void`, UI 스레드 동기 블로킹(`.Result`/`.Wait()`)
- **릭**: 장수명 퍼블리셔 이벤트 구독 해제, static 이벤트 핸들러, DependencyProperty 메타데이터 공유 오염
- **성능**: `Freeze()` 누락, `OnRender` 내 브러시 생성, 가상화 깨짐(중첩 ScrollViewer), 바인딩 에러

## 🔌 MCP 구성 ([.mcp.json](.mcp.json))

| 서버 | 용도 |
|---|---|
| **Figma Dev Mode** | 디자이너의 Figma 프레임에서 레이아웃·색·타이포를 직접 읽어 XAML 로 구현 — 스크린샷 왕복 없이 디자인→코드 |
| **Microsoft Learn** | WPF / .NET 공식 문서를 근거로 인용 — "추측 금지" 원칙의 실탄 |
| **GitHub** | 이슈·PR 조회, 코드 검색 (원격 공식 서버) |

> Figma Dev Mode MCP 는 Figma 데스크톱 앱에서 활성화하면 로컬(`127.0.0.1:3845`)로 뜹니다.
> 디자인 시안이 있는 화면 작업에서 `wpf-executor` 가 시안의 수치를 그대로 근거로 사용합니다.

## 🚀 설치

```bash
# 1. 프로젝트 루트에 압축 해제 (.claude/ 와 .mcp.json 이 루트에 오도록)
# 2. CLAUDE.md.example 을 CLAUDE.md 로 복사 후 프로젝트에 맞게 수정
# 3. Claude Code 실행 후:
/work 설정 화면에 통신 포트 선택 콤보박스 추가해줘
```

## 📁 구조

```
claude-wpf-agents/
├── .claude/
│   ├── agents/
│   │   ├── wpf-executor.md        # MVVM-first 구현
│   │   ├── dev-executor.md        # 범용 구현 (WinForms 등)
│   │   ├── wpf-reviewer.md        # 읽기 전용 검토 ×5
│   │   ├── wpf-reporter.md        # 취합·합의 판단 + 보고서
│   │   └── git-manager.md         # 승인 기반 형상관리
│   └── skills/
│       └── work/SKILL.md          # /work 파이프라인 오케스트레이터
├── .mcp.json                      # Figma · Microsoft Learn · GitHub
├── CLAUDE.md.example              # 프로젝트 규칙 템플릿
└── README.md
```

## 🧭 설계 원칙

1. **쓰는 두뇌와 검사하는 두뇌를 분리한다** — 리뷰어는 `Edit`/`Write` 권한 자체가 없음
2. **막히면 추측하지 않고 즉시 멈춘다** — 요구사항이 두 갈래면 사용자에게 되묻는다
3. **바인딩이 할 수 있는 일은 코드비하인드에 두지 않는다** — 단, 순수 뷰 관심사는 정당하게 허용
4. **git 은 사람이 승인한다** — 검토 통과 ≠ 푸시 허가

## 📄 License

MIT
