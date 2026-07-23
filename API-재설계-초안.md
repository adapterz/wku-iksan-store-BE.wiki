# API 재설계 초안 (전체 통합본: 기존 API + M3 신규 — 찜 / 검색 / 카테고리)

> 본 문서는 기존 [API 설계](API-설계) 페이지를 수정하지 않고, M3(찜/검색/카테고리) 신규 기능을 반영해
> **기존 API + 신규 API를 처음부터 끝까지 하나로 재정리한 전체 재설계 초안**입니다.
> "변경 없음"은 기존 API 설계와 동일, "확장"/"신규"만 실제 변경 사항입니다.

## 0. 설계 원칙
- URL: `/api/{리소스 복수형}`, 하위 자원 `/:id`, 액션 `/:id/action`
- 응답 포맷: `{ status, code, message, data }` (전 구간 동일)
- 인증: `express-session` 쿠키 + `requireLogin` 미들웨어 (미인증 시 401 UNAUTHORIZED)
- 필드 매핑: DB snake_case → 응답 camelCase
- 에러코드 네이밍: `REQUIRED_*`, `*_NOT_FOUND`, `*_ALREADY_*`, `FORBIDDEN_NOT_OWNER`, `INTERNAL_SERVER_ERROR`
- 페이지네이션: **도입하지 않음**. 추후 실제 응답 속도·트래픽에서 성능 이슈가 체감될 때 재검토

---

## 1. 인증 — 변경 없음

### 1-1. 회원가입

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| POST | `/api/auth/signup` | `email: String, password: String, nickname: String` | 필수: email, password, nickname |

| Response status | data |
| --- | --- |
| 201 | `{ "status":201, "code":"SIGNUP_SUCCESS", "message":null, "data":{ "userId":1, "email":"test@test.kr", "nickname":"테스트777", "createdAt":"2026-07-03T09:59:50.000Z" } }` |
| 400 | `{ "status":400, "code":"REQUIRED_EMAIL", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"REQUIRED_PASSWORD", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"REQUIRED_NICKNAME", "message":null, "data":null }` |
| 409 | `{ "status":409, "code":"EMAIL_ALREADY_EXISTS", "message":null, "data":null }` |
| 409 | `{ "status":409, "code":"NICKNAME_ALREADY_EXISTS", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

### 1-2. 로그인

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| POST | `/api/auth/login` | `email: String, password: String` | 필수: email, password |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"LOGIN_SUCCESS", "message":null, "data":{ "userId":1, "email":"test@test.kr", "nickname":"테스트777" } }` |
| 400 | `{ "status":400, "code":"REQUIRED_EMAIL", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"REQUIRED_PASSWORD", "message":null, "data":null }` |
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

## 2. 유저 — 변경 없음

### 2-1. 유저 검색

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | `/api/users/search?nickname={nickname}` | - | 인증 필요, 받는 사람 검색 |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"USER_SEARCH_SUCCESS", "message":null, "data":{ "userId":2, "nickname":"친구닉네임" } }` |
| 404 | `{ "status":404, "code":"USER_NOT_FOUND", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

---

## 3. 상품 — 확장 (검색 · 카테고리 필터 · 찜 여부 반영)

### 3-1. 상품 목록 조회 / 검색 / 카테고리 필터 *(확장)*

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | `/api/products?keyword={keyword}&categoryId={categoryId}` | - | 인증 불필요. `keyword`(선택): 상품명(name)+브랜드명(brand) LIKE 검색. `categoryId`(선택): 카테고리 정확 일치 필터. 두 파라미터 동시 사용 시 AND 조건 |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"PRODUCT_LIST_SUCCESS", "message":null, "data":[ { "id":1, "name":"익산역 아메리카노 교환권", "brand":"익산역점", "price":4500, "thumbnailUrl":"https://.../p1.jpg", "categoryId":1, "categoryName":"음료" } ] }` |
| 400 | `{ "status":400, "code":"INVALID_CATEGORY_ID", "message":null, "data":null }` (categoryId가 숫자가 아닌 경우) |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

> `keyword` 쿼리: `WHERE name LIKE '%keyword%' OR brand LIKE '%keyword%'`

### 3-2. 상품 상세 조회 *(확장)*

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | `/api/products/:id` | - | params: productId. 로그인 상태면 응답에 `isWished` 포함 |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"PRODUCT_DETAIL_SUCCESS", "message":null, "data":{ "id":1, "name":"익산역 아메리카노 교환권", "brand":"익산역점", "price":4500, "thumbnailUrl":"https://.../p1.jpg", "description":"...", "usageInfo":"발급일로부터 30일 이내 사용 가능", "categoryId":1, "categoryName":"음료", "isWished":true } }` |
| 404 | `{ "status":404, "code":"PRODUCT_NOT_FOUND", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

> 비로그인 요청 시 `isWished` 필드는 응답에서 생략됩니다.

---

## 4. 카테고리 — 신규

### 4-1. 카테고리 목록 조회

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | `/api/categories` | - | 인증 불필요 |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"CATEGORY_LIST_SUCCESS", "message":null, "data":[ { "id":1, "name":"음료" }, { "id":2, "name":"베이커리" }, { "id":3, "name":"도시락" } ] }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

> flat 구조(단일 depth), 상위/하위 분류 없음. 카테고리별 상품 조회는 3-1의 `categoryId` 쿼리로 처리.

---

## 5. 찜 — 신규

### 5-1. 찜 등록

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| POST | `/api/wishlists` | `productId: Number` | 인증 필요, 필수: productId |

| Response status | data |
| --- | --- |
| 201 | `{ "status":201, "code":"WISHLIST_CREATE_SUCCESS", "message":null, "data":{ "wishlistId":10, "productId":1, "createdAt":"2026-07-23T10:00:00Z" } }` |
| 400 | `{ "status":400, "code":"REQUIRED_PRODUCT_ID", "message":null, "data":null }` |
| 401 | `{ "status":401, "code":"UNAUTHORIZED", "message":null, "data":null }` |
| 404 | `{ "status":404, "code":"PRODUCT_NOT_FOUND", "message":null, "data":null }` |
| 409 | `{ "status":409, "code":"PRODUCT_ALREADY_WISHED", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

### 5-2. 찜 해제

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| DELETE | `/api/wishlists/:productId` | - | 인증 필요, params: productId, 본인 찜만 해제 가능 |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"WISHLIST_REMOVE_SUCCESS", "message":null, "data":{ "productId":1 } }` |
| 401 | `{ "status":401, "code":"UNAUTHORIZED", "message":null, "data":null }` |
| 404 | `{ "status":404, "code":"WISHLIST_NOT_FOUND", "message":null, "data":null }` |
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

## 6. 주문 — 변경 없음

### 6-1. 주문 생성

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| POST | `/api/orders` | `productId: Number, message: String, isSelfGift: Boolean, receiverId: Number` | 인증 필요, 필수: productId, isSelfGift / isSelfGift가 false일 경우 receiverId 필수 (receiverId는 GET /api/users/search로 사전 조회) |

- `isSelfGift: true` → 주문자(로그인 유저) 본인이 선물함 소유자가 됨. `receiverId` 무시.
- `isSelfGift: false` → `receiverId`로 지정된 유저가 선물함 소유자가 됨.

| Response status | data |
| --- | --- |
| 201 | `{ "status":201, "code":"ORDER_CREATE_SUCCESS", "message":null, "data":{ "orderId":101, "giftId":55 } }` |
| 400 | `{ "status":400, "code":"REQUIRED_PRODUCT_ID", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"REQUIRED_IS_SELF_GIFT", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"REQUIRED_RECEIVER_ID", "message":null, "data":null }` (isSelfGift가 false인데 receiverId 누락 시) |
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

> `isSelfGift`가 true인 경우에도 `receiver`에는 항상 본인 정보(userId, nickname)가 채워져서 반환됩니다. (null 반환 없음)
> `paymentStatus`는 항상 `paid`로 반환됩니다.

---

## 7. 선물함 / 바코드 — 변경 없음

### 7-1. 받은 선물 조회

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | `/api/gifts?status=unused\|used` | - | 인증 필요, query: status, **receiverId 기준**으로 조회 (본인이 받은 선물만), status는 선택 사항이며, 값이 없으면 받은 선물 전체를 반환 |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"GIFT_LIST_SUCCESS", "message":null, "data":[ { "giftId":55, "productName":"익산역 아메리카노 교환권", "thumbnailUrl":"https://.../p1.jpg", "status":"unused", "senderNickname":"보낸사람닉네임", "isSelfGift":false, "createdAt":"2026-07-03T10:00:00Z" } ] }` |
| 401 | `{ "status":401, "code":"UNAUTHORIZED", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

### 7-2. 선물 바코드 상세 조회

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | `/api/gifts/:id` | - | 인증 필요, params: giftId, **소유자(receiverId)만** 조회 가능 |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"GIFT_DETAIL_SUCCESS", "message":null, "data":{ "giftId":55, "productName":"익산역 아메리카노 교환권", "thumbnailUrl":"https://.../p1.jpg", "barcode":"880123456789", "status":"unused", "usedAt":null, "sender":{ "userId":1, "nickname":"보낸사람닉네임" }, "message":"소중한 나에게 주는 선물입니다" } }` |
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

## 8. DB 스키마 변경 (M3 신규 — 선행 작업 필요)

### 8-1. `categories` 테이블 (신규)

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| id | INT PK AUTO_INCREMENT | |
| name | VARCHAR UNIQUE | 카테고리명 (예: 음료, 베이커리, 도시락) |
| created_at | DATETIME | |

### 8-2. `products` 테이블 변경

- `category_id INT NULL` 컬럼 추가, FK → `categories(id)`
- 기존 18개 시드 상품에 대한 카테고리 매핑 데이터 별도 마이그레이션 필요
  - **BE 담당**: 마이그레이션 스크립트 작성 (`categories` 테이블 생성, `products.category_id` 컬럼 추가, 매핑 UPDATE 쿼리)
  - **FE 담당**: 기존 18개 상품이 각각 어떤 카테고리(음료/베이커리/도시락 등)에 속하는지 리스트업하여 BE에 전달
- `brand` 컬럼은 그대로 유지(매장명 성격) — 이번 범위에서 Store 테이블 정규화는 하지 않음. category(상품 유형)와 brand(매장명)는 별개 축으로 취급.

### 8-3. `wishlists` 테이블 (신규)

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| id | INT PK AUTO_INCREMENT | |
| user_id | INT FK → users(id) | |
| product_id | INT FK → products(id) | |
| created_at | DATETIME | |
| UNIQUE(user_id, product_id) | | 중복 찜 방지 |

---

## 9. 신규 코드 목록 (M3)

| 코드 | 구분 | 설명 | 사용 API |
| --- | --- | --- | --- |
| `CATEGORY_LIST_SUCCESS` | 성공 200 | 카테고리 목록 조회 성공 | `GET /api/categories` |
| `WISHLIST_CREATE_SUCCESS` | 성공 201 | 찜 등록 성공 | `POST /api/wishlists` |
| `WISHLIST_REMOVE_SUCCESS` | 성공 200 | 찜 해제 성공 | `DELETE /api/wishlists/:productId` |
| `WISHLIST_LIST_SUCCESS` | 성공 200 | 찜 목록 조회 성공 | `GET /api/wishlists` |
| `PRODUCT_ALREADY_WISHED` | 에러 409 | 이미 찜한 상품 | `POST /api/wishlists` |
| `WISHLIST_NOT_FOUND` | 에러 404 | 찜 내역 없음 | `DELETE /api/wishlists/:productId` |
| `INVALID_CATEGORY_ID` | 에러 400 | categoryId 형식 오류 | `GET /api/products` |

> `REQUIRED_PRODUCT_ID`, `PRODUCT_NOT_FOUND`, `UNAUTHORIZED`, `INTERNAL_SERVER_ERROR`는 기존 코드를 그대로 재사용합니다.

---

## 10. 열린 논의 사항 (결정 완료)

1. **`keyword` 검색 범위** → 상품명(`name`) + 브랜드명(`brand`) 모두 포함. 쿼리: `WHERE name LIKE '%keyword%' OR brand LIKE '%keyword%'`
2. **기존 18개 상품 카테고리 매핑 시드 데이터 작성 주체** → BE(마이그레이션 스크립트) / FE(카테고리 리스트업) 역할 분담 (8-2 반영)
3. **`brand`/`category` 개념 분리** → `brand`는 검색(`keyword`), `category`는 필터(`categoryId`)로 역할 분리, 두 필드 독립 유지

### 2번에 대한 작업 프로세스
1. FE가 18개 상품 카테고리 리스트업
2. BE가 그 리스트업 받아서 마이그레이션 스크립트 작성 및 실행 (categories 테이블 생성 + products.category_id 추가 + UPDATE)
3. BE가 3-1, 4-1 등 실제 API 로직 구현 (이때 category_id 컬럼이 이미 존재해야 쿼리 작성 가능)