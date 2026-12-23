# ⚡ MK Pick 콘텐츠 스튜디오 — 인수인계 핵심 요약본

> **⚠️ 진행 순서**: **① 후임자(인수자)가 `Import` 복제를 먼저 완료** → **② 기존 담당자(인계자)가 기존 배포 끄기**  
> **📂 별도 전달 파일**: **`0개`** (소스 코드·기획서·사용가이드 PDF/PPTX·API 연동 로직 전체가 이미 GitHub에 포함되어 있어 아래 복제 1회로 100% 이전됩니다.)

---

## 1️⃣ 후임자(인수자) 진행 순서 — 완전 복제 & 새 사이트 켜기

1. **GitHub 완전 독립 복제 (`Import`)**
   * 본인 GitHub 로그인 후 **https://github.com/new/import** 접속
   * **Your old repository's clone URL** 입력:
     ```text
     https://github.com/mk-pr-content-agent/mk-pick-content-studio.git
     ```
   * **Repository name**: `mk-pick-content-studio`
   * **Privacy**: **`Public`** 선택 *(무료 GitHub Pages 웹 배포 필수 조건)* → **`[Begin import]`** 클릭 (약 1분 소요)

2. **새 사이트 배포 켜기 (GitHub Pages)**
   * 복제된 본인 저장소 상단 **`[Settings]` → 좌측 `[Pages]`** 클릭
   * **Build and deployment → Branch**를 **`main` / `/ (root)`**로 선택 후 **`[Save]`** 클릭
   * 1~2분 뒤 **`https://[후임자GitHub아이디].github.io/mk-pick-content-studio/`** 주소로 새 서비스가 열리며 API 연동까지 즉시 작동합니다.
   * 접속 확인 후 인계자에게 **“복제 완료”**를 알려주세요.

3. **본인 PC & Antigravity(안티그래비티) 연결**
   * 터미널에서 본인 저장소 내려받기:
     ```bash
     git clone https://github.com/[후임자GitHub아이디]/mk-pick-content-studio.git
     ```
   * 본인 **Antigravity** 실행 → **`File` → `Open Folder`**로 내려받은 `mk-pick-content-studio` 폴더 열기
   * 수정 시 Antigravity 채팅창에 수정 내용을 요청하고 ***"버전 숫자(`?v=99` → `?v=100`) 올리고 GitHub main에 푸시해줘"***라고 지시하면 약 30초 뒤 새 사이트에 자동 반영됩니다.

---

## 2️⃣ 기존 담당자(인계자) 진행 순서 — 기존 배포 끄기 & 원본 보관

*(후임자의 1️⃣번 복제 완료 연락을 받은 뒤 진행하세요)*

1. **기존 사이트 배포만 끄기 (`Unpublish site`)**
   * **https://github.com/mk-pr-content-agent/mk-pick-content-studio/settings/pages** 접속
   * 상단 **Your site is live at...** 우측 **`[⋯]` 클릭 → `Unpublish site`** 선택 *(또는 아래 **Branch**를 `main` → **`None`** 변경 후 `[Save]`)*
   * 기존 URL 접속만 중단되고, **내 GitHub에는 건드리지 않은 원본 코드와 커밋 기록 전체가 100% 그대로 보존**됩니다.

2. **(선택) 내 원본 저장소 비공개(`Private`) 전환**
   * 후임자가 `Import`를 끝낸 뒤에는 두 저장소가 완전히 분리되어 있으므로, `Settings` 하단 **Danger Zone → `Change repository visibility` → `Change to private`**으로 잠가두셔도 후임자 사이트에 아무 영향이 없습니다.

---

## 3️⃣ 유지보수 핵심 체크포인트 3줄 요약

* **핵심 코드 위치**: 화면·AI·API 로직은 `public/app.js`, 캘린더·유형·필터 데이터는 `public/mockData.js`, 스타일은 `public/styles.css`
* **배포 시 캐시 방지**: 코드 수정 푸시 시 `index.html`과 `public/index.html`의 버전 번호(`?v=99`, `BUILD_V = '99'`)를 `1`씩 올리기
* **API 키 변경 시**: 사이트 우측 상단 **`[🔑 API 연동 설정]`**에서 변경하거나, 기본 내장 키 교체 시 `public/app.js`의 `getDefaultTeamKey()` 수정
