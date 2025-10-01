# 오프그리드 축제 · 탄소 계산기 v2 (Clean UI)

> ✅ **중요**: `github.com/사용자명/저장소` 주소는 **코드 저장소 페이지**여서 항상 `README.md`가 보입니다.  
> **공개 웹페이지**는 `https://사용자명.github.io/저장소이름/` 입니다. 이 주소로 접속해야 계산 페이지가 열립니다.

이 저장소는 모바일/데스크톱에서 모두 잘 보이는 **깔끔한 인터페이스**의 계산기 페이지를 제공합니다.

- `index.html` → **GitHub Pages가 서비스하는 실제 계산 페이지**
- `README.md` → 저장소 설명 (이 문서)

---

## 1) 배포(필수 설정)

1. GitHub에서 **Public 저장소**를 만들고, `index.html`과 `README.md`를 업로드합니다.
2. 저장소 상단 **Settings → Pages** 이동
   - **Build and deployment → Source: Deploy from a branch**
   - **Branch: main**, **Folder: /** (root) 선택 → **Save**
3. 1–2분 후 접속:
   ```
   https://<GitHub-사용자명>.github.io/<저장소이름>/
   ```
   예) `https://greenhyejin.github.io/offgrid-calculator/`

> ⚠️ `README.md`가 열리면, 보통은 **Pages URL이 아니라 저장소 URL**을 연 것입니다. 위의 **Pages URL**로 접속해 보세요.

---

## 2) 폴더를 /docs로 쓰는 경우(선택)
- Settings → Pages에서 **Folder: /docs**를 선택했다면,
  - `index.html` 파일을 **/docs 폴더 안에** 두어야 계산 페이지가 열립니다.

---

## 3) 흔한 문제 & 해결

- **문제: 계산 페이지 대신 README가 보임**
  - (1) **접속 주소 확인**: `https://사용자명.github.io/저장소/` 인가요? (repo 페이지 아님)
  - (2) **`index.html` 존재/위치 확인**: Pages에서 선택한 폴더(root 또는 /docs)에 **정확히 `index.html`**이 있어야 합니다.
  - (3) **파일명 철자**: `Index.html`, `index.htm`, `index (1).html`처럼 다르면 안 됩니다. **소문자 `index.html`**이어야 해요.
  - (4) **배포 반영 대기/새로고침**: 1–2분 대기 후 **강력 새로고침**(Windows: Ctrl+F5 / Mac: Cmd+Shift+R).

- **문제: 404 / Not Found**
  - Pages 설정이 저장되지 않았거나, `index.html`이 없는 폴더를 지정한 경우입니다.
  - Settings → Pages에서 Branch/Folder를 재확인하고, `index.html`을 해당 폴더에 두세요.

- **문제: 모바일에서 레이아웃이 깨짐**
  - 이 버전은 반응형으로 설계되어 있습니다. 여전히 문제가 있으면 브라우저 캐시를 지운 뒤 다시 시도해 보세요.

---

## 4) 사용 방법(참가자 시점)
1. 페이지를 열고 4가지 값을 입력합니다. (이동거리 km / 전기 분 / 통신 분 / 일회용품 개)
2. **계산하기** 버튼을 누르거나 입력 시 자동 갱신된 값을 확인합니다.
3. 결과 항목:
   - **총 배출량 (kgCO₂e)**
   - **한국인 1일 평균 대비 절감/초과**
   - **나무(30년생 소나무) 환산 비유**
   - 내러티브 메시지

---

## 5) 커스터마이징
- 축제 로고/색상을 적용하려면 `index.html` 상단 `<style>`을 수정하세요.
- 평균값/계수는 코드 내부에서 고정되어 있습니다(EF.*). 현장 기준이 바뀌면 수치를 업데이트하세요.

---

## 6) 라이선스
이 저장소의 웹페이지는 행사/교육용 안내 도구로 제공됩니다.
