# BSCOSMOS 공식 홈페이지

사이트에 표시할 정적 파일은 `public/`에 있습니다.

## 페이지 구조

| 경로 | 내용 | 비고 |
| --- | --- | --- |
| `/` (`public/index.html` + `public/assets/`) | **D안 (메인)** — 우상향 비대칭 8잎 코스모스 + Lora 워드마크, 미네랄 브론즈·지구본 레이아웃 | 검색 노출(`index, follow`), canonical `https://www.bscosmos.com/` |
| `/a/` (`public/a/`) | A안 보존 (기존 루트 디자인) | `noindex, follow` 아카이브 |
| `/c/` (`public/c/`) | C안 보존 | `noindex, follow` 아카이브 |
| `/d/` (`public/d/`) | D안 (기존 공유 링크 유지용, 메인과 동일 디자인) | `noindex, follow` 아카이브 |

- 각 페이지는 자기 폴더의 `assets/`만 상대 경로로 참조합니다. 페이지를 옮길 때는 `index.html`과 `assets/`를 함께 옮기세요.
- B안은 2026-12-30부터 비활성화(라이브 `/b/` 404)했고, 소스는 `public/` 밖 `archive/b/`에 그대로 보관합니다. 다시 노출하려면 `archive/b`를 `public/b`로 되돌리면 됩니다.
- 하단 A/B/C/D 전환 칩은 제거했습니다.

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
메인(`/`) 문구 및 섹션은 `public/index.html`, 색상과 레이아웃은 `public/assets/d.css`를 수정합니다. A안은 `public/a/index.html`·`public/a/assets/styles.css`에 있습니다. main에 반영되면 Cloudflare Builds 연결을 통해 자동 배포됩니다.
