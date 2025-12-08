> 커밋, 이슈, PR, 스타일, 명명 규칙을 통합하여 팀의 모든 개발 표준을 정의합니다.

<br/>

## Naming Convention

### 파일 및 디렉토리 명명 규칙

이 규칙은 파일명, 디렉토리명, 그리고 URL 서브 패스에 모두 적용됩니다.

| 대상 | 규칙 | 예시 |
| :--- | :--- | :--- |
| 디렉토리명 | `kebab-case` 사용 | `user-profile`, `config-settings` |

<br/>

### 코드 요소 명명 규칙

| 대상 | 규칙 | 예시 |
| :--- | :--- | :--- |
| 함수명 | `camelCase` | `getUserData`, `isLoading` |

<br/>

## Style Convention

### Prettier

| 설정 | 값 | 설명 |
| :--- | :--- | :--- |
| `"singleQuote"` | `true` | 작은따옴표(single quote) 사용 |
| `"semi"` | `false` | 문장 끝에 세미콜론(semicolon) 사용 안 함 |
| `"useTabs"` | `false` | 들여쓰기에 탭 대신 공백(space) 사용 |
| `"tabWidth"` | `2` | 탭 너비(들여쓰기 너비)를 2개의 공백으로 설정 |
| `"printWidth"` | `150` | 한 줄의 최대 길이를 150자로 설정 |
| `"trailingComma"` | `all` | 가능한 모든 곳에 후행 쉼표(trailing comma) 사용 |
| `"arrowParens"` | `avoid` | 화살표 함수에서 매개변수가 하나일 때 괄호 생략 |
| **플러그인** | `prettier-plugin-tailwindcss` | Tailwind CSS 클래스명 자동 정렬 |
| **플러그인** | `prettier-plugin-sort-imports` | import 문 자동 정렬 |

<br/>

### ESlint

```
```

<br/>

## 3. Commit Convention

### Commit Type / Issue Label

이 목록은 커밋 타입인 동시에 이슈 라벨의 분류 기준으로 사용됩니다.

| Type | 설명 |
| :--- | :--- |
| **feature** | 기능 추가 |

<br/>

### Commit Template

```
// 템플릿
```

<br/>

## Issue Convention

### Issue Template

```

```

<br/>

## Pull Request Convention

### PR Template

```md

```

<br/>

### Merge 전략

* **전략:** Merge만 사용 (Rebase, Squash x)
* **리뷰어:** 최소 3명의 리뷰어의 승인 이후 가능함