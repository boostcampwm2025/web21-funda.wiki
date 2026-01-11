- 작성일: 2026-01-11
- 작성자: 박준혁
- 상태: Proposed

## Context

현재는 비로그인 기준 MVP만 개발한 상태다. 이제 로그인 기능을 추가해야 하며, 외부 계정 연동을 고려한다.

## Problem

### 인증 세션 방식 결정

- OAuth2 로그인 이후의 인증 상태를 어떤 방식으로 유지할지 결정해야 한다.
- 웹/모바일/외부 서비스 확장을 고려하면 API 단위 인증이 필요하다.

### 보안 및 수명 관리

- 만료, 재발급, 로그아웃 처리 전략이 필요하다.
- 토큰 탈취 대응과 회수 정책을 정의해야 한다.

### 운영 편의성

- 로그인 제공자 추가 시 구현 비용을 낮춰야 한다.
- 인증 방식 변경 비용을 줄여야 한다.

## Options

### OAuth2 + JWT 단독 (Access Token만)

- 장점: API 호출 단위 인증에 적합, stateless
- 단점: 탈취 시 즉시 폐기가 어려움, 만료 정책이 까다로움

### OAuth2 + JWT (Access/Refresh)

- 장점: 외부 로그인 확장 용이, API 인증 표준화, 확장성 높음
- 단점: 초기 구현 복잡, 토큰 관리/저장 전략 필요

### OAuth2 + 세션

- 장점: 외부 로그인 연동은 가능
- 단점: 클라이언트/배포 확장성은 제한적

## Refresh 없이 구현하면?

### 1) 메모리에만 Access 저장

- 새로고침하면 토큰 소실
- 매번 재로그인(재발급)이 필요
- UX가 좋지 않음

### 2) Access를 로컬/쿠키에 저장

- 새로고침 후에도 토큰 유지 가능
- 구현은 단순하지만 보안 위험 증가
  - XSS/탈취 위험이 커짐

## Refresh를 쓰면?

### 장점

- Access는 짧게 유지하고, 만료 시 재발급
- 새로고침 후에도 자동 복구 가능
- 보안과 사용자 경험의 균형 확보

### 비용

- Refresh 저장/폐기 로직 필요
- 구현 복잡도 증가

## 제안

- OAuth2 로그인 + JWT 기반 인증을 도입한다.
- Access Token은 짧은 만료, Refresh Token은 장기 만료로 운영한다.
- OAuth2 Provider로부터 받은 식별자를 내부 사용자 계정과 매핑한다.
- API는 Authorization 헤더의 Bearer 토큰으로 인증한다.
- Refresh Token은 서버 저장(또는 안전한 저장소) 기반으로 관리한다.
- Access Token 만료 시 Refresh Token으로 재발급하는 엔드포인트를 제공한다.
- 로그아웃 시 Refresh Token을 폐기한다.
- Access Token은 메모리에 보관하고, Refresh Token은 HttpOnly 쿠키로 전달한다.

## 전체 흐름 정리

### A. 로그인

1. 사용자가 GitHub 로그인 버튼 클릭
2. 서버가 GitHub OAuth 로그인 URL로 리다이렉트
3. GitHub 인증/동의 후, `code`가 서버로 전달됨
4. 서버가 `code`로 GitHub 토큰 교환
5. GitHub 사용자 정보 조회
6. 내부 사용자 계정 매핑/생성
7. Access Token 발급(짧은 만료)
8. Refresh Token 발급(긴 만료)
9. Refresh Token은 HttpOnly 쿠키로 내려줌
10. Access Token은 응답 바디로 내려줌

### B. 일반 API 요청

1. 프론트엔드는 Access Token을 메모리에 저장
2. API 요청 시 `Authorization: Bearer <accessToken>` 헤더 추가
3. 서버는 서명/만료/클레임을 검증하고 요청 처리

### C. Access 만료 처리

1. 서버가 401 응답(토큰 만료)
2. 프론트엔드가 `/auth/refresh` 호출
3. 브라우저가 HttpOnly 쿠키의 Refresh Token을 자동 전송
4. 서버가 Refresh Token 검증(저장소 확인 포함)
5. 새 Access Token 발급
6. 프론트엔드는 Access Token을 메모리에 갱신 후 재요청

### D. Refresh 만료 처리

1. Refresh Token도 만료되면 재발급 불가
2. 사용자는 다시 로그인해야 함

### E. 로그아웃

1. 프론트엔드가 `/auth/logout` 호출
2. 서버가 Refresh Token 폐기(저장소 삭제)
3. 클라이언트는 Access Token 메모리 삭제

### F. 저장소 역할

- Access Token: 메모리 보관, 서버 검증 시 DB 조회 없음
- Refresh Token: 서버 저장(DB/Redis) + 클라이언트는 HttpOnly 쿠키로 보관
- 저장소 덕분에 로그아웃/강제 폐기/탈취 대응 가능

## 예상 효과

- 외부 로그인 연동 확장 가능
- 모바일/웹/외부 서비스까지 인증 방식 통일
- 세션 의존도를 줄여 배포/확장에 유리
- 짧은 Access Token으로 보안 리스크 완화

## 결과

### 장점

- 확장성 높은 인증 구조 확보
- OAuth 제공자 추가가 용이
- API 인증이 일관적이고 표준화됨

### 단점/리스크

- 토큰 저장/폐기 로직 구현 필요
- Refresh Token 탈취 대응 전략 필요
- 초기 구현 복잡도 증가
