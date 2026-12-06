# Jaemin Baek's blog

Jekyll + GitHub Pages 기술 블로그.

## 배포 (5분)

1. GitHub에서 새 저장소를 **`qorwoals-dev.github.io`** 이름으로 만든다 (Public).
2. 이 폴더 내용을 그대로 올린다:
   ```bash
   cd blog
   git init
   git add .
   git commit -m "init blog"
   git branch -M main
   git remote add origin https://github.com/qorwoals-dev/qorwoals-dev.github.io.git
   git push -u origin main
   ```
3. 저장소 **Settings → Pages → Build and deployment**
   - Source: `Deploy from a branch`
   - Branch: `main` / `(root)` → Save
4. 1~2분 뒤 https://qorwoals-dev.github.io 에서 확인.

> 저장소 이름을 다르게(예: `blog`) 만들면 `_config.yml`의 `baseurl`을 `"/blog"`로 바꾸세요.

## 글 쓰기

`_posts/` 폴더에 `YYYY-MM-DD-영문-제목.md` 파일을 만들고:

```markdown
---
title: "글 제목"
tags: [android, flutter]
---

본문...
```

push 하면 자동으로 배포됩니다.

## 로컬 미리보기 (선택)

```bash
bundle install
bundle exec jekyll serve
# http://localhost:4000
```

## 수정할 곳

- 이름·메뉴·링크: `_config.yml`
- 홈 소개글: `index.html`
- 디자인: `assets/main.css`
