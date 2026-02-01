# 🚀 Prisma 입문 가이드
#### 작성자: J174 윤혜정 (헷)

## Prisma 입문 가이드

Prisma는 기존 ORM(TypeORM, Sequelize 등)보다 더 **직관적인 데이터 모델링**과 **강력한 타입 안정성**을 제공하는 차세대 ORM입니다. 이 문서는 Prisma의 설정부터 실제 비즈니스 로직 적용까지의 과정을 단계별로 안내합니다.

---

## 1. Prisma의 핵심 컨셉

Prisma는 크게 세 가지 구성 요소로 이루어져 있습니다.

- **Prisma Schema**: 데이터 모델과 DB 연결 설정을 정의하는 중심 파일 (`schema.prisma`)
- **Prisma Client**: 스키마에 정의된 모델에 따라 자동 생성되는 **Type-safe**한 쿼리 빌더
- **Prisma Migrate**: 선언적 스키마 정의를 실제 DB 테이블로 변환하는 마이그레이션 도구

---

## 2. 환경 설정 및 설치

프로젝트에 Prisma를 이식하는 첫 번째 단계입니다.

### 팩키지 설치 및 초기화

```Bash

`# 1. Prisma Client 설치
$ npm install @prisma/client

# 2. Prisma CLI 초기화 (prisma 폴더 및 .env 파일 생성)
$ npx prisma init`
```

### 데이터베이스 연결 (`.env`)

`.env` 파일에 사용 중인 DB의 접속 정보를 입력합니다.

코드 스니펫

`DATABASE_URL="mysql://USERNAME:PASSWORD@HOST:PORT/DBNAME"`

---

## 3. 데이터 모델링 (Schema 작성)

`prisma/schema.prisma` 파일에서 테이블 구조와 관계를 정의합니다. Prisma의 특징은 `@map`을 통해 코드상의 필드명과 DB상의 컬럼명을 분리할 수 있다는 점입니다.

[Database schema entity relationship diagram 이미지](https://encrypted-tbn3.gstatic.com/licensed-image?q=tbn:ANd9GcSv3joPJ16eFfxsGWcFuflNDFA1VcE9nMBQ8WJgyAQi26akPOBBJ5PlaspQNIqWNOVMdbpm5uT479qm75CeomST_G88-3_3aNj_wUgoKkKFlUDPP24)

Shutterstock

코드 스니펫
```prisma
`// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "mysql"
  url      = env("DATABASE_URL")
}

model User {
  id        Int      @id @default(autoincrement()) @map("user_id")
  email     String   @unique
  password  String
  name      String
  createdAt DateTime @default(now()) @map("created_at")
  posts     Post[]   // 1:N 관계
}

model Post {
  id        Int       @id @default(autoincrement()) @map("post_id")
  title     String
  content   String
  published Boolean
  authorId  Int       @map("author_id")
  author    User      @relation(fields: [authorId], references: [id], onDelete: Cascade)
  createdAt DateTime  @default(now()) @map("created_at")
  comments  Comment[]
}

model Comment {
  id        Int      @id @default(autoincrement()) @map("comment_id")
  content   String
  postId    Int      @map("post_id")
  post      Post     @relation(fields: [postId], references: [id], onDelete: Cascade)
  createdAt DateTime @default(now()) @map("created_at")
}`
```
> 💡 팁: 스키마를 수정했다면 반드시 npx prisma generate를 실행하세요. 이 명령어가 node_modules 안에 현재 스키마에 최적화된 타입을 생성해 줍니다.
> 

---

## 4. Prisma Client 활용법

Prisma는 싱글톤 패턴으로 인스턴스를 관리하는 것이 권장됩니다.

### Prisma 인스턴스 설정

TypeScript

`// prisma/context.ts
import { PrismaClient } from "@prisma/client";

const prisma = new PrismaClient();
export default prisma;`

### 실무 예시 1: 유저 생성 (Create & Validation)

`findFirst`로 중복을 체크하고 `create`로 데이터를 삽입하는 흐름입니다.

```TypeScript

`export class UserService {
  public async createUser(createUserDto: CreateUserDto): Promise<User> {
    // 1. 중복 유저 체크
    const existingUser = await prisma.user.findFirst({
      where: { email: createUserDto.email },
    });

    if (existingUser) {
      throw new Error("이미 가입된 이메일입니다.");
    }

    // 2. 유저 생성
    return await prisma.user.create({
      data: {
        email: createUserDto.email,
        password: createUserDto.password,
        name: createUserDto.name,
      },
    });
  }
}`
```
### 실무 예시 2: 복합 조건 조회 및 Relation (Read & Include)

`include` 옵션을 사용하면 복잡한 Join 쿼리 없이도 연관된 데이터를 함께 가져올 수 있습니다.

```TypeScript

`export class PostService {
  public async getPostsByUser(name: string) {
    return await prisma.post.findMany({
      where: {
        AND: [
          { author: { name: name } }, // 관계 필터를 통한 유저 검색
          { published: true }
        ],
        title: { contains: "graphql" }, // SQL의 LIKE %graphql%과 동일
      },
      include: {
        comments: true, // 연관된 댓글 데이터 포함 (Eager Loading)
      },
    });
  }
}`
```
---

## 5. 요약 및 기존 ORM과의 차이점

| **특징** | **TypeORM** | **Prisma** |
| --- | --- | --- |
| **접근 방식** | Class/Decorator 기반 (OOP) | Schema DSL 기반 (Functional) |
| **타입 안정성** | 개발자가 직접 정의 필요 | 스키마 기반 자동 생성 (강력함) |
| **쿼리 스타일** | SQL에 가까운 QueryBuilder | 프로그래밍 객체 조작 방식 |
| **마이그레이션** | 수동 제어 요소가 많음 | 자동화 및 선언적 관리 |

### 🏁 마치며

Prisma는 SQL 문법의 복잡함을 추상화하면서도, 개발자가 실수하지 않도록 **타입 자동완성**을 통해 가이드를 제공합니다. 처음에는 `schema.prisma` 문법이 낯설 수 있지만, 한 번 익숙해지면 생산성이 비약적으로 상승하는 것을 경험하실 수 있을 것입니다.

---
- [노션 - Prisma J174 윤혜정 (햇)](https://www.notion.so/Prisma-2e6d2bdba92980c7a22eef0a075192b8?source=copy_link)
