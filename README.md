# BSCOSMOS 공식 홈페이지
기존 보라색/크림색 브랜드 홈페이지입니다. 사이트에 표시할 정적 파일은 `public/`에 있습니다.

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
홈페이지 문구 및 섹션은 `public/index.html`, 색상과 레이아웃은 `public/assets/styles.css`를 수정합니다. main에 반영되면 Cloudflare Builds 연결을 통해 자동 배포됩니다. 처음 연결할 때 Cloudflare Dashboard에서 실제 Worker 이름과 도메인이 일치하는지 확인하세요.
