# Jest 테스트 환경 구성 트러블슈팅: 모노레포 및 Zod 호환성 문제 해결
#### 작성자: J052 김연신 (싱)

---
## 0. 개요

단위 테스트 환경을 구축하던 중 발생한 주요 에러들에 대한 해결 과정에 대해 정리하였습니다.

---

## 1. 외부 패키지 Import 구문 에러

### 🚨 발생 현상

테스트 실행 시, 로컬 프로젝트 외부(`packages/shared`)에 있는 DTO나 스키마 파일을 import 할 때 아래와 같은 에러가 발생하며 테스트가 중단됨.

```bash
C:\...\packages\shared\schemas\auth.ts:1
import { z } from 'zod';
^^^^^^
SyntaxError: Cannot use import statement outside a module
```

### 🔍 원인 분석

1. **Jest의 실행 환경**: Jest는 기본적으로 Node.js 환경에서 실행되므로 **CommonJS(CJS)** 방식을 따릅니다.
2. **변환 제외 대상**: Jest는 기본적으로 `node_modules` 내부(또는 심볼릭 링크된 외부 패키지)의 파일은 변환(Compile)하지 않고 무시합니다.
3. **충돌**: 공유 패키지(`@repo/shared`)는 TypeScript(ESM 문법)로 작성되어 있는데, Jest가 이를 컴파일 없이 그대로 실행하려다 보니 `import` 키워드를 인식하지 못해 에러가 발생했습니다.

### ✅ 해결 방법

`package.json`의 Jest 설정에서 외부 파일을 강제로 변환하고, 모듈 시스템을 통일시켰습니다.

1. **`transformIgnorePatterns` 설정**: `@repo`로 시작하는 패키지는 `node_modules` 경로에 있더라도 무시하지 않고 **변환 대상에 포함**시킵니다.
    
    ```json
    "transformIgnorePatterns": [
      "node_modules/(?!@repo/shared)"
    ]
    ```
    
2. **`ts-jest` CommonJS 강제**: `transform` 옵션에서 `tsconfig`를 인라인으로 재정의하여, 컴파일 시 결과물을 무조건 **CommonJS**로 출력하도록 설정했습니다.
    
    > "`moduleResolution`과 `resolvePackageJsonExports` 설정은 복잡한 최신 모듈 해석 규칙(`exports` 필드 등)을 비활성화하고, Jest가 확실하게 지원하는 레거시 Node.js 방식(`main` 필드)으로 파일을 찾도록 강제합니다."
    > 
    
    ```json
    "transform": {
      "^.+\\.(t|j)s$": [
        "ts-jest",
        {
          "tsconfig": {
            "module": "commonjs", // 핵심: ESM 코드를 CJS로 변환
            "moduleResolution": "node", // 최신 ESM 해석 규칙 대신 안정적인 Node.js 방식 사용
            "resolvePackageJsonExports": false // exports 필드를 무시하고 main 필드(CJS)를 우선 참조하여 호환성 확보
          }
         }
      ]
    }
    ```
    

---

## 2. 잘못된 컴파일러 옵션 에러 (TS5023)

### 🚨 발생 현상

`ts-jest` 설정에 `include` 옵션을 추가한 후 테스트 실행 시 발생.

```bash
error TS5023: Unknown compiler option 'include'.
```

### 🔍 원인 분석

`tsconfig.json` 파일 내에서는 `include`가 유효한 옵션이지만, **`ts-jest`의 인라인 설정(inline config)** 에서는 사용할 수 없습니다. Jest는 파일 탐색을 자체적인 `roots`나 `testRegex` 옵션으로 제어하기 때문입니다.

### ✅ 해결 방법

`transform` 설정 내의 `include`를 제거하고, 대신 Jest의 **`roots`** 옵션을 사용하여 소스 코드와 공유 패키지 경로를 명시했습니다.

```json
"roots": [
  "<rootDir>/src",
  "<rootDir>/../../packages/shared"
]
```

---

## 3. Zod 확장 함수 미인식 에러 (TypeError)

### 🚨 발생 현상

Controller 테스트 코드 실행 중 DTO 스키마를 불러올 때 에러 발생.

```bash
TypeError: zodSchema.openapi is not a function
```

### 🔍 원인 분석

1. **라이브러리 특성**: `@asteasolutions/zod-to-openapi`는 `extendZodWithOpenApi(z)` 함수를 실행해야 Zod 객체에 `.openapi()` 메서드가 주입(Prototype 확장)됩니다.
2. **JS 호이스팅(Hoisting)**: 테스트 파일 상단에 확장 함수를 호출하더라도, 자바스크립트의 `import` 구문이 파일 최상단으로 끌어올려져 먼저 실행됩니다.
3. **순서 꼬임**: 확장이 적용되기 **전에** Controller와 DTO 파일이 import 되면서, `.openapi()` 메서드를 찾지 못해 에러가 발생했습니다.

### ✅ 해결 방법

모든 테스트 파일이 실행되기 직전에 환경을 설정해주는 **Jest Setup File**을 도입했습니다.

1. **설정 파일 생성** (`__test__/jest-setup.ts`):
    
    ```tsx
    import { extendZodWithOpenApi } from '@asteasolutions/zod-to-openapi';
    import { z } from 'zod';
    
    // 전역적으로 Zod 확장 적용
    extendZodWithOpenApi(z);
    ```
    
2. **Jest 설정 연결** (`package.json`):
    
    ```json
    "setupFilesAfterEnv": [
      "<rootDir>/__test__/jest-setup.ts"
    ]
    ```
    

---

- [노션 - 싱 노트 - Jest 테스트 환경 구성 트러블슈팅 모노레포 및 Zod 호환성 문제 해결](https://www.notion.so/Jest-Zod-2fbd2bdba929804f8a9edc884f8e6b3e?source=copy_link)