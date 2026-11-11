# ERD 설계 v2

> **현재 DB 구조를 확인할 때 참고하는 갱신 문서입니다.** 기존 [ERD 설계](ERD-설계)는 이전 설계 기록으로 보존합니다. 문서 갱신은 DB 변경 적용을 뜻하지 않으며, 실제 적용 이력은 별도로 확인합니다.
> 스키마 원본: [db/schema.sql](https://github.com/adapterz/wku-iksan-store-BE/blob/main/db/schema.sql). 후속 변경은 아래 개정 이력에 기록하며, 2026-11-09에는 `develop c581069`과 대조했습니다. 저장소의 서술형 `db/ERD.md`와 Wiki는 갱신 시점이 다를 수 있으므로 구현 확인 시 기준 커밋·스키마·모델을 함께 확인합니다.

**개정 이력**
- 2026-11-11: `develop 3b59864`의 `schema.sql`과 14개 테이블 컬럼명·명명된 제약을 재대조했습니다. `user_sanctions`에 CHECK 제약이 없다는 기존 정정을 유지합니다. 스키마 변경이나 운영 DB 재조회는 하지 않았습니다.
- 2026-11-09: 16장 마이그레이션 목록에 `migrate_gift_cancellation.sql` 누락 보완. 11/7 Bio가 적용 완료를 공유한 뒤 main 배포·팀 운영 확인을 진행했습니다. 담당자 완료 공유와 DB 직접 조회 검증은 구분하며, 이미 적용한 SQL을 재실행하지 않습니다.
- 2026-11-07: [BE #154](https://github.com/adapterz/wku-iksan-store-BE/pull/154)의 미사용 교환권 취소 상태와 최초 취소 시각을 반영했습니다. 9장의 변경은 `develop` 기준이며 운영 DB 적용 여부와는 별개입니다.
- 2026-09-28: 이슈 #90 코드 대조 검토(Ethan) 반영 — `reports.review_author_id_snapshot`(+FK), `user_sanctions.notified_at`(+`idx_sanctions_type_status`), `cart_items` CHECK 제약(`chk_cart_quantity`, `chk_cart_version`) 본문 누락 보완.
- 2026-09-26: `cart_items`, `order_groups`, `reviews`(구현 완료로 전환), `reports`, `inquiries`, `user_sanctions`, `search_logs`, `blocked_keywords` 8개 테이블 신규 반영. `users`(auth_version, role), `products`(status), `orders`(order_group_id 등 스냅샷 컬럼), `gifts`(notified_at, barcode UNIQUE) 컬럼 변경 반영.
- (이전 이력은 원본 [ERD 설계](ERD-설계) 참고)

---

## 1. 전체 구조 개요 (변경)

| 테이블 | 설명 | 관계 |
| --- | --- | --- |
| users | 회원 정보 (`auth_version`, `role` 포함) | 주문자·수신자로 orders 참조, gifts는 orders 경유, wishlists/cart_items/order_groups(1:N), reviews/reports/inquiries/user_sanctions 참조 |
| categories | 상품 카테고리 정보 | products(1:N) |
| products | 상품 정보 (`status` 포함) | orders(1:N), wishlists(1:N), cart_items(1:N), reviews(1:N), categories(N:1) |
| wishlists | 찜(위시리스트) 정보 | users(N:1), products(N:1) |
| cart_items | 장바구니 (신규) | users(N:1), products(N:1) |
| order_groups | 묶음주문/즉시구매 묶음 (신규) | users(발신자/수신자 N:1), orders(1:N) |
| orders | 주문 정보 (`order_group_id`, 상품 스냅샷 포함) | 주문별 발신자·수신자 각 0..1명, 상품 1개, 선물 0..1개, order_groups(N:1, nullable) |
| gifts | 선물함/바코드 정보 (`notified_at`, `cancelled_at`, 바코드 UNIQUE 포함) | 주문 1건당 교환권 0..1개, 교환권 1개당 리뷰 0..1개 |
| reviews | 상품 리뷰 (구현 완료) | products(N:1), gifts(1:1), users(N:0..1) |
| reports | 리뷰 신고 (신규) | reviews(N:0..1), users(신고자 N:0..1) |
| inquiries | 문의하기 (신규) | users(N:1) |
| user_sanctions | 회원 제재(경고/정지) (신규) | users(대상 N:1), users(관리자 N:0..1) |
| search_logs / blocked_keywords | 검색 로그·차단 키워드 (신규) | 다른 테이블과 FK 없음 |

---

## 2. users 테이블 (변경)

```sql
CREATE TABLE users (
    id              BIGINT AUTO_INCREMENT PRIMARY KEY,
    email           VARCHAR(255) NOT NULL,
    password        VARCHAR(255) NOT NULL,
    auth_version    INT UNSIGNED NOT NULL DEFAULT 1,
    role            VARCHAR(20) NOT NULL DEFAULT 'user',
    nickname        VARCHAR(50) COLLATE utf8mb4_0900_ai_ci NOT NULL,
    created_at      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT uq_users_email UNIQUE (email),
    CONSTRAINT uq_users_nickname UNIQUE (nickname)
);
```

- `email`, `nickname`: UNIQUE (원본과 동일)
- `nickname`: `COLLATE utf8mb4_0900_ai_ci`로 대소문자 비구분 (원본과 동일)
- **`auth_version`(신규, #122)**: `INT UNSIGNED NOT NULL DEFAULT 1`, 유효 범위 1~4294967295. 로그인 시 서버 세션에 스냅샷을 저장하고, 비밀번호 변경 시 조건부 UPDATE로 원자적 증가. 상한에서는 변경 자체를 거부(초기화하지 않음). 마이그레이션: [migrate_user_auth_version.sql](https://github.com/adapterz/wku-iksan-store-BE/blob/main/db/migrate_user_auth_version.sql). 상세: [세션 무효화](https://github.com/adapterz/wku-iksan-store-BE/blob/main/docs/BE/SESSION_INVALIDATION.md).
- **`role`(신규, #90 1단계)**: `'user'`(기본) 또는 `'admin'`. `requireAdmin` 미들웨어가 이 값으로 관리자 API 접근을 제어. 마이그레이션: [migrate_admin_role.sql](https://github.com/adapterz/wku-iksan-store-BE/blob/main/db/migrate_admin_role.sql).

---

## 3. categories 테이블 (유지)

```sql
CREATE TABLE categories (
    id              BIGINT AUTO_INCREMENT PRIMARY KEY,
    name            VARCHAR(50) NOT NULL,
    created_at      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT uq_categories_name UNIQUE (name)
);
```

관리자 카테고리 생성/수정 API(`POST`/`PATCH /api/admin/categories`)가 추가됐지만 스키마 변경은 없습니다.

---

## 4. products 테이블 (변경)

```sql
CREATE TABLE products (
    id                 BIGINT AUTO_INCREMENT PRIMARY KEY,
    name               VARCHAR(255) COLLATE utf8mb4_0900_ai_ci NOT NULL,
    brand              VARCHAR(255) COLLATE utf8mb4_0900_ai_ci NOT NULL,
    price              INT NOT NULL,
    thumbnail_url      VARCHAR(500),
    description        TEXT,
    description_image_url VARCHAR(500),
    valid_period       VARCHAR(300),
    usage_method       VARCHAR(300),
    exchange_location  VARCHAR(300),
    caution            VARCHAR(300),
    category_id        BIGINT NOT NULL,
    status             VARCHAR(20) NOT NULL DEFAULT 'active',

    CONSTRAINT fk_products_category FOREIGN KEY (category_id) REFERENCES categories(id) ON DELETE RESTRICT
);

CREATE INDEX idx_products_status ON products (status);
CREATE INDEX idx_products_brand ON products (brand);
```

- `usage_info` 단일 컬럼이 `valid_period`/`usage_method`/`exchange_location`/`caution`으로 분리되고 `description_image_url`이 추가된 것은 원본과 동일(M3 이전 변경).
- **`status`(신규, 관리자 페이지 #90)**: `active`(기본)/`hidden`/`discontinued`. 고객용 상품 목록·상세·랭킹 API는 `active`만 노출하며, 관리자는 `GET /api/admin/products?status=`로 전체 조회. 마이그레이션: [migrate_products_status.sql](https://github.com/adapterz/wku-iksan-store-BE/blob/main/db/migrate_products_status.sql).
- `description_image_url`, 상세 필드 확장 마이그레이션: [migrate_product_description_image.sql](https://github.com/adapterz/wku-iksan-store-BE/blob/main/db/migrate_product_description_image.sql), [migrate_product_detail_fields.sql](https://github.com/adapterz/wku-iksan-store-BE/blob/main/db/migrate_product_detail_fields.sql).

---

## 5. wishlists 테이블 (유지)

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

---

## 6. cart_items 테이블 (추가 — 이슈 #94)

```sql
CREATE TABLE cart_items (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    quantity INT NOT NULL,
    version INT NOT NULL DEFAULT 1,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    CONSTRAINT uq_cart_user_product UNIQUE (user_id, product_id),
    CONSTRAINT chk_cart_quantity CHECK (quantity BETWEEN 1 AND 10),
    CONSTRAINT chk_cart_version CHECK (version > 0),
    CONSTRAINT fk_cart_user FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    CONSTRAINT fk_cart_product FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE
);
```

- `(user_id, product_id)` UNIQUE — 같은 상품은 한 행의 수량으로 합칩니다.
- `quantity`: 1~10 제한. 애플리케이션(`constants/cart.js`)과 **DB `CHECK` 제약(`chk_cart_quantity`) 이중으로 적용** — 우회 경로로도 허용 범위 밖 값이 저장되지 않음. `version`: 낙관적 잠금(수정 시 클라이언트가 조회했던 버전과 일치해야 반영, 불일치 시 `409 CART_CHANGED`)이며 `chk_cart_version`으로 양수만 허용.
- 회원·상품 삭제 시 CASCADE.
- 마이그레이션: [migrate_cart_items.sql](https://github.com/adapterz/wku-iksan-store-BE/blob/main/db/migrate_cart_items.sql).

---

## 7. order_groups 테이블 (추가 — 이슈 #94, #125)

```sql
CREATE TABLE order_groups (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT,
    receiver_id BIGINT,
    sender_nickname_snapshot VARCHAR(50) NOT NULL,
    receiver_nickname_snapshot VARCHAR(50) NOT NULL,
    message VARCHAR(500),
    is_self_gift BOOLEAN NOT NULL,
    total_price BIGINT NOT NULL,
    payment_status VARCHAR(20) NOT NULL,
    idempotency_key VARCHAR(64) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    request_hash CHAR(64) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT uq_group_user_key UNIQUE (user_id, idempotency_key),
    CONSTRAINT chk_group_price CHECK (total_price > 0),
    CONSTRAINT fk_group_sender FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE SET NULL,
    CONSTRAINT fk_group_receiver FOREIGN KEY (receiver_id) REFERENCES users(id) ON DELETE SET NULL
);
```

- 장바구니 묶음주문(`POST /api/order-groups`)과 즉시구매(`POST /api/order-groups/direct`)가 이 테이블을 공유합니다(요청 해시에 `source: direct/cart` 구분자만 다름).
- `(user_id, idempotency_key)` UNIQUE + `request_hash`(정규화된 요청 본문의 SHA-256)로 중복 주문 방지. 키·해시는 ASCII binary 비교.
- 발신자·수신자 FK는 `SET NULL`(탈퇴해도 주문 이력 보존), 닉네임 스냅샷 유지.
- 마이그레이션: [migrate_order_groups.sql](https://github.com/adapterz/wku-iksan-store-BE/blob/main/db/migrate_order_groups.sql).

---

## 8. orders 테이블 (변경)

```sql
CREATE TABLE orders (
    id                           BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id                      BIGINT,
    sender_nickname_snapshot     VARCHAR(50) NOT NULL,
    product_id                   BIGINT NOT NULL,
    receiver_id                  BIGINT,
    receiver_nickname_snapshot   VARCHAR(50) NOT NULL,
    total_price                  INT NOT NULL,
    message                      VARCHAR(500),
    is_self_gift                 BOOLEAN NOT NULL,
    payment_status               VARCHAR(20) NOT NULL,
    order_group_id               BIGINT NULL,
    product_name_snapshot        VARCHAR(255) NULL,
    brand_snapshot                VARCHAR(255) NULL,
    thumbnail_url_snapshot        VARCHAR(500) NULL,
    created_at                   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_orders_group (order_group_id, id),
    CONSTRAINT fk_orders_group FOREIGN KEY (order_group_id) REFERENCES order_groups(id) ON DELETE RESTRICT,
    CONSTRAINT fk_orders_user FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE SET NULL,
    CONSTRAINT fk_orders_product FOREIGN KEY (product_id) REFERENCES products(id),
    CONSTRAINT fk_orders_receiver FOREIGN KEY (receiver_id) REFERENCES users(id) ON DELETE SET NULL
);
```

- 기존 컬럼(회원 FK 정책 포함)은 원본과 동일합니다.
- **신규 컬럼**: `order_group_id`(nullable, 장바구니를 거치지 않은 기존 단건 주문은 NULL), `product_name_snapshot`/`brand_snapshot`/`thumbnail_url_snapshot`(주문 시점 상품 스냅샷 — 신규 단건 주문에도 저장되며, 과거 NULL인 주문은 기존처럼 실시간 조회로 표시).
- `order_groups` 삭제는 RESTRICT(묶음 1건 : 주문 N건, 묶음이 삭제되면 안 됨 — 실제로는 삭제 API가 없어 발생하지 않음).

---

## 9. gifts 테이블 (변경)

```sql
CREATE TABLE gifts (
    id              BIGINT AUTO_INCREMENT PRIMARY KEY,
    order_id        BIGINT NOT NULL,
    barcode         VARCHAR(50) NOT NULL,
    status          VARCHAR(20) NOT NULL,
    used_at         DATETIME,
    notified_at     DATETIME NULL,
    created_at      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    cancelled_at    DATETIME NULL,

    CONSTRAINT uq_gifts_order_id UNIQUE (order_id),
    CONSTRAINT uq_gifts_barcode UNIQUE (barcode),
    CONSTRAINT fk_gifts_order FOREIGN KEY (order_id) REFERENCES orders(id)
);
```

- 기존 FK·UNIQUE 제약은 유지합니다. 교환권 상태는 `unused`에서 `used` 또는 `cancelled`로 바뀝니다.
- **`cancelled_at` (#153):** 최초 취소 시각. 취소 전에는 NULL이고, 취소 후에도 `used_at`은 NULL입니다. 재취소 시 최초 시각은 유지합니다.
- 취소 시 같은 트랜잭션에서 개별 주문 `orders.payment_status`를 `paid → cancelled`로 변경합니다. 실제 환불이 아니며 개별 주문 금액과 `order_groups`의 금액·상태는 바뀌지 않습니다.
- 기존 DB에는 [migrate_gift_cancellation.sql](https://github.com/adapterz/wku-iksan-store-BE/blob/develop/db/migrate_gift_cancellation.sql)로 nullable 컬럼만 추가합니다. 백필이나 seed 재실행은 필요 없습니다.
- **`uq_gifts_barcode`(신규)**: 묶음주문 도입으로 여러 교환권이 한 번에 생성되면서 바코드 충돌 가능성이 생겨 UNIQUE 제약을 추가(crypto 기반 12자리, 충돌 시 최대 5회 재시도). 마이그레이션: [migrate_gift_barcode_unique.sql](https://github.com/adapterz/wku-iksan-store-BE/blob/main/db/migrate_gift_barcode_unique.sql).
- **`notified_at`(신규, #101)**: 선물 도착 안내 확인 시각, 기본 NULL. `gifts.status`/`used_at`(교환권 사용 여부)과는 별개 축입니다. 기존 데이터는 최초 적용 시 `created_at`으로 초기화되어 알림 대상에서 제외됩니다. 마이그레이션: [migrate_gift_notifications.sql](https://github.com/adapterz/wku-iksan-store-BE/blob/main/db/migrate_gift_notifications.sql).

---

## 10. reviews 테이블 (변경 — "구현 예정" → 구현 완료로 갱신)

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

- 원본 설계 초안(당시 10-2장)과 실제 스키마가 **동일**합니다 — CHECK 제약 2개(`rating`, `status`) 모두 실제로 적용됨.
- `gift_id` UNIQUE: 선물 1건당 리뷰 1건, 사용자 직접 삭제 후 재작성 가능.
- 회원 탈퇴 시 `user_id NULL`, 닉네임 스냅샷·내용·별점은 유지.
- `status='hidden'`은 공개 목록·평균·개수에서 제외되지만, 중복 작성 검사와 신고 스냅샷에는 포함(13-4/15장 관리자 모더레이션과 연동).
- 마이그레이션: [migrate_reviews.sql](https://github.com/adapterz/wku-iksan-store-BE/blob/main/db/migrate_reviews.sql). 상세: [db/ERD.md 리뷰 관계](https://github.com/adapterz/wku-iksan-store-BE/blob/main/db/ERD.md#리뷰-관계), [REVIEWS.md](https://github.com/adapterz/wku-iksan-store-BE/blob/main/docs/BE/REVIEWS.md).

---

## 11. reports 테이블 (추가 — 이슈 #90 6절)

```sql
CREATE TABLE reports (
    id                         BIGINT AUTO_INCREMENT PRIMARY KEY,
    review_id                  BIGINT,
    reporter_id                BIGINT,
    review_author_id_snapshot  BIGINT,
    review_content_snapshot    VARCHAR(1000) NOT NULL,
    review_rating_snapshot     TINYINT NOT NULL,
    reason                     VARCHAR(500) NOT NULL,
    status                     VARCHAR(20) NOT NULL DEFAULT 'pending',
    created_at                 DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT uq_reports_review_reporter UNIQUE (review_id, reporter_id),
    CONSTRAINT fk_reports_review
        FOREIGN KEY (review_id) REFERENCES reviews(id) ON DELETE SET NULL,
    CONSTRAINT fk_reports_reporter
        FOREIGN KEY (reporter_id) REFERENCES users(id) ON DELETE SET NULL,
    CONSTRAINT fk_reports_author_snapshot
        FOREIGN KEY (review_author_id_snapshot) REFERENCES users(id) ON DELETE SET NULL
);

CREATE INDEX idx_reports_status_created
    ON reports (status, created_at, id);
```

- 신고 대상은 초기에는 리뷰만 지원(사용자·상품 신고는 범위 밖).
- `review_id`/`reporter_id`는 CASCADE가 아닌 **SET NULL** — 신고 처리 전에 리뷰가 삭제되거나 신고자가 탈퇴해도, 스냅샷(`review_content_snapshot`, `review_rating_snapshot`)이 남아 관리자가 계속 조치 가능.
- `review_author_id_snapshot`: 리뷰가 삭제된 뒤에도 관리자가 제재 화면에서 **작성자를 계속 연결**할 수 있도록 신고 접수 시점의 작성자 ID를 별도로 저장(`fk_reports_author_snapshot`, `ON DELETE SET NULL`). 작성자 계정까지 삭제되면 이 값도 NULL이 되어 연결이 끊김.
- 동일 회원의 동일 리뷰 중복 신고는 `UNIQUE(review_id, reporter_id)`로 금지.
- `status`: `pending`/`dismissed`/`actioned`. `reviews`와 달리 **CHECK 제약 없이 애플리케이션 검증**으로만 통제.
- 마이그레이션: [migrate_reports.sql](https://github.com/adapterz/wku-iksan-store-BE/blob/main/db/migrate_reports.sql).

---

## 12. inquiries 테이블 (추가 — 이슈 #90 8절)

```sql
CREATE TABLE inquiries (
    id                    BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id               BIGINT NOT NULL,
    category              VARCHAR(20) NOT NULL DEFAULT 'general',
    content               VARCHAR(1000) NOT NULL,
    admin_reply           VARCHAR(1000),
    resolved_sanction_id  BIGINT,
    status                VARCHAR(20) NOT NULL DEFAULT 'pending',
    created_at            DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT fk_inquiries_user
        FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE INDEX idx_inquiries_status_created
    ON inquiries (status, created_at, id);

CREATE INDEX idx_inquiries_user_created
    ON inquiries (user_id, created_at, id);
```

- 계정 삭제 시 문의도 함께 삭제(`user_id` CASCADE) — 신고/제재와 달리 탈퇴 후 보존할 실익이 없는 개인 기록으로 판단.
- `category`: `general`/`sanction_appeal` 두 가지, 별도 테이블로 분리하지 않고 관리자 큐 구분 용도로만 사용.
- `resolved_sanction_id`: FK가 아닌 일반 컬럼 — 정지 이의제기를 승인하며 함께 지정한 `sanctionId`를 기록(sanctionId 없이 처리하면 NULL). 답변 재시도 판정 시 답변 문구와 이 값을 함께 비교해, 문구만 같고 대상 정지가 다른 요청을 재시도로 오인하지 않도록 함.
- `status`: `pending`/`answered`, CHECK 제약 없이 애플리케이션 검증.
- 마이그레이션: [migrate_inquiries.sql](https://github.com/adapterz/wku-iksan-store-BE/blob/main/db/migrate_inquiries.sql).

---

## 13. user_sanctions 테이블 (추가 — 이슈 #90 7절)

```sql
CREATE TABLE user_sanctions (
    id              BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id         BIGINT NOT NULL,
    type            VARCHAR(20) NOT NULL,
    reason          VARCHAR(500) NOT NULL,
    issued_by       BIGINT,
    ends_at         DATETIME,
    status          VARCHAR(20) NOT NULL DEFAULT 'active',
    notified_at     DATETIME NULL,
    created_at      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT fk_sanctions_user
        FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    CONSTRAINT fk_sanctions_admin
        FOREIGN KEY (issued_by) REFERENCES users(id) ON DELETE SET NULL
);

CREATE INDEX idx_sanctions_user_created
    ON user_sanctions (user_id, created_at, id);

CREATE INDEX idx_sanctions_type_status
    ON user_sanctions (type, status);
```

- `type`: `warning`(경고, `ends_at` NULL) / `suspension`(정지, `ends_at` 필수).
- 경고가 이미 1건 이상 있는 유저에게 또 경고를 시도하면 애플리케이션 레벨에서 거부(자동 격상 없음, 관리자가 명시적으로 `suspension`을 다시 요청해야 함).
- `status`: `active`/`lifted`. **정지의 자연 만료는 상태를 바꾸지 않고, 조회 시점에 `ends_at`으로 판단**(SQL `NOW()` 대신 Node 시계로 비교 — DB/서버 타임존 오차 방지).
- `notified_at`: 알림함(이슈 #97) 미확인 경고 판단용. **대상은 `type='warning'`뿐** — 정지는 별도 알림 흐름이 없고, `status='lifted'`로 해제된 경고도 `notified_at`이 NULL이면 계속 미확인 알림 대상에 포함됨([API 설계 v2 — 본인 제재 안내](API-설계-v2#sanction-notifications) 참고).
- `idx_sanctions_type_status`는 관리자 대시보드의 활성 정지 조회(`type='suspension' AND status='active'`)를 지원.
- `user_id`는 CASCADE(유저 삭제 시 제재 기록도 함께 삭제 — 단, `DELETE /api/users/me`가 활성 정지 중엔 삭제 자체를 막으므로 실제로는 `lifted`/만료된 기록만 CASCADE로 사라짐), `issued_by`는 SET NULL(제재를 내린 관리자가 나중에 탈퇴해도 제재 기록은 유지).
- 이 테이블에는 CHECK 제약을 두지 않음(`type`·`status` 값은 애플리케이션에서 검증).
- 마이그레이션: [migrate_user_sanctions.sql](https://github.com/adapterz/wku-iksan-store-BE/blob/main/db/migrate_user_sanctions.sql), [migrate_sanction_notification.sql](https://github.com/adapterz/wku-iksan-store-BE/blob/main/db/migrate_sanction_notification.sql)(알림함 관련 보강).

---

## 14. search_logs / blocked_keywords 테이블 (추가 — 이슈 #136)

```sql
CREATE TABLE search_logs (
    id                  BIGINT AUTO_INCREMENT PRIMARY KEY,
    keyword             VARCHAR(100) NOT NULL,
    normalized_keyword  VARCHAR(100) COLLATE utf8mb4_0900_ai_ci NOT NULL,
    result_count        INT NOT NULL DEFAULT 0,
    client_hash         CHAR(64) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    searched_at         DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_search_logs_searched_at
    ON search_logs (searched_at);

CREATE INDEX idx_search_logs_keyword_searched_at
    ON search_logs (normalized_keyword, searched_at);

CREATE TABLE blocked_keywords (
    id                  BIGINT AUTO_INCREMENT PRIMARY KEY,
    normalized_keyword  VARCHAR(100) COLLATE utf8mb4_0900_ai_ci NOT NULL,
    created_at          DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT uq_blocked_keywords_keyword UNIQUE (normalized_keyword)
);
```

- `search_logs`: 다른 테이블과 FK 없음(회원 여부와 무관하게 기록). `client_hash`는 로그인 회원이면 `user_id` 기반, 비회원이면 `IP+User-Agent` 기반 SHA-256 해시 — **원본 IP/식별자는 저장하지 않음**.
- **14일 보관**: 애플리케이션(`searchLogModel.startSearchLogCleanupSchedule`)이 하루 주기로 `searched_at < NOW() - 14일`인 행을 DELETE. 전용 cron 인프라가 없어 단일 BE 프로세스 내 `setInterval`로 처리.
- `blocked_keywords`: 인기 검색어 집계에서 제외할 정규화 키워드 목록. 등록/조회 API는 없고 테이블만 존재(필요 시 DB에 직접 등록).
- 마이그레이션: [migrate_search_logs.sql](https://github.com/adapterz/wku-iksan-store-BE/blob/main/db/migrate_search_logs.sql).

---

## 15. 관계 요약 (변경 — ERD 텍스트 표현 전체 갱신)

```
users (0..1) ──< (N) orders
users (0..1) ──< (N) order_groups   (발신자/수신자, SET NULL)
users (0..1) ──< (N) gifts           (간접 관계: orders.receiver_id 경유, 직접 FK 없음)
users (1)    ──< (N) wishlists       [ON DELETE CASCADE]
users (1)    ──< (N) cart_items      [ON DELETE CASCADE]
users (0..1) ──< (N) reviews         [ON DELETE SET NULL]
users (0..1) ──< (N) reports         (신고자, SET NULL)
users (1)    ──< (N) inquiries       [ON DELETE CASCADE]
users (1)    ──< (N) user_sanctions  (대상, CASCADE)
users (0..1) ──< (N) user_sanctions  (issued_by 관리자, SET NULL)

products (1) ──< (N) orders
products (1) ──< (N) wishlists       [ON DELETE CASCADE]
products (1) ──< (N) cart_items      [ON DELETE CASCADE]
products (1) ──< (N) reviews         [ON DELETE RESTRICT]
categories (1) ──< (N) products      [ON DELETE RESTRICT]

order_groups (1) ──< (N) orders      [ON DELETE RESTRICT]
orders (1) ── (0..1) gifts           [gifts.order_id UNIQUE]
gifts (1) ── (0..1) reviews          [reviews.gift_id UNIQUE]
reviews (0..1) ──< (N) reports       [ON DELETE SET NULL]

search_logs, blocked_keywords: 다른 테이블과 FK 없음
```

---

## 16. 마이그레이션 파일 종합 (추가)

| 파일 | 관련 기능 |
| --- | --- |
| migrate_admin_role.sql | users.role, requireAdmin |
| migrate_reviews.sql | reviews 테이블 |
| migrate_cart_items.sql | cart_items 테이블 |
| migrate_order_groups.sql | order_groups 테이블, orders 확장 컬럼 |
| migrate_gift_barcode_unique.sql | gifts.barcode UNIQUE |
| migrate_gift_notifications.sql | gifts.notified_at |
| migrate_gift_cancellation.sql | gifts.cancelled_at, 최초 취소 시각. 기존 상태·금액 백필 없음 |
| migrate_reports.sql | reports 테이블 |
| migrate_inquiries.sql | inquiries 테이블 |
| migrate_user_sanctions.sql | user_sanctions 테이블 |
| migrate_sanction_notification.sql | 제재 알림함 보강 |
| migrate_user_auth_version.sql | users.auth_version |
| migrate_products_status.sql | products.status |
| migrate_product_description_image.sql / migrate_product_detail_fields.sql | products 상세 필드 |
| migrate_order_nickname_snapshot.sql / migrate_orders_fk_set_null.sql / migrate_report_author_id_snapshot.sql | 스냅샷·FK 정책 보강 |
| migrate_perf_indexes.sql | 성능 인덱스 보강 |
| migrate_search_logs.sql | search_logs, blocked_keywords |

각 파일의 정확한 적용 순서·백업/검증 절차는 해당 기능의 `docs/BE/*.md` 문서를 따릅니다(예: [CART_ORDER_GROUPS.md](https://github.com/adapterz/wku-iksan-store-BE/blob/main/docs/BE/CART_ORDER_GROUPS.md) 4장, [GIFT_NOTIFICATIONS.md](https://github.com/adapterz/wku-iksan-store-BE/blob/main/docs/BE/GIFT_NOTIFICATIONS.md) 3장). **이 위키 문서 갱신 자체는 운영 DB에 아무 영향도 주지 않습니다.**

---

## 17. 참고 (추가)

전체 CREATE문 원본: [db/schema.sql](https://github.com/adapterz/wku-iksan-store-BE/blob/main/db/schema.sql). 서술형 최신 문서(테이블별 근거·PR 링크 포함): [db/ERD.md](https://github.com/adapterz/wku-iksan-store-BE/blob/main/db/ERD.md).
