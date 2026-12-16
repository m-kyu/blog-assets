# blog-assets

살림스펙노트 · 테크스펙노트 · 웰니스스펙 블로그 본문에 넣는 이미지 저장소입니다.
GitHub Pages로 서빙되며, 공개 URL로 바로 hotlink 할 수 있습니다.

- 사이트 루트: https://m-kyu.github.io/blog-assets/
- 저장소: https://github.com/m-kyu/blog-assets

## 폴더 규칙

| 폴더 | 블로그 | 발행 |
| --- | --- | --- |
| `salim/` | 살림스펙노트 (homelab-pick.blogspot.com) | 매일 09:00 |
| `tech/` | 테크스펙노트 | 매일 10:00 |
| `wellness/` | 웰니스스펙 | 매일 11:00 |

파일 이름은 `YYYY-MM-DD-N.png` (그날 올린 이미지 순번). 예: `salim/2026-12-16-1.png`

## URL 규칙

```
https://m-kyu.github.io/blog-assets/{폴더}/{파일명}
```

예) `https://m-kyu.github.io/blog-assets/salim/2026-12-16-1.png`

## 운영 메모

- `main` 브랜치 루트(`/`)를 GitHub Pages 소스로 사용합니다.
- `.nojekyll`이 있으므로 `_`로 시작하는 파일·폴더도 그대로 서빙됩니다.
- 이미지 파일은 커밋 후 보통 30초~1분 안에 반영됩니다(캐시 수명 10분, 재배포 시 갱신).
- 썸네일은 1672×941 PNG(약 1.8MB)라 본문 삽입용으로는 무겁습니다. 본문에는
  1200px 폭 WebP(100~200KB)로 줄여 올리는 것을 권장합니다.
