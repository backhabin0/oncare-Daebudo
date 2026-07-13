# 대부도 하수구 뚫는곳 — 원케어배관 랜딩페이지

대표 주소 (반드시 이 주소로만 등록):

```
https://oncare-daebudo.pages.dev/
```

절대 `http://`로 등록하지 마세요. 캐노니컬, OG, 사이트맵, robots.txt 모두 위 HTTPS 주소 하나로 통일되어 있습니다.

## SEO 수정 후 재수집 절차 (네이버 서치어드바이저)

1. GitHub push
2. Cloudflare Pages 배포 성공 확인
3. 사이트 직접 접속 확인 — https://oncare-daebudo.pages.dev/
4. robots.txt 직접 접속 확인 — https://oncare-daebudo.pages.dev/robots.txt
5. sitemap.xml 직접 접속 확인 — https://oncare-daebudo.pages.dev/sitemap.xml
6. title.png 직접 접속 확인 — https://oncare-daebudo.pages.dev/title.png
7. 네이버 서치어드바이저 URL 검사
8. robots.txt 수집 요청
9. 웹 페이지 수집 요청
10. 사이트맵 다시 제출
11. 네이버 검색창에서 `site:oncare-daebudo.pages.dev` 검색으로 색인 확인
12. 네이버 URL 검사 기준으로 아래 항목 재점검

## URL 검사에서 정상이어야 하는 항목

- 페이지 정상 접속 (200 OK)
- robots.txt 접근 가능
- sitemap.xml 접근 가능
- 로봇 메타 태그 index, follow
- 페이지 제목 / 설명 정상 노출
- Open Graph 제목·설명·이미지 정상
- canonical URL이 HTTPS 기준으로 통일
- 모바일 접근성 정상

## 배포 전 확인할 placeholder

- `naver-site-verification` 값은 실제 네이버 서치어드바이저 발급 키인지 확인
- `google-site-verification`을 쓸 경우 실제 발급 키로만 입력 (현재 미사용)
- LocalBusiness JSON-LD의 `telephone`은 실제 상담 번호(010-9164-6943)로 유지
- 실제 사업장 주소, 후기, 수상 내역은 확인 전까지 추가하지 않음 (허위 정보 금지)

## 참고

- `code.html`, `screen.png`, 루트의 `KakaoTalk_20260629_184528616_08.jpg`는 이전 초안/스크린샷 파일로 실제 서비스 페이지(`index.html`)에서 사용하지 않습니다. `robots.txt`에서 `code.html`은 색인 제외 처리했습니다. 불필요하다면 저장소에서 삭제해도 됩니다.
- `sitemap.xml`의 `xmlns="http://www.sitemaps.org/schemas/sitemap/0.9"`는 sitemaps.org의 공식 스키마 식별자로, 실제 접속 주소가 아니라 규격상 `http`를 그대로 사용하는 것이 정상입니다.
