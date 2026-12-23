# 📘 MK Pick GEO 콘텐츠 스튜디오 — 서비스 이관 및 개발 인수인계 가이드

본 문서는 **MK Pick 콘텐츠 스튜디오**의 기존 원본 저장소를 안전하게 보존하면서, 후임 담당자의 GitHub 계정 및 Antigravity(안티그래비티) 개발 환경으로 서비스를 **100% 독립 이관**하기 위한 단계별 매뉴얼입니다.

---

## 0. 전체 이관 흐름 요약 (3단계)

1. **[인수자(후임자)]** 본인 GitHub 계정에서 **`Import repository`(완전 독립 복제)** 기능으로 원본 저장소 전체를 복제하고, 본인 계정의 **GitHub Pages 배포**를 켭니다.
2. **[인계자(기존 담당자)]** 인수자의 복제 및 새 사이트 접속이 확인되면, 기존 원본 저장소의 **GitHub Pages 배포를 끕니다(`Unpublish site`)**. (필요 시 저장소를 `Private`으로 전환해 개인 원본 포트폴리오로 영구 보관 가능)
3. **[인수자(후임자)]** 본인 PC에 복제된 저장소를 `git clone`으로 내려받고, 본인의 **Antigravity**에서 폴더를 열어 유지보수·업데이트를 이어갑니다.

> **⚠️ 주의사항 (순서 엄수!)**  
> 인수자가 **`Import`(복제)를 먼저 완료하기 전까지는** 기존 원본 저장소를 `Private(비공개)`으로 바꾸지 마세요. (복제가 끝난 뒤에는 `Private`으로 바꿔도 인수자 저장소에 아무 영향이 없습니다.)

---

## PART 1. 인수자(후임 담당자) 세팅 가이드

### STEP 1. GitHub 저장소 완전 독립 복제 (`Fork` 대신 `Import` 사용)
`Fork`가 아닌 `Import`를 사용하면 기존 담당자의 저장소와 연결 고리가 전혀 없는 **완전 독립 저장소**로 전체 파일과 버전 히스토리가 복제됩니다.

1. 본인 GitHub 계정에 로그인한 상태에서 아래 주소로 접속합니다.
   * 👉 **https://github.com/new/import**
2. 각 항목을 아래와 같이 입력합니다.
   * **Your old repository's clone URL**:
     ```text
     https://github.com/mk-pr-content-agent/mk-pick-content-studio.git
     ```
   * **Owner**: 본인(또는 새 팀)의 GitHub 계정 선택
   * **Repository name**: `mk-pick-content-studio` (원하는 이름으로 변경 가능)
   * **Privacy**: **`Public`** 선택 *(무료 GitHub 계정에서 GitHub Pages 웹 배포를 쓰려면 Public이어야 합니다)*
3. 하단 초록색 **`[Begin import]`** 버튼을 누르고 약 30초~1분 기다리면 전체 개발 파일·기획서·사용가이드 PDF/PPTX 복제가 완료됩니다.

---

### STEP 2. 새 운영 사이트 배포 켜기 (GitHub Pages 활성화)
1. 방금 생성된 본인 저장소(`https://github.com/[본인아이디]/mk-pick-content-studio`)로 이동합니다.
2. 상단 탭 **`[Settings]`** → 왼쪽 메뉴 **`[Pages]`** 클릭
3. **Build and deployment** 영역에서 아래와 같이 설정합니다.
   * **Source**: `Deploy from a branch`
   * **Branch**: `main` 선택 / 폴더는 `/ (root)` 선택 → **`[Save]`** 클릭
4. 약 1~2분 뒤 페이지를 새로고침하면 상단에 새 서비스 주소가 생성됩니다.
   * 새 접속 주소: **`https://[본인아이디].github.io/mk-pick-content-studio/`**
5. 해당 주소로 접속해 사이트와 실시간 트렌드·초안 생성(API 연동)이 정상 작동하는지 확인한 뒤, 인계자에게 복제 완료를 알려줍니다.

---

### STEP 3. 본인 PC 및 Antigravity(안티그래비티) 개발 환경 연결
1. 본인 PC에 **Git**을 설치하고, 터미널(PowerShell 또는 명령 프롬프트)에서 원하는 작업 폴더 위치로 이동한 뒤 아래 명령어로 본인 저장소를 내려받습니다.
   ```bash
   git clone https://github.com/[본인아이디]/mk-pick-content-studio.git
   ```
2. 본인 계정으로 로그인된 **Antigravity**를 실행합니다.
3. 상단 메뉴 **`File` → `Open Folder`**를 클릭하여 방금 내려받은 **`mk-pick-content-studio`** 폴더를 엽니다.
4. 최초 1회 Git 로그인 연동 확인을 위해 Antigravity 채팅창에 *"현재 git remote 주소와 로그인 상태 확인해줘"*라고 입력해 본인 GitHub 계정으로 푸시 권한이 연결되어 있는지 확인합니다.
5. 이후부터는 Antigravity 채팅창에 원하는 수정 사항을 자연어로 지시하고 ***"수정 후 버전 숫자 올리고 GitHub main에 푸시·배포해줘"***라고 요청하면 약 30초 뒤 실제 사이트에 자동 반영됩니다.

---

## PART 2. 인계자(기존 담당자) 마무리 가이드 (내 원본 보관 & 기존 배포 끄기)

인수자가 **PART 1의 STEP 1~2(복제 완료)**를 마쳤다는 연락을 받은 뒤 아래 순서대로 진행합니다.

### STEP 1. 기존 사이트 배포만 깔끔하게 끄기 (`Unpublish site`)
1. 기존 원본 저장소 설정 페이지로 접속합니다.
   * 👉 **https://github.com/mk-pr-content-agent/mk-pick-content-studio/settings/pages**
2. 상단 **Your site is live at...** 박스 우측의 **`[⋯]` (점 세 개 버튼)**을 클릭하고 **`Unpublish site`**를 선택합니다.
   * *(만약 브랜치 설정을 아예 해제하고 싶다면 **Build and deployment → Branch**를 `main`에서 **`None`**으로 바꾸고 **`[Save]`**를 누릅니다.)*
3. 이렇게 하면 기존 URL 접속만 중단되어 팀원들이 구버전 주소로 잘못 접속하는 일을 막아주며, **GitHub 안의 원본 코드와 커밋 이력은 100% 그대로 보존**됩니다.

### STEP 2. (선택) 내 원본 저장소를 나만 볼 수 있게 비공개(`Private`) 전환하기
후임자가 `Import`로 독립 복제를 끝낸 뒤라면, 원본 저장소를 비공개로 잠가두셔도 후임자 사이트에는 아무 영향이 없습니다.
1. `https://github.com/mk-pr-content-agent/mk-pick-content-studio/settings` 하단 **Danger Zone**으로 이동
2. **`Change repository visibility` → `Change to private`** 클릭 시 본인(`moneymoeungu`)만 열람 가능한 비공개 원본 보관소로 전환됩니다.

---

## PART 3. 유지보수 시 꼭 알아둘 핵심 구조 및 규칙 (Antigravity 참고용)

인수자가 Antigravity로 기능을 수정할 때 아래 규칙만 기억하면 오류 없이 안정적으로 운영할 수 있습니다.

### 1. 핵심 파일 구성
| 파일 경로 | 역할 설명 |
| :--- | :--- |
| `index.html` | 루트 접속 시 `./public/index.html?v=99`로 자동 이동시키는 진입 파일 |
| `public/index.html` | 메인 웹앱 HTML 뼈대 및 캐시 방지 버전(`BUILD_V = '99'`) 관리 |
| `public/app.js` | 화면 렌더링, Perplexity 실시간 언론사 검색·초안 집필, AI 채팅 수정, 히스토리 등 전체 프론트엔드 핵심 로직 |
| `public/mockData.js` | 5가지 콘텐츠 유형 정의, 2026 월별 마케팅 캘린더 데이터, GEO 체크리스트, 키워드·언론사 필터링 규칙 |
| `public/styles.css` | 매경 오렌지(`#F37021`) 기반 플랫 UI 스타일시트 |
| `public/live-trends.json` | 초기 접속 시(과금 0원) 즉시 보여주는 5개 탭 검증 뉴스 스냅샷 |
| `MK_Pick_GEO_콘텐츠_스튜디오_사용가이드.pdf / .pptx` | 서비스 내 `[📘 사용 가이드]` 모달 및 실무자 매뉴얼 원본 |

### 2. 배포 시 브라우저 캐시 갱신 규칙 (필수!)
* 코드를 수정해 GitHub에 푸시할 때마다 기존 사용자 브라우저에 옛날 JS/CSS 캐시가 남지 않도록, **`index.html`**과 **`public/index.html`** 안의 버전 번호(현재 `?v=99`, `BUILD_V = '99'`)를 **`100`, `101`, `102`... 순으로 1씩 함께 올려서 푸시**하세요.

### 3. Perplexity API 연동 및 키 변경 방법
* 현재 `public/app.js` 내에 기본 팀 API 연동이 내장되어 있어 복제 즉시 그대로 작동합니다.
* 향후 다른 Perplexity API 키로 교체하고 싶을 때는 사이트 우측 상단 **`[🔑 API 연동 설정]`** 버튼에서 새 키(`pplx-...`)를 입력하거나 공유 링크 기능을 사용할 수 있으며, 기본 내장 키 자체를 교체할 때는 Antigravity에게 *"`public/app.js`의 `getDefaultTeamKey()` 내장 키를 새 키로 교체해줘"*라고 지시하면 됩니다.
