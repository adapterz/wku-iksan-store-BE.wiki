# API 설계

> 2026-09-04: 리뷰 연동과 관련된 기존 상품·주문·선물·브랜드 명세를 develop `4c58115` 기준으로 정리했습니다. **12장은 구현 예정인 리뷰 API 설계이며 현재 제공되는 API가 아닙니다.** 운영 배포 상태는 [운영 배포·마이그레이션 이슈 #87](https://github.com/adapterz/wku-iksan-store-BE/issues/87)에서 별도로 확인합니다.

**개정 이력**
- 2026-07-24: [이슈 #7](https://github.com/adapterz/wku-iksan-store-BE/issues/7) 검토 반영 (찜 상태 처리 기준 / FK 타입 / 검색 바인딩 / 입력 검증 / 카테고리 스키마)
- 2026-07-24: [회원가입 검증 및 보안 규칙 강화](회원가입-검증-및-보안-규칙-강화) 반영 (회원가입 비밀번호 검증 / 로그인 호환성 / 오류 코드)
- 2026-07-27: 실제 코드 기준 선물 조회 응답 필드 반영 (`brand`, `usedAt`, `isSelfGift`)
- 2026-07-27: 친구 선물의 본인 수신자 예외 정책 반영 (`400 CANNOT_GIFT_TO_SELF`, [BE PR #11](https://github.com/adapterz/wku-iksan-store-BE/pull/11) 머지 완료)

## 0. 설계 원칙
- URL: `/api/{리소스 복수형}`, 하위 자원 `/:id`, 액션 `/:id/action`
- 응답 포맷: `{ status, code, message, data, meta? }` (메타데이터가 필요할 때만 `meta` 포함)
- 인증: `express-session` 쿠키 + `requireLogin` 미들웨어 (미인증 시 401 UNAUTHORIZED)
- 필드 매핑: DB snake_case → 응답 camelCase
- 에러코드 네이밍: `REQUIRED_*`, `INVALID_*`, `CANNOT_*`, `*_TOO_SHORT`, `*_TOO_LONG`, `*_NOT_FOUND`, `*_ALREADY_*`, `COMMON_PASSWORD`, `FORBIDDEN_NOT_OWNER`, `INTERNAL_SERVER_ERROR`
- 페이지네이션: 기존 기본 목록은 유지합니다. 지속적으로 데이터가 증가하는 **리뷰 목록에는 page/limit 페이지네이션을 도입할 예정**입니다(12장).
- 사용자 입력값(검색어, id 등)은 SQL 문자열에 직접 결합하지 않고 항상 파라미터 바인딩 사용
---

## 1. 인증

### 1-1. 회원가입

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| POST | `/api/auth/signup` | `email: String, password: String, nickname: String` | 필수: email, password, nickname. 비밀번호는 8~15자, 공백·탭·줄바꿈 사용 불가, 흔하거나 추측하기 쉬운 값 사용 불가 |

> 이메일은 문자열 타입을 확인한 뒤 앞뒤 공백을 제거하고 소문자로 통일합니다. 중간 공백과 잘못된 형식은 허용하지 않으며 최대 255자까지 입력할 수 있습니다.
> 회원가입 비밀번호는 입력값을 임의로 변경하지 않습니다. 검증을 통과한 원본 비밀번호만 bcrypt로 해시하여 저장합니다.
> 닉네임은 2~8자의 한글·영문·숫자만 허용하며 공백과 특수문자는 사용할 수 없습니다. 입력한 원본 표기는 유지하되 영문 대소문자를 구분하지 않고 중복 처리합니다.

| Response status | data |
| --- | --- |
| 201 | `{ "status":201, "code":"SIGNUP_SUCCESS", "message":null, "data":{ "userId":1, "email":"test@test.kr", "nickname":"테스트777", "createdAt":"2026-07-03T09:59:50.000Z" } }` |
| 400 | `{ "status":400, "code":"REQUIRED_EMAIL", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"INVALID_EMAIL_TYPE", "message":null, "data":null }` (문자열이 아닌 값) |
| 400 | `{ "status":400, "code":"INVALID_EMAIL_FORMAT", "message":null, "data":null }` (이메일 형식 또는 중간 공백 오류) |
| 400 | `{ "status":400, "code":"EMAIL_TOO_LONG", "message":null, "data":null }` (255자 초과) |
| 400 | `{ "status":400, "code":"REQUIRED_PASSWORD", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"INVALID_PASSWORD_TYPE", "message":null, "data":null }` (문자열이 아닌 값) |
| 400 | `{ "status":400, "code":"INVALID_PASSWORD_FORMAT", "message":null, "data":null }` (공백·탭·줄바꿈 포함) |
| 400 | `{ "status":400, "code":"PASSWORD_TOO_SHORT", "message":null, "data":null }` (8자 미만) |
| 400 | `{ "status":400, "code":"PASSWORD_TOO_LONG", "message":null, "data":null }` (15자 초과) |
| 400 | `{ "status":400, "code":"COMMON_PASSWORD", "message":null, "data":null }` (흔하거나 추측하기 쉬운 비밀번호) |
| 400 | `{ "status":400, "code":"REQUIRED_NICKNAME", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"INVALID_NICKNAME_TYPE", "message":null, "data":null }` (문자열이 아닌 값) |
| 400 | `{ "status":400, "code":"INVALID_NICKNAME_FORMAT", "message":null, "data":null }` (공백·특수문자 등 허용되지 않은 문자 포함) |
| 400 | `{ "status":400, "code":"NICKNAME_TOO_SHORT", "message":null, "data":null }` (2자 미만) |
| 400 | `{ "status":400, "code":"NICKNAME_TOO_LONG", "message":null, "data":null }` (8자 초과) |
| 409 | `{ "status":409, "code":"EMAIL_ALREADY_EXISTS", "message":null, "data":null }` |
| 409 | `{ "status":409, "code":"NICKNAME_ALREADY_EXISTS", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

### 1-2. 로그인

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| POST | `/api/auth/login` | `email: String, password: String` | 필수: email, password. 이메일은 회원가입과 동일하게 정규화·검증하고, 비밀번호는 필수값·문자열 타입만 확인 후 원문을 bcrypt.compare()로 비교(형식 검증은 기존 사용자 호환을 위해 생략) |

> 로그인 이메일은 앞뒤 공백 제거와 소문자 통일 후 형식·길이를 검사합니다. 비밀번호는 필수값과 문자열 타입만 확인한 뒤 원문을 `bcrypt.compare()`에 전달합니다. 이메일 미존재와 비밀번호 불일치는 모두 `INVALID_EMAIL_OR_PASSWORD`로 통일합니다.

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"LOGIN_SUCCESS", "message":null, "data":{ "userId":1, "email":"test@test.kr", "nickname":"테스트777" } }` |
| 400 | `{ "status":400, "code":"REQUIRED_EMAIL", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"INVALID_EMAIL_TYPE", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"INVALID_EMAIL_FORMAT", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"EMAIL_TOO_LONG", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"REQUIRED_PASSWORD", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"INVALID_PASSWORD_TYPE", "message":null, "data":null }` |
| 401 | `{ "status":401, "code":"INVALID_EMAIL_OR_PASSWORD", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

### 1-3. 로그아웃

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| POST | `/api/auth/logout` | - | 세션 종료, 인증 필요 |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"LOGOUT_SUCCESS", "message":null, "data":null }` |
| 401 | `{ "status":401, "code":"UNAUTHORIZED", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

### 1-4. 로그인 상태 확인

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | `/api/auth/me` | - | 세션 유효성 확인 |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"SESSION_VALID", "message":null, "data":{ "userId":1, "email":"test@test.kr", "nickname":"테스트777" } }` |
| 401 | `{ "status":401, "code":"UNAUTHORIZED", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

---

## 2. 유저

### 2-1. 유저 검색

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | `/api/users/search?nickname={nickname}` | - | 인증 필요, 받는 사람 검색. 닉네임은 회원가입과 동일하게 2~8자의 한글·영문·숫자만 허용하고 공백·특수문자는 거부 |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"USER_SEARCH_SUCCESS", "message":null, "data":{ "userId":2, "nickname":"친구닉네임" } }` |
| 400 | `{ "status":400, "code":"REQUIRED_NICKNAME", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"INVALID_NICKNAME_TYPE", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"INVALID_NICKNAME_FORMAT", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"NICKNAME_TOO_SHORT", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"NICKNAME_TOO_LONG", "message":null, "data":null }` |
| 401 | `{ "status":401, "code":"UNAUTHORIZED", "message":null, "data":null }` |
| 404 | `{ "status":404, "code":"USER_NOT_FOUND", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

---

## 3. 상품 (검색 · 카테고리 필터)

### 3-1. 상품 목록 조회 / 검색 / 카테고리 필터

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | `/api/products?keyword={keyword}&categoryId={categoryId}&brand={brand}` | - | 인증 불필요. `keyword`(선택): 상품명(name)+브랜드명(brand) LIKE 검색, 미전달 시 전체 조회. `categoryId`(선택): 카테고리 정확 일치 필터(양의 정수). `brand`(선택, M4): 브랜드명 **정확 일치** 필터(LIKE 아님). 세 파라미터는 함께 사용 시 AND 조건 |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"PRODUCT_LIST_SUCCESS", "message":null, "data":[ { "id":1, "name":"익산역 아메리카노 교환권", "brand":"익산역점", "price":4500, "thumbnailUrl":"https://.../p1.jpg", "categoryId":1, "categoryName":"음료" } ] }` |
| 400 | `{ "status":400, "code":"INVALID_KEYWORD", "message":null, "data":null }` (keyword가 공백/빈 문자열만 존재) |
| 400 | `{ "status":400, "code":"INVALID_CATEGORY_ID", "message":null, "data":null }` (categoryId가 양의 정수가 아닌 경우) |
| 400 | `{ "status":400, "code":"INVALID_BRAND", "message":null, "data":null }` (brand가 빈 문자열이거나 255자 초과, M4) |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

> **검색 조건 및 파라미터 바인딩**: 사용자 입력을 SQL 문자열에 직접 결합하지 않고 `?` 바인딩으로 처리합니다. `keyword`는 공백을 기준으로 검색 단어를 나누며, 각 단어가 상품명(`name`) 또는 브랜드명(`brand`) 중 한 곳에는 모두 포함되어야 합니다. 예를 들어 `익산 커피`는 아래처럼 단어별 조건을 `AND`로 연결합니다.
> ```sql
> WHERE (p.name LIKE ? ESCAPE '!' OR p.brand LIKE ? ESCAPE '!')
>   AND (p.name LIKE ? ESCAPE '!' OR p.brand LIKE ? ESCAPE '!')
>   AND p.category_id = ?
> ```
> 각 검색 단어의 바인딩 값은 `%검색어%` 형태이며, `%`, `_`, 이스케이프 문자는 일반 문자로 검색되도록 바인딩 전에 이스케이프합니다. `keyword`/`categoryId`/`brand`의 존재 여부에 따라 조건절과 파라미터를 동적으로 구성합니다.
>
> **관련도 정렬**: 검색 결과는 전체 검색 문구를 기준으로 `상품명 정확 일치 → 브랜드명 정확 일치 → 상품명 시작 일치 → 브랜드명 시작 일치 → 상품명 포함 → 브랜드명 포함` 순으로 정렬합니다. 다중 단어 검색은 이 순서에 더해 각 단어의 관련도 점수 합계가 높은 결과를 먼저 표시하고, 관련도가 같으면 `p.id ASC`로 정렬합니다.
> ```sql
> ORDER BY CASE
>   WHEN p.name = ? THEN 1
>   WHEN p.brand = ? THEN 2
>   WHEN p.name LIKE ? ESCAPE '!' THEN 3
>   WHEN p.brand LIKE ? ESCAPE '!' THEN 4
>   WHEN p.name LIKE ? ESCAPE '!' THEN 5
>   WHEN p.brand LIKE ? ESCAPE '!' THEN 6
>   ELSE 7
> END ASC,
> /* 다중 단어인 경우 단어별 CASE 점수 합계를 추가로 비교 */
> p.id ASC
> ```
> `keyword`는 trim 후 최대 100자까지 허용합니다(초과 시 `400 INVALID_KEYWORD`). 검색 결과가 없거나, categoryId가 유효한 양의 정수이지만 해당 카테고리에 속한 상품이 없는 경우, 또는 그런 categoryId 자체가 categories 테이블에 존재하지 않는 경우에도(카테고리 존재 여부는 별도로 검증하지 않음) 에러가 아닌 200 / data: []로 응답합니다.
> keyword 검색은 대소문자를 구분하지 않습니다(products 테이블 collation utf8mb4_0900_ai_ci 기준). 초성 검색은 지원 범위 밖입니다.
> 목록 응답에는 `isWished`를 포함하지 않습니다 (3-2 하단 "찜 여부 처리 기준" 참고).
> **(M4)** `brand` 필터는 `WHERE p.brand = ?`로 완전 일치 비교합니다(LIKE 아님). 브랜드 후보 목록은 10-1 `GET /api/brands`로 먼저 조회한 뒤, 그 값 그대로 `brand` 파라미터에 넘기는 흐름을 전제로 합니다.

### 3-2. 상품 상세 조회

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | `/api/products/:id` | - | params: productId(양의 정수) |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"PRODUCT_DETAIL_SUCCESS", "message":null, "data":{ "id":1, "name":"익산역 아메리카노 교환권", "brand":"익산역점", "price":4500, "thumbnailUrl":"https://.../p1.jpg", "description":"...", "descriptionImageUrl":null, "validPeriod":"샘플 유효기간 안내", "usageMethod":"샘플 사용 방법", "exchangeLocation":"샘플 교환처", "caution":"샘플 주의사항", "categoryId":1, "categoryName":"음료" } }` |
| 400 | `{ "status":400, "code":"INVALID_PRODUCT_ID", "message":null, "data":null }` (productId가 양의 정수가 아닌 경우) |
| 404 | `{ "status":404, "code":"PRODUCT_NOT_FOUND", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

> **찜 여부(`isWished`) 처리 기준**: `isWished`는 상품 자체의 정보가 아니라 로그인 사용자마다 달라지는 상태이므로, 상품 목록(3-1)·상세(3-2) 응답 **어디에도 포함하지 않습니다**.
> FE는 상품 정보와 `GET /api/wishlists`(5-3)로 조회한 찜 목록을 상품 ID 기준으로 조합해서 화면에 표시합니다.
> 상품 목록은 [FE PR #5](https://github.com/adapterz/wku-iksan-store-FE/pull/5)에서 `sessionStorage`에 5분간 캐시되므로, 사용자별 상태를 목록/상세 응답에 직접 포함하면 로그인 전환이나 찜 등록·해제 이후에도 캐시에 옛 찜 상태가 남는 문제가 발생합니다. 찜 등록·해제 시에는 해당 상품 아이콘만 즉시 갱신하고, 상품 목록 캐시 자체는 그대로 유지합니다.

---

## 4. 카테고리

### 4-1. 카테고리 목록 조회

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | `/api/categories` | - | 인증 불필요 |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"CATEGORY_LIST_SUCCESS", "message":null, "data":[ { "id":1, "name":"음료" }, { "id":2, "name":"베이커리" }, { "id":3, "name":"도시락" } ] }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

> flat 구조(단일 depth), 상위/하위 분류 없음. 카테고리별 상품 조회는 3-1의 `categoryId` 쿼리로 처리. 정렬은 `id` 오름차순(`ORDER BY id ASC`)으로 고정합니다.

---

## 5. 찜

### 5-1. 찜 등록

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| POST | `/api/wishlists` | `productId: Number` | 인증 필요, 필수: productId(양의 정수) |

| Response status | data |
| --- | --- |
| 201 | `{ "status":201, "code":"WISHLIST_CREATE_SUCCESS", "message":null, "data":{ "wishlistId":10, "productId":1, "createdAt":"2026-07-23T10:00:00Z" } }` |
| 400 | `{ "status":400, "code":"REQUIRED_PRODUCT_ID", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"INVALID_PRODUCT_ID", "message":null, "data":null }` (productId가 양의 정수가 아닌 경우) |
| 401 | `{ "status":401, "code":"UNAUTHORIZED", "message":null, "data":null }` |
| 404 | `{ "status":404, "code":"PRODUCT_NOT_FOUND", "message":null, "data":null }` |
| 409 | `{ "status":409, "code":"PRODUCT_ALREADY_WISHED", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

> 동시 요청으로 `wishlists (user_id, product_id)` UNIQUE 제약이 위반되는 경우에도 500이 아닌 `409 PRODUCT_ALREADY_WISHED`로 변환해서 응답합니다.

### 5-2. 찜 해제

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| DELETE | `/api/wishlists/:productId` | - | 인증 필요, params: productId(양의 정수), 본인 찜만 해제 가능 |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"WISHLIST_REMOVE_SUCCESS", "message":null, "data":{ "productId":1 } }` (이미 해제된 찜을 다시 요청해도 200, 멱등 처리)|
| 400 | `{ "status":400, "code":"INVALID_PRODUCT_ID", "message":null, "data":null }` |
| 401 | `{ "status":401, "code":"UNAUTHORIZED", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

### 5-3. 내 찜 목록 조회

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | `/api/wishlists` | - | 인증 필요, 본인 것만 조회, `createdAt` DESC 정렬 |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"WISHLIST_LIST_SUCCESS", "message":null, "data":[ { "wishlistId":10, "product":{ "id":1, "name":"익산역 아메리카노 교환권", "brand":"익산역점", "price":4500, "thumbnailUrl":"https://.../p1.jpg", "categoryId":1, "categoryName":"음료" }, "createdAt":"2026-07-23T10:00:00Z" } ] }` |
| 401 | `{ "status":401, "code":"UNAUTHORIZED", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

---

## 6. 주문

### 6-1. 주문 생성

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| POST | `/api/orders` | `productId: Number, message: String, isSelfGift: Boolean, receiverId: Number` | 인증 필요, 필수: productId, isSelfGift / isSelfGift가 false일 경우 receiverId 필수 (receiverId는 GET /api/users/search로 사전 조회) |

- `isSelfGift: true` → 주문자(로그인 유저) 본인이 선물함 소유자가 됨. `receiverId` 무시.
- `isSelfGift: false` → `receiverId`로 지정된 유저가 선물함 소유자가 됨.
- `isSelfGift: false`인데 `receiverId`가 로그인 사용자 본인의 ID와 같으면 친구 선물 요청으로 처리하지 않고 `400 CANNOT_GIFT_TO_SELF`를 반환.

| Response status | data |
| --- | --- |
| 201 | `{ "status":201, "code":"ORDER_CREATE_SUCCESS", "message":null, "data":{ "orderId":101, "giftId":55 } }` |
| 400 | `{ "status":400, "code":"REQUIRED_PRODUCT_ID", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"REQUIRED_IS_SELF_GIFT", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"REQUIRED_RECEIVER_ID", "message":null, "data":null }` (isSelfGift가 false인데 receiverId 누락 시) |
| 400 | `{ "status":400, "code":"CANNOT_GIFT_TO_SELF", "message":null, "data":null }` (친구 선물에서 receiverId가 로그인 사용자 본인일 때) |
| 401 | `{ "status":401, "code":"UNAUTHORIZED", "message":null, "data":null }` |
| 404 | `{ "status":404, "code":"PRODUCT_NOT_FOUND", "message":null, "data":null }` |
| 404 | `{ "status":404, "code":"RECEIVER_NOT_FOUND", "message":null, "data":null }` (receiverId에 해당하는 유저가 없을 시) |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

### 6-2. 주문 상세 조회

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | `/api/orders/:id` | - | 인증 필요, params: orderId, 주문자 본인만 조회 가능 |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"ORDER_DETAIL_SUCCESS", "message":null, "data":{ "orderId":101, "product":{ "id":1, "name":"익산역 아메리카노 교환권", "brand":"익산역점", "thumbnailUrl":"https://.../p1.jpg" }, "totalPrice":4500, "message":"나는 내가 챙긴다! 소중한 나에게 주는 선물", "isSelfGift":false, "receiver":{ "userId":2, "nickname":"친구닉네임" }, "paymentStatus":"paid", "giftId":55, "createdAt":"2026-07-03T10:00:00Z" } }` |
| 401 | `{ "status":401, "code":"UNAUTHORIZED", "message":null, "data":null }` |
| 403 | `{ "status":403, "code":"FORBIDDEN_NOT_OWNER", "message":null, "data":null }` |
| 404 | `{ "status":404, "code":"ORDER_NOT_FOUND", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

> `receiver.nickname`은 현재 회원 닉네임이 아닌 주문 당시 `receiver_nickname_snapshot`을 반환합니다. 수신자 탈퇴 후에는 `receiver.userId`가 `null`이어도 객체와 당시 닉네임은 유지합니다. 주문 상세는 주문자 본인만 조회 가능합니다.
> `paymentStatus`는 항상 `paid`로 반환됩니다.

---

## 7. 선물함 / 바코드

> 현재 `senderNickname`과 `sender.nickname`은 주문 당시 발신자 닉네임 스냅샷을 사용합니다. 발신자 탈퇴 후 상세의 `sender.userId`는 `null`일 수 있지만 수신자의 선물 조회는 유지합니다.
> **리뷰 연동 예정:** 목록·상세에 `productId`, `canReview`, `reviewId`를 추가합니다(12-4). 아래 예시는 현재 응답이며 예정 필드가 아직 제공된다는 의미는 아닙니다.

### 7-1. 받은 선물 조회

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | `/api/gifts?status=unused\|used` | - | 인증 필요, query: status, **receiverId 기준**으로 조회 (본인이 받은 선물만), status는 선택 사항이며, 값이 없으면 받은 선물 전체를 반환 |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"GIFT_LIST_SUCCESS", "message":null, "data":[ { "giftId":55, "productName":"익산역 아메리카노 교환권", "thumbnailUrl":"https://.../p1.jpg", "brand":"익산역점", "status":"unused", "senderNickname":"보낸사람닉네임", "isSelfGift":false, "createdAt":"2026-07-03T10:00:00Z", "usedAt":null } ] }` |
| 401 | `{ "status":401, "code":"UNAUTHORIZED", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

### 7-2. 선물 바코드 상세 조회

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | `/api/gifts/:id` | - | 인증 필요, params: giftId, **소유자(receiverId)만** 조회 가능 |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"GIFT_DETAIL_SUCCESS", "message":null, "data":{ "giftId":55, "productName":"익산역 아메리카노 교환권", "thumbnailUrl":"https://.../p1.jpg", "barcode":"880123456789", "status":"unused", "usedAt":null, "isSelfGift":false, "sender":{ "userId":1, "nickname":"보낸사람닉네임" }, "message":"소중한 나에게 주는 선물입니다" } }` |
| 401 | `{ "status":401, "code":"UNAUTHORIZED", "message":null, "data":null }` |
| 403 | `{ "status":403, "code":"FORBIDDEN_NOT_OWNER", "message":null, "data":null }` |
| 404 | `{ "status":404, "code":"GIFT_NOT_FOUND", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

> 바코드는 `barcode` 문자열 하나만 응답에 포함되며, 프론트엔드에서 JsBarcode 등의 라이브러리로 이 값을 렌더링합니다. (`barcodeImageUrl` 없음)

### 7-3. 바코드 사용

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| PATCH | `/api/gifts/:id/use` | - | 인증 필요, params: giftId, unused → used |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"GIFT_USE_SUCCESS", "message":null, "data":{ "giftId":55, "status":"used", "usedAt":"2026-07-03T11:00:00Z" } }` |
| 401 | `{ "status":401, "code":"UNAUTHORIZED", "message":null, "data":null }` |
| 403 | `{ "status":403, "code":"FORBIDDEN_NOT_OWNER", "message":null, "data":null }` |
| 404 | `{ "status":404, "code":"GIFT_NOT_FOUND", "message":null, "data":null }` |
| 409 | `{ "status":409, "code":"GIFT_ALREADY_USED", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

---

## 8. 기존 M3 DB 스키마 변경 이력

> 기존 카테고리·찜 도입 절차입니다. 리뷰 추가 시 재실행하는 절차가 아니며 리뷰 작업은 12장을 따릅니다.

### 8-1. `categories` 테이블 (신규)

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| id | BIGINT AUTO_INCREMENT PK | 기존 테이블(`users`, `products` 등)과 동일하게 BIGINT로 통일 |
| name | VARCHAR(50) NOT NULL UNIQUE | 카테고리명 (예: 음료, 베이커리, 도시락) |
| created_at | DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP | |

표시 순서는 `id` 오름차순(`ORDER BY id ASC`)으로 확정합니다. 현재 카테고리 수가 적고 순서 변경 기능도 없어 별도 컬럼은 두지 않으며, 추후 노출 순서를 자유롭게 바꿔야 하는 요구가 생기면 그때 `display_order` 컬럼을 추가합니다.

### 8-2. `products` 테이블 변경

- `category_id BIGINT NULL` 컬럼 추가 (마이그레이션 중 NULL 허용), FK → `categories(id)`
- `brand` 컬럼은 그대로 유지(매장명 성격) — 이번 범위에서 Store 테이블 정규화는 하지 않음. category(상품 유형)와 brand(매장명)는 별개 축으로 취급

권장 마이그레이션 순서는 다음과 같습니다.

1. `categories` 테이블 생성
2. 카테고리 데이터 등록
3. `products.category_id` 컬럼을 NULL 허용으로 추가
4. 기존 18개 상품 카테고리 매핑 (BE: 마이그레이션 스크립트 작성 / FE: 카테고리 리스트업 후 전달, `db/seed.sql`의 모든 상품에도 반영)
5. 매핑 누락 확인
6. 검증 완료 후 `products.category_id`를 `NOT NULL`로 전환하고 `categories(id)` FK 제약(`ON DELETE RESTRICT`)을 적용
7. `wishlists` 테이블 생성

**5번 매핑 누락 확인 체크리스트**

- `category_id IS NULL`인 상품이 0개인지 확인: `SELECT COUNT(*) AS unmapped_count FROM products WHERE category_id IS NULL;`
- 존재하지 않는 카테고리 ID를 참조하는 상품이 없는지 확인: `SELECT p.id, p.name, p.category_id FROM products p LEFT JOIN categories c ON c.id = p.category_id WHERE p.category_id IS NULL OR c.id IS NULL;`
- 두 쿼리 결과가 모두 없고 `seed.sql`에도 매핑이 반영되어 있으면 6번(`NOT NULL` 전환)으로 진행합니다.

카테고리 삭제 정책은 `ON DELETE RESTRICT`로 확정합니다(연결된 상품이 있으면 카테고리 삭제 차단, 카테고리 없는 상품이 생기는 것을 방지). 다만 현재 M3 범위에는 카테고리 생성·삭제 API 자체가 없고 `GET /api/categories` 조회만 존재하므로, 이 제약은 우선 DB 레벨 보호 장치이며 실제로 걸리는 시점은 향후 카테고리 관리 API가 추가된 이후입니다. 그때를 대비해 FK 위반이 500이 아닌 `409 CATEGORY_IN_USE`로 응답하도록 9장에 코드를 미리 정의해둡니다.

### 8-3. `wishlists` 테이블 (신규)

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| id | BIGINT AUTO_INCREMENT PK | |
| user_id | BIGINT NOT NULL FK → users(id) | |
| product_id | BIGINT NOT NULL FK → products(id) | |
| created_at | DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP | |
| UNIQUE(user_id, product_id) | | 중복 찜 방지 |

FK 제약은 `user_id → users(id) ON DELETE CASCADE`, `product_id → products(id) ON DELETE CASCADE`로 확정합니다. `wishlists`는 회원·상품을 연결하는 관계 데이터이므로, 회원 탈퇴나 상품 삭제가 실제로 일어나면 관련 찜 데이터도 함께 삭제되는 것이 자연스럽다는 판단입니다. `(user_id, product_id)` 조합에는 UNIQUE 제약을 걸어 중복 찜을 막습니다.

현재 develop의 주문 회원 FK(`user_id`, `receiver_id`)는 nullable + `ON DELETE SET NULL`입니다. 회원 탈퇴 시 주문·선물은 보존하고 찜은 CASCADE로 삭제합니다. 상품 FK는 계속 삭제를 제한하므로 주문 이력이 있는 상품의 물리 삭제는 차단됩니다. 리뷰도 회원 탈퇴 후 보존하도록 설계합니다(12장).

---

## 9. 신규 코드 목록 (M3)

| 코드 | 구분 | 설명 | 사용 API |
| --- | --- | --- | --- |
| `CATEGORY_LIST_SUCCESS` | 성공 200 | 카테고리 목록 조회 성공 | `GET /api/categories` |
| `WISHLIST_CREATE_SUCCESS` | 성공 201 | 찜 등록 성공 | `POST /api/wishlists` |
| `WISHLIST_REMOVE_SUCCESS` | 성공 200 | 찜 해제 성공 | `DELETE /api/wishlists/:productId` |
| `WISHLIST_LIST_SUCCESS` | 성공 200 | 찜 목록 조회 성공 | `GET /api/wishlists` |
| `PRODUCT_ALREADY_WISHED` | 에러 409 | 이미 찜한 상품 (UNIQUE 제약 위반 포함) | `POST /api/wishlists` |
| `INVALID_CATEGORY_ID` | 에러 400 | categoryId가 양의 정수가 아님 | `GET /api/products` |
| `INVALID_KEYWORD` | 에러 400 | keyword가 공백/빈 문자열만 존재 | `GET /api/products` |
| `INVALID_PRODUCT_ID` | 에러 400 | productId가 양의 정수가 아님 | `GET /api/products/:id`, `POST /api/wishlists`, `DELETE /api/wishlists/:productId` |
| `CATEGORY_IN_USE` | 에러 409 | 연결된 상품이 있어 카테고리를 삭제할 수 없음 | (예약) 향후 카테고리 삭제 API 도입 시 |

> `REQUIRED_PRODUCT_ID`, `PRODUCT_NOT_FOUND`, `UNAUTHORIZED`, `INTERNAL_SERVER_ERROR`는 기존 코드를 그대로 재사용합니다.
> `CATEGORY_IN_USE`는 현재 M3 범위에 카테고리 삭제 API가 없어 아직 호출되는 곳이 없습니다. `categories(id)` FK를 `ON DELETE RESTRICT`로 걸어두었으므로, 나중에 삭제 API가 추가될 때 DB 레벨 FK 위반을 이 코드로 변환해서 응답하기 위해 미리 정의해둔 것입니다.

---

## 10. 브랜드 · 상품 랭킹 (M4)

**개정 이력**
- 2026-08-17: PR #45(브랜드 필터), #46(브랜드 목록), #47(찜 랭킹) 머지 완료 반영. 3-1의 `brand` 필터 파라미터도 이번에 함께 반영.
- 2026-08-24: [PR #51](https://github.com/adapterz/wku-iksan-store-BE/pull/51) 랭킹 결과 5분 캐시 및 응답 메타데이터(`meta.computedAt`) 반영.

### 10-1. 브랜드 목록 조회

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | `/api/brands?keyword={keyword}` | - | 인증 불필요. `keyword`(선택): 브랜드명 LIKE 검색. **미전달 시** 전체 브랜드 반환, **전달 시** 일치하는 모든 브랜드 반환. 4개 제한 없음 |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"BRAND_LIST_SUCCESS", "message":null, "data":[ { "brand":"익산역 카페", "productCount":3, "thumbnailUrl":"https://.../p1.jpg" } ] }` |
| 400 | `{ "status":400, "code":"INVALID_KEYWORD", "message":null, "data":null }` (keyword가 공백/빈 문자열만 존재하거나 100자 초과) |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

> 정렬 기준은 `brand ASC`입니다.
> `thumbnailUrl`은 해당 브랜드에 속한 상품 중 `id`가 가장 작은(가장 먼저 등록된) 상품의 썸네일 하나를 대표로 반환합니다.
> `keyword`는 3-1과 동일하게 trim 후 최대 100자까지 허용하며, 검증 규칙과 에러코드(`INVALID_KEYWORD`)를 그대로 재사용합니다.

### 10-2. 상품 랭킹 조회 (찜 순위)

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | `/api/products/ranking` | - | 인증 불필요. 찜(wishlist) 개수 기준 인기 상품 **상위 10개** 조회. 찜이 **1개 이상**인 상품만 포함(0개 상품은 제외) |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"PRODUCT_RANKING_SUCCESS", "message":null, "data":[ { "rank":1, "id":5, "name":"익산 한우 불고기 세트", "brand":"익산축산협동조합", "price":65000, "thumbnailUrl":"https://.../p5.jpg", "categoryId":3, "categoryName":"축산·농산물", "wishlistCount":12 } ], "meta":{ "computedAt":"2026-08-22T08:30:00.000Z" } }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

> 정렬 기준은 `wishlistCount DESC, id ASC`이며, 상위 10개로 고정됩니다(페이지네이션 없음, 쿼리 파라미터 없음).
> `rank`는 DB 컬럼이 아니라 응답 배열 순번(1부터)을 서버가 계산해서 내려주는 값입니다.
> 랭킹 결과는 서버에서 5분간 캐시하며, 캐시가 유지되는 동안 모든 요청에 동일한 랭킹 결과를 반환합니다.
> `meta.computedAt`은 현재 랭킹 결과를 계산한 시각(ISO 8601 형식)이며, 캐시가 갱신되면 함께 변경됩니다.
> URL 경로가 `/api/products/:id`보다 먼저 등록되어야 `ranking`이 상품 ID로 오인되지 않습니다(라우터 등록 순서 주의).

---

## 11. 신규 코드 목록 (M4)

| 코드 | 구분 | 설명 | 사용 API |
| --- | --- | --- | --- |
| `BRAND_LIST_SUCCESS` | 성공 200 | 브랜드 목록 조회 성공 | `GET /api/brands` |
| `PRODUCT_RANKING_SUCCESS` | 성공 200 | 찜 랭킹 조회 성공 | `GET /api/products/ranking` |
| `INVALID_BRAND` | 에러 400 | brand가 빈 문자열이거나 255자 초과 | `GET /api/products` |

> `INVALID_KEYWORD`, `UNAUTHORIZED`, `INTERNAL_SERVER_ERROR`는 기존 코드를 그대로 재사용합니다.

---

## 12. 리뷰 API — 구현 예정

기준 문서: [리뷰 페이지 설계 이슈 #77](https://github.com/adapterz/wku-iksan-store-BE/issues/77).
담당: **Ethan(BE·샘플 페이지)**. API·ERD 검토: Aon. 운영 DB 적용: Bio와 일정 협의.
문서·로컬 개발은 진행하며, 운영 배포는 #87 완료 확인 후 별도 진행합니다.

### 12-1. 정책·경로

- 사용 완료(`used`)·결제 완료(`paid`)된 선물의 실제 수신자만 작성합니다.
- 선물 1건당 동시에 리뷰 1개. 사용자 직접 삭제 후 재작성 가능, 회원 탈퇴 시에는 리뷰를 유지합니다.
- 닉네임은 작성 당시 스냅샷으로 표시하며 탈퇴 여부는 공개하지 않습니다.
- 공개 목록은 `visible`만 포함하고, 내 리뷰·수정용 단건 조회·수정·삭제는 작성자 본인에게만 허용합니다.
- 숨김 리뷰도 중복 작성 여부에 포함합니다. 상태 변경·이미지·신고·관리자 화면은 초기 범위에서 제외합니다.
- 경로 파라미터는 기존 코드처럼 `:id`. 요청 본문의 `giftId`와 필터 `productId`는 그대로 유지합니다.

| 메서드 | 경로 | 입력 / 권한 | 성공 코드 |
| --- | --- | --- | --- |
| GET | `/api/products/:id/reviews` | 공개 목록·통계, page/limit/sort | 200 REVIEW_LIST_SUCCESS |
| POST | `/api/reviews` | 인증, giftId/rating/content | 201 REVIEW_CREATE_SUCCESS |
| GET | `/api/reviews/me` | 인증, page/limit, 선택 productId | 200 MY_REVIEW_LIST_SUCCESS |
| GET | `/api/reviews/:id` | 인증, 작성자 본인의 수정용 조회 | 200 REVIEW_DETAIL_SUCCESS |
| PATCH | `/api/reviews/:id` | 인증, 작성자 본인, rating/content 중 하나 이상 | 200 REVIEW_UPDATE_SUCCESS |
| DELETE | `/api/reviews/:id` | 인증, 작성자 본인, 행 삭제 | 200 REVIEW_DELETE_SUCCESS |

`/me`를 `/:id`보다 먼저 등록합니다. 상품별 리뷰 경로는 기존 products 라우터에, 나머지는 신규 reviews 라우터에 등록합니다.

### 12-2. 입력·응답 기준

- ID: 양의 정수. `rating`: 숫자형 정수 1~5. `content`: 문자열, trim 후 1~1000자.
- page: 기본 1, 1 이상의 정수. limit: 기본 10, 1~50의 정수.
- sort: `latest`, `rating_desc`, `rating_asc`.
- 최신순은 `created_at DESC, id DESC`; 별점순은 rating 정렬 후 `created_at DESC, id DESC`.
- product/user ID는 선물·세션에서 서버가 결정합니다. 사용자 요청으로 관계 ID나 status를 수정할 수 없습니다.
- 성공·오류 응답은 공통 형식을 유지합니다. 세부 응답 필드·코드 초안은 이슈 #77의 5~7장을 기준으로 합니다.

공개 목록의 `data`는 `{ summary: { averageRating, reviewCount }, reviews: [...] }`입니다.
각 리뷰에는 `reviewId, nickname, rating, content, isMine, createdAt, updatedAt`을 사용합니다.
평균·개수는 해당 상품 전체 공개 리뷰 기준이며 현재 페이지의 리뷰만 집계하지 않습니다.
리뷰가 없으면 평균 0.0, 개수 0입니다.
페이지 정보는 `meta: { page, limit, totalCount, totalPages }`에 담습니다.

### 12-3. 인증·캐시·오류

- 리뷰 관련 응답에 `Cache-Control: private, no-store` 적용. 공개 목록도 로그인 사용자별 `isMine`이 달라질 수 있으므로 공용 캐시에 저장하지 않습니다.
- FE 상품 sessionStorage 캐시에 리뷰 목록을 넣지 않습니다. 작성·수정·삭제 성공 직후 리뷰 목록·통계와 해당 선물의 리뷰 상태를 다시 조회합니다.
- 입력 오류 400, 미인증 401, 타인 리뷰 접근 403, 리뷰 미존재 404.
- 사전 중복 확인과 DB `uq_reviews_gift` 위반 모두 `409 REVIEW_ALREADY_EXISTS`로 처리합니다.
- 리뷰 내용은 샘플·최종 화면 모두 `textContent`로 출력합니다.

### 12-4. 기존 선물 응답 확장 (미구현)

`GET /api/gifts`, `GET /api/gifts/:id`의 기존 필드를 유지하고 다음 필드를 추가합니다.

| 필드 | 의미 |
| --- | --- |
| productId | 해당 선물의 상품 ID |
| canReview | 본인 수신 + paid + used + 리뷰 없음일 때 true |
| reviewId | 기존 리뷰 ID, 없으면 null; 숨김 리뷰도 포함 |

- giftModel의 목록·상세 쿼리에 `p.id AS product_id` 추가, 컨트롤러에서 `productId` 매핑.
- 상세 쿼리에도 `o.payment_status`를 조회하여 작성 가능 조건을 일관되게 판단.
- `LEFT JOIN reviews r ON r.gift_id = g.id`: visible 조건을 걸지 않아 숨김 리뷰도 중복 판단에 포함.
- 버튼 상태와 별개로 POST에서 실제 작성 권한을 다시 검증.
- 선물함 전체 조회 방식은 유지하며 데이터 증가로 문제가 확인되면 성능 개선을 검토.

### 12-5. 상품 카드·배포 경계

상품 카드의 고정 `리뷰 0`은 FE 연동 전에 다음 중 하나로 결정합니다.
① 상세 리뷰부터 연동하고 고정 문구 임시 제거 ② 상품 목록에 통계 추가.
통계를 추가하면 리뷰를 상품별로 먼저 집계하여 찜 조인으로 건수가 중복되지 않게 합니다.
5분 TTL 상품 캐시에 통계를 포함할 경우 최대 약 5분의 표시 지연은 초기 허용하며 리뷰 화면은 최신 조회합니다.

운영 반영 순서: **#87 운영 DB·배포·검증 완료 확인 → DB 버전 확인·백업 → reviews 마이그레이션·제약 확인 → BE 배포·검증 → FE 연동**.
문서 갱신만으로 API나 운영 DB에 변경이 적용되지는 않습니다.
