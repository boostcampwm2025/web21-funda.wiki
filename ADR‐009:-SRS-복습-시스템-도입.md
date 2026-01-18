- 작성일: 2026-01-18
- 작성자: 박준혁
- 상태: Proposed

## Context

SRS 복습 로직을 구현해야 한다. 현재 테이블 설계에 `UserQuizStatus`와 `SolveLog`가 존재하지만, 복습 큐 생성과 SM-2 알고리즘 적용을 위한 일부 컬럼과 인덱스가 부족하다.

## Problem

### 복습 알고리즘 선택

- 단순 오답 재출제 수준을 넘어서, 장기 기억을 목표로 한 간격 반복이 필요하다.
- 구현 난이도와 서비스 초기 복잡도를 균형 있게 맞춰야 한다.

### 테이블 구조 보완

- 복습 스케줄 계산을 위한 최소 상태값이 필요하다.
- 복습 큐 조회 성능을 확보해야 한다.
- 통계 확장을 위해 풀이 이력에 품질 점수를 남길 필요가 있다.

## Options

### 1) 단순 오답노트 기반 복습

- 장점: 구현이 가장 단순함
- 단점: 장기 기억 효과가 낮고, 복습 간격을 설계할 수 없음

### 2) 고정 간격 규칙 기반 복습

- 장점: 단순한 규칙으로 빠르게 출시 가능
- 단점: 사용자별 난이도 차이를 반영하기 어려움

### 3) SM-2 알고리즘 적용

- 장점: 검증된 간격 반복 모델, 개인화 가능한 복습 간격 제공
- 단점: 품질 점수와 상태 업데이트 로직이 필요

## Decision

SM-2 알고리즘을 적용한다. 초기 구현은 정답/오답 여부의 단순 품질 점수 매핑으로 시작하고, 이후 정답 속도나 재시도 횟수를 반영해 확장한다.

## DB 변경

### UserQuizStatus

- `last_quality` (Int) 추가: 마지막 풀이 품질 점수(0~5)
- `review_count` (Int) 추가: 복습 시도 횟수 누적
- `lapse_count` (Int) 추가: 틀린 경우로 인한 리셋 횟수(복습 도중 또 틀리는 문제 추적 가능)
- `user_id + quiz_id` 유니크 인덱스 추가: 한 사용자당 퀴즈 상태는 1개로 고정
- `user_id + next_review_at` 인덱스 추가: 복습 큐 조회 성능 확보

### SolveLog

- `quality` (Int) 추가: 풀이 당시 품질 점수 기록

## SM-2 구현 방식

### 품질 점수 매핑 (MVP)

- 정답: 5점
- 오답: 2점

> 이유: 빠른 출시를 위해 정답 여부만 반영한다. 추후 소요 시간, 재시도 횟수를 반영해 세분화할 수 있다.

## 구현 변경

### 정답 체크 로직

- 위치: `submitQuiz`
- 현재 흐름: 정답 판정 → `SolveLog` 저장
- 변경 흐름: 정답 판정 → `SolveLog` 저장 → `UserQuizStatus` 갱신
- 정답 판정 로직 자체는 유지하고, 판정 결과를 SRS 갱신에 전달한다.

### 변경 시점

- 퀴즈 제출 API 처리 시점
- 비로그인인 경우 갱신은 건너뛴다.

### 상태 갱신 흐름(요약)

1. 제출값으로 정답 여부를 계산한다.
2. `SolveLog`에 풀이 기록을 저장한다.
3. `UserQuizStatus`를 조회하거나 없으면 생성한다.
4. 품질 점수를 계산하고 SM-2 규칙에 따라 상태를 갱신한다.

### 트랜잭션 처리

- `SolveLog` 저장과 `UserQuizStatus` 갱신은 같은 트랜잭션으로 묶는다.
- 한쪽만 저장되는 상황을 방지해야 복습 큐와 오답 노트가 어긋나지 않는다.

### 상태 업데이트 규칙

1. `quality < 3`인 경우(MVP 기준 오답)
   - `repetition = 0`
   - `interval = 1`
   - `lapse_count += 1`
   - `status = "learning"`
   - `is_wrong = true`
2. `quality >= 3`인 경우(MVP 기준 정답)
   - `repetition += 1`
   - `interval` 계산
     - `repetition == 1` → `interval = 1`
     - `repetition == 2` → `interval = 6`
     - `repetition >= 3` → `interval = round(interval * ease_factor)`
   - `status = "review"`
   - `is_wrong = false`

### 공통 업데이트

- `ease_factor`는 SM-2 공식으로 갱신
- `next_review_at = now + interval days`
- `last_solved_at = now`
- `last_quality = quality`
- `review_count += 1`

### mastered 기준 (표시용)

- `interval >= 30`일이면 `status = "mastered"`로 표시
- 복습 큐에서 제외하지는 않으며, UI에서 만약에 숙련 상태를 표현하는 기능이 추가되면 사용한다

## 복습 큐 조회 로직

- 대상: `next_review_at <= now` 인 항목
- 정렬: `next_review_at` 오름차순
- 필터:
  - `status`와 무관하게 조회 (숙련도는 표시용)

## 복습 노트 구현 방식

### 데이터 기준

- 복습 큐는 `next_review_at <= now` 기준으로 구성한다.
- `is_wrong = true`는 오답 강조 표시에 사용해도 될 것 같음.
- 정렬 기준은 `next_review_at ASC`로 통일한다.

### 조회 방식(기본)

- `user_quiz_statuses` 기준 조회
- 조건: `user_id = ? AND next_review_at <= now`
- 정렬: `next_review_at ASC`
- 필요한 정보: `quiz_id`, `last_solved_at`, `status`, `interval`, `next_review_at`
- 상세 문제 정보는 `quizzes` 조인으로 가져온다.

## 결과

### 장점

- 검증된 SRS 알고리즘으로 복습 효과 강화
- 복습 큐 계산이 단순하고 명확함
- 향후 품질 점수 확장에 대응 가능한 구조

### 단점/리스크

- MVP 기준으로는 품질 점수 설계가 단순하여 개인화 수준이 제한됨
- 상태 업데이트 로직이 늘어나서 비즈니스 로직 복잡도가 증가함

### 참고/레퍼런스
- https://super-memory.com/english/ol/sm2.htm