# 동네 한 칸 — 지역 정착 경험 지도·추천

- 활동 ID: ACT-011
- 분류: 팀 서비스·프로젝트
- 기간: 2026-10-31 ~ 2026-11-09 (팀 Git), 본인 11/06~11/07
- 상태: 팀 소스 및 본인 기여 확인, 공모전·수상은 미확인
- 본인 역할·공동 작업: 팀 백엔드 이력 28개 중 본인 명의 3개. Gemini 호출 안정성과 추천 검증, 응답 지연 시 기본 추천 fallback, 요청별 AI 코스 생성. 프론트 팀 공동 소스 보존(본인 명의 main 이력 0개).
- 기술 스택: Java 21, Spring Boot 4.1, Spring Security, JPA, Flyway, MySQL→PostgreSQL/Neon, Gemini, React 19/TypeScript/Vite, TanStack Query, axios, Kakao Map, Render/Vercel 설정

## 문제와 프로젝트 목적

대구·경북 지역에 새로 온 사람이 주민 일상 기반 산책/지역 코스를 탐색·추천받고 다녀온 경험을 저장하는 서비스.

## 의사결정과 작업 흐름

1. 10/31~11/01 팀은 찾기/코스/로그인/내 한 칸 API·프론트와 지도/토큰 처리 시작(721ebb0, 0cd7f0a, 2797ebd).
2. 11/05 팀은 현재 위치 지역/주변 산책, 지역별 AI 추천 API 확장(f2fe6aa, 52e35e8). 11/06 본인 af56d51에서 Gemini 응답 안정성과 추천 검증 보완. AI 결과의 신뢰성과 응답 시간 이슈를 직접 다룸.
3. 11/07 본인 d4137de에서 Gemini 응답 지연 시 기본 추천으로 빠르게 전환해 서비스 응답을 유지. 3862feb에서 요청별 새 AI 코스를 생성하도록 변경. fallback과 개인화/다양성 간 균형이 주요 의사결정.
4. 팀은 카카오 외 자체 로그인 추가(bc0a189), 경험 태그 기본 데이터(86ff67c), 데이터베이스 MySQL→PostgreSQL(Neon) 전환(b29e825), 로컬 프로필 H2와 배포 Dockerfile/헬스 체크(b048b5f, c5be73b). 프론트 지도 흐름과 Vercel 새로고침 설정 개선 37ea7a8. DB 전환의 개인 결정 배경은 미확인.

## 결과와 증빙 범위

코스/경험 기록, 지도, 인증, AI 추천 API와 지연 fallback 코드 확인. 현재 운영 URL·추천 품질/지연 실측·공모전 참가·수상은 미확인. 데이터 샘플은 원 README상 가상 예시로 설명됨.

## 미확인 및 다음 검증

활동명·주최·기간·실제 참가(단디톤 여부 포함)·수상·발표·실사용 지표 확인. AI 추천 검증 기준과 fallback timeout의 실제 수치 증빙 확보.

## 코드·원본 기록

- 새 아카이브: [dongne-hankan-archive](https://github.com/b-jongwon/dongne-hankan-archive)
- [dongne-hankan/backend](https://github.com/dongne-hankan/backend) → `backend/`, 기준 커밋 `c5be73b65ad7fa583a8a6a95a9406bfe73612f23` (2026-11-09)
- [dongne-hankan/frontend](https://github.com/dongne-hankan/frontend) → `frontend/`, 기준 커밋 `37ea7a88eac09800bbae6132462aa379eb6c9e90` (2026-11-08)


## 2026-12-29 · 추가 확인
추천 이유의 생성이 실패하면 지역 추천을 유지한다. 중복 장소와 알 수 없는 장소는 제외하고, 정해둔 시간을 넘으면 끝 지점을 줄인다. 본인 공개 백엔드 PR 2·4·5를 참조한다.
