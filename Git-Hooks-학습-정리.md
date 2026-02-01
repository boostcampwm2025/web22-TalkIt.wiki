
# 📗 Git Hooks + Husky 관련 학습 정리
#### 작성자: J052 김연신 (싱)

---
## Git Hooks

git hooks는 `git commit`, `git push` 같은 특정 명령어(이벤트)가 실행될 때 전후에 자동으로 실행되는 스크립트입니다. 이 훅은 클라이언트 훅과 서버 훅으로 나눠집니다. 

- 위치: 훅은 `.git/hooks`디렉토리에 저장합니다.
- hooks 디렉토리에는 기본적으로 `.sample`  확장자가 붙은 예제 스크립트 파일들이 존재합니다. 여기서 사용할 스크립트 파일에서 `.sample` 만 지워주면 훅을 사용할 수 있습니다.
<img width="1256" height="78" alt="image" src="https://github.com/user-attachments/assets/912ab187-46b9-433f-bbe8-8a3627486356" />

### 클라이언트 훅

로컬 저장소에서 커밋이나 병합 등의 작업을 할 때 실행됩니다.

> 커밋 워크플로우 훅
> 
- `pre-commit`: 커밋 메시지를 작성하기 전에 실행됩니다.
    - 용도: 코드 스타일 검사(Lint), 테스트 실행, 라인 끝 문자 확인 등. 0이 아닌 값을 반환하면 커밋이 취소됩니다.
- `prepare-commit-msg`: 커밋 메시지 편집기가 열리기 전에 실행됩니다.
    - 용도: 커밋 메시지 템플릿을 생성하거나, 자동 생성된 커밋 메시지(merge, squash 등)를 수정할 때 사용합니다.
- `commit-msg`: 커밋 메시지를 입력한 후에 실행됩니다.
    - 용도: 커밋 메시지 형식이 프로젝트 규칙(패턴)에 맞는지 검증합니다.
- `post-commit`: 커밋이 완료된 후에 실행됩니다.
    - 용도: 커밋 사실을 알리거나(슬랙, 이메일 등), 깃헙 등의 연동 시스템에 알림을 보낼 때 사용합니다. (커밋을 되돌릴 수는 없습니다.)

> 이메일 워크플로우 훅
> 

`applypatch-msg`, `pre-applypatch`, `post-applypatch`: `git am` 명령으로 이메일을 통해 패치를 적용할 때 사용됩니다.

> 기타 훅
> 
- `pre-rebase`: 리베이스(Rebase)하기 전에 실행됩니다.
- `post-rewrite`: `amend`나 `rebase` 처럼 커밋을 변경하는 명령 실행 후에 호출됩니다.
- `post-checkout`: `git checkout` 성공 후에 실행됩니다. (작업 환경 설정 등에 사용)
- `post-merge`: `git merge`가 성공적으로 끝난 후에 실행됩니다. (파일 권한 복구 등에 사용)
- `pre-push`: `git push` 실행 중, 원격 저장소로 데이터를 보내기 전에 실행됩니다. 푸시하려는 내용을 검증할 때 유용합니다.

### 서버 훅

시스템 관리자에게는 서버 훅이 더 중요합니다. 원격 저장소로 커밋을 푸시(Push) 받을 때 서버에서 실행됩니다. 정책을 강제하거나 로그를 남길 때 사용합니다.

- `pre-receive`: 클라이언트가 푸시를 하면 가장 먼저 실행됩니다.
    - 용도: 푸시 권한을 체크하거나, 커밋 메시지나 브랜치 규칙을 위반하는 경우 푸시 자체를 거절(Reject)할 수 있습니다.
- `update`: `pre-receive`와 비슷하지만, 업데이트되는 브랜치마다 한 번씩 실행됩니다.
    - 용도: 여러 브랜치가 동시에 푸시될 때, 특정 브랜치만 거부하고 나머지는 허용하는 등의 세밀한 제어가 가능합니다.
- `post-receive`: 푸시가 완전히 끝나고 서버에 반영된 후에 실행됩니다.
    - 용도: 다른 사용자에게 이메일을 보내거나, CI(지속적 통합) 서버를 트리거하거나, 이슈 트래커를 업데이트하는 데 사용됩니다. (클라이언트와의 연결을 끊지 않고 실행되므로 실행 시간이 길다면 주의해야 합니다.)

### Git Hooks를 우리 프로젝트에 적용 시키는 이유?

- 깃 플로우를 강제로 지키게 할 수 있다. (main, dev 브랜치에 푸시를 사전 차단)
- 커밋 메시지 형식을 강제함으로써 팀 단위로 정한 커밋 컨벤션을 실수로 지키지 못하는 상황을 미연에 방지 가능하다.
- 커밋하기 전에 lint 규칙을 잘 지키는지 포맷팅은 잘 지켰는지를 검사할 수 있다.
- push하기 전에 테스트는 잘 수행했는지? 테스트를 자동 실행하도록 할 수 있다.

---

## Husky + lint-staged

### 기술 도입 배경

1. git hooks는 `.git` 디렉토리 내부에 위치하기 때문에 버전 관리 대상이 아니므로 레포지토리에 올라가지 않는다. 즉, 기본적인 git의 구조 상 팀원간 공유가 불가능하다. 
    
    → 그러면 팀원마다 일일이 스크립트를 복사하거나 권한을 설정하는 수동 작업이 필요하다는 문제가 존재!
    
2. git hooks는 단순히 `pre-commit`에 린트(Lint) 명령어를 넣으면, 커밋할 때마다 프로젝트 전체 파일을 검사하게 된다. 이는 매번 비효율적인 검사를 해야하고 프로젝트 규모가 커질수록 점점 더 커밋할 때 오랜 시간이 소요될 것!

### Husky 도입

Husky는 Node.js 환경에서 Git Hooks를 쉽고 편하게 관리하도록 도와주는 도구로 번거로운 Git Hook 설정을 자동화하고 설정 파일을 버전 관리(Git)에 포함시킬 수 있게 해줍니다.

- 기존 `.git/hooks`와 달리, Husky는 프로젝트 루트의 `.husky` 디렉토리에 훅 스크립트를 저장합니다.
    - 이는 git의 버전 관리 대상이기 때문에 원격 저장소에 올라가 팀원 모두 같은 훅 스크립트 설정을 공유하게 됩니다.
- `package.json`의 scripts에 `prepare` 스크립트(`husky install`)를 등록해둠으로써, 팀원이 프로젝트를 클론 받고 `npm install`을 실행하는 순간 자동으로 Husky가 Git Hooks 경로를 설정합니다.
    - 이를 통해서 모든 팀원들에게 훅이 적용되는 공통된 환경을 구성할 수 있습니다.

### lint-staged 도입

husky가 Git Hooks를 실행시키는 역할을 한다면, lint-staged는 효율적인 git hook 적용의 역할을 담당합니다. husky만 사용하면 프로젝트의 모든 파일을 검사하게 되는데 이러한 문제를 개선하기 위해 도입합니다.

- 검사 대상 최소화
    - `git add` 명령어로 Staging Area에 올라간 파일, 수정한 파일만을 필터링하여 검사합니다.
    - 모든 파일이 아닌 일부 파일만 검사하므로 프로젝트 규모와 관계없이 검사하므로 커밋 속도가 느려지지 않음.
- 자동 수정 및 반영
    - 단순히 오류를 검사하는것 뿐만 아니라 개발자가 일일이 포맷팅 명령어를 치지 않아도, 커밋하는 순간 스타일이 자동으로 교정되어 저장소에 올라갑니다.

### Husky + lint-staged 동작 매커니즘

1. 코드 수정 후 `git add` 및 `git commit` 실행
2. Husky: Git의 `pre-commit` 이벤트를 감지하여 lint-staged를 실행시키는 스크립트 가동
3. lint-staged
    1. 현재 Staged 된 파일 목록을 확인합니다.
    2. 설정 파일(`.lintstagedrc` 등)에 정의된 패턴(예: `.{ts,tsx}`)에 맞는 파일만 골라냅니다.
    3. 해당 파일들에 대해 린트(Lint) 및 포맷팅(Prettier) 명령어를 실행합니다.
    4. 문제가 있으면 커밋을 중단하고, 수정이 완료되면 커밋을 통과시킵니다.
4. 결과적으로 모든 커밋은 린트와 포맷팅 규칙을 준수한 상태임을 보장합니다

---

## 실제 적용 과정

1. Husky 설치

```bash
pnpm add --save-dev -w husky
```

1. Husky 초기화 (자동 초기 설정)

```bash
pnpm exec husky init
```

이 초기화를 통해서

- 루트 디렉토리에 `.husky/` 폴더가 생성
- `.husky/pre-commit` 파일이 생성
- 루트 `package.json`의 `scripts` 섹션에 `"prepare": "husky"`가 추가
1. 작동 테스트

`.husky/pre-commit` 파일의 내용에 아래 내용을 추가

```bash
echo "🐶 Husky is working!"

```

이 후 아무 커밋이나 시도했을 때

<img width="319" height="136" alt="image" src="https://github.com/user-attachments/assets/44c7152b-e8a3-42ae-867d-e32abf3cac1f" />

> `pre-commit` 스크립트에 `pnpm test` 가 기본으로 설정되어 있는데 아직 테스트 설정이 되어있지 않아 발생한 에러, 허스키를 통한 pre-commit 설정은 정상적으로 됐음을 확인!
> 

1. lint-staged 설치
    
    ```bash
    pnpm add lint-staged --save-dev
    ```
    
2. package.json 설정
    
    ```tsx
    "lint-staged": {
        "apps/fe/**/*.{ts,tsx,js,jsx}": [
          "eslint --config apps/fe/eslint.config.js --fix",
          "prettier --write"
        ],
        "apps/be/**/*.ts": [
          "eslint --config apps/be/eslint.config.mjs --fix",
          "prettier --write"
        ],
        "packages/**/*.{js,ts}": [
          "prettier --write"
        ],
        "**/*.{json,md}": [
          "prettier --write"
        ]
      }
    ```
    
3. pre-commit 스크립트 작성
    
    ```bash
    echo "🔎 [BE] 타입 정합성 검사를 수행합니다..."
    npx tsc --noEmit -p apps/be/tsconfig.json || exit 1
    
    echo "🔎 [FE] 타입 정합성 검사를 수행합니다..."
    npx tsc --noEmit -p apps/fe/tsconfig.app.json || exit 1
    
    echo "🚦 스테이징된 파일 검사(Lint-staged)를 시작합니다..."
    npx lint-staged || exit 1
    
    # echo "🧪 테스트를 수행합니다..."
    # pnpm test || exit 1
    
    echo "✅ 모든 검사를 통과했습니다. 커밋을 진행합니다!"
    ```
    

### ESlint 설정 충돌 문제

1. git commit 명령을 실행했을 때 `lint-staged` 가 실행되면서 다음과 같은 에러가 발생
    
    ```bash
    ConfigError: Config "typescript-eslint/base": Key "plugins": Cannot redefine plugin "@typescript-eslint".
    ```
    

이는 ESLint 9 환경에서 플러그인이 중복으로 정의되었다는 에러로 모노레포의 base.js에서 그리고 백엔드에서도 중복으로 플러그인을 정의하고 있었습니다.

모노레포 구조는 `packages/eslint-config/base.js`라는 공통 설정을 각 앱(`apps/fe`, `apps/be`)에서 가져다 쓰는 방식으로

- **Base Config:** `tseslint.configs.recommended`를 포함하고 있음.
- BE App Config: `recommendedTypeChecked` 등 더 구체적인 TS 설정을 추가함.
- 여기서 ESLint 시스템이 같은 플러그인을 두 번 정의했다는 에러를 발생시킨 것

다음과 같이 해결했습니다.

```tsx
// packages/eslint-config/base.js
import js from "@eslint/js";
import turboPlugin from "eslint-plugin-turbo";
// import tseslint from "typescript-eslint";  <-- 제거 (여기서 TS 설정을 하지 않음)

export const config = [
  js.configs.recommended,
  // ...tseslint.configs.recommended,         <-- 제거 (중복 정의 방지)
  {
    plugins: {
      turbo: turboPlugin,
    },
    // ...
  }
];
```

1. 프론트엔드에서 tsconfig 상속이 잘못된 부분 수정

`pre-commit` 단계에서 `tsc` 명령어가 정상 작동하도록 `tsconfig` 상속 구조를 수정했습니다.

`apps/fe/tsconfig.app.json` 파일이 모노레포의 공통 TS 설정을 제대로 상속받도록 수정했습니다.

```tsx
// apps/fe/tsconfig.app.json
{
  "extends": "@repo/typescript-config/base.json", // 공통 설정 상속 추가
  ...
}
```

---

## 레퍼런스

https://typicode.github.io/husky/

https://git-scm.com/book/ko/v2/Git%EB%A7%9E%EC%B6%A4-Git-Hooks

https://library.gabia.com/contents/8492/
---
- [노션 - Git Hooks J052 김연신 (싱)](https://www.notion.so/Git-Hooks-2cbd2bdba9298024ac86ff4d645de88a?source=copy_link)