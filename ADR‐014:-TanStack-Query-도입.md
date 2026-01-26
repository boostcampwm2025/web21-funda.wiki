## 상태
**작성일:** 2026-01-26  

**작성자:** 남승현  

**상태:** Accepted  

<br/>

## 컨텍스트
프로젝트에서 인증 및 주요 데이터 로딩에 대해 **Suspense 기반 전역 로딩 처리**를 적용하려고 했습니다.

초기 접근은 다음과 같았습니다.

- App 루트에 `Suspense`를 적용해 로딩 UI를 통합
- 인증 및 데이터 fetch는 기존처럼 `useEffect` 내부에서 수행
- fetch 완료 후 store 상태를 갱신하여 UI 렌더링

그러나 이 과정에서 구조적인 한계가 드러났습니다.

- `Suspense`는 **렌더링 중 Promise가 throw(= suspend)될 때만 동작**
- 기존 fetch는 `useEffect`에 감싸져 있어 **렌더 이후 실행**
- 그 결과 `Suspense`가 fetch를 캐치하지 못하고,
  - 컴포넌트가 먼저 렌더됨
  - 인증 상태가 반영되기 전의 “구 상태”가 UI에 노출됨
  - 로그인 상태에서도 비로그인 UI가 잠깐 보이는 플래시 발생

즉, **Suspense로 로딩을 제어하려면 데이터 로딩 자체가 렌더 단계에서 Promise를 반환해야 했지만**,  
기존의 일반적인 `useEffect + fetch` 방식으로는 이를 만족할 수 없었습니다.

이 문제를 해결하기 위해,  
**렌더 단계에서 Promise를 throw하여 Suspense와 자연스럽게 결합할 수 있는 데이터 로딩 방식**이 필요했고,  
그 대안으로 **TanStack Query의 `useSuspenseQuery` 도입을 검토하게 되었습니다.**

<br/>

## 결정
**데이터 fetching을 TanStack Query 기반으로 전환하고,  
인증 조회에는 `useSuspenseQuery`를 사용**하는 방식을 채택했습니다.

이를 통해 데이터 로딩이 `useEffect` 이후가 아니라  
**렌더 단계에서 suspend되어 Suspense가 직접 제어**할 수 있는 구조로 변경했습니다.

<br/>

## 고려 가능한 옵션
### 1) 기존 fetch 구조 유지
- `useEffect` 기반 fetch
- Suspense는 UI 분기용으로만 사용

### 2) TanStack Query + `useSuspenseQuery` 도입 (선택)
- 렌더 단계에서 Promise를 throw
- Suspense 기반 전역 로딩 처리 가능

<br/>

## 결정 근거
### 1) Suspense와 구조적으로 맞는 데이터 로딩 방식
- `useEffect` 기반 fetch는 Suspense가 제어할 수 없음
- `useSuspenseQuery`는 렌더 중 Promise를 throw
- 로딩 완료 전까지 UI 렌더 자체를 지연 가능

→ Suspense를 “형식적으로”가 아니라 **의도대로 사용할 수 있는 구조**

<br/>

## 결과
TanStack Query를 도입하면서,  
초기 목적이었던 **Suspense 기반 로딩 처리 안정화** 외에도 다음과 같은 효과를 자연스럽게 얻을 수 있었습니다.

### 1) Prefetch 및 캐싱 전략 개선
- Step hover 시 데이터를 미리 받아와 `sessionStorage`에 저장하던 구조를  
  → Query cache 기반 prefetch로 단순화
- 이미 로드된 데이터는 캐시에서 즉시 사용되어  
  → 퀴즈 페이지 진입 시 로딩 화면이 반복 노출되지 않음

### 2) 로딩 UX 개선
- 동일 query key에 대해 캐시가 존재하면 로딩 화면 없이 즉시 렌더
- 매 페이지 진입마다 로딩 화면이 뜨던 UX 문제 개선

### 3) 랭킹 화면의 주기적 데이터 갱신 처리
- 랭킹 화면에 TanStack Query의 background fetching 메커니즘 적용
- 다음 옵션을 통해 화면 전환 없이 데이터만 갱신되도록 구성

```ts
staleTime: 0,
refetchInterval: 1000 * 60,
refetchIntervalInBackground: false,
refetchOnWindowFocus: true,
```

### 4) 데이터 로딩 구조의 일관성 확보
- fetch / prefetch / cache / refetch를 하나의 메커니즘으로 통합
- 컴포넌트는 “언제 fetch할지”보다 “데이터를 어떻게 사용할지”에 집중 가능

<br/>

### 현재 상태
- `useSuspenseQuery` 기반 인증 로딩 정상 동작
- Suspense 기반 전역 로딩 UI 안정화
- Prefetch 및 캐싱으로 로딩 UX 개선
- 랭킹 화면 background fetching 정상 동작
- TanStack Query를 데이터 로딩의 표준 레이어로 사용 중