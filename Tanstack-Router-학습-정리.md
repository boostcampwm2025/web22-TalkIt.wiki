# 🛣️ Tanstack Router 관련 학습 정리
#### 작성자: J052 김연신 (싱)

---

## 파일 기반 라우팅 (File-Based Routing) 권장

TanStack Router는 CLI(Command Line Interface)를 통한 파일 기반 라우팅을 권장합니다. 기본적으로 공식문서의 내용은 대부분 파일 기반 라우팅을 기준으로 설명하고 있고, 다음과 같은 이점을 제공합니다.

- 단순성: 별도의 라우팅 설정 파일을 작성할 필요가 없고 폴더와 파일 구조가 곧 URL 경로가 되므로, 시각적으로 직관적이며 이해하기 쉽습니다.
- 타입 안전성 (Type-Safety): 가장 큰 장점으로 CLI가 파일 구조를 분석하여 `routeTree.gen.ts` 파일을 자동으로 생성합니다. 이를 통해 복잡한 타입 정의를 직접 작성할 필요 없이, 완벽하게 연결된 타입 추론을 누릴 수 있습니다.
- 자동 코드 분할(Automatic Code-Splitting): 라우터가 각 페이지를 자동으로 코드 분할(Code-split)하여 성능을 최적화합니다.
- 일관성 및 조직화: 프로젝트가 커져도 라우트 구조가 일관되게 유지됩니다. 새 라우트를 추가할 때도 단순히 파일을 생성하기만 하면 되므로 확장성이 뛰어납니다.

---

## 파일 네이밍 컨벤션

Tasntack router는 파일 기반 라우팅을 권장하고 있는데, `routes` 디렉토리 내부에 파일에 따라 라우팅이 자동으러 설정이 된다. 이 때 아래와 같은 네이밍 규칙이 존재한다고 한다.

| **__root.tsx** | - 루트 라우트의 파일 이름은 __root.tsx로 정의된다.- routesDirectory의 루트에 파일이 위치해야한다. |
| --- | --- |
| **. 구분자** | - . 문자를 사용해 중첩 라우트를 표현한다.- blog.post라면 blog의 하위로 post가 생성됨을 의미한다. |
| **$ 토큰** | - URL 경로명에서 값을 추출하여 라우트 파라미터로 사용한다. |
| **_ 접두사** | - 레이아웃 라우트로 간주된다. (자체적 렌더링시 사용)- 하위 자식 라우트들의 URL일치 여부에는 관여하지 않는다. |
| **_ 접미사** | - 부모 라우트 아래 중첩되지 않도록 제외된다. |
| **index** **토큰** | - 부모 경로와 URL이 정확히 일치할 때, 부모 경로를 매치한다. |
| **.route.tsx 파일** | - route 접미사를 사용하여 디렉터리 경로에 라우트 파일을 생성한다.- blog.post.route.tsx 또는 blog/post/route.tsx는 /blog/post 라우트의 파일로 사용될 수 있다. |
| **.lazy.tsx 파일** | - 라우트의 컴포넌트를 코드 분할 할 수 있다. |

https://5ffthewall.tistory.com/122

---

## **Router Type Safety**

보통 `react-router` 같은 라이브러리를 쓸 때, 라이브러리 자체는 개발자가 `/home`을 만들었는지, `/users/:id`를 만들었는지 알 방법이 없습니다. 그래서 링크를 걸 때 오타가 나도 코드를 실행해보기 전까지는 에러를 잡기 어렵습니다.

```tsx
declare module '@tanstack/react-router' {
  interface Register {
    // This infers the type of our router and registers it across your entire project
    router: typeof router
  }
}
```

위와 같이 타입을 정의하고 라우터를 등록하면 프로젝트 전체에서 라우팅과 관련된 모든 항목에 대해 타입 안정성을 확보할 수 있다고 합니다. 

**`router: typeof router`**

- 여기서 `typeof router`는  `createRouter` 등을 통해 만든 실제 라우터 인스턴스의 타입입니다.
- 이 타입을 `Register` 인터페이스 안에 집어넣음으로써, 라이브러리 전체가 "이 프로젝트의 라우터 구조는 이렇게 생겼구나!" 라고 인식하게 됩니다.

이 원리는 아래와 같습니다.

TypeScript의 선언 병합이라는 기능은 같은 이름의 `interface`가 여러 곳에서 선언되면 이를 하나로 합치는 기능인데,

- 라이브러리(TanStack Router): `interface Register {}`
- 내 코드(User): `interface Register { router: typeof myRouter }` (내 라우터 타입을 정의)
- TypeScript 결과: `interface Register { router: typeof myRouter }` (합쳐짐)

이렇게 병합되면 Tastack Router의 내부 훅(useNavigate, useSearch 등)과 컴포넌트(Link)는 이 병합된 인터페이스를 참조하여 타입을 추론합니다.

이를 통해서 가지는 이점은 아래와 같습니다.

1. 자동 완성
    
    ```tsx
    // 오타 발생 시 빨간 줄이 그어짐 (컴파일 에러)
    <Link to="/dashboard" /> // (O)
    <Link to="/dashbord" />  // (X) Type Error!
    ```
    
2. 파라미터 타입 검증
    
    ```tsx
    // params를 빼먹으면 에러 발생
    <Link to="/posts/$postId" params={{ postId: '123' }} />
    ```
    
3. `useParams`, `useSearch`의 자동 추론
    
    ```tsx
    function PostComponent() {
      // 별도의 타입 선언 없이도 postId가 string임을 앎
      const { postId } = useParams({ from: '/posts/$postId' }) 
      return <div>{postId}</div>
    }
    ```
    

---

- [노션 - Tanstack Router 관련 정리 J052 김연신 (싱)](https://www.notion.so/Tanstack-Router-2e7d2bdba92980949e8fde88501adf71?source=copy_link)