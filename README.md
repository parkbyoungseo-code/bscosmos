# BSCOSMOS 공식 홈페이지

사이트에 표시할 정적 파일은 `public/`에 있습니다.

## 페이지 구조 (라이브: `/` 단일 운영)

| 경로 | 내용 | 비고 |
| --- | --- | --- |
| `/` (`public/index.html` + `public/assets/`) | **D안 (메인)** — 우상향 비대칭 8잎 코스모스 + Lora 워드마크, 미네랄 브론즈·지구본 레이아웃 | 검색 노출(`index, follow`), canonical `https://www.bscosmos.com/` |

- **라이브는 `/` 하나만 운영합니다.** `/a/`, `/b/`, `/c/`, `/d/`는 모두 비활성화(HTTP `404`)이며, `public/` 안에는 `a`·`b`·`c`·`d` 폴더가 없습니다.
- A·B·C·D 안 보존은 저장소 루트 `archive/`에서 합니다 (절대 삭제하지 않음):
  - `archive/a/` — A안 (기존 루트 디자인)
  - `archive/b/` — B안
  - `archive/c/` — C안
  - `archive/d/` — D안 (메인과 동일 디자인, 기존 공유 링크 보존용)
- 다시 노출하려면 해당 `archive/{a,b,c,d}` 폴더를 `public/{a,b,c,d}`로 되돌리면 됩니다. 각 페이지는 자기 폴더의 `assets/`만 상대 경로로 참조하므로 `index.html`과 `assets/`를 함께 옮기세요.
- 하단 A/B/C/D 전환 칩은 제거했습니다.
- `wrangler.toml`에는 `/a`, `/b`, `/c`, `/d` 라우트·리다이렉트·캐시 예외 설정이 없습니다. `[assets]`는 `./public`을 그대로 정적 제공하므로 `public/`에 없는 경로는 자동으로 `404`입니다.

## 운영
- 운영 주소: https://www.bscosmos.com/ 및 https://bscosmos.com/
- Cloudflare Workers 프로젝트: `crimson-wind-19a9`
- 배포 브랜치: `main`
- Root directory: repository root
- Build command: 비워 둠 (정적 HTML/CSS)
- Deploy command: `npx wrangler deploy`
- 로컬에서 확인: `python3 -m http.server 8000 --directory public`

Cloudflare Workers & Pages에서 위의 기존 Worker를 선택하고 Settings → Builds → Connect를 통해 이 저장소에 연결합니다. 저장소의 Wrangler 설정에서 기존 Worker 이름 및 두 도메인을 보존합니다. 새 Worker를 생성하거나 DNS 레코드를 직접 변경하지 마세요.

## 변경 방법
메인(`/`) 문구 및 섹션은 `public/index.html`, 색상과 레이아웃은 `public/assets/d.css`를 수정합니다. main에 반영되면 Cloudflare Builds 연결을 통해 자동 배포됩니다.
