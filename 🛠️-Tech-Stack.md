# 🛠 Tech Stack

`Funda`는 **TurboRepo**를 기반으로 한 **모노레포** 구조를 따르며, **React**와 **NestJS**를 사용하여 개발하고 있습니다.

## 🏗 Common Infrastructure

| Category | Tech | Version |
| :--- | :--- | :--- |
| **Package Manager** | ![pnpm](https://img.shields.io/badge/pnpm-F69220?style=flat-square&logo=pnpm&logoColor=white) | `9.0.0` |
| **Monorepo / Build** | ![TurboRepo](https://img.shields.io/badge/TurboRepo-EF4444?style=flat-square&logo=turborepo&logoColor=white) | `2.6.3` |
| **Language** | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) | `5.9.2` (Node >=18) |
| **Git Hooks** | ![Husky](https://img.shields.io/badge/Husky-brown?style=flat-square&logo=git&logoColor=white) ![lint-staged](https://img.shields.io/badge/lint--staged-29B6F6?style=flat-square&logo=lintstaged&logoColor=white) | Husky `9.1.7` / Lint-staged `6.2.7` |

<br/>

## 📡 Backend (NestJS)

| Category | Tech | Version / Note |
| :--- | :--- | :--- |
| **Framework** | ![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white) | `10.4.15` |
| **Database** | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) | `3.12.0` (mysql2) |
| **ORM** | ![TypeORM](https://img.shields.io/badge/TypeORM-FE0C05?style=flat-square&logo=typeorm&logoColor=white) | `0.3.20` |

<br/>

## 💻 Frontend (React + Vite)

| Category | Tech | Version |
| :--- | :--- | :--- |
| **Core** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) | React `19.2.0` + Vite `7.2.4` |
| **State Mgt** | ![Zustand](https://img.shields.io/badge/Zustand-orange?style=flat-square&logo=react&logoColor=white) | `5.0.9` |
| **Styling** | ![Emotion](https://img.shields.io/badge/Emotion-D26AC2?style=flat-square&logo=emotion&logoColor=white) | `@react 11.14.0` / `@styled 11.14.1` |
| **Animation** | ![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=flat-square&logo=framer&logoColor=white) | `12.23.26` |
| **Assets** | ![SVG](https://img.shields.io/badge/SVG-FFB13B?style=flat-square&logo=svg&logoColor=white) | `vite-plugin-svgr 4.5.0` |

<br/>

## 🧪 Quality & Testing

| Category | Tech | Version |
| :--- | :--- | :--- |
| **Linter** | ![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=flat-square&logo=eslint&logoColor=white) | `9.39.1` |
| **Formatter** | ![Prettier](https://img.shields.io/badge/Prettier-F7B93E?style=flat-square&logo=prettier&logoColor=white) | `3.7.4` |
| **Unit Test** | ![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white) ![Jest](https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white) | Vitest `4.0.15` / Jest |
| **E2E Test** | ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white) | `1.57.0` |
| **UI Test** | ![Storybook](https://img.shields.io/badge/Storybook-FF4785?style=flat-square&logo=storybook&logoColor=white) | `10.1.6` |

<br/>

## 📂 Monorepo Structure

```bash
├── 📂 apps
│   ├── 📂 backend 
│   └── 📂 frontend 
└── 📂 packages
    ├── 📂 eslint-config    
    └── 📂 typescript-config 
```

---

## ℹ️ Reference: Git Hooks

![Husky](https://img.shields.io/badge/Husky-brown?style=flat-square&logo=git&logoColor=white) 와 ![lint-staged](https://img.shields.io/badge/lint--staged-29B6F6?style=flat-square&logo=lintstaged&logoColor=white) 를 사용하는 이유:

매 커밋(Commit)이나 PR마다 프로젝트 전체 파일을 검사하는 것은 매우 비효율적입니다.
우리는 **현재 Staging(`git add`) 상태의 변경된 코드**에 대해서만 린트와 포매팅을 수행하여, 개발 속도를 저하시키지 않으면서 합리적으로 코드 품질을 유지합니다.