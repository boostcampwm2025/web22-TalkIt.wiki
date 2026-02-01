# 🛠️ Turborepo 모노레포에서 shared 패키지의 ESM/CJS 호환 문제 해결
#### 작성자: J180 이다은 (땅)
---

## 📋 개요

Turborepo 모노레포 환경에서 shared 패키지를 FE(ESM)와 BE(CJS)에서 동시에 사용할 때 발생한 `SyntaxError: Unexpected token 'export'` 에러의 원인 분석 및 해결 과정을 정리한 문서입니다. 동일한 코드에서 팀원 간 동작이 달랐던 원인이 Node.js v22.18.0의 TypeScript 네이티브 지원 기능 때문임을 밝히고, 해결 방법을 제시합니다.

## 🐛 배경

`apps/be`에서 `pnpm dev` 실행 시 아래 에러가 발생했습니다.

```
SyntaxError: Unexpected token 'export'
    at compileSourceTextModule (node:internal/modules/esm/utils:344:16)
    at ModuleLoader.importSyncForRequire (node:internal/modules/esm/loader:420:18)
    at loadESMFromCJS (node:internal/modules/cjs/loader:1561:24)
```

## ⚠️ 문제 상황

Turborepo 모노레포에서 `@repo/shared` 패키지를 여러 앱에서 공유하고 있었습니다.

| 앱 | 모듈 시스템 | 빌드 도구 |
| --- | --- | --- |
| `apps/fe` | ESM | Vite |
| `apps/be` | CJS | NestJS (tsc) |

`@repo/shared`의 `exports`가 빌드되지 않은 raw `.ts` 파일을 직접 가리키고 있었고, NestJS의 `nest start --watch`는 `tsc`로 `apps/be/src`만 컴파일한 뒤 `node dist/main.js`를 실행합니다. 런타임에서 `require('@repo/shared/schemas/auth')`가 호출되면 `packages/shared/schemas/auth.ts`로 resolve되는데, Node.js는 기본적으로 `.ts` 파일을 실행할 수 없으므로 `export` 키워드를 만나면 SyntaxError가 발생합니다.

## 🔍 해결 과정

### 📦 초기 접근: dist 빌드 방식

shared 패키지를 사전 빌드하여 `.js` 파일을 배포하는 방식으로 해결하려 했습니다.

원래 문제는 Node.js가 `.ts` 파일을 직접 실행할 수 없어서 발생한 것이므로, shared 패키지를 미리 JavaScript로 컴파일해두면 런타임에서 `.js` 파일을 로드하게 되어 ESM/CJS 어느 환경에서든 정상 동작합니다. `package.json`의 `exports` 필드를 `dist/` 하위의 `.js` 파일로 변경하면, `require('@repo/shared/schemas/auth')` 호출 시 컴파일된 `dist/schemas/auth.js`를 resolve하므로 SyntaxError가 발생하지 않습니다.

- **`packages/shared/tsconfig.json` 변경**
    
    ```json
    // Before
    {
      "extends": "@repo/typescript-config/base.json",
      "compilerOptions": {
        "outDir": "dist",
        "rootDir": "src"
      },
      "include": ["src"],
      "exclude": ["node_modules", "dist"]
    }
    
    // After
    {
      "extends": "@repo/typescript-config/base.json",
      "compilerOptions": {
        "outDir": "dist",
        "rootDir": ".",
        "declaration": true,
        "declarationMap": true
      },
      "include": ["constants", "schemas", "types"],
      "exclude": ["node_modules", "dist"]
    }
    
    ```
    
- **`packages/shared/package.json` 변경**
    
    ```json
    // Before
    {
      "type": "module",
      "exports": {
        "./constants/*": "./constants/*.ts",
        "./types/*": "./types/*.ts",
        "./schemas/*": "./schemas/*.ts"
      }
    }
    
    // After
    {
      "type": "module",
      "exports": {
        "./constants/*": {
          "types": "./dist/constants/*.d.ts",
          "default": "./dist/constants/*.js"
        },
        "./types/*": {
          "types": "./dist/types/*.d.ts",
          "default": "./dist/types/*.js"
        },
        "./schemas/*": {
          "types": "./dist/schemas/*.d.ts",
          "default": "./dist/schemas/*.js"
        }
      },
      "scripts": {
        "build": "tsc"
      }
    }
    
    ```
    

### 🚨 의문점: 팀원 간 동작 불일치

그런데 이 작업을 진행하는 도중, 동일한 코드임에도 어떤 팀원은 에러가 발생하고 어떤 팀원은 원래 설정에서도 정상 동작하는 것을 발견했습니다. 코드는 GitHub을 통해 동일하게 공유되고 있었으므로, 개개인의 로컬 환경 차이를 의심했고, 가장 유력한 원인으로 Node.js 버전 차이를 확인해 보았습니다.

### 💡 의문점 해소: Node.js v22.18.0의 TypeScript 네이티브 지원

확인 결과, Node.js v22.18.0에서 `--experimental-strip-types`가 기본 활성화된 것이 원인이었습니다.

| 버전 | TypeScript 지원 | 결과 |
| --- | --- | --- |
| v22.17.x 이하 | `.ts` 파일 네이티브 실행 불가 | `export` → SyntaxError |
| v22.18.0 이상 | type stripping 기본 활성화 | `.ts` 파일 직접 실행 가능 |

v22.18.0 릴리즈의 핵심 변경사항은 다음과 같습니다.

1. `module: unflag --experimental-strip-types` — 플래그 없이 기본 활성화
2. `module: remove experimental warning from type stripping` — 경고 메시지 제거
3. `module: refactor commonjs typescript loader` — CJS에서 TS 로드 개선

v22.18.0 이상을 사용하는 팀원은 Node.js가 `@repo/shared`의 `.ts` 파일에서 타입을 strip하고 바로 실행할 수 있어서 에러가 발생하지 않았고, v22.17.x를 사용하는 팀원은 Node.js가 `.ts` 파일을 이해하지 못해서 에러가 발생한 것입니다.

## ✅ 해결

두 가지 방법 모두 유효한 해결책입니다.

| 방법 | 장점 | 단점 |
| --- | --- | --- |
| dist 빌드 방식 | Node.js 버전에 의존하지 않음 | shared 수정 시마다 빌드 필요 |
| Node.js 버전 업데이트 | 빌드 없이 즉시 반영 | 팀 전체 Node.js 버전 통일 필요 |

본 프로젝트에서는 개발 편의성을 고려하여 Node.js v22.18.0 이상으로 버전을 통일하는 방식을 채택했습니다.

## 📚 참고 자료

- [Node.js v22.18.0 Release Blog](https://nodejs.org/en/blog/release/v22.18.0)
- [Marco Ippolito's announcement on X](https://x.com/satanacchio/status/1951146917766803461)
- [Related issue: node 22.18 breaks npm package because of experimental-strip-types](https://github.com/nodejs/node/issues/59364)

---

[노션 - Turborepo 모노레포에서 shared 패키지의 ESM/CJS 호환 문제 해결 J180 이다은 (땅)](https://www.notion.so/Turborepo-shared-ESM-CJS-2f7d2bdba929809295aef3b01def3646?source=copy_link)
