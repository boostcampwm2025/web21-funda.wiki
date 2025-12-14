> 팀이 합의한 코드베이스의 디렉토리 구조 및 파일 배치 규칙을 정의합니다.

<br/>

## 📦 모노레포 기반 구조

```bash
root
├── 📂 apps
│   ├── 📂 backend
│   └── 📂 frontend
└── 📂 packages
    ├── 📂 eslint-config
    └── 📂 typescript-config
```


## 🖥️ 프론트엔드 디렉토리 구조

```bash
📂 apps/frontend/src
├── 📄 App.tsx              # 애플리케이션 루트 컴포넌트
├── 📄 main.tsx             # 엔트리 포인트
├── 📂 apis                 # 서버 통신 로직
├── 📂 assets               # 이미지, 폰트 등 정적 리소스
├── 📂 components           # 재사용 가능한 UI 컴포넌트
├── 📂 constants            # 전역 상수 정의
├── 📂 hooks                # 커스텀 React Hooks
├── 📂 stores               # 전역 상태 관리
├── 📂 styles               # 공용 스타일, 테마
├── 📂 types                # 전역 타입 정의
└── 📂 utils                # 공용 유틸리티 함수
```

## 🧩 백엔드 디렉토리 구조 (NestJS)

```bash
📂 apps/backend/src
├── 📄 main.ts                   # 애플리케이션 진입점
├── 📄 app.module.ts             # 루트 모듈
├── 📂 config                    # 환경 변수 및 설정
├── 📂 common                    # 전역 공통 로직
│   ├── 📂 filters               # Exception Filters
│   ├── 📂 interceptors          # Interceptors
│   └── 📂 pipes                 # Pipes
├── 📂 modules                   # 도메인 단위 모듈
│   ├── 📂 domain1
│   │   ├── 📂 dto
│   │   │   └── 📄 create-domain1.dto.ts
│   │   ├── 📂 entities
│   │   │   └── 📄 domain1.entity.ts
│   │   ├── 📄 domain1.controller.ts
│   │   ├── 📄 domain1.service.ts
│   │   └── 📄 domain1.module.ts
│   └── 📂 domain2
│       ├── 📂 dto
│       │   └── 📄 create-domain2.dto.ts
│       ├── 📂 entities
│       │   └── 📄 domain2.entity.ts
│       ├── 📄 domain2.controller.ts
│       ├── 📄 domain2.service.ts
│       └── 📄 domain2.module.ts
└── 📂 shared                  # 도메인 간 공유 로직
```