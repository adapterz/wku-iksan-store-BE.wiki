# ERD 재설계 초안 (전체 통합본: 기존 ERD + M3 신규 — 카테고리 / 찜)

> 본 문서는 기존 [ERD 설계](ERD-설계) 페이지를 수정하지 않고, [API 재설계 초안](API-재설계-초안)에 반영된 M3(찜/검색/카테고리) 신규 기능을 스키마에 반영해
> **기존 테이블 + 신규 테이블을 처음부터 끝까지 하나로 재정리한 전체 재설계 초안**입니다.
> "변경 없음"은 기존 ERD 설계와 동일, "신규"/"변경"만 실제 변경 사항입니다.

**개정 이력**
- 2026-08-04: [API 재설계 초안](API-재설계-초안) 8장(DB 스키마 변경) 기준으로 최초 작성 — `categories`, `wishlists` 테이블 신규, `products.category_id` 컬럼 추가
- 2026-08-04: 재검토 — `users.nickname`에 실제 스키마 기준 `COLLATE utf8mb4_0900_ai_ci` 반영(기존 참고 페이지가 반영 전 버전이었음), `products.name`/`brand` 콜레이션 근거 문구 보강

---

## 1. 전체 구조 개요

| 테이블 | 설명 | 관계 | 비고 |
| --- | --- | --- | --- |
| users | 회원 정보 | orders(1:N), gifts(1:N, receiver/sender), wishlists(1:N) | 변경 없음 |
| categories | 상품 카테고리 정보 | products(1:N) | 신규 |
| products | 상품 정보 | orders(1:N), wishlists(1:N), categories(N:1) | 변경 (`category_id` 추가) |
| orders | 주문 정보 | users(N:1), products(N:1), gifts(1:1) | 변경 없음 |
| gifts | 선물함/바코드 정보 | orders(1:1), users(N:1, receiver/sender) | 변경 없음 |
| wishlists | 찜(위시리스트) 정보 | users(N:1), products(N:1) | 신규 |

---

## 2. users 테이블 — 변경 없음

API 명세: 1-1(회원가입), 1-2(로그인), 2-1(유저 검색) 반영

```sql
CREATE TABLE users (
    id              BIGINT AUTO_INCREMENT PRIMARY KEY,
    email           VARCHAR(255) NOT NULL,
    password        VARCHAR(255) NOT NULL,
    nickname        VARCHAR(50) COLLATE utf8mb4_0900_ai_ci NOT NULL,
    created_at      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT uq_users_email UNIQUE (email),
    CONSTRAINT uq_users_nickname UNIQUE (nickname)
);
```

- `email`, `nickname` : UNIQUE 적용 → 409 EMAIL_ALREADY_EXISTS, 409 NICKNAME_ALREADY_EXISTS 응답 근거
- `nickname` : `COLLATE utf8mb4_0900_ai_ci`로 대소문자 비구분 통일 (`db/migrate_nickname_collation.sql`로 별도 반영됨, M3 범위는 아니지만 실제 스키마 기준으로 표기). [API 재설계 초안](API-재설계-초안) 1-1의 "영문 대소문자를 구분하지 않고 중복 처리"가 이 콜레이션으로 구현됨

---

## 3. categories 테이블 — 신규

API 명세: [API 재설계 초안](API-재설계-초안) 4-1(카테고리 목록 조회), 8-1(DB 스키마 변경) 반영

```sql
CREATE TABLE categories (
    id              BIGINT AUTO_INCREMENT PRIMARY KEY,
    name            VARCHAR(50) NOT NULL,
    created_at      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT uq_categories_name UNIQUE (name)
);
```

- `id` : 기존 테이블(`users`, `products` 등)과 동일하게 BIGINT로 통일
- `name` : UNIQUE 적용, 카테고리명 중복 방지 (예: 음료, 베이커리, 도시락)
- 표시 순서는 별도 컬럼 없이 `id` 오름차순(`ORDER BY id ASC`)으로 고정합니다. 현재 카테고리 수가 적고 순서 변경 기능도 없어 `display_order` 컬럼은 두지 않으며, 추후 노출 순서를 자유롭게 바꿔야 하는 요구가 생기면 그때 추가합니다
- flat 구조(단일 depth), 상위/하위 분류 없음

---

## 4. products 테이블 — 변경 (`category_id` 컬럼 추가)

API 명세: 3-1(상품 목록 조회/검색/카테고리 필터), 3-2(상품 상세 조회), 8-2(DB 스키마 변경) 반영

```sql
CREATE TABLE products (
    id              BIGINT AUTO_INCREMENT PRIMARY KEY,
    name            VARCHAR(255) NOT NULL,
    brand           VARCHAR(255) NOT NULL,
    price           INT NOT NULL,
    thumbnail_url   VARCHAR(500),
    description     TEXT,
    usage_info      VARCHAR(500),
    category_id     BIGINT NOT NULL,

    CONSTRAINT fk_products_category FOREIGN KEY (category_id) REFERENCES categories(id) ON DELETE RESTRICT
);
```

- `category_id` : 신규 추가 컬럼. `categories(id)` 참조, `ON DELETE RESTRICT`(연결된 상품이 있으면 카테고리 삭제 차단, 카테고리 없는 상품이 생기는 것을 방지)
- `brand` : 기존 그대로 유지(매장명 성격). category(상품 유형)와 brand(매장명)는 별개 축으로 취급하며, 이번 범위에서 Store 테이블 정규화는 하지 않음
- `usage_info` : 기존과 동일, 유효기간 등 이용 안내 문구를 텍스트로만 저장 (예: "발급일로부터 30일 이내 사용 가능"). 별도 유효기간 필드/자동 만료 기능 없음
- `name`, `brand` : 별도 `COLLATE` 지정 없이 DB 기본 콜레이션(`utf8mb4_unicode_ci`, 대소문자 비구분)을 그대로 따릅니다. [API 재설계 초안](API-재설계-초안) 3-1의 "keyword 검색은 대소문자를 구분하지 않는다"는 정책이 이 기본 콜레이션에 근거합니다
- 위 CREATE문은 마이그레이션 완료 후 최종 스키마 기준입니다. 마이그레이션 중간 단계에서는 `category_id`가 `NULL` 허용 상태를 거치며, 데이터 매핑·검증 완료 후 `NOT NULL`로 전환합니다 (8번 "마이그레이션 순서" 참고)

---

## 5. orders 테이블 — 변경 없음

API 명세: 6-1(주문 생성), 6-2(주문 상세 조회) 반영

```sql
CREATE TABLE orders (
    id              BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id         BIGINT NOT NULL,
    product_id      BIGINT NOT NULL,
    receiver_id     BIGINT NOT NULL,
    total_price     INT NOT NULL,
    message         VARCHAR(500),
    is_self_gift    BOOLEAN NOT NULL,
    payment_status  VARCHAR(20) NOT NULL,
    created_at      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT fk_orders_user FOREIGN KEY (user_id) REFERENCES users(id),
    CONSTRAINT fk_orders_product FOREIGN KEY (product_id) REFERENCES products(id),
    CONSTRAINT fk_orders_receiver FOREIGN KEY (receiver_id) REFERENCES users(id)
);
```

- `user_id` : 주문자(로그인 유저)
- `receiver_id` : 선물함 소유자. `is_self_gift = true`인 경우에도 주문자 본인의 `id`를 그대로 저장 (null 없음)
- `payment_status` : ENUM/CHECK 미사용, 일반 문자열 컬럼. 저장값은 `paid`로 소문자 통일
- `status`, `used_at` 관련 컬럼은 **orders에 두지 않음** (gifts에서만 관리)
- `user_id`, `product_id` FK는 `ON DELETE` 절이 없어 기본값인 RESTRICT로 동작 (7번 wishlists 테이블 설명의 CASCADE 상호작용 참고)

---

## 6. gifts 테이블 — 변경 없음

API 명세: 7-1(받은 선물 조회), 7-2(선물 바코드 상세 조회), 7-3(바코드 사용) 반영

```sql
CREATE TABLE gifts (
    id              BIGINT AUTO_INCREMENT PRIMARY KEY,
    order_id        BIGINT NOT NULL,
    barcode         VARCHAR(50) NOT NULL,
    status          VARCHAR(20) NOT NULL,
    used_at         DATETIME,
    created_at      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT uq_gifts_order_id UNIQUE (order_id),
    CONSTRAINT fk_gifts_order FOREIGN KEY (order_id) REFERENCES orders(id)
);
```

- `order_id` : UNIQUE 적용 → orders와 1대1 관계 보장
- `barcode` : 바코드 문자열 하나만 저장 (이미지 URL 컬럼 없음)
- `status` : ENUM/CHECK 미사용, 일반 문자열 컬럼. 저장값은 `unused`, `used`로 소문자 통일
- `used_at` : 선물 사용 시각. 선물 사용 여부 관련 정보는 gifts 테이블에서만 관리

---

## 7. wishlists 테이블 — 신규

API 명세: 5-1(찜 등록), 5-2(찜 해제), 5-3(내 찜 목록 조회), 8-3(DB 스키마 변경) 반영

```sql
CREATE TABLE wishlists (
    id              BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id         BIGINT NOT NULL,
    product_id      BIGINT NOT NULL,
    created_at      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT uq_wishlists_user_product UNIQUE (user_id, product_id),
    CONSTRAINT fk_wishlists_user FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    CONSTRAINT fk_wishlists_product FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE
);
```

- `(user_id, product_id)` : UNIQUE 적용 → 중복 찜 방지. 동시 요청으로 이 제약이 위반되는 경우에도 500이 아닌 `409 PRODUCT_ALREADY_WISHED`로 변환해서 응답
- FK는 `user_id`, `product_id` 모두 `ON DELETE CASCADE`로 확정 — 회원 탈퇴나 상품 삭제가 실제로 일어나면 관련 찜 데이터도 함께 삭제되는 것이 자연스럽다는 판단
- 다만 `orders` 테이블도 `user_id`/`product_id`를 참조하고 있고, 이 FK들은 `ON DELETE` 절이 없어 기본값인 RESTRICT로 동작합니다. 즉 주문 이력이 있는 회원·상품은 `orders` FK가 먼저 삭제를 막기 때문에, `wishlists`의 CASCADE가 실제로 실행되는 경우는 "주문 이력은 없지만 찜만 한" 회원·상품을 삭제할 때로 한정됩니다
- 회원 탈퇴·상품 삭제 자체의 정책(예: 소프트 삭제 여부)은 이 문서(M3 찜/검색/카테고리)의 범위가 아니며, 해당 기능을 별도로 설계할 때 그 문서에서 함께 정의합니다
- 찜 여부(`isWished`)는 상품 목록/상세 응답에 포함하지 않고, FE에서 상품 정보와 `GET /api/wishlists` 응답을 상품 ID 기준으로 조합해서 표시합니다 (`sessionStorage` 캐시 문제 방지 목적)

---

## 8. 마이그레이션 순서 (M3 신규 스키마 적용)

1. `categories` 테이블 생성
2. 카테고리 데이터 등록
3. `products.category_id` 컬럼을 NULL 허용으로 추가
4. 기존 18개 상품 카테고리 매핑 (BE: 마이그레이션 스크립트 작성 / FE: 카테고리 리스트업 후 전달, `db/seed.sql`의 모든 상품에도 반영)
5. 매핑 누락 확인:
   - `category_id IS NULL`인 상품이 0개인지 확인: `SELECT COUNT(*) AS unmapped_count FROM products WHERE category_id IS NULL;`
   - 존재하지 않는 카테고리 ID를 참조하는 상품이 없는지 확인: `SELECT p.id, p.name, p.category_id FROM products p LEFT JOIN categories c ON c.id = p.category_id WHERE p.category_id IS NULL OR c.id IS NULL;`
6. 검증 완료 후 `products.category_id`를 `NOT NULL`로 전환하고 `categories(id)` FK 제약(`ON DELETE RESTRICT`)을 적용
7. `wishlists` 테이블 생성

> 현재 M3 범위에는 카테고리 생성·삭제 API 자체가 없고 `GET /api/categories` 조회만 존재하므로, `ON DELETE RESTRICT` 제약은 우선 DB 레벨 보호 장치이며 실제로 걸리는 시점은 향후 카테고리 관리 API가 추가된 이후입니다. 그때를 대비해 FK 위반이 500이 아닌 `409 CATEGORY_IN_USE`로 응답하도록 코드를 미리 정의해둔 상태입니다 (아직 호출되는 곳 없음).

---

## 9. 관계 요약 (ERD 텍스트 표현)

```
users (1) ──< (N) orders
users (1) ──< (N) gifts           (receiver 조회는 orders.receiver_id를 경유)
users (1) ──< (N) wishlists       [wishlists.user_id, ON DELETE CASCADE]
products (1) ──< (N) orders
products (1) ──< (N) wishlists    [wishlists.product_id, ON DELETE CASCADE]
categories (1) ──< (N) products   [products.category_id, ON DELETE RESTRICT]
orders (1) ── (1) gifts           [gifts.order_id UNIQUE]
```

- `users.id` → `orders.user_id` (주문자)
- `users.id` → `orders.receiver_id` (받는 사람)
- `users.id` → `wishlists.user_id`
- `products.id` → `orders.product_id`
- `products.id` → `wishlists.product_id`
- `categories.id` → `products.category_id`
- `orders.id` → `gifts.order_id` (1:1, UNIQUE)
