## 기본 전략
Trunk Base Development + Dev 전략을 활용합니다.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/6c8df7fe-3feb-4298-8071-b55d861b4c15" />

<br/>

## 브랜치 네이밍 규칙

| 목적 | 브랜치명 예시 | 설명 |
| --- | --- | --- |
| 메인 배포용 | `main` | 항상 안정적인 배포 가능한 버전 |
| 기능 통합용 | `dev(trunk)` | 현재 개발중인 버전 |
| 기능 개발용 | `feature/example` | feature, fix / 설명 |

<br/>

## 작업 흐름 요약

| 단계 | 설명 | 예시 |
| --- | --- | --- |
| 1 | 개인 레포로 fork 후 기능 개발 | `feature/example` |
| 2 | 작업 커밋 후 저장 | `git commit -m "feat: login validation"` |
| 2 | 충돌 해결 및 커밋 정리 | `git pull origin develop` + 충돌 해결 |
| 5 | PR 생성 → `feature/example` | GitHub에서 Pull Request 작성 |
| 6 | 통합 후 QA | `dev`에서 기능 통합 및 테스트 |
| 7 | 특정 기능 완성 시 `release` 달아서 `main`으로 병합 | QA 완료 후 `main`에 merge |

<br/>

### 충돌 처리 원칙

1. 충돌은 **개인 브랜치 내부에서만 해결**
2. 해결이 어려우면 충돌 구간을 스크린샷 후 팀원과 상의