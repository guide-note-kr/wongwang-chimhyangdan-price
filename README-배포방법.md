# 원광 대왕 침향단 가격 — GitHub Pages 배포 메모

- 저장소: `https://github.com/guide-note-kr/wongwang-chimhyangdan-price` (Public)
- 라이브: `https://guide-note-kr.github.io/wongwang-chimhyangdan-price/`
- 전용 링크: `https://replyalba.com/pt/UT8p4DN6aP` (메인 CTA 1곳 + 모바일 하단 고정 바 1곳 = 정확히 2곳)
- 서치 콘솔 메타태그: `google-site-verification` = `gSHnHqK6jWGvQcONw7uMDqpjlYT5AGxXFYy00ISs0lw`
- 구성: `index.html`, `images/wongwang-01.webp`~`wongwang-05.webp`(실사 사진 5장, 같은 도메인 상대경로·외부 요청 0), `robots.txt`, `sitemap.xml`

## 배포 순서
1. `git push -u origin main`
2. 저장소 Settings → Pages → Source `Deploy from a branch` → `main` / `/ (root)` → Save
3. `https://guide-note-kr.github.io/wongwang-chimhyangdan-price/` HTTP 200 확인
4. Google 서치 콘솔 → URL 접두어 `https://guide-note-kr.github.io/wongwang-chimhyangdan-price/` → 소유권 확인 → `sitemap.xml` 제출 → 색인 요청

## 금지어 점검
- `유선`/`유선상담` 0건, `무료`·`공짜`·`최저가`·`저렴` 0건, `복용`·`약`·`치료`·`예방` 0건, `부모님`·`효도` 0건
- 가격 숫자(원 단위 금액) 0건, 질병명 0건, 거주 지역·개인정보 0건
