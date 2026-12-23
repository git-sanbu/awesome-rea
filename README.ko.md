# Awesome REA — Reverse Engineer Anything

![Awesome REA](assets/cover.svg)

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · **한국어** · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md)

**REA로 소프트웨어를 이해하세요. 무엇을 만들 것인가?**

레거시 게임 포트부터 작은 색상 선택기까지 Reverse Engineer Anything를 사용하여 공개 프로젝트를 탐색해 보세요. 무엇이 구축되었는지, REA가 어떻게 기여했는지, 아직 확인되지 않은 사항을 확인하세요.

[GitHub에서 컬렉션을 탐색하고 별표를 표시하세요.](https://github.com/git-sanbu/awesome-rea) · [소프트웨어, 목적 또는 키워드 검색](https://awesome-rea-e7l.pages.dev/ko/) · [사례 제출](https://github.com/git-sanbu/awesome-rea/issues/new?template=case_submission.yml)

**53 공개 사례** — 7 공식 쇼케이스 및 46 커뮤니티 프로젝트 또는 작가 실험. 업데이트됨: 2026-12-23. 각 사례는 자체 출처 검토 날짜를 유지합니다.

> 검토된 출처; 작성자 테스트는 독립적으로 다시 실행되지 않습니다.

[CHANGELOG](CHANGELOG.md) · [Localization (English)](LOCALIZATION.md)

이 버전은 편집 영어 버전에서 기계 번역되었습니다. 원래 인용문은 원어로 유지됩니다. 표현이 불분명할 경우 영어 및 링크된 소스를 참조하세요.

## 인기 프로젝트

스냅샷: 2026-11-03. 별표별로 정렬된 최소 100 GitHub Stars가 포함된 소스 검토 카탈로그 프로젝트입니다. Stars는 독립적인 재생산이나 생산 준비가 아닌 관심을 나타냅니다. [스냅샷 소스](data/popularity.json).

| 프로젝트/데모 | GitHub Stars | 프로세스 및 제한사항 |
| --- | ---: | --- |
| [cranebeaker/coop-anything](https://github.com/cranebeaker/coop-anything) | 1837 | [Co-op Anything: 캠페인 멀티플레이어 진입점 조사](cases/ko/coop-anything.md) |
| [Caho1/open-claude-ui](https://github.com/Caho1/open-claude-ui) | 1666 | [Open Claude UI: 데스크톱 상호 작용 문서화 및 재사용 가능한 UI 구성 요소 게시](cases/ko/open-claude-ui.md) |
| [Zfinix/eleven](https://github.com/Zfinix/eleven) | 961 | [Eleven: 에이전트 기반 데스크톱 워크벤치를 REA에 연결](cases/ko/eleven.md) |
| [MiaAI-Lab/sparkDash](https://github.com/MiaAI-Lab/sparkDash) | 816 | [sparkDash: REA 분석을 다중 장치 대시보드에 통합](cases/ko/sparkdash-rea.md) |
| [michaelshimeles/terminal](https://github.com/michaelshimeles/terminal) | 327 | [Terminal (formerly terminal-rs): TradingView 상호작용을 통해 정보를 받는 시장 터미널](cases/ko/terminal-rs.md) |
| [michaelshimeles/rec-rs](https://github.com/michaelshimeles/rec-rs) | 115 | [rec-rs: OBS에서 영감을 받은 기본 macOS 레코더](cases/ko/rec-rs.md) |

## 공식 쇼케이스

| 프로젝트/데모 | 질문 | 기본 소스 |
| --- | --- | --- |
| [DX-Ball: 스테레오 사운드 패닝 재구성](cases/ko/dx-ball.md) | 화면상의 위치는 어떻게 사운드 팬 값이 되나요? | [기본 소스](https://github.com/morluto/rea/blob/42fc6c53ae188978deb3bedfe88287b6b316ba22/website/evidence/dx-ball-sound-pan.md) |
| [Notion: Electron 서식 있는 텍스트 클립보드 브리지 추적](cases/ko/notion-clipboard.md) | 웹 편집기는 데스크탑 클립보드를 통해 서식 있는 텍스트를 어떻게 작성합니까? | [기본 소스](https://github.com/morluto/rea/blob/42fc6c53ae188978deb3bedfe88287b6b316ba22/website/evidence/notion-clipboard.md) |
| [TH04: PC-98 총알 링 각도 복구](cases/ko/th04.md) | 총알은 어떻게 링 주위에 고르게 분포되어 플레이어를 향하게 됩니까? | [기본 소스](https://github.com/morluto/rea/blob/42fc6c53ae188978deb3bedfe88287b6b316ba22/website/evidence/th04-bullet-ring.md) |
| [Aegis: Android TOTP 알고리즘 찾기](cases/ko/aegis-totp.md) | 30초마다 6자리 로그인 코드가 어떻게 계산되나요? | [기본 소스](https://github.com/morluto/rea/blob/42fc6c53ae188978deb3bedfe88287b6b316ba22/website/public/showcase/aegis/index.html) |
| [DownUnderCTF: 플래그 확인 방정식 복구](cases/ko/ductf-masked-squares.md) | 기호나 소스 코드 없이 입력 유효성 검사를 어떻게 복구할 수 있나요? | [기본 소스](https://github.com/morluto/rea/blob/42fc6c53ae188978deb3bedfe88287b6b316ba22/website/evidence/ctf-masked-squares.md) |
| [Windows 계산기의 백분율 계산](cases/ko/windows-calculator-percent.md) | 연산자에 따라 % 계산이 달라지는 이유는 무엇인가? | [기본 소스](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#windows-calculator) |
| [웹 공룡 게임의 가속 규칙](cases/ko/dino-speed.md) | 속도가 13을 넘을 수 있을까? | [기본 소스](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#dinosaur-speed) |

## 게임

| 프로젝트/데모 | 질문 | 기본 소스 |
| --- | --- | --- |
| [Desktop Games: 데스크탑 장난감을 macOS 및 브라우저로 포팅](cases/ko/desktop-games-nostalgia.md) | Peter 인터프리터, 프로그램 트리, 상호 작용 및 자산을 어떻게 이해하고 이식할 수 있습니까? | [기본 소스](https://github.com/ucodia/desktop-games-nostalgia/blob/27946dfe49d4a9b522dfe017c14eefbc0ca40b2a/README.md) |
| [Ski or Die: Rust에서 Snowball War 재구축](cases/ko/ski-or-die.md) | DOS 게임에서 던지기, 충돌, 생성 및 득점 규칙을 어떻게 복구할 수 있습니까? | [기본 소스](https://github.com/tuunanet/rea-ski-or-die-reconstruction/blob/0eac0671c90e21a16e663da7772b60710101ef7f/README.md) |
| [OpenBattlefield2: 기능 수준 Evidence](cases/ko/openbattlefield2.md) | 십자선, HUD 및 바이너리 동작 연구는 추적 가능한 엔진 구현에 어떤 정보를 제공할 수 있습니까? | [기본 소스](https://github.com/Moxnatiy/OpenBattlefield2/blob/48078865c89ab6c3a98af8ecb06a40349b640e34/docs/functions/hud-crosshair.md) |
| [GunZRs: 게임 데이터에서 다시 빌드하기 전에 패킹 경계 식별](cases/ko/gunzrs.md) | 압축된 실행 파일이 게임 로직의 정적 복구를 방해하는 경우 재구성을 어떻게 계속할 수 있습니까? | [기본 소스](https://github.com/OpenRsG/GunZRs/blob/485575b7451912ed1d62661c388663b08dce4faf/docs/formats.md) |
| [Co-op Anything: 캠페인 멀티플레이어 진입점 조사](cases/ko/coop-anything.md) | 두 번째 플레이어가 참여하도록 허용하면서 캠페인의 스크립트와 측면을 어떻게 유지할 수 있습니까? | [기본 소스](https://github.com/cranebeaker/coop-anything/blob/9e972b6d8e8aa62c53ad933cff3b64ae489e4ee3/games/command-and-conquer-3/NOTES.md) |
| [Open Scrantic: Rust에서 Johnny Castaway 화면 보호기 엔진 재구축](cases/ko/open-scrantic.md) | 16-bit 화면 보호기의 스크립트 해석기, 스토리 일정 및 무작위 동작을 최신 시스템에서 어떻게 실행할 수 있습니까? | [기본 소스](https://github.com/glauberlima/open-scrantic/blob/8c049614158f2adb09e517ce9e29da89e8a3ac38/README.md) |
| [SmashSet Forever: 일본 무료 게임과 저장 데이터 보존](cases/ko/smashset-forever.md) | 기존 저장 형식을 유지하면서 최신 플랫폼에서 게임을 실행하려면 어떻게 해야 할까? | [기본 소스](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/README.md#development-tools) |
| [Solar Realms Elite: DOS 전자게시판 게임 보존](cases/ko/solar-realms-elite.md) | 소스 코드가 사라진 전자게시판 게임을 Linux에서 어떻게 보존할 수 있을까? | [기본 소스](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/README.md#history) |
| [Sonic 1 웹 이식 프로젝트의 REA 연결 테스트](cases/ko/sonic1-web-recomp.md) | Sonic 1을 웹으로 이식할 때 REA를 Ghidra에 연결할 수 있을까? | [기본 소스](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/README.md#rea) |

## 응용

| 프로젝트/데모 | 질문 | 기본 소스 |
| --- | --- | --- |
| [Sketch (formerly paper-rs): Paper에서 영감을 받은 Rust 무한 캔버스](cases/ko/paper-rs.md) | 캔버스, 레이아웃 및 편집기 상호 작용이 독립적인 디자인 도구에 어떻게 정보를 제공할 수 있습니까? | [기본 소스](https://github.com/michaelshimeles/sketch/blob/af814b7ab2bd77328a906a1986a048c233e25f9c/README.md) |
| [rec-rs: OBS에서 영감을 받은 기본 macOS 레코더](cases/ko/rec-rs.md) | 초점이 맞춰진 화면, 카메라, 오디오 레코더를 어떻게 만들 수 있나요? | [기본 소스](https://github.com/michaelshimeles/rec-rs/blob/93dd4948cdc8919e8b444a5af0141cf7c3628e7c/README.md) |
| [Terminal (formerly terminal-rs): TradingView 상호작용을 통해 정보를 받는 시장 터미널](cases/ko/terminal-rs.md) | 차트 상호 작용 연구는 어떻게 독립적인 Rust 시장 인터페이스에 정보를 제공할 수 있습니까? | [기본 소스](https://github.com/michaelshimeles/terminal/blob/0690de8c6c86e1939d9226a482ebe7476cc79156/README.md) |
| [Wispr Flow: 음성 입력 분해 및 소형 로컬 프로토타입](cases/ko/wispr-flow.md) | 녹음, 전사, 컨텍스트 및 붙여넣기는 어떻게 연결됩니까? | [기본 소스](https://github.com/az9713/wispr-flow-rea-teardown/blob/5edbe6fcf70bbb4594d565212a5ecc7b0c7dfe68/README.md) |
| [hexgrab: PowerToys 색상 선택기 조사 중](cases/ko/hexgrab.md) | 전역 단축키, 픽셀 샘플링 및 클립보드는 어떻게 함께 작동합니까? | [기본 소스](https://github.com/iammukeshm/hexgrab/blob/511c58078776af4fb0d2e3601e098f98e9f90c9a/README.md) |
| [AdamTerm: Ghostty의 쉘 조사 및 터미널 구축](cases/ko/adamterm.md) | 터미널 코어, 기본 창, 메뉴 및 서비스는 어떻게 구분됩니까? | [기본 소스](https://github.com/AdamLinCodes/AdamTerm/blob/5278f12a7e885c793bbf5aeb567950fa17798ba5/README.md) |
| [Ledger Reborn: QuickBooks 연구를 통해 정보를 얻은 로컬 원장](cases/ko/ledger-reborn.md) | 데스크톱 회계 워크플로가 독립 로컬 앱에 어떻게 정보를 제공할 수 있나요? | [기본 소스](https://github.com/lxistired/ledger-reborn/blob/d7f6b8a1f4ad6c4ae8b10100d1c93cf15940c21d/README.md) |
| [DiskLens: 릴리스된 바이너리에서 디스크 검색 및 트리맵 알고리즘 확인](cases/ko/disklens.md) | 새 인터페이스를 구축하기 전에 디스크 스캐닝, 트리맵 및 중복 감지를 어떻게 확인할 수 있습니까? | [기본 소스](https://github.com/KarlssonChristoffer/DiskLens/blob/c7d67f4b084b408d9b3e1bb22ee8723727494488/README.md) |
| [Hyper3D: 캡처된 웹 번들부터 독립적인 3D 프로토타입까지](cases/ko/hyper3d-clone.md) | 인터페이스 및 API 관찰은 3D 모델을 내보내는 프로토타입에 어떻게 정보를 제공할 수 있습니까? | [기본 소스](https://github.com/payswapdotorg/hyper3d-clone/blob/b8a3f5fcfb5774c615b1f30372b346274b6e136f/README.md) |
| [Open Claude UI: 데스크톱 상호 작용 문서화 및 재사용 가능한 UI 구성 요소 게시](cases/ko/open-claude-ui.md) | 입력 구성, 스크롤 및 데스크탑 상호 작용 규칙은 재사용 가능한 인터페이스 구성 요소에 어떻게 알릴 수 있습니까? | [기본 소스](https://github.com/Caho1/open-claude-ui/blob/c1f923ae0051a871941b98a0e2e3183a545e6a85/code-examples/RichComposerWithMentions.tsx) |
| [Screen Studio: 정적 검사를 기록 및 내보내기 증거에서 분리](cases/ko/screenstudio-research.md) | Electron 및 기본 도우미 결과를 기록, 내보내기 및 호환성 증명과 별도로 어떻게 보관할 수 있습니까? | [기본 소스](https://github.com/Royo-Qiao/screenstudio-rea-research/blob/01ef9c96ad7dfc86023fa9254ee96fdfb73d6720/docs/evidence.md) |
| [DESIGN:OS Studio: Figma .fig 파일을 읽고 쓰는 독립 데스크톱 스튜디오](cases/ko/design-os-studio.md) | 독립 데스크톱 스튜디오에서 Figma .fig 컨테이너를 읽고 쓰며 편집기 동작을 재구현하려면 어떻게 해야 하는가? | [기본 소스](https://github.com/jangtrinh/design-os-studio/blob/df14c593e86edcc039adc2c67067bf8db64e9e84/docs/specs/v0.6/E1-4-styles-hold-variable-aliases.md) |
| [chkntfs: Linux에서 NTFS 복구 동작 확인](cases/ko/chkntfs.md) | Linux용 NTFS 검사 도구는 복구 동작을 어떻게 검증할 수 있을까? | [기본 소스](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/README.md#why-the-fix-semantics-are-trustworthy) |

## 하드웨어 및 호환성

| 프로젝트/데모 | 질문 | 기본 소스 |
| --- | --- | --- |
| [VSL-DSP: 공급업체 라이브러리 결과를 오디오 DSP 도구에 적용](cases/ko/vsl-dsp.md) | 공급업체 컨트롤러는 어떻게 장치를 검색하고, 매개변수를 등록하고, 게인을 표시합니까? | [기본 소스](https://github.com/grisuno/VSL-DSP/blob/e619f0877ffca3c183be37cdd9474f2d7e348ad5/README.md) |
| [Virtual Desktop Streamer: 대체 플랫폼 레이어를 통한 Linux 포트](cases/ko/vd-streamer-linux.md) | 프로토콜 라이브러리를 유지하면서 어떻게 캡처, 인코딩, 오디오 및 입력을 Linux로 이동할 수 있습니까? | [기본 소스](https://github.com/cudanexus/vd-streamer-linux/blob/e65c302f13639f044742bdc4951ab1a424c1c929/README.md) |
| [Pixel Watch: 동반 APK 분석을 통해 정보를 얻은 eSIM 핸드오프 도우미](cases/ko/watch-esim-helper.md) | 별도의 도우미가 컴패니언 앱의 기존 watch-eSIM 다운로드 흐름을 어떻게 찾아 열 수 있나요? | [기본 소스](https://github.com/AllMySlop/pixel-watch-esim-writer/blob/a097e819556430bd98c1e7a797016209839c9b1b/README.md) |
| [PicoPrint: 모바일 감열식 프린터를 Windows 인쇄에 연결](cases/ko/picoprint.md) | 드라이버가 연결되었지만 인쇄되지 않는 경우 핸드셰이크 차이점을 어떻게 찾을 수 있습니까? | [기본 소스](https://github.com/bigtower17/picoprint/blob/2a366129ffd21b2c8238608caa060efa957e00d7/README.md) |
| [V5VPN: 범위가 지정된 포털 및 터널 클라이언트에 대한 프로토콜 연구](cases/ko/v5vpn-rea-client.md) | 인증, 리소스 검색 및 연결 연구는 범위가 지정된 독립 클라이언트에 어떻게 알릴 수 있습니까? | [기본 소스](https://github.com/hygkui/v5vpn-rea-client/blob/9a82b4029feae8e9c5031197b3a448b723684d36/README.md) |
| [iCSee localmod: 스톡 드라이버를 유지하면서 카메라 명령 추적](cases/ko/icsee-localmod.md) | 작동 중인 드라이버와 SD 녹화를 유지하면서 기본 명령 연구를 통해 로컬 카메라 제어를 어떻게 활성화할 수 있습니까? | [기본 소스](https://github.com/Vittuu/icsee-localmod/blob/52f0ca06064faa2e62ee6d9c600f048bd1768207/docs/REA-GHIDRA-WORKFLOW.md) |

## 분석 및 평가

| 프로젝트/데모 | 질문 | 기본 소스 |
| --- | --- | --- |
| [OpenBSD netcat: 배송된 ELF의 정적 분석](cases/ko/netcat-analysis.md) | 배송된 netcat 바이너리에는 어떤 네트워크, 프록시 및 보안 관련 구현이 포함되어 있습니까? | [기본 소스](https://github.com/NullLabTests/OpenBSD_netcat_REA/blob/cc1870d34e83bad0b8a6ca2489f6fa177efa6a2a/README.md) |
| [REA on REA: 도구 조사 및 예측 테스트](cases/ko/rea-on-rea.md) | REA는 기본 분석 제공자를 어떻게 선택하고 사용할 수 없는 제공자를 감지합니까? | [기본 소스](https://github.com/az9713/REA-demo/blob/d01fc8ac812abaddae85e86f7ff116cd8b9b52c3/README.md) |
| [rea-groundtruth: 알려진 소스에 대한 분석 사각지대 확인](cases/ko/rea-groundtruth.md) | IPC 호출이나 창이 0이라는 보고는 앱이나 분석 공백을 반영합니까? | [기본 소스](https://github.com/UnknownHacker1/rea-groundtruth/blob/5b48f366368c9fbe2abaaab810aba6814c27190b/README.md) |
| [rea-lab: Windows 리버스 엔지니어링에 대한 REA의 기여도 측정](cases/ko/rea-lab.md) | REA를 추가하면 상담원의 성공률, 시간 및 비용에 어떤 영향을 미치나요? | [기본 소스](https://github.com/pablodiazjorge/rea-lab/blob/db3e90f60700cf7ad3d4149ddcc95a9389a63a2b/README.md) |
| [bzip2: 기호화된 빌드에 대해 제거된 바이너리 결과 확인](cases/ko/bzip2-groundtruth.md) | 출력 문자열에서 함수를 찾고 호출 관계를 확인하려면 어떻게 해야 합니까? | [기본 소스](https://github.com/morluto/rea/discussions/2254) |
| [로컬 27B 모델: 더 작은 MCP 도구 목록으로 기능 분석 가능](cases/ko/local-model-mcp.md) | REA 도구 설명 및 분석이 로컬 모델의 32K 컨텍스트에 어떻게 적합할 수 있습니까? | [기본 소스](https://github.com/morluto/rea/discussions/3098) |
| [Open-source REA Lab: npm 아티팩트 고정 및 해당 항목 슬라이스 분석](cases/ko/opensource-rea-lab.md) | 제한된 항목 파일 질문에 답하기 전에 릴리스 아티팩트를 어떻게 식별할 수 있습니까? | [기본 소스](https://github.com/martinlofranodeoliveira/opensource-rea-lab/blob/f1496d87bf196d637ba1a69d33a9fced7774f2df/analyses/rea-agents-6.4.0/README.md) |

## 학습과 재생산

| 프로젝트/데모 | 질문 | 기본 소스 |
| --- | --- | --- |
| [rea-playbook: Electron Evidence를 보고서 및 재구성으로 전환](cases/ko/rea-playbook.md) | 큰 Evidence JSON이 어떻게 읽을 수 있는 사실과 확인된 재구성이 될 수 있습니까? | [기본 소스](https://github.com/jinshi666888/rea-playbook/blob/0ad65a85139025f32402be13ed64c8003e39b00a/README.md) |
| [ReaFuse: 두 라이브러리의 동작을 조사한 후 결합](cases/ko/reafuse.md) | 어떻게 두 프로젝트가 동작 사양이 되고 새로운 결합 도구가 될 수 있습니까? | [기본 소스](https://github.com/sickpyramid/ReaFuse/blob/c64502a2827832c042d894ba90dc678a95772cb1/README.md) |
| [REA in Spanish: 작성자 소유 키 유효성 검사기 재구성](cases/ko/rea-spanish-lab.md) | 작은 스트립 프로그램의 승인 규칙을 어떻게 원본과 비교하여 재구성하고 확인할 수 있습니까? | [기본 소스](https://github.com/harkiventures/rea-muestra-gratuita/blob/210febeb7b43392b3d09147695e7a193c5c4de5d/practica/verificador-reconstruido.py) |

## 도구 및 통합

| 프로젝트/데모 | 질문 | 기본 소스 |
| --- | --- | --- |
| [sparkDash: REA 분석을 다중 장치 대시보드에 통합](cases/ko/sparkdash-rea.md) | 웹 인터페이스는 어떻게 장기 실행 원격 REA 작업을 제출하고 요청 시 큰 결과를 로드할 수 있습니까? | [기본 소스](https://github.com/MiaAI-Lab/sparkDash/blob/be35be9f594c65a3324f1d97ace58668d3a22068/README.md) |
| [REA Safe Agent: 포함된 두 프로세스 간의 정적 분석 중개](cases/ko/rea-safe-agents.md) | 입력, 호스트 도구 및 모델 요청에 대한 액세스가 제한된 상태에서 에이전트가 REA를 쿼리하려면 어떻게 해야 합니까? | [기본 소스](https://github.com/dagoSte/rea-safe-agents/blob/c6f45cd27f1ed8ca774d5438d86d4b4f81c484fe/docs/validation.md) |
| [REA Studio: MCP 도구를 제공하고 로컬 웹 UI에 Evidence를 기록했습니다.](cases/ko/rea-studio.md) | 로컬 인터페이스는 어떻게 설치된 REA 도구를 노출하고 해당 도구의 증거와 제한 사항을 읽을 수 있게 만들 수 있습니까? | [기본 소스](https://github.com/theyishaik-lab/rea-studio/blob/aee05c85c45bbbaf3b50f3527d216702365b8cf2/server/rea.js) |
| [dsh-rea: MCP 계약을 유지하면서 주문형 도구 공개](cases/ko/dsh-rea.md) | 어댑터는 어떻게 각 에이전트 요청에서 사용되지 않는 스키마를 유지하면서 업스트림 도구 계약을 보존할 수 있습니까? | [기본 소스](https://github.com/JeremyWangCY/dsh-rea/blob/6f4f0fb52533664baa98adb7bd50f20492bfb7e7/verification/README.md) |
| [App X-Ray: REA 조사 결과를 공유 가능한 앱 보고서로 전환](cases/ko/app-xray.md) | 정적 REA 증거가 어떻게 읽을 수 있는 구성 요소 보고서와 버전 간 차이점이 될 수 있습니까? | [기본 소스](https://github.com/Eliot5566/app-xray/blob/66a7b06fb45d99e0e1d1dbcf221856a62639faab/src/core/rea.ts) |
| [Eleven: 에이전트 기반 데스크톱 워크벤치를 REA에 연결](cases/ko/eleven.md) | 탐색 및 편집 가능한 주석이 공유 워크벤치에 계속 표시되는 동안 에이전트는 어떻게 바이너리를 검사할 수 있나요? | [기본 소스](https://github.com/Zfinix/eleven/blob/9fb1042696a0e0a3387e3c3317b6e697013ae835/app/src/bridge/reaProxy.ts) |
| [pig-rea: PiG에 버전을 고정한 REA 런타임 패키징](cases/ko/pig-rea.md) | 로컬 통합에서 REA 런타임 버전을 어떻게 일관되게 유지할까? | [기본 소스](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/extensions/rea/extension.go) |
| [crashlens의 REA 기반 Linux 충돌 기록 분석](cases/ko/crashlens.md) | 저장된 충돌 기록을 근거를 추적할 수 있는 보고서로 만들려면? | [기본 소스](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/README.md#how-it-works) |

## 어떤 경우가 포함되나요?

공개 기본 소스에는 REA 사용, 구체적인 질문, 프로세스 및 출력이 명시적으로 표시되어야 합니다. 분석, 독립적 구현 및 역사적 작업은 별도로 귀속됩니다. 실패한 실험, 평가 및 구현된 REA 통합을 환영합니다. 도구 소개, 미러 및 구현되지 않은 계획은 제외됩니다.

[기여](CONTRIBUTING.md) · [REA FAQ (English)](ABOUT.md) · [소스 레코드](SOURCES.md) · [케이스 데이터 열기](data/cases.json)

[설치 및 버전 요구 사항은 REA 업스트림 프로젝트를 참조하세요.](https://github.com/morluto/rea)

Sanbu가 큐레이팅한 독립 커뮤니티 컬렉션입니다. REA 업스트림 프로젝트와 관련이 없습니다.

독립적인 편집 요약. 크레딧은 원저자에게 있습니다. 대상 소프트웨어, 설치 프로그램 및 전체 디컴파일러 출력은 여기에 재배포되지 않습니다. [MIT](LICENSE).
