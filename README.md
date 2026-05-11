# gamer-pick-pipeline

게임 무료/할인 정보를 자동으로 수집·큐레이션하여 티스토리 블로그에 발행하는 자동화 파이프라인입니다.

블로그: [gamer-pick.tistory.com](https://gamer-pick.tistory.com)

## 개요

Epic Games Store, Steam 등 플랫폼의 무료/특가 게임 정보를 크롤링하고, 마크다운 포스트를 자동 생성한 뒤 티스토리 API로 발행합니다. 최종적으로 GitHub Actions cron으로 전체 파이프라인을 무인 실행합니다.

## 로드맵

| Week | 목표 | 상태 |
|------|------|------|
| Week 1 | 손글 첫 글 작성 및 블로그 세팅 | ✅ 완료 |
| Week 2 | Epic Games 크롤러 구현 | 🔄 진행 중 |
| Week 3 | 티스토리 자동 발행 연동 | 예정 |
| Week 4 | GitHub Actions cron + 검증 자동화 | 예정 |

## 기술 스택

- **Python** — 크롤링 및 파이프라인 오케스트레이션
- **Playwright** — JavaScript 렌더링 페이지 크롤링
- **ffmpeg** — 미디어 처리 (스크린샷·썸네일)
- **GitHub Actions** — 스케줄 실행 및 CI (예정)

## 폴더 구조

```
gamer-pick-pipeline/
├── posts/      # 발행된 마크다운 포스트 아카이브
├── media/      # 이미지·썸네일 (대용량 파일은 .gitignore 처리)
├── tmp/        # 임시 파일 (.gitignore 처리)
└── ...
```

## 관련 프로젝트

- [L-Beom/er-patchnote-dashboard](https://github.com/L-Beom/er-patchnote-dashboard) — 이터널 리턴 패치노트 대시보드
