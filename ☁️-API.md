> 프론트엔드와 백엔드 간의 통신 규약 및 API 명세서를 관리합니다.

<br>

구분 | 이름 | 메서드 | 엔드포인트 | 비고
-- | -- | -- | -- | --
Field | 분야 리스트 조회 | GET | /api/fields | 전체 카테고리
  | 로드맵 조회 | GET | /api/fields/{fieldSlug}/roadmap | 요약된 로드맵
  | 분야 내 유닛 상세 조회 | GET | /api/fields/{fieldSlug}/units | 전체 유닛/스텝 포함
  | 첫 번째 유닛 조회 | GET | /api/fields/{fieldSlug}/units/first | 시작하기 용도
Unit/Step | 스텝별 퀴즈 목록 | GET | /api/steps/{stepId}/quizzes | 문제 데이터
Quiz | 정답 제출 및 확인 | POST | /api/quizzes/{quizId}/submissions/ | 채점 결과