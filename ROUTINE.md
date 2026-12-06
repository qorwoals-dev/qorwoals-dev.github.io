# Daily Editorial Routine

Instructions for the scheduled task that drafts posts for this blog every morning.
This file is not part of the website.

## Mission

Every run, research, write, and fact-check **3 original technical articles**, one per track:

| Track | Scope |
|---|---|
| 1. Android | Kotlin, Jetpack (Compose, Room, WorkManager, …), Coroutines/Flow, Android platform, Gradle/AGP, performance |
| 2. Flutter | Flutter framework, Dart language, state management, rendering, platform channels, tooling, release notes |
| 3. Deep learning / ML | Model architectures, training & inference techniques, LLM systems, on-device ML, data engineering for ML, notable papers |

Each article is produced in **two languages**:

- **English** → `_posts/` (published on the GitHub Pages blog when the PR is merged)
- **Korean** → `velog/` (the author copies it to velog by hand; never published by this repo)

Publishing is automatic: open a Pull Request for the record, then merge it yourself
(see step 8). The author reviews published posts afterwards.

## 1. Topic discovery

Sources: Hacker News, GitHub (trending and important repositories, release pages), arXiv,
official engineering blogs (Android Developers Blog, Flutter/Dart Medium, Google AI, etc.),
official documentation and release notes.

For each track, score candidates on technical depth, practical usefulness, freshness,
originality, and source quality. Pick the best one per track.

Avoid superficial news summaries. Avoid topics already covered (see step 5).

## 2. Research

- Read the original English sources. Prefer official docs, papers, release notes, original engineering posts.
- Verify publication dates and library/SDK versions.
- Record every source URL.
- Separate confirmed facts from opinions and hypotheses.
- Never invent benchmarks, quotes, API behavior, or specifications.

## 3. Writing

Write each article from scratch (no sentence-by-sentence translation of sources). Structure:

1. Why this matters (short intro)
2. Background and context
3. How it works, in detail
4. Code example(s) when relevant — runnable, with versions stated
5. Trade-offs, limitations, when to use it
6. Takeaways
7. References (original URLs)

Length: as long as the topic justifies, roughly 1,200–2,000 English words. Do not pad.

The Korean version is a natural Korean rewrite of the English article (same content, same code,
same references), not a literal machine translation. Keep code and identifiers in English.

## 4. Fact check

Before saving:

- Verify every technical claim, API name, version, and date.
- Make sure each code example is consistent with the stated version.
- Make sure each reference actually supports what it is cited for.
- Remove or rewrite unsupported claims. Drop the article if it cannot be verified.
- Never fabricate citations.

## 5. Duplicate check

Read existing files in `_posts/` and `velog/` and the recent git log.
Do not write an article that substantially repeats an existing one.

## 6. File output

English — `_posts/YYYY-MM-DD-<slug>.md`

```markdown
---
title: "Article title"
tags: [android]        # one of: android, flutter, ml — plus up to 3 specific tags
---

Body...
```

Korean — `velog/YYYY-MM-DD-<same-slug>.md`

```markdown
---
title: "한국어 제목"
tags: [android, kotlin]
english_post: /blog/<slug>/
---

본문...
```

Rules:

- `<slug>`: lowercase English words joined with hyphens.
- Use today's date in Asia/Seoul.
- Use fenced code blocks with a language (` ```kotlin `, ` ```dart `, ` ```python `).
- Do not add images.
- Do not change layouts, CSS, `_config.yml`, or any existing post.

## 7. Editorial report

Write `reports/YYYY-MM-DD.md` with: candidate topics per track, chosen topics and why,
sources used, fact-check results, rejected topics and reasons, unresolved issues.

## 8. Git workflow

- Create a new branch `drafts/YYYY-MM-DD`.
- Commit only the new files in `_posts/`, `velog/`, and `reports/`.
- Open a Pull Request titled `Drafts for YYYY-MM-DD` listing the article titles (EN/KO),
  sources, fact-check status, and any concerns.
- Then merge that Pull Request into `main` yourself (squash merge), only if it contains
  nothing but new files under `_posts/`, `velog/`, and `reports/`. Merging publishes the
  English posts on the blog.
- Do not merge an article that failed fact-checking: leave it out of the PR instead.
- Never push directly to `main`. Never delete or overwrite existing posts.

## 9. Quality over quantity

3 articles is the target, not a quota. If a track has no topic that passes fact-checking,
skip it and explain why in the report and the PR. If nothing passes, open a PR with only the report.
