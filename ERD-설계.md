# ERD 설계

> 2026-09-04: 기존 상품·주문 스키마를 develop `4c58115` 기준으로 정리했습니다. **10장의 reviews는 구현 예정 설계이며 현재 schema.sql·운영 DB에 존재한다는 의미가 아닙니다.** 운영 반영은 [배포·마이그레이션 이슈 #87](https://github.com/adapterz/wku-iksan-store-BE/issues/87)과 별도 관리합니다.

**개정 이력**
- 2026-08-04: [API 재설계 초안](API-재설계-초안) 8장(DB 스키마 변경) 기준으로 최초 작성 — `categories`, `wishlists` 테이블 신규, `products.category_id` 컬럼 추가
- 2026-08-04: 재검토 — `users.nickname`에 실제 스키마 기준 `COLLATE utf8mb4_0900_ai_ci` 반영(기존 참고 페이지가 반영 전 버전이었음), `products.name`/`brand` 콜레이션 근거 문구 보강

---

## 1. 전체 구조 개요

| 테이블 | 설명 | 관계 |
| --- | --- | --- |
| users | 회원 정보 | 주문자·수신자로 orders 참조, gifts는 orders 경유, wishlists(1:N) |
| categories | 상품 카테고리 정보 | products(1:N) |
| products | 상품 정보 | orders(1:N), wishlists(1:N), categories(N:1) |
| orders | 주문 정보 | 주문별 발신자·수신자 각각 0..1명, 상품 1개, 선물 0..1개 |
| gifts | 선물함/바코드 정보 | 선물별 주문 정확히 1건, 회원은 orders 경유(직접 FK 없음) |
| wishlists | 찜(위시리스트) 정보 | users(N:1), products(N:1) |

---

## 2. users 테이블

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

## 3. categories 테이블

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

## 4. products 테이블 (`category_id` 컬럼 추가)

API 명세: 3-1(상품 목록 조회/검색/카테고리 필터), 3-2(상품 상세 조회), 8-2(DB 스키마 변경) 반영

```sql
CREATE TABLE products (
    id              BIGINT AUTO_INCREMENT PRIMARY KEY,
    name            VARCHAR(255) COLLATE utf8mb4_0900_ai_ci NOT NULL,
    brand           VARCHAR(255) COLLATE utf8mb4_0900_ai_ci NOT NULL,
    price           INT NOT NULL,
    thumbnail_url   VARCHAR(500),
    description     TEXT,
    description_image_url VARCHAR(500),
    valid_period    VARCHAR(300),
    usage_method    VARCHAR(300),
    exchange_location VARCHAR(300),
    caution         VARCHAR(300),
    category_id     BIGINT NOT NULL,

    CONSTRAINT fk_products_category FOREIGN KEY (category_id) REFERENCES categories(id) ON DELETE RESTRICT
);
```

- `category_id` : 신규 추가 컬럼. `categories(id)` 참조, `ON DELETE RESTRICT`(연결된 상품이 있으면 카테고리 삭제 차단, 카테고리 없는 상품이 생기는 것을 방지)
- `brand` : 기존 그대로 유지(매장명 성격). category(상품 유형)와 brand(매장명)는 별개 축으로 취급하며, 이번 범위에서 Store 테이블 정규화는 하지 않음
- 기존 `usage_info`는 `valid_period`, `usage_method`, `exchange_location`, `caution`으로 분리되었습니다. `description_image_url`은 상품설명 이미지입니다. 이 필드들은 안내 콘텐츠이며 자동 만료 기능을 의미하지 않습니다.
- `name`, `brand` : COLLATE utf8mb4_0900_ai_ci로 명시 지정 (대소문자 비구분), 이 콜레이션에 근거합니다
- 위 CREATE문은 마이그레이션 완료 후 최종 스키마 기준입니다. 마이그레이션 중간 단계에서는 `category_id`가 `NULL` 허용 상태를 거치며, 데이터 매핑·검증 완료 후 `NOT NULL`로 전환합니다 (8번 "마이그레이션 순서" 참고)

---

## 5. orders 테이블

API 명세: 6-1(주문 생성), 6-2(주문 상세 조회) 반영

```sql
CREATE TABLE orders (
    id              BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id         BIGINT,
    sender_nickname_snapshot VARCHAR(50) NOT NULL,
    product_id      BIGINT NOT NULL,
    receiver_id     BIGINT,
    receiver_nickname_snapshot VARCHAR(50) NOT NULL,
    total_price     INT NOT NULL,
    message         VARCHAR(500),
    is_self_gift    BOOLEAN NOT NULL,
    payment_status  VARCHAR(20) NOT NULL,
    created_at      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT fk_orders_user FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE SET NULL,
    CONSTRAINT fk_orders_product FOREIGN KEY (product_id) REFERENCES products(id),
    CONSTRAINT fk_orders_receiver FOREIGN KEY (receiver_id) REFERENCES users(id) ON DELETE SET NULL
);
```

- `user_id` : 주문자. 탈퇴 시 NULL로 변경합니다.
- `receiver_id` : 수신자. 본인 선물도 생성 시 본인 ID를 저장하지만 수신자 탈퇴 시 NULL이 됩니다.
- `sender_nickname_snapshot`, `receiver_nickname_snapshot`: 주문 당시 닉네임. 회원 탈퇴·닉네임 변경 후에도 주문·선물 조회에서 사용합니다.
- `payment_status` : ENUM/CHECK 미사용, 일반 문자열 컬럼. 저장값은 `paid`로 소문자 통일
- `status`, `used_at` 관련 컬럼은 **orders에 두지 않음** (gifts에서만 관리)
- 회원 FK는 SET NULL로 계정 연결만 해제합니다. 상품 FK는 삭제를 제한하여 주문 이력을 보존합니다.

---

## 6. gifts 테이블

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

## 7. wishlists 테이블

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
- 회원 탈퇴 시 주문의 회원 FK는 SET NULL, 찜은 CASCADE로 삭제됩니다. 주문이 있는 상품은 상품 FK의 삭제 제한이 먼저 적용됩니다.
- 리뷰는 계정 탈퇴 후 유지하도록 설계합니다(10장). 주문·리뷰가 연결된 상품은 물리 삭제 대신 판매 중지·숨김 방향으로 관리자 설계와 연계합니다.
- 찜 여부(`isWished`)는 상품 목록/상세 응답에 포함하지 않고, FE에서 상품 정보와 `GET /api/wishlists` 응답을 상품 ID 기준으로 조합해서 표시합니다 (`sessionStorage` 캐시 문제 방지 목적)

---

## 8. 기존 카테고리·찜 마이그레이션 이력

> 아래는 기존 작업의 절차입니다. 리뷰 도입 시 다시 실행할 목록이 아닙니다. 리뷰 배포 순서는 10장을 따릅니다.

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
users (0..1) ──< (N) orders
users (0..1) ──< (N) gifts       (간접 관계: orders.receiver_id 경유, 직접 FK 없음)
users (1) ──< (N) wishlists       [wishlists.user_id, ON DELETE CASCADE]
products (1) ──< (N) orders
products (1) ──< (N) wishlists    [wishlists.product_id, ON DELETE CASCADE]
categories (1) ──< (N) products   [products.category_id, ON DELETE RESTRICT]
orders (1) ── (0..1) gifts           [gifts.order_id UNIQUE]
```

- `users.id` → `orders.user_id` (주문자)
- `users.id` → `orders.receiver_id` (받는 사람)
- `users.id` → `wishlists.user_id`
- `products.id` → `orders.product_id`
- `products.id` → `wishlists.product_id`
- `categories.id` → `products.category_id`
- `orders.id` → `gifts.order_id` (주문 1건당 선물 0..1건, UNIQUE)

---

## 10. reviews 테이블 — 구현 예정

설계·검토: [리뷰 페이지 설계 이슈 #77](https://github.com/adapterz/wku-iksan-store-BE/issues/77). 담당: Ethan. API: [API 설계 12장](API-설계#12-리뷰-api--구현-예정).

### 10-1. 관계와 보존 정책

- 상품 1건 → 리뷰 0..N건, 상품 1건 → 주문 0..N건.
- 주문 1건 → 선물 0..1건(`gifts.order_id UNIQUE`).
- 선물 1건 → 리뷰 0..1건(`reviews.gift_id UNIQUE`).
- 리뷰 1건 → 회원 0..1명. 회원 탈퇴 시 `user_id NULL`, 리뷰·별점·작성 당시 닉네임 유지.
- 공개 조회는 작성 당시 닉네임을 사용하고 탈퇴 여부는 공개하지 않습니다.
- 리뷰의 product_id는 선물에 연결된 주문에서, user_id는 검증된 로그인 세션에서 결정합니다. 클라이언트가 관계 ID나 status를 변경하지 못하게 합니다.
- 사용자 직접 리뷰 삭제는 행 삭제이며 같은 선물로 재작성할 수 있습니다. 계정 삭제 시 리뷰 보존과는 별개입니다.

### 10-2. 테이블·인덱스 초안

```sql
CREATE TABLE reviews (
    id                          BIGINT AUTO_INCREMENT PRIMARY KEY,
    product_id                  BIGINT NOT NULL,
    gift_id                     BIGINT NOT NULL,
    user_id                     BIGINT,
    reviewer_nickname_snapshot  VARCHAR(50) COLLATE utf8mb4_0900_ai_ci NOT NULL,
    rating                      TINYINT NOT NULL,
    content                     VARCHAR(1000) NOT NULL,
    status                      VARCHAR(20) NOT NULL DEFAULT 'visible',
    created_at                  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at                  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
                                ON UPDATE CURRENT_TIMESTAMP,

    CONSTRAINT uq_reviews_gift UNIQUE (gift_id),
    CONSTRAINT chk_reviews_rating CHECK (rating BETWEEN 1 AND 5),
    CONSTRAINT chk_reviews_status CHECK (status IN ('visible', 'hidden')),
    CONSTRAINT fk_reviews_product
        FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE RESTRICT,
    CONSTRAINT fk_reviews_gift
        FOREIGN KEY (gift_id) REFERENCES gifts(id) ON DELETE RESTRICT,
    CONSTRAINT fk_reviews_user
        FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE SET NULL
);

CREATE INDEX idx_reviews_product_status_created
    ON reviews (product_id, status, created_at, id);

CREATE INDEX idx_reviews_user_created
    ON reviews (user_id, created_at, id);
```

- `status`는 초기 visible만 생성하고 관리자 숨김·복구는 후속 범위입니다.
- hidden은 공개 목록·평균·개수에서 제외하지만 중복 리뷰 검사와 선물함 리뷰 조인에는 포함합니다.
- 별점 정렬은 rating 이후 created_at/id 내림차순으로 순서를 고정합니다. 별점 전용 인덱스는 측정 후 검토합니다.
- DB UNIQUE 위반은 API에서 409로 변환하고, FK·CHECK·조회 SQL은 실제 로컬 MySQL에서도 검증합니다.

### 10-3. CHECK 도입·관리자 연계

CHECK는 리뷰 테이블에 우선 적용하며 기존 테이블 전체를 변경하지 않습니다.
BE에서 별점·상태를 검증하고 DB에서도 허용 범위를 제한합니다.
로컬·운영 DB의 `SELECT VERSION()`으로 MySQL 8.0.16 이상을 확인해야 하며 collation만으로 세부 버전을 확정하지 않습니다.
[MySQL CHECK 설명](https://dev.mysql.com/blog-archive/mysql-8-0-16-introducing-check-constraint/)

상품의 물리 삭제는 기존 orders.product_id FK도 제한합니다. 리뷰 FK의 RESTRICT는 이력 보존 방향을 유지합니다.
상품 판매 중지·숨김에 필요한 컬럼과 관리자 API는 Aon과 별도 설계에서 확정하며, 이번에는 구현하지 않습니다.

### 10-4. 작업·운영 반영 순서

1. 이슈·Wiki 설계 정리 및 검토.
2. 후속 구현 작업에서 `db/migrate_reviews.sql`, `db/schema.sql`, `db/ERD.md` 반영.
3. 로컬 DB 버전·제약 확인, API 구현·통합 테스트·샘플 검증.
4. **#87의 운영 DB 반영·배포·검증 완료를 담당자에게 확인.**
5. 운영 DB 버전 확인·백업 → 리뷰 마이그레이션·제약 확인 → BE 배포·검증 → FE 연동.

이 문서의 SQL은 설계 예시입니다. 이번 문서 정리에서는 SQL 파일이나 운영 DB를 변경하지 않습니다.
