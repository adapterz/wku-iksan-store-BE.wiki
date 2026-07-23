# API 재설계 초안 (전체 통합본: 기존 API + M3 신규 — 찜 / 검색 / 카테고리)

> 본 문서는 기존 [API 설계](API-설계) 페이지를 수정하지 않고, M3(찜/검색/카테고리) 신규 기능을 반영해
> **기존 API + 신규 API를 처음부터 끝까지 하나로 재정리한 전체 재설계 초안**입니다.
> "변경 없음"으로 표시된 절은 기존 API 설계와 동일합니다. "확장"/"신규"로 표시된 절만 실제 변경 사항입니다.

## 0. 설계 원칙
- URL: `/api/{리소스 복수형}`, 하위 자원 `/:id`, 액션 `/:id/action`
- 응답 포맷: `{ status, code, message, data }` (전 구간 동일)
- 인증: `express-session` 쿠키 + `requireLogin` 미들웨어 (미인증 시 401 UNAUTHORIZED)
- 필드 매핑: DB snake_case → 응답 camelCase
- 에러코드 네이밍: `REQUIRED_*`, `*_NOT_FOUND`, `*_ALREADY_*`, `FORBIDDEN_NOT_OWNER`, `INTERNAL_SERVER_ERROR`
- 페이지네이션: **도입하지 않음**. 추후 실제 응답 속도·트래픽 등에서 성능 이슈가 체감될 때 도입을 재검토

---

## 1. 인증 (Authentication) — 변경 없음

### 1-1. 회원가입
- **POST** `/api/auth/signup`
- 요청 본문: `email`(필수), `password`(필수), `nickname`(필수)
- 성공 201: `userId`, `email`, `nickname`, `createdAt`
- 실패: `400 REQUIRED_EMAIL/REQUIRED_PASSWORD/REQUIRED_NICKNAME`, `409 EMAIL_ALREADY_EXISTS/NICKNAME_ALREADY_EXISTS`, `500 INTERNAL_SERVER_ERROR`

### 1-2. 로그인
- **POST** `/api/auth/login`
- 요청 본문: `email`(필수), `password`(필수)
- 성공 200: `userId`, `email`, `nickname`
- 실패: `400 REQUIRED_EMAIL/REQUIRED_PASSWORD`, `401 INVALID_EMAIL_OR_PASSWORD`, `500 INTERNAL_SERVER_ERROR`

### 1-3. 로그아웃
- **POST** `/api/auth/logout`
- 인증 필수, 세션 종료
- 성공 200: `LOGOUT_SUCCESS`
- 실패: `401 UNAUTHORIZED`, `500 INTERNAL_SERVER_ERROR`

### 1-4. 로그인 상태 확인
- **GET** `/api/auth/me`
- 세션 유효성 확인
- 성공 200: `userId`, `email`, `nickname`
- 실패: `401 UNAUTHORIZED`, `500 INTERNAL_SERVER_ERROR`

---

## 2. 유저 (User) — 변경 없음

### 2-1. 유저 검색 (닉네임 기준, 받는 사람 검색용)
- **GET** `/api/users/search?nickname={nickname}`
- 인증 필수
- 성공 200: `userId`, `nickname`
- 실패: `404 USER_NOT_FOUND`, `500 INTERNAL_SERVER_ERROR`

---

## 3. 상품 (Product) — 확장 (검색 · 카테고리 필터 · 찜 여부 반영)

### 3-1. 상품 목록 조회 / 검색 / 카테고리 필터 *(확장)*
- **GET** `/api/products?keyword={keyword}&categoryId={categoryId}`
- 인증 불필요
- 쿼리 파라미터 (모두 선택, 동시 사용 시 AND 조건)
  - `keyword`: 상품명(`name`) 및 브랜드명(`brand`) LIKE 검색 — `WHERE name LIKE '%keyword%' OR brand LIKE '%keyword%'`
  - `categoryId`: 정확히 일치하는 카테고리로 필터
- 성공 200 (배열): 기존 필드(`id, name, brand, price, thumbnailUrl`) + **신규** `categoryId`, `categoryName`
- 실패: `400 INVALID_CATEGORY_ID`(categoryId가 숫자가 아닌 경우), `500 INTERNAL_SERVER_ERROR`
- 비고: `keyword`는 검색(상품명+브랜드명 대상), `categoryId`는 필터(카테고리 정확 일치)로 역할이 분리되어 있으며 두 조건은 독립적으로 유지됨

### 3-2. 상품 상세 조회 *(확장)*
- **GET** `/api/products/:id`
- 파라미터: `productId`
- 성공 200: 기존 필드(`id, name, brand, price, thumbnailUrl, description, usageInfo`) + **신규** `categoryId`, `categoryName`, 로그인 시 `isWished`(boolean, 찜 여부)
- 실패: `404 PRODUCT_NOT_FOUND`, `500 INTERNAL_SERVER_ERROR`

---

## 4. 카테고리 (Category) — 신규

### 4-1. 카테고리 목록 조회
- **GET** `/api/categories`
- 인증 불필요
- 성공 200 (배열): `id`, `name`
- 실패: `500 INTERNAL_SERVER_ERROR`
- 비고: flat 구조(단일 depth), 상위/하위 분류 없음. 카테고리별 상품 조회는 별도 엔드포인트 없이 3-1의 `categoryId` 쿼리로 처리.

---

## 5. 찜 (Wishlist) — 신규

### 5-1. 찜 등록
- **POST** `/api/wishlists`
- 인증 필수
- 요청 본문: `productId`(필수)
- 성공 201: `wishlistId`, `productId`, `createdAt`
- 실패: `400 REQUIRED_PRODUCT_ID`, `401 UNAUTHORIZED`, `404 PRODUCT_NOT_FOUND`, `409 ALREADY_WISHED`, `500 INTERNAL_SERVER_ERROR`

### 5-2. 찜 해제
- **DELETE** `/api/wishlists/:productId`
- 인증 필수, 본인 찜 목록만 해제 가능
- 성공 200: `code: WISHLIST_REMOVED`
- 실패: `401 UNAUTHORIZED`, `404 WISHLIST_NOT_FOUND`, `500 INTERNAL_SERVER_ERROR`

### 5-3. 내 찜 목록 조회
- **GET** `/api/wishlists`
- 인증 필수, 본인 것만 조회
- 성공 200 (배열, `createdAt` DESC): `wishlistId`, `product: { id, name, brand, price, thumbnailUrl, categoryId, categoryName }`, `createdAt`
- 실패: `401 UNAUTHORIZED`, `500 INTERNAL_SERVER_ERROR`

---

## 6. 주문 (Order) — 변경 없음

### 6-1. 주문 생성
- **POST** `/api/orders`
- 인증 필수
- 요청 본문: `productId`(필수), `message`(선택), `isSelfGift`(필수), `receiverId`(조건부: `isSelfGift=false`일 때 필수)
- 성공 201: `orderId`, `giftId`
- 실패: `400 REQUIRED_PRODUCT_ID/REQUIRED_IS_SELF_GIFT/REQUIRED_RECEIVER_ID`, `401 UNAUTHORIZED`, `404 PRODUCT_NOT_FOUND/RECEIVER_NOT_FOUND`, `500 INTERNAL_SERVER_ERROR`

### 6-2. 주문 상세 조회
- **GET** `/api/orders/:id`
- 인증 필수, 주문자 본인만 조회 가능
- 성공 200: `orderId`, `product(id/name/brand/thumbnailUrl)`, `totalPrice`, `message`, `isSelfGift`, `receiver(userId/nickname)`, `paymentStatus`("paid" 고정), `giftId`, `createdAt`
- 실패: `401 UNAUTHORIZED`, `403 FORBIDDEN_NOT_OWNER`, `404 ORDER_NOT_FOUND`, `500 INTERNAL_SERVER_ERROR`

---

## 7. 선물함 / 바코드 (Gift / Barcode) — 변경 없음

### 7-1. 받은 선물 조회
- **GET** `/api/gifts?status=unused|used`
- 인증 필수, 본인이 받은 선물만 조회
- 성공 200 (배열): `giftId`, `productName`, `thumbnailUrl`, `status`, `senderNickname`, `isSelfGift`, `createdAt`
- 실패: `401 UNAUTHORIZED`, `500 INTERNAL_SERVER_ERROR`

### 7-2. 선물 바코드 상세 조회
- **GET** `/api/gifts/:id`
- 인증 필수, 소유자만 조회 가능
- 성공 200: `giftId`, `productName`, `thumbnailUrl`, `barcode`(문자열), `status`, `usedAt`, `sender(userId/nickname)`, `message`
- 실패: `401 UNAUTHORIZED`, `403 FORBIDDEN_NOT_OWNER`, `404 GIFT_NOT_FOUND`, `500 INTERNAL_SERVER_ERROR`

### 7-3. 바코드 사용
- **PATCH** `/api/gifts/:id/use`
- 인증 필수, unused → used 전환
- 성공 200: `giftId`, `status`("used")`, `usedAt`
- 실패: `401 UNAUTHORIZED`, `403 FORBIDDEN_NOT_OWNER`, `404 GIFT_NOT_FOUND`, `409 GIFT_ALREADY_USED`, `500 INTERNAL_SERVER_ERROR`

---

## 8. DB 스키마 변경 (M3 신규 — 선행 작업 필요)

### 8-1. `categories` 테이블 (신규)
| 컬럼 | 타입 | 설명 |
|---|---|---|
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
|---|---|---|
| id | INT PK AUTO_INCREMENT | |
| user_id | INT FK → users(id) | |
| product_id | INT FK → products(id) | |
| created_at | DATETIME | |
| UNIQUE(user_id, product_id) | | 중복 찜 방지 |

---

## 9. 전체 에러/성공 코드 목록

**기존 (변경 없음)**: `REQUIRED_EMAIL`, `REQUIRED_PASSWORD`, `REQUIRED_NICKNAME`, `EMAIL_ALREADY_EXISTS`, `NICKNAME_ALREADY_EXISTS`, `INVALID_EMAIL_OR_PASSWORD`, `LOGOUT_SUCCESS`, `USER_NOT_FOUND`, `PRODUCT_NOT_FOUND`, `REQUIRED_PRODUCT_ID`(주문), `REQUIRED_IS_SELF_GIFT`, `REQUIRED_RECEIVER_ID`, `RECEIVER_NOT_FOUND`, `FORBIDDEN_NOT_OWNER`, `ORDER_NOT_FOUND`, `GIFT_NOT_FOUND`, `GIFT_ALREADY_USED`, `UNAUTHORIZED`, `INTERNAL_SERVER_ERROR`

**신규 (M3)**:
- `ALREADY_WISHED`
- `WISHLIST_NOT_FOUND`
- `WISHLIST_REMOVED` (성공 코드)
- `INVALID_CATEGORY_ID`

> 참고: `REQUIRED_PRODUCT_ID`는 기존 주문 생성 API에도 존재하는 코드로, 찜 등록 API(5-1)에서도 동일 이름으로 재사용합니다.

---

## 10. 열린 논의 사항 (결정 완료)

1. **`keyword` 검색 범위** → 상품명(`name`) + 브랜드명(`brand`) 모두 포함하는 것으로 확정.
   - 쿼리: `WHERE name LIKE '%keyword%' OR brand LIKE '%keyword%'`
   - 반영: 3-1 상품 목록 조회/검색 API의 `keyword` 설명에 반영됨

2. **기존 18개 상품 카테고리 매핑 시드 데이터 작성 주체** → 역할 분담 확정
   - BE: 마이그레이션 스크립트(`categories` 테이블 생성, `products.category_id` 컬럼 추가 및 UPDATE 쿼리) 작성
   - FE: 기존 18개 상품이 각각 어떤 카테고리(음료/베이커리/도시락 등)에 속하는지 리스트업하여 BE에 전달
   - 반영: 8-2 `products` 테이블 변경 절에 담당자 정보 반영됨

3. **`brand`/`category` 개념 분리** → 1번 결정에 따라 자연스럽게 정리됨: `brand`는 검색(`keyword`)에 사용, `category`는 필터(`categoryId`)에 사용하는 것으로 역할 분리. 두 필드는 독립적으로 유지.

4. **페이지네이션 재검토 조건** → "상품 수 100개 초과 시 재검토"라는 수치 기준 대신, 실제 응답 속도·트래픽 등에서 성능 이슈가 체감될 때 도입을 검토하는 방향으로 수정.
   - 반영: 0. 설계 원칙 절의 페이지네이션 항목에 반영됨