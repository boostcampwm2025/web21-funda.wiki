> 팀이 합의한 코드베이스의 디렉토리 구조 및 파일 배치 규칙을 정의합니다.

<br/>

## 📁 모노레포 기반 구조

```bash
root
├── apps                 
│   ├── frontend         
│   └── backend          
└── packages
    ├── eslint-config
    └── prettier-config
```

pnpm Workspaces를 사용해 프론트엔드·백엔드를 단일 리포지토리에서 관리하며, 공통 설정을 패키지화했습니다.

<br/>

## 📁 프론트엔드 구조

```md
src
├── App.tsx             # 애플리케이션 루트 컴포넌트
├── main.tsx
├── apis/               # 서버 통신 관련 로직
├── assets/
├── components/         # 재사용 가능한 UI 컴포넌트
├── constants/          # 상수 정리
├── hooks/              # 커스텀 훅
├── stores/             # 전역 상태 관리
├── styles/             # 공용 스타일
├── types/              # 전역 타입 정의
└── utils/              # 공용 유틸 메서드
```

<br/>

## 📁 백엔드 구조

```md
src
  ├── app.module.ts           # 루트 모듈 
  ├── common
  │   ├── filters
  │   ├── interceptors
  │   └── pipes
  ├── config
  ├── main.ts                 # 애플리케이션 진입점
  ├── modules                 # 기능(도메인)별 모듈
  │   ├── domain1/
  │   │   ├── dto/
  │   │   │   └── create-domain1.dto.ts
  │   │   └── entities/
  │   │   │   └── domain1.entity.ts
  │   │   ├── domain1.controller.ts
  │   │   ├── domain1.service.ts
  │   │   └── domain1.module.ts
  │   └── domain2/
  │       ├── dto/
  │       │   └── create-domain2.dto.ts
  │       ├── entities/
  │       │   └── domain2.entity.ts
  │       ├── domain1.controller.ts
  │       ├── domain2.service.ts
  │       └── domain2.module.ts
  └── shared
```