## 1. GitHub GraphQL API Token 보안 문제

### 문제:
GitHub GraphQL API를 프론트엔드에서 직접 호출하면 Personal Access Token이 브라우저 환경에 노출될 수 있어, 클라이언트에서 Token을 직접 사용하는 구조를 적용하기 어려웠다.

### 원인:
프론트엔드의 환경변수는 빌드 과정에서 클라이언트 코드에 포함될 수 있기 때문에, GitHub API 인증에 사용하는 Token을 `VITE_` 환경변수 등으로 관리하면 브라우저에서 노출될 수 있다.

### 해결 과정:
1. 프론트엔드에서 GitHub GraphQL API를 직접 호출하는 대신 별도의 서버를 거치는 구조로 변경하기로 결정했다.
2. 로컬 개발 환경에 Express 서버를 구성하고, GitHub Token은 서버의 환경변수에서만 관리하도록 했다.
3. 프론트엔드는 `/api/github`로 요청하고, Express 서버가 Token을 사용해 GitHub GraphQL API를 호출하도록 구성했다.
4. Vite Proxy를 사용해 개발 환경에서 `/api` 요청을 Express 서버로 전달하도록 구성했다.

### 결과:
GitHub Token을 브라우저에 노출하지 않고 GitHub API를 호출할 수 있는 서버 중계 구조를 구축했다. 또한 추후 Vercel 배포 시에도 Token을 서버 측 환경변수로 관리할 수 있는 기반을 마련했다.

#

## 2. API 서버 구조 리팩터링 및 응답 구조 불일치 문제
### 문제:
기능이 추가되면서 하나의 파일에 GitHub 사용자 조회, Contribution History 조회, 데이터 가공 등의 로직이 함께 들어가 API 서버의 역할이 복잡해졌다.

### 원인:
초기에는 MVP 구현을 위해 하나의 서버 파일에서 여러 기능을 처리했지만, Contribution History 및 통계 계산 등 기능이 추가되면서 기능별 책임을 분리할 필요가 생겼다.

### 해결 과정:
1. 기존 서버 파일의 역할을 분석하고 로직을 분리하여 기능별 모듈로 구조를 변경했다. (Express 서버 진입점, GitHub 사용자 조회, Contribution History 조회, 데이터 가공)
2. 리팩터링 이후 Detail 페이지에서 데이터가 정상적으로 렌더링되지 않는 문제가 발생했다.
3. 서버의 실제 반환값과 프론트엔드가 기대하는 API 응답 구조를 확인했더니, 유저 데이터를 반환하는 `githubUser.ts`에서 기존 `{ data: { user } }` 응답 구조가 유지되지 않았음을 확인했다.
4. 기존 API 응답 계약을 유지하도록 반환 구조를 수정했다.

### 결과:
API 서버의 기능별 책임을 분리하면서 구조를 명확하게 개선했고, 리팩터링 과정에서 발생한 응답 구조 불일치 문제도 수정하였다. 그 결과 Detail 페이지에서 데이터가 정상적으로 렌더링되었다.

#

## 3. GitHub GraphQL API Error Handling

### 문제:
기존의 GitHub API 예외 처리는 존재하지 않는 사용자와 서버 오류를 중심으로 404, 500, 200 정도의 단순한 응답 상태만 구분하고 있었다. 
<br>
하지만 실제 API 응답을 확인하면서 GitHub GraphQL API에서는 HTTP 상태 코드만으로 모든 오류 상황을 구분하기 어렵다는 것을 알게 되었다. 
<br>
또한 GitHub 계정 검색 시 Organization 계정은 개인 계정과 별도로 처리해야 했으며, Rate Limit 초과 상황에 대해 사용자에게 적절한 안내를 제공할 필요가 있었다.

### 원인:
GitHub GraphQL API는 HTTP 상태 코드 외에도, GraphQL 응답의 `errors` 필드와 Rate Limit 관련 응답 헤더를 함께 확인해야 오류 상황을 정확하게 판단할 수 있었다.
<br>특히 GitHub GraphQL API에서는 일부 오류가 HTTP 200 응답과 함께 반환될 수 있으며, Rate Limit 역시 Primary와 Secondary로 구분되어 있어서 서로 다른 방식으로 처리할 필요가 있었다. 
<br>또한 `user(login:)` 조회 결과만으로는 Organization 계정을 명확하게 구분하기 어려워, 별도의 Organization 조회를 통해 계정 유형을 판단할 필요가 있었다.

### 해결 과정:
1. _**API 응답 구조 분석:**_
<br>서버에서 GitHub GraphQL API의 HTTP 응답과 GraphQL `errors` 객체를 직접 확인하여 오류 상황별 응답 구조를 분석했다. 
<br>이를 통해 단순한 HTTP 상태 코드뿐만 아니라 GraphQL 오류 유형, 오류 경로, Rate Limit 관련 응답 헤더 등을 함께 확인해야 한다는 점을 파악했다.

2. _**오류 유형 분류:**_ 
<br>분석한 응답 구조를 기반으로 GitHub API 오류를 다음과 같이 분류했다.
<br>오류 유형에 따라 재시도 가능 여부도 구분하여 필요한 경우에만 Retry 동작을 제공하도록 구성했다.
    * `404` — 존재하지 않는 GitHub 사용자
    * `403` — Secondary Rate Limit 등 Rate Limit 관련 오류
    * `422` — 지원하지 않는 Organization 계정
    * `500` — 서버 또는 예상하지 못한 오류

3. _**Organization 계정 구분:**_
<br>`user(login:)` 조회 결과만으로는 개인 계정과 Organization 계정을 구분하기 어려운 문제를 확인했다. 
<br>이에 Organization 조회를 추가하여 사용자가 존재하지 않는 경우와 Organization 계정인 경우를 구분하고, Organization 계정에는 별도로 지정한 `OrganizationError`를 발생시키도록 서버 로직을 수정했다.

4. _**Rate Limit 처리:**_
<br>GitHub API의 Rate Limit이 하나의 유형으로만 존재하지 않는다는 점을 확인하고 Primary 및 Secondary Rate Limit 상황을 각각 고려하여 처리했다.
    * Primary Rate Limit: 응답 헤더의 `x-ratelimit-remaining` 값을 확인하고, 잔여 요청량이 0인 경우 별도로 지정한 `RateLimitError`를 발생시키도록 구성했다.
    * Secondary Rate Limit: HTTP 403 응답 역시 서버에서 별도의 Rate Limit 오류로 분류하여 클라이언트에서 재시도 가능한 오류로 처리했다.

5. _**클라이언트 예외 처리:**_
<br>서버에서 분류된 오류를 HTTP 상태 코드로 전달하도록 수정하고, React Query 기반의 Detail 페이지에서 오류 유형에 따라 서로 다른 Error UI를 제공하도록 변경했다.
    * Rate Limit → 재시도 가능한 오류
    * Organization → 계정 유형 안내, Retry 미제공
    * 기타 서버/네트워크 오류 → 재시도 제공
    * 존재하지 않는 사용자 → Not Found 페이지

### Error Handling Flow
```
GitHub GraphQL API
              │
              ▼
         HTTP Response
              │
   ┌──────────┴─────────────┐
   │                        │
  200                     !200
   │                        │
   ▼                        ▼
GraphQL errors?         HTTP Status
   │                        │     
   │              ┌─────────┼──────────┐
   │             403       404        500
   │              │         │          │
   │              │         │          └─ Unexpected Error
   │              │         └─── Not Found
   │              └─ Rate Limit
   ▼
GraphQL errors
   │
   ├─ Rate Limit → 403
   │ 
   ├─ User NOT_FOUND
   │    ├─ Organization exists → 422
   │    └─ Organization absent → 404
   │ 
   └─ Other errors → 500
```

### 결과:
GitHub GraphQL API의 다양한 오류 상황을 서버에서 명확하게 분류하고, 오류 유형에 맞는 HTTP 응답과 UI를 제공할 수 있도록 개선했다.
<br>이를 통해 존재하지 않는 사용자, Organization 계정, Rate Limit, 네트워크 및 서버 오류를 구분하여 사용자에게 적절한 안내를 제공할 수 있게 되었다. 
<br>또한 재시도가 의미 있는 오류에 대해서만 Retry 기능을 제공하도록 개선했다.

<br>