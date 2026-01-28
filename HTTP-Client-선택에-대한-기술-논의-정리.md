# 🧱 HTTP Client 선택에 대한 기획·기술 논의 정리  
### (fetch / axios / ky 비교 및 Streaming 고려)
#### 작성자: J180 이다은 (땅)

---

## 0. 논의 배경

우리 프로젝트는 다음과 같은 처리 흐름을 가진다.

**녹음 → STT 변환 → AI 평가 → 피드백 제공**

이 과정에서 STT 결과나 AI 평가 응답을 사용자에게 **실시간으로 보여주기 위해 Streaming 처리가 필요**하다.  
따라서 HTTP Client를 선택할 때 단순한 CRUD 요청뿐 아니라,

- Streaming 응답 처리 가능 여부
- 음성 파일 업로드 시 진행률 표시 가능 여부

가 중요한 판단 기준이 된다.

이에 따라 `fetch`, `axios`, `ky`를 비교하고,  
프로젝트에 적합한 사용 전략을 정리하였다.

---

## 1. 결론 요약

> **옵션 A**  
> axios 중심으로 사용하고,  
> Streaming이 필요한 부분만 ky(또는 fetch)를 사용한다.

> **옵션 B**  
> ky를 중심으로 사용하고,  
> 업로드 진행률이 필요한 부분만 axios를 사용한다.

fetch/ky는 Streaming을 지원하지만 업로드 진행률을 지원하지 않고,  
axios는 업로드 진행률을 지원하지만 브라우저 환경에서 Streaming 응답을 처리할 수 없다.

따라서 **두 기능을 모두 사용하려면 혼용 전략이 필요**하다.

---

## 2. 라이브러리별 특징 정리

---

### 2.1 axios

#### 장점

- 팀 내 사용 경험이 많아 러닝커브가 거의 없음
- Interceptor가 강력하여 인증, 공통 에러 처리에 유리
- 업로드 / 다운로드 **진행률(Progress)** 추적이 내장되어 있음
- 4xx / 5xx 응답을 자동으로 에러로 throw
- try-catch 기반 에러 처리가 직관적

#### 단점

- 브라우저 환경에서 **Streaming 응답 처리 불가**
  - Node.js 환경에서는 가능
- 번들 크기가 상대적으로 큼 (약 13KB)
- 재시도(retry)는 별도 플러그인 필요 (`axios-retry` 등)

---

### 2.2 ky

`fetch`를 감싼 경량 HTTP Client 라이브러리

#### 장점

- fetch 기반이므로 **Streaming 응답 완벽 지원**
- 재시도(retry) 기능 내장 (exponential backoff 포함)
- 4xx / 5xx 자동 에러 throw
- TypeScript 지원이 매우 우수
  - 예: `.json<User>()`
- 번들 크기가 작음 (약 4KB)

#### 단점

- **업로드 진행률 추적 불가**
  - fetch 자체의 한계
- ESM-only 라이브러리
  - 환경에 따라 설정 이슈 발생 가능
- axios에 비해 레퍼런스가 적음

---

### 2.3 fetch (Native)

브라우저 및 Node.js에 기본 내장된 API

#### 장점

- 의존성 없음
- 번들 크기 증가 없음
- Streaming 네이티브 지원
- 웹 표준 API로 안정적

#### 단점

- 4xx / 5xx를 자동으로 에러로 처리하지 않음
- 재시도, 타임아웃 직접 구현 필요
- 보일러플레이트 코드가 많아짐
  - `response.ok`
  - `response.json()`
  - 에러 분기 처리 등

---

## 3. 핵심 기능 비교표

| 기능 | axios | ky | fetch |
| --- | --- | --- | --- |
| 번들 크기 | ~13KB | ~4KB | 0 |
| Streaming (브라우저) | ❌ | ✅ | ✅ |
| 업로드 진행률 | ✅ | ❌ | ❌ |
| 재시도 내장 | ❌ | ✅ | ❌ |
| Interceptor / Hooks | ✅ | ✅ | ❌ |
| 4xx/5xx 자동 throw | ✅ | ✅ | ❌ |
| TypeScript 지원 | ✅ | ✅ | ✅ |

---

## 4. axios에서 Streaming이 불가능한 이유

axios는 브라우저 환경에서 내부적으로 `XMLHttpRequest(XHR)`를 사용한다.

XHR은 응답이 **완전히 종료된 이후에만 데이터 접근이 가능**하다.  
즉, 응답이 스트리밍으로 전달되더라도 중간 데이터를 처리할 수 없다.

반면 fetch는 `response.body`를 통해 **ReadableStream**을 제공하므로,  
데이터가 도착하는 즉시 처리할 수 있다.

### 실제 사용자 체감 차이

```txt
AI 응답: "안녕하세요 반갑습니다"

[fetch / ky]
100ms → "안녕"
200ms → "안녕하세요"
300ms → "안녕하세요 반갑습니다"
→ 타이핑되듯 점진적으로 표시

[axios]
100ms → 대기
200ms → 대기
300ms → "안녕하세요 반갑습니다"
→ 한 번에 표시
```


---

## 5. 업로드 진행률은 왜 axios에서만 가능한가?

XHR은 `upload.onprogress` 이벤트를 네이티브로 지원한다.  
이를 통해 업로드 진행 상황을 쉽게 추적할 수 있다.

fetch는 이 기능을 제공하지 않기 때문에  
업로드 진행률 UI를 구현하기 어렵다.

### axios 업로드 진행률 예시

```jsx
axios.post('/api/upload', formData, {
  onUploadProgress: (event) => {
    const percent = Math.round((event.loaded * 100) / event.total);
    setProgress(percent);
  }
});
```

## 6. 옵션 A: axios 중심 + Streaming만 ky

대부분의 API 호출은 axios로 처리하고,  
**Streaming 응답이 필요한 일부 구간에서만 ky(또는 fetch)를 사용하는 방식**이다.

이 구조에서는 axios의 강점인 업로드 진행률 관리와 인터셉터 기반 공통 처리를 최대한 활용하고,  
axios가 브라우저 환경에서 지원하지 못하는 Streaming 기능만 ky로 보완한다.

### 구조

```txt
API 호출
├── axios (메인)
│ ├── 일반 CRUD API
│ ├── 음성 파일 업로드 (진행률 표시)
│ └── 인증 / 공통 에러 처리 (Interceptor)
│
└── ky 또는 fetch (Streaming 전용)
├── STT 실시간 결과 수신
└── AI 평가 Streaming 응답 처리
```


### 특징

- 대부분의 코드가 axios 기반이라 팀 내 학습 비용이 낮음
- Streaming 사용 범위가 명확하게 분리됨
- axios의 안정성과 ky의 Streaming 장점을 모두 활용 가능

---

## 7. 옵션 B: ky 중심 + 업로드만 axios

ky를 메인 HTTP Client로 사용하고,  
**업로드 진행률이 필요한 음성 파일 업로드 구간만 axios를 사용하는 방식**이다.

Streaming과 재시도 로직이 필요한 대부분의 API를 ky로 통일할 수 있다는 장점이 있다.

### 구조

```txt
API 호출
├── ky (메인)
│ ├── 일반 CRUD API
│ ├── STT / AI 평가 Streaming 응답
│ └── 인증 / 에러 처리 (Hooks)
│
└── axios (업로드 전용)
└── 음성 파일 업로드 (진행률 표시)
```


### 특징

- Streaming 관련 구현이 자연스러움
- 번들 크기가 비교적 작음
- 업로드 전용으로 axios를 사용하므로 역할이 명확함
- ESM 환경 설정에 대한 고려 필요

---

## 8. 개인적인 판단

> **의견**  
> 두 옵션 모두 합리적이지만, 현재 팀 상황과 프로젝트 특성을 고려했을 때  
> **옵션 A (axios 중심 전략)** 이 조금 더 적합하다고 판단한다.

### 판단 이유

1. 팀원 대부분이 axios에 익숙할 가능성이 높음
2. 문제 발생 시 참고할 수 있는 레퍼런스가 풍부함
3. Streaming이 필요한 영역이 STT / AI 평가 등으로 제한적임
4. ESM 관련 환경 이슈를 피할 수 있음
5. 공통 인증 / 에러 처리 구조를 안정적으로 유지 가능

다만, ky의 간결한 API와 내장된 재시도 로직, 작은 번들 크기가 매력적인 만큼  
향후 Streaming 사용 범위가 넓어질 경우 옵션 B도 충분히 고려할 수 있다.

---

## 9. 최종 비교 요약

| 항목 | 옵션 A (axios 중심) | 옵션 B (ky 중심) |
| --- | --- | --- |
| 메인 HTTP Client | axios | ky |
| 보조 Client | ky / fetch (Streaming) | axios (업로드) |
| 러닝커브 | 낮음 | 약간 있음 |
| 번들 크기 | 상대적으로 큼 | 더 작음 |
| 레퍼런스 | 매우 많음 | 비교적 적음 |
| ESM 이슈 | 없음 | 환경에 따라 발생 가능 |

---

## 10. 결론

이 문서는 특정 라이브러리를 강제하기 위한 것이 아니라,  
**우리 프로젝트의 요구사항(STT, AI 평가, Streaming, 업로드 UX)**을 기준으로  
각 선택지가 가지는 장단점을 명확히 정리한 기록이다.

이를 바탕으로 팀 내 합의를 통해  
- MVP 단계에서는 옵션 A를 선택하거나
- Streaming 비중이 커질 경우 옵션 B로 전환

과 같은 유연한 결정이 가능할 것이다.

---

- [노션 - 땅 노트 - HTTP Client 자료 조사](https://www.notion.so/HTTP-Client-2e8d2bdba92980ac8a91e23d1fc3306b?source=copy_link)