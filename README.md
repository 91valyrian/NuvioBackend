## 자동 생성되는 Sitemap / RSS

- `https://도메인/sitemap.xml` : 공개 게시판과 최신 글을 최대 1000개까지 포함합니다.
- `https://도메인/rss.xml` : 비회원 열람 가능한 게시판에서 RSS 사용이 허용된 최신 글 30개(최대 100개까지 확장 가능)를 출력합니다.
- 캐시 파일을 만들지 않고 실시간으로 데이터를 조회하므로, 대규모 사이트에서는 `G5_SITEMAP_MAX_URLS` 상수를 `config.php` 등에 정의하여 URL 수를 조절하세요.
- RSS 항목 수를 조절하려면 `rss.xml?rows=50` 과 같이 `rows` 파라미터를 사용할 수 있습니다. (최대 100)







# NuvioBackend
