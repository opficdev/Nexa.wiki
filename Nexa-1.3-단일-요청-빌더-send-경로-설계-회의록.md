> [!NOTE]
> 이 문서는 Nexa 1.3 공개 요청 흐름의 설계 회의 기록입니다.
> 구현 완료 기록이 아니며, 아래 결정의 코드 반영과 검증은 별도 구현 이슈의 범위입니다.

# Nexa 1.3 단일 요청 빌더 send 경로 설계 회의록

# 설계 상태

- 상태: 구현 전 설계 결정
- 목적: 문자열 path 기반 요청의 기준 흐름을 `NXRequestBuilder` 하나로 정리하는 방향
- 유지 원칙: 기존 endpoint 실행, 요청 구성, 실행 순서, 오류 매핑 및 확장 지점의 동작 보존

# 배경

- 현재 문자열 path 기반 요청은 `NXRequestBuilder`와 `NXTypedRequestBuilder<Response>`의 두 흐름으로 분리된 상태
- `NXRequestBuilder`는 `raw()`와 `preparedURLRequest()` 중심의 타입 없는 요청 구성 담당
- `NXTypedRequestBuilder<Response>`는 `.as(_:)` 또는 `get(_:as:)` 등의 HTTP method overload를 통한 응답 디코딩 담당
- 같은 요청 modifier와 실행 기반을 두 builder가 나누어 가지므로, 응답 타입 지정 시점과 builder 선택이 먼저 필요한 구조
- Nexa의 최초 설계 방향인 `send()` 단일 실행 지점을 다시 기준 흐름으로 삼기 위한 재구성 필요

# 결정 사항

## 기준 요청 흐름

문자열 path 기반 요청은 모두 `NXRequestBuilder`에서 시작하고, 응답 수신 방식은 `send()`의 반환 문맥 또는 `send(as:)`로 결정하는 구조.

```swift
let response = try await client
	.get("/users")
	.send()
```

타입 문맥이 없는 `send()`는 `NXRawResponse` 반환 경로.

```swift
let user: User = try await client
	.get("/users/42")
	.send()
```

반환 타입 문맥이 있는 `send()`는 해당 `Decodable` 타입 디코딩 경로.

```swift
let user = try await client
	.get("/users/42")
	.send(as: User.self)
```

`send(as:)`는 응답 타입을 호출 위치에서 명시하는 디코딩 경로.

- `NXRequestBuilder`를 문자열 path 기반 공개 요청의 기준 builder로 설정
- `send()`를 요청 실행의 기준 진입점으로 설정
- `preparedURLRequest()`는 실행 전 요청 확인 용도로 유지
- 요청 modifier의 값 의미론과 체이닝 방식 유지

## 사용 중단 예정 API

| 대상 | 대체 경로 | 처리 방침 |
| --- | --- | --- |
| `raw()` | 타입 문맥이 없는 `send()` | 사용 중단 예정 |
| `as(_:)` | `send(as:)` 또는 문맥 기반 `send()` | 사용 중단 예정 |
| `get(_:as:)`, `post(_:as:)`, `put(_:as:)`, `patch(_:as:)`, `delete(_:as:)` | `get/post/put/patch/delete` 후 `send(as:)` 또는 문맥 기반 `send()` | 사용 중단 예정 |

- 사용 중단 표시는 기존 호출부의 단계적 이전을 위한 호환성 수단
- 대체 경로는 새로운 builder를 추가하지 않고 동일한 `NXRequestBuilder` 체인에서 완결하는 방식

## `NXTypedRequestBuilder` 유지 결정

`NXTypedRequestBuilder<Response>` 타입 자체는 사용 중단 대상이 아님.

- `NXEndpoint.configure(_:)`가 `NXTypedRequestBuilder<Response>`를 매개변수와 반환값으로 사용하는 공개 호환성 경계
- 기존 `NXEndpoint` 구현체의 `configure(_:)` 시그니처 보존 필요
- `client.request(_:)`, `client.send(_:)`를 통한 endpoint 기반 요청 흐름 보존 필요
- 문자열 path 기반 요청의 기준 흐름 변경과 endpoint 공개 계약 변경을 분리하기 위한 결정

# 대안 검토

## 두 builder 구조 유지

- 장점: 기존 공개 API 변경 최소화
- 제외 사유: 문자열 path 기반 요청에서 타입 지정 방식과 builder 선택 방식이 계속 분산되는 문제

## `NXTypedRequestBuilder` 타입까지 사용 중단

- 장점: 공개 요청 builder의 표면적 단순화
- 제외 사유: `NXEndpoint.configure(_:)` 시그니처 변경에 따른 기존 endpoint 구현체의 호환성 훼손

## `send(as:)`만 제공

- 장점: 응답 타입 지정 위치의 일관성
- 제외 사유: 반환 타입 문맥이 충분한 호출부에서 문맥 기반 `send()`를 사용할 수 있는 Swift의 타입 추론 이점 손실

# 실행 흐름 보존

```text
NXAPIClient
	→ NXRequestBuilder
	→ query/header/authorized/retry/validate/intercept 등의 요청 구성
	→ send()
	→ 요청 조립
	→ retry, auth, 공통 interceptor, 요청 범위 interceptor, logger, cache interceptor 구성
	→ NXHTTPTransport 전송
	→ 응답 검증
	→ NXRawResponse 반환 또는 Decodable 디코딩
```

- 요청 조립, interceptor 실행, `NXHTTPTransport` 전송, 응답 검증, 응답 디코딩 순서 보존
- `NXRetryInterceptor`, `NXAuthInterceptor`, 공통 interceptor, 요청 범위 interceptor, logger, cache interceptor의 구성 순서 보존
- `NXHTTPTransport` 대체를 통한 테스트용 transport 주입 가능성 보존
- retry, 인증 토큰 처리, cache 적용 조건, validation, 디코딩, `NXError` 매핑 및 로그 이벤트 순서 보존
- endpoint 기반 요청은 기존 `NXEndpoint.configure(_:)`와 `NXTypedRequestBuilder<Response>` 흐름을 유지하여 동일한 실행 기반 사용

# 호환성 규칙

- 기존 `NXEndpoint` 구현체의 수정 요구 없음
- 기존 `NXHTTPTransport`, `NXHTTPInterceptor`, `NXAuthTokenProvider`, `NXLogger` 확장 지점의 시그니처 변경 없음
- 기존 요청 modifier의 이름, 기본값, 조립 결과 및 실행 순서 변경 없음
- 사용 중단 예정 API는 즉시 삭제하지 않고 대체 경로 안내와 함께 유지
- `NXTypedRequestBuilder<Response>`는 endpoint 호환성 경계로 유지

# 범위 제외

- 빈 응답 본문 처리 방식 결정
- `204 No Content`의 `Void` 또는 별도 빈 응답 타입 지원
- 빈 `Data` 디코딩 실패의 오류 정책 변경
- cache 무효화 정책 변경
- retry 정책, 인증 정책, interceptor 실행 순서 변경
- Swift Package target, 의존성, App 또는 Simulator 관련 변경

# 검증 요구 사항

구현 이슈에서는 아래 항목의 테스트와 검증 필요.

- 타입 문맥이 없는 `send()`가 `NXRawResponse`를 반환하는지 확인
- 반환 타입 문맥이 있는 `send()`가 해당 `Decodable` 타입으로 디코딩하는지 확인
- `send(as:)`가 명시한 응답 타입으로 디코딩하는지 확인
- `raw()`, `as(_:)`, 응답 타입 매개변수가 있는 HTTP method overload의 사용 중단 표시와 대체 경로 확인
- 기존 `NXEndpoint.configure(_:)` 구현체가 변경 없이 컴파일되는지 확인
- endpoint 기반 `client.request(_:)`, `client.send(_:)`의 응답 타입과 실행 결과 보존 확인
- `NXHTTPTransport` 대체, retry, 인증, cache, validation, interceptor, 오류 매핑, 디코딩 순서 회귀 확인
- 공개 API 변경에 대한 DocC, `README.md`, `README.ko.md` 검토와 공개 테스트 추가
- `swift build`, `swift test`, 변경 파일 SwiftLint 검증

# 후속 구현 이슈 범위

- `NXRequestBuilder`의 `send()` overload와 `send(as:)` 추가
- 기존 `raw()`, `as(_:)`, 응답 타입 매개변수가 있는 HTTP method overload의 사용 중단 표시
- `NXTypedRequestBuilder<Response>`와 `NXEndpoint.configure(_:)` 공개 호환성 유지
- 요청 실행 경로 단일화와 중복 구현 제거
- 공개 API 문서, README, DocC, 회귀 테스트 갱신
- 빈 응답 본문 처리 방식은 별도 이슈에서 결정
