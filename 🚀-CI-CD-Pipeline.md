> 본 문서는 초안이며 지속적으로 보완 및 수정될 수 있습니다.

## 브랜치 기준

- `develop`: CI만 수행 (테스트/품질 체크)
- `main`: CI + CD 수행 (테스트 통과 시 배포)

## 파이프라인 개요

### 1) CI

코드 품질과 테스트 신뢰도를 확보한다.

1. Checkout
   - `actions/checkout@v3`로 러너에 소스 가져오기
2. Node.js 세팅
   - `actions/setup-node@v3` + `node-version: 20`
   - corepack 사용 시 `cache: pnpm`을 생략 (pnpm 설치 이전에 캐시 단계에서 실패할 수 있음)
3. pnpm 세팅
   - `corepack enable`
   - `corepack prepare pnpm@9.0.0 --activate`
4. pnpm 캐시
   - `pnpm store path`로 경로 확보
   - `actions/cache@v3`로 store 캐시
5. 의존성 설치
   - `pnpm install --frozen-lockfile`
6. 린트
   - `pnpm -r lint`
7. 타입체크
   - 현재는 백엔드만 check-types 스크립트를 가지고 있어서 프론트도 추가했을때 추가필요
8. 테스트
   - 테스트 코드 작성 후 FE/BE 테스트 스크립트 작성 후 추가
9. FE 환경변수 파일 생성
   - `apps/frontend/.env.production` 파일 생성 (빌드 시점에 포함)

### 2) CD

이미지 빌드/푸시 후 서버에서 compose로 배포한다.

1. Docker 이미지 빌드
   - `Dockerfile.backend`, `Dockerfile.frontend`
2. 레지스트리 로그인 후 이미지 푸시
   - `${REGISTRY}/funda-backend:latest`
   - `${REGISTRY}/funda-frontend:latest`
3. 서버 배포
   - SSH 접속 후 `git pull` 수행
   - `.env` 및 `apps/backend/.env.production` 생성
   - `docker compose -f docker-compose.deploy.yml pull && docker compose -f docker-compose.deploy.yml up -d` 실행

기술적 결정 이유:

- CI에서 빌드 이전에 정적 검증들을 통과시켜 배포 실패율을 낮춘다.
- pnpm store 캐시는 설치 시간을 줄여 CI 속도를 개선하고 네트워크 변동 영향을 줄인다.
- 빌드/테스트는 CI에서 수행하고 서버는 빌드하지 않고 pull-only로 유지해서 CI에서 만든 결과물을 그대로 실행하게 되서 배포 안정성과 일관성이 확보된다.

## 향후 개선/수정 포인트

- 롤백을 위해 `latest` 대신 `commit-sha`/버전 태그 기반 배포로 전환
