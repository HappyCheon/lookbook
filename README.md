# 해피 룩북 갤러리 (Happy Lookbook Gallery)

날짜별 **아침 출근룩**과 **저녁 해변 일러스트**를 모아 보는 **완전 비공개 로그인 갤러리**입니다.

- 주소: https://happycheon.github.io/lookbook/
- 순수 HTML5 · CSS3 · 바닐라 JS (단일 `index.html`, 프레임워크·빌드 도구·외부 스크립트 없음)
- 모바일(360px) 우선 반응형 + PC 지원

## 어떻게 비공개로 동작하나요

| 구간 | 내용 |
|---|---|
| 사진 | Supabase Storage **비공개 버킷 `lookbook`** (Public 꺼짐). 공개 URL로는 열리지 않음 |
| 목록 | Supabase `public.lookbook_items` 테이블. RLS로 **로그인한 허용 계정의 SELECT만** 허용, `anon`은 완전 차단 |
| 사진 주소 | 로그인 성공 뒤 `createSignedUrls`로 **6시간짜리 서명 URL**을 받아서만 표시 |
| 회원가입 | Supabase Auth **Allow new users to sign up = 꺼짐** (허용 계정 1개만 대시보드에서 발급) |

이 저장소(공개)에는 **Supabase 프로젝트 주소와 anon(공개) 키만** 들어 있습니다.
사진·데이터·비밀 키는 들어 있지 않습니다. `service_role`/secret 키는 절대 넣지 않습니다.

## 기능

1. 이메일 + 비밀번호 로그인 (`signInWithPassword` → `/auth/v1/token`) · 세션은 브라우저에 저장, 만료 시 자동 갱신 · **나가기**(로그아웃)
2. 날짜별 최신순 타임라인 — 하루에 **아침 1장 + 저녁 3장**(정면·옆모습·뒷모습) 그룹
3. 필터 탭 — `전체` / `아침 룩` / `저녁 해변` / `🎬 동영상` (장수 표시)
4. 사진을 누르면 **전체 화면 확대 보기**(라이트박스) — 좌우 버튼 · 키보드 ←/→ · Esc · 스와이프, 이전/다음 미리 불러오기
5. **동영상(.mp4) 재생** (2026-12-25 추가) — 격자에 `▶` 재생 뱃지가 붙은 타일로 보이고, 누르면 라이트박스에서 `<video controls playsinline>`로 바로 재생. `전체` 탭에서는 그날 묶음 안에 함께, `🎬 동영상` 탭에서는 동영상만 모아 보기
7. **사이트에서 직접 올리기** (2026-12-25 추가) — 상단 `올리기` 버튼 → 파일 여러 개 선택(`multiple`) → 날짜·구분·캡션 한 번에 적용해 차례로 업로드. 사진은 브라우저에서 WebP로 변환, GIF·동영상은 원본 그대로(gif·mp4·mov). Supabase INSERT 정책은 허용 계정만.
6. 화면 너비 360px 모바일 우선, 2열 → 4열(PC), 아침 룩은 큰 1장

## 파일

- `index.html` — 앱 전체 (스타일·스크립트 포함)
- `.nojekyll` — GitHub Pages가 그대로 정적 파일을 올리도록
- `robots.txt` — 검색엔진 수집 거부

사진 원본(WebP 최적화본·manifest)은 **비공개 저장소 `HappyCheon/lookbook-archive`** 에 있습니다.
