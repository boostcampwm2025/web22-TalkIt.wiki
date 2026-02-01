# 📝 Shared 패키지 Type Definition 전략
#### 작성자: J180 이다은 (땅), J052 김연신 (싱)
---
## 1. 배경 (Context)

우리 프로젝트는 모노레포 환경에서 `shared` 패키지를 통해 프론트엔드와 백엔드가 사용할 공통 타입(DTO 등)을 관리하고자 합니다.
이때 객체의 타입을 정의하는 방식인 `Interface`와 `Type Alias` 중 어떤 것을 표준으로 사용할지 결정이 필요했습니다.

* **상황:** `shared` 패키지는 API 통신을 위한 Request/Response DTO(데이터 전송 객체)를 주로 다룹니다.
* **요구사항:** 백엔드(NestJS)의 Class 기반 DTO와 호환되어야 하며, 프론트엔드에서도 타입 안정성을 보장해야 합니다.

## 2. 의사결정 (Decision)

> **우리 프로젝트의 `shared` 패키지 내 모든 DTO 및 통신용 객체 타입은 `Type Alias`를 사용하여 정의합니다.**

```typescript
// ✅ Good: Type Alias 사용
export type CreateUserRequest = {
  loginId: string;
  password: string;
};

// ❌ Bad: Interface 사용
export interface CreateUserRequest {
  loginId: string;
  password: string;
}

```

## 3. 선정 이유 (Why Type Alias?)

일반적으로 TypeScript 팀은 성능과 확장성을 이유로 `Interface`를 권장하지만, **"API 통신 규격(Contract) 정의"** 라는 우리의 목적에는 `Type Alias`가 더 적합하다고 판단했습니다.

### 3.1. 의도치 않은 '선언 병합(Declaration Merging)' 방지

`Interface`는 동일한 이름으로 여러 번 선언될 경우 자동으로 속성이 합쳐지는 **선언 병합** 기능을 제공합니다. 이는 라이브러리 확장에는 유리하지만, 엄격해야 할 통신 규격에는 위험 요소가 될 수 있습니다.

* **Interface의 위험성:**
```typescript
// 의도치 않게 다른 파일이나 모듈에서 같은 이름을 사용한 경우
interface UserDTO { id: string; }
interface UserDTO { name: string; } 

// 결과: UserDTO는 { id: string; name: string; }으로 병합됨 (에러 발생 안 함)

```


* **Type Alias의 안전성:**
`Type Alias`는 중복 선언 시 즉시 컴파일 에러를 발생시켜, DTO의 구조가 오염되는 것을 원천적으로 방지합니다.
```typescript
type UserDTO = { id: string; };
type UserDTO = { name: string; }; // 🚨 Error: Duplicate identifier 'UserDTO'

```



### 3.2. 유틸리티 타입(Utility Types)과의 호환성 및 간결함

DTO는 기본 타입에서 특정 필드를 뽑거나(`Pick`), 제외하는(`Omit`) 경우가 빈번합니다. `Type Alias`는 이를 훨씬 간결하게 표현할 수 있습니다.

* **Type Alias:**
```typescript
type CreateUserDTO = Pick<UserDTO, "loginId" | "password">; 
// 직관적이고 보일러플레이트가 없음

```


* **Interface:**
```typescript
interface CreateUserDTO extends Pick<UserDTO, "loginId" | "password"> {}
// 불필요한 extends 문법과 빈 객체 블록({})이 필요함

```



### 3.3. 개발자 경험 (DX) - IDE 호버링

VS Code 등 에디터에서 타입 위에 마우스를 올렸을 때, `Interface`는 이름만 표시되지만 `Type Alias`는 **객체의 상세 구조(프로퍼티 목록)를 직관적으로 보여줍니다.** 이는 개발 시 DTO 내부를 확인하기 위해 파일을 이동하는 비용을 줄여줍니다.

### 3.4. 백엔드 Class 구현 호환성

`Type Alias`로 정의된 객체 타입도 Class에서 `implements` 하는 데 전혀 문제가 없습니다.

```typescript
// shared/types.ts
export type CreateUserRequest = {
  loginId: string;
  password: string;
};

// backend/dto/create-user.dto.ts
export class CreateUserRequestDto implements CreateUserRequest {
  @IsString()
  loginId: string; // Type Alias의 규격을 준수하며 데코레이터 추가 가능

  @IsString()
  password: string;
}

```

## 4. 참고: Interface는 언제 사용하는가?

우리가 `Type Alias`를 선택했다고 해서 `Interface`가 나쁜 것은 아닙니다. 다음과 같은 상황(주로 라이브러리 설계나 엄격한 객체 지향 프로그래밍)에서는 `Interface`가 더 유리할 수 있다는 점을 인지합니다.

* **선언 병합이 필요한 경우:** 외부 라이브러리의 타입을 확장해서 써야 할 때 (예: `Window` 객체에 속성 추가).
* **복잡한 계층 구조의 상속:** `extends` 키워드를 통한 명시적인 상속 관계 표현이 중요할 때.
* **컴파일러 성능 최적화:** 매우 방대한 양의 타입 교차(`&`)가 일어나는 경우, `Interface`의 캐싱 성능이 더 우수함. (단, 우리 프로젝트의 DTO 규모에서는 무시할 수 있는 수준임)

---

## 📚 References

* [TypeScript Performance: Preferring Interfaces Over Intersections](https://github.com/microsoft/TypeScript/wiki/Performance#preferring-interfaces-over-intersections)
* [SK C&C Tech Blog: Type vs Interface](https://devocean.sk.com/blog/techBoardDetail.do?ID=165230&boardType=techBlog)
* [F-Lab Insight: TypeScript Type vs Interface](https://f-lab.kr/insight/typescript-type-vs-interface-20240801)

---

- [노션 - Type vs Interface J052 김연신 (싱)](https://www.notion.so/Type-vs-Interface-2cbd2bdba92980e8b9e4e80cc7e88fc0?source=copy_link)
- [노션 - Type Alias vs Interface 생각 정리 J180 이다은 (땅)](https://www.notion.so/Type-Alias-vs-Interface-2cad2bdba92980889797d8305ba95145?source=copy_link)