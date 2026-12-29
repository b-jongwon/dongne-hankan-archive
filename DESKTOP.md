# 생성 실패 시 기본 추천과 시간 예산

추천 이유의 생성이 실패하면 지역 추천을 유지한다. 중복 장소와 알 수 없는 장소는 제외하고, 정해둔 시간을 넘으면 끝 지점을 줄인다. 본인 공개 백엔드 PR 2·4·5를 참조한다.

## 재현 기준
기존 README의 실행 환경과 버전을 따른다. 테스트의 존재와 실제 실행 기록을 구별한다. 공개 사본은 학습·기록용이다.


## 원본에서 확인한 PR

- [feat: 동네 찾기에서 요청마다 새 AI 코스 생성](https://github.com/dongne-hankan/backend/pull/5) · 2026-11-07 병합
- [fix: Gemini 지연 시 기본 추천으로 빠르게 전환](https://github.com/dongne-hankan/backend/pull/4) · 2026-11-07 병합
- [취소: 담당 범위 외 프론트엔드 변경 철회](https://github.com/dongne-hankan/frontend/pull/3) · 병합 미확인
- [feat: Gemini AI 연동 안정성 및 추천 응답 검증 보완](https://github.com/dongne-hankan/backend/pull/2) · 2026-11-06 병합
