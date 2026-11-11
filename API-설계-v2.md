# API 설계 v2

> 현재 구현의 요청·응답과 정책을 정리합니다. 문서 갱신은 새로운 정책이나 기능의 확정을 뜻하지 않습니다.
> 최초 작성 기준: `develop` 병합 커밋 `8e050d1`. 후속 변경은 아래 개정 이력에 기록하며, 2026-11-09 보완은 `develop c581069`의 구현을 대조했습니다.

출처: [API 설계](API-설계) · 구현 기준 `develop c581069`

**개정 이력**
- 2026-11-11: health를 포함해 명시된 HTTP 경로 56개를 라우터와 재대조하고 health 응답 예외를 명시했습니다. 기능 계약 변경은 없으며, 후속 과제는 [#158](https://github.com/adapterz/wku-iksan-store-BE/issues/158)로 이관했습니다.
- 2026-11-10: 기본 명세의 출처 링크 정리, 선물 도착 알림의 상태 조건과 인기 검색어 식별 해시 기준 통일. 프로젝트 문서의 develop 병합과 main 반영 시점을 구분했습니다.
- 2026-11-09 추가 대조: 요청 제한의 적용 범위, 비밀번호 변경의 401/409 분기, 로그아웃 저장소 실패 시 500, FE의 충돌 안내 구현 상태를 정정했습니다. 프로젝트 문서 보완은 [PR #157](https://github.com/adapterz/wku-iksan-store-BE/pull/157)에 정리했습니다.
- 2026-11-09: 찜 목록 관심 수(#144), 탈퇴·주문 동시성(#151), 본인 후기 신고 차단(#152) 누락 보완. 교환권 취소는 11/7 main 배포 후 팀이 취소·내역·바코드 숨김·마이페이지 개수를 확인했습니다([BE #156](https://github.com/adapterz/wku-iksan-store-BE/pull/156), [FE #129](https://github.com/adapterz/wku-iksan-store-FE/pull/129)). 상세 상단 ‘오류’ 표시는 알려진 FE 표시 사항으로 기록하며 API 실패를 의미하지 않습니다.
- 2026-11-07: [BE #154](https://github.com/adapterz/wku-iksan-store-BE/pull/154) 기준으로 7장에 미사용 교환권 취소와 조회·사용·알림 변경을 반영했습니다. 이 변경은 `develop` 기준이며 운영 배포 여부와는 별개입니다.
- 2026-09-28: 이슈 #90 코드 대조 검토(Ethan) 반영 — 15장 관리자 신고 응답에 `authorId` 필드·작성자 삭제 시 `null` 가능성 명시, 17-2장 알림함(`unnotified`/`notify`)이 `warning`만 대상임을 명시, 18장 검색 로그 설명을 "식별자만 해시, 검색어는 원문 저장"으로 정정, 본문 장 번호 참조(18/19/20장) 정정. 문의 캐시 차단 누락은 코드 수정(PR #141)으로 해결.
- 2026-09-26: 관리자 페이지(8종 컨트롤러), 장바구니·묶음주문·즉시구매, 신고, 문의하기, 회원 제재, 선물 도착 알림, 인기 검색어·검색 로그, API 반복 요청 제한, 세션 무효화(비밀번호 변경 시 재로그인)를 신규 반영. 12장 리뷰 API를 "구현 예정"에서 "구현 완료"로 갱신.
- (이전 이력은 원본 [API 설계](API-설계) 참고)

## 0. 설계 원칙 (변경)
- URL: `/api/{리소스 복수형}`, 하위 자원 `/:id`, 액션 `/:id/action`. 관리자 리소스는 `/api/admin/{리소스}` 하위에 둡니다.
- 업무 API 응답: `{ status, code, message, data, meta? }` (메타데이터가 필요할 때만 `meta` 포함). 기동 확인용 `GET /api/health`는 예외로 `{ "status": "ok" }`를 반환하며 DB·Redis 연결 검증은 아닙니다.
- 인증: `express-session` 쿠키 + `requireLogin` 미들웨어 (미인증 시 401 UNAUTHORIZED). 관리자 전용 API는 `requireLogin` 뒤에 `requireAdmin`을 추가로 요구하며, 로그인했지만 `role !== 'admin'`이면 `403 FORBIDDEN_NOT_ADMIN`입니다.
- 필드 매핑: DB snake_case → 응답 camelCase
- 에러코드 네이밍: `REQUIRED_*`, `INVALID_*`, `CANNOT_*`, `*_TOO_SHORT`, `*_TOO_LONG`, `*_NOT_FOUND`, `*_ALREADY_*`, `FORBIDDEN_*`, `INTERNAL_SERVER_ERROR`
- 페이지네이션: 리뷰/신고/문의/제재처럼 계속 늘어나는 목록은 공통으로 `page`(기본 1)/`limit`(기본 10, 최대 50) 쿼리를 사용하고 `meta:{page,limit,totalCount,totalPages}`를 반환합니다.
- 사용자 입력값(검색어, id 등)은 SQL 문자열에 직접 결합하지 않고 항상 파라미터 바인딩 사용
- 개인화된 응답(내 리뷰·선물·제재·문의·장바구니 등)은 `Cache-Control: private, no-store`를 붙여 브라우저·중간 캐시에 남기지 않습니다(`middlewares/reviewCache`).
- 주요 쓰기 API에는 `express-rate-limit` 기반 반복 요청 제한이 걸려 있습니다(19장).
- 설명에서는 교환권, API·DB 명칭에서는 `gifts`를 사용합니다. 묶음 주문은 여러 주문·교환권을 생성하는 동작이고, 주문 그룹(`order_groups`)은 장바구니 체크아웃·즉시 구매가 공유하는 저장·조회 단위입니다.
---

## 1. 인증 (변경)

회원가입·로그인·로그아웃·세션 확인을 제공하며, 반복 요청 제한과 세션 버전 검사를 적용합니다.

- **로그인 반복 요청 제한**: IP당 15분에 `RATE_LIMIT_LOGIN_MAX`(기본 100)회. 초과 시 `429 TOO_MANY_REQUESTS` (19장 참고).
- **세션 버전 관리(#122)**: 로그인 성공 시 서버 세션에 `authVersion`(회원의 `users.auth_version` 스냅샷)을 저장합니다. 비밀번호 변경 시 이 버전이 올라가며, 이후 다른 기기의 기존 세션은 다음 보호 API 요청에서 `401 UNAUTHORIZED`로 거부됩니다(20장 세션 무효화 참고).

출처: [인증 요청·응답](API-설계#1-인증)

## 2. 유저 (변경)

### 2-1. 유저 검색 (유지)
`GET /api/users/search?nickname={nickname}` — 인증 필요. **회원당 10분에 `RATE_LIMIT_SEARCH_MAX`(기본 60)회로 반복 요청 제한**이 추가됐습니다(닉네임 존재 여부를 무제한 조회하는 열거 통로 차단, #121).

### 2-2. 내 계정 관리 (추가)

| 메서드 | 경로 | 본문 | 설명 |
| --- | --- | --- | --- |
| PATCH | `/api/users/me/nickname` | `nickname` | 인증 필요. 비밀번호 재확인 없이 세션만으로 변경 |
| PATCH | `/api/users/me/email` | `email, password` | 인증 필요. 비밀번호 재확인 필요 |
| PATCH | `/api/users/me/password` | `currentPassword, newPassword` | 인증 필요. 성공 시 **현재 세션 포함 모든 기존 로그인 무효화**(20장) |
| DELETE | `/api/users/me` | `password` | 인증 필요. 계정 하드 삭제(아래 조건 참고) |

- `PATCH /me/email`: 새 이메일이 **본인의 현재 이메일과 같으면** `409 EMAIL_SAME_AS_CURRENT`, 타인이 쓰는 이메일이면 `409 EMAIL_ALREADY_EXISTS` (#139).
- `PATCH /me/password`: 새 비밀번호가 **현재 비밀번호와 같으면** `409 PASSWORD_SAME_AS_CURRENT`로 거부합니다 — 값이 안 바뀌었는데도 `auth_version`이 올라가 다른 기기가 로그아웃되는 부작용을 막기 위함(#138). 동시 변경 경합이면 `409 PASSWORD_CHANGE_CONFLICT`.
- `DELETE /me` (계정 삭제) 조건:
  - 본인이 **수신자인 결제 완료(`paid`)·미사용(`unused`) 선물이 남아있으면** 삭제 거부: `409 ACCOUNT_HAS_UNUSED_GIFTS`. 취소 건은 미사용 보유 검사에서 제외합니다.
  - **활성 정지(suspension)가 있으면** 삭제 거부: `403 ACCOUNT_HAS_ACTIVE_SANCTION` — 그렇지 않으면 정지 이력이 `user_sanctions` CASCADE로 함께 삭제되어, 탈퇴 후 같은 이메일로 재가입해 제재 없이 재활동하는 회피 경로가 생김(이슈 #90 7-5절). 경고(warning)만 있고 활성 정지가 없으면 삭제를 막지 않습니다.
  - 성공 코드: `200 ACCOUNT_DELETE_SUCCESS`.
  - #151: 회원 행 잠금·미사용 선물 검사·활성 정지 검사·삭제를 같은 트랜잭션에서 처리합니다. 주문이 먼저 완료되면 미사용 선물로 탈퇴를 거절하고, 탈퇴가 먼저 완료되면 뒤의 선물 주문은 수신자 없음으로 거절합니다. 잠금 대기 중 이미 탈퇴한 본인 요청은 `401 UNAUTHORIZED`입니다.

---

## 3. 상품 (검색 · 카테고리 필터) (변경)

### 3-1. 상품 목록 조회 / 검색 / 카테고리 필터

`GET /api/products?keyword&categoryId&brand`는 검색·필터·관련도 정렬을 지원합니다. 응답과 캐시 동작은 다음과 같습니다.

출처: [상품 목록 요청·응답](API-설계#3-1-상품-목록-조회--검색--카테고리-필터)

- 응답 `data` 배열의 각 상품에 **`wishlistCount`**(찜 개수)가 추가됐습니다.
- 목록 조회 결과는 **Redis에 조합별로 5분(`PRODUCT_LIST_CACHE_TTL_SECONDS`) 캐시**됩니다. Redis 장애 시에는 캐시를 건너뛰고 DB로 폴백합니다. 관리자가 상품/카테고리를 생성·수정·상태변경하면 해당 캐시를 즉시 무효화합니다.
- `keyword`가 있는 요청은(빈 검색 제외) **검색 로그**로 기록됩니다 → 18장 참고. 요청 처리 자체를 막지 않는 fire-and-forget이며 실패해도 응답에 영향 없습니다.
- `keyword`가 있을 때만 **회원/IP별 10분에 `RATE_LIMIT_PRODUCT_SEARCH_MAX`(기본 60)회** 반복 요청 제한이 적용됩니다(닉네임 검색과 별개 카운터, #136).

### 3-2. 상품 상세 조회 (유지)

출처: [상품 상세 요청·응답](API-설계#3-2-상품-상세-조회)

---

## 4. 카테고리 (유지)

출처: [카테고리 요청·응답](API-설계#4-카테고리)

## 5. 찜 (변경 — 관심 수 추가)

기존 등록·해제·조회 경로는 유지합니다. `GET /api/wishlists`의 `data[].product.wishlistCount`에 해당 상품의 전체 찜 개수를 숫자로 반환합니다(#144).
목록은 본인의 찜만 반환하며 다른 회원 식별자는 노출하지 않습니다. 새 API·DB 컬럼은 추가하지 않았습니다.

출처: [찜 요청·응답](API-설계#5-찜)

## 6. 주문 (변경)

### 6-1 / 6-2 (유지 — 요청·응답 형식)

출처: [주문 요청·응답](API-설계#6-주문)

- `orders` 테이블에 **`order_group_id`(nullable), `product_name_snapshot`, `brand_snapshot`, `thumbnail_url_snapshot`** 컬럼이 추가됐습니다(장바구니 묶음주문 도입, 14장). 장바구니를 거치지 않는 기존 단건 주문(`POST /api/orders`)도 이제 상품 스냅샷을 저장하며, 과거에 생성돼 스냅샷이 NULL인 주문은 기존 방식대로 실시간 상품 조회로 표시합니다.
- 기존 단건 주문 API의 요청·응답 형식 자체는 바뀌지 않았습니다.

---

## 7. 선물함 / 바코드 (변경)

### 7-1 ~ 7-3. 목록·상세·사용 (변경)

| API | 취소 기능 반영 후 동작 |
| --- | --- |
| `GET /api/gifts` | 필터 생략 시 본인이 받은 결제 완료 주문의 미사용·사용 완료 교환권만 반환. `?status=cancelled`는 본인의 취소 내역만 반환. 지원하는 값은 `unused`, `used`, `cancelled`이며 그 외 값은 `400 INVALID_GIFT_STATUS` |
| `GET /api/gifts/:id` | 수신자만 조회 가능. 취소 건은 `barcode: null`, `canReview: false`. 목록·상세 모두 `cancelledAt`을 반환하며 취소 전에는 `null` |
| `PATCH /api/gifts/:id/use` | 취소 건은 `409 GIFT_CANCELLED`, 이미 사용한 건은 `409 GIFT_ALREADY_USED`, 그 밖의 사용 불가 상태는 `409 GIFT_NOT_USABLE`. 사용과 취소가 동시에 성공하지 않음 |

- `gifts.barcode`에 **UNIQUE 제약**이 추가됐습니다(묶음주문 도입 시 바코드 충돌 방지, 14장).
- 목록·상세 응답에 **`productId`, `canReview`, `reviewId`**를 반환합니다(12-4장 참고).

### 7-4. 선물 도착 알림 (추가 — 이슈 #101)

`gifts.notified_at`(도착 안내 확인 시각, 기본 NULL)을 이용한 두 API입니다. 둘 다 세션 로그인 필요, `Cache-Control: private, no-store`.

| 메서드 | 경로 | 설명 |
| --- | --- | --- |
| GET | `/api/gifts/unnotified` | 본인 수신 + `is_self_gift=false` + `payment_status='paid'` + `gifts.status IN ('unused', 'used')` + `notified_at IS NULL`인 교환권 ID를 오름차순으로 반환. 취소 건 제외 |
| PATCH | `/api/gifts/notify` | `{ giftIds:[51,52] }` — 요청 ID만 확인 처리 |

```json
{ "status":200, "code":"GIFT_UNNOTIFIED_SUCCESS", "message":null, "data":{ "count":2, "giftIds":[51,52] } }
```
```json
{ "status":200, "code":"GIFT_NOTIFY_SUCCESS", "message":null, "data":{ "count":2, "giftIds":[51,52] } }
```

- `giftIds`는 비어있지 않은 JSON 숫자 배열, 각각 양의 안전 정수. 문자열/소수/0/음수는 `400 INVALID_GIFT_IDS`.
- 하나라도 존재하지 않거나 타인 수신·미결제 등 부적격이면 **전체 요청을 거부**(`404 GIFT_NOTIFICATION_TARGET_NOT_FOUND`), 타인의 존재 여부는 구분해서 노출하지 않습니다.
- 이미 확인된 선물도 성공하며, `count`는 "이번에 새로 갱신한 건수"가 아니라 **확인 완료된 요청 ID 수**입니다(재시도해도 동일). `notified_at`은 최초 시각만 유지합니다.
- 사용 완료 여부·발신자 탈퇴 여부는 알림 대상 제외 조건이 아닙니다.
- 취소 건은 미확인 목록에서 제외합니다. 목록 조회 뒤 취소된 본인 수신 선물이 확인 요청에 섞이면 그 ID도 `count`·`giftIds`에 포함하되 `notified_at`은 변경하지 않습니다. 함께 요청한 정상 선물만 갱신합니다. 타인 수신·자기 선물·없는 ID 등이 섞이면 전체 요청을 거절합니다.

상세: [선물 도착 알림](https://github.com/adapterz/wku-iksan-store-BE/blob/develop/docs/BE/GIFT_NOTIFICATIONS.md)

### 7-5. 미사용 교환권 취소 (추가 — #153)

`PATCH /api/gifts/:id/cancel` · 로그인 필수 · 요청 본문 없음 · `Cache-Control: private, no-store`

**받은 사람만** 본인 구매 또는 받은 선물을 취소할 수 있습니다. 결제 완료된 개별 주문의 미사용 교환권만 대상이며 만료 여부는 따로 판단하지 않습니다. 취소는 되돌릴 수 없고 실제 환불이나 구매자 알림은 제공하지 않습니다.

```json
{"status":200,"code":"GIFT_CANCEL_SUCCESS","message":null,"data":{"giftId":123,"status":"cancelled","cancelledAt":"2026-11-06T10:00:00.000Z"}}
```

같은 수신자가 다시 요청하면 같은 성공 결과와 최초 취소 시각을 반환합니다. 개별 주문과 교환권은 함께 변경하고 묶음 주문의 상태·금액은 그대로 유지합니다.

| HTTP | 코드 | 사유 |
| --- | --- | --- |
| 400 / 401 | `INVALID_GIFT_ID` / `UNAUTHORIZED` | 잘못된 ID / 로그인 필요 |
| 403 / 404 | `FORBIDDEN_NOT_OWNER` / `GIFT_NOT_FOUND` | 수신자가 아님 / 교환권 없음 |
| 409 | `GIFT_ALREADY_USED` / `GIFT_NOT_CANCELLABLE` | 이미 사용함 / 결제·교환권 상태가 취소 조건에 맞지 않음 |

---

## 8. 기존 M3 DB 스키마 변경 이력 (유지 — 역사적 기록)

출처: [M3 DB 변경 이력](API-설계#8-기존-m3-db-스키마-변경-이력)

## 9. 신규 코드 목록 (M3) (유지 — 역사적 기록)

출처: [M3 코드 목록](API-설계#9-신규-코드-목록-m3)

## 10. 브랜드 · 상품 랭킹 (M4) (변경)

### 10-1 / 10-2 (유지 — 요청·응답 형식)

출처: [브랜드 목록](API-설계#10-1-브랜드-목록-조회) · [상품 랭킹](API-설계#10-2-상품-랭킹-조회-찜-순위)

### 10-3. 인기 검색어 조회 (추가 — #136)

| 메서드 | 경로 | 설명 |
| --- | --- | --- |
| GET | `/api/products/popular-keywords` | 인증 불필요. 최근 7일간 Top 10 인기 검색어 |

```json
{
  "status":200, "code":"POPULAR_KEYWORDS_SUCCESS", "message":null,
  "data":[ { "rank":1, "keyword":"아메리카노" } ],
  "meta":{ "computedAt":"2026-09-22T08:30:00.000Z" }
}
```

- 서버가 5분간 캐시하며(`resetPopularKeywordsCache`로 테스트에서만 초기화), `meta.computedAt`은 계산 시각입니다.
- 최근 7일의 검색 결과가 있는 로그 중 **서로 다른 식별 해시(`client_hash`)가 3개 이상인 검색어만** 노출합니다. 회원은 회원 ID, 비회원은 IP·User-Agent 기반이므로 정확한 실제 인원수나 개인정보 노출 방지를 보장하는 기준은 아닙니다. `blocked_keywords`에 등록된 정규화 키워드는 집계에서 제외합니다.
- 상세 알고리즘·차단어 운영은 18장 참고.

---

## 11. 신규 코드 목록 (M4) (유지 — 역사적 기록)

출처: [M4 코드 목록](API-설계#11-신규-코드-목록-m4)

---

## 12. 리뷰 API

구현 근거: 이슈 #77 · PR #91. 아래는 `controllers/reviewsController.js`·`db/models/reviewModel.js` 기준입니다.

### 12-1. 정책·경로

| 메서드 | 경로 | 입력 / 권한 | 성공 코드 |
| --- | --- | --- | --- |
| GET | `/api/products/:id/reviews` | 공개, page/limit/sort | 200 REVIEW_LIST_SUCCESS |
| POST | `/api/reviews` | 인증, `{giftId, rating, content}` | 201 REVIEW_CREATE_SUCCESS |
| GET | `/api/reviews/me` | 인증, page/limit, 선택 productId | 200 MY_REVIEW_LIST_SUCCESS |
| GET | `/api/reviews/:id` | 인증, 작성자 본인 수정용 조회 | 200 REVIEW_DETAIL_SUCCESS |
| PATCH | `/api/reviews/:id` | 인증, 작성자 본인, rating/content 중 하나 이상 | 200 REVIEW_UPDATE_SUCCESS |
| DELETE | `/api/reviews/:id` | 인증, 작성자 본인 | 200 REVIEW_DELETE_SUCCESS |

- 사용 완료(`used`)·결제 완료(`paid`)된 선물의 실제 수신자만 작성. 선물 1건당 리뷰 1개(`reviews.gift_id` UNIQUE), 직접 삭제 후 재작성 가능.
- 공개 목록은 `status='visible'`만 포함. 숨김(hidden) 리뷰도 중복 작성 판단·선물 응답(`reviewId`)에는 포함됩니다.
- 사전 중복 확인과 DB UNIQUE 위반 모두 `409 REVIEW_ALREADY_EXISTS`.
- 허용하지 않은 body 필드·빈 PATCH는 `400 INVALID_REVIEW_BODY`.

### 12-2. 입력·응답 기준

- `rating`: 정수 1~5. `content`: trim 후 유니코드 코드포인트 1~1000자.
- page 기본 1, limit 기본 10(최대 50). sort: `latest`/`rating_desc`/`rating_asc`.
- 공개 목록 `data`: `{ summary:{averageRating, reviewCount}, reviews:[...] }`. 각 리뷰: `reviewId, nickname, rating, content, isMine, createdAt, updatedAt`.
- 본인 조회·생성·수정 응답에는 `giftId`, `product{id,name,brand,thumbnailUrl}`, `status`가 추가됩니다.
- 평균은 소수점 한 자리 반올림, 리뷰 없으면 평균 0/개수 0/totalPages 0.

### 12-3. 정지 회원의 작성·수정 제한 (추가 — #90)

`POST /api/reviews`, `PATCH /api/reviews/:id`에 활성 정지 확인이 걸립니다.

| 회원 상태 | 작성·수정 | 조회·본인 삭제 |
| --- | --- | --- |
| 활성 정지 중 | 403 `SUSPENDED_FROM_REVIEWS` | 기존 권한대로 허용 |
| 경고만/정지 없음/만료·조기해제 | 허용 | 허용 |

### 12-4. 선물 응답 확장 (변경 — 구현 완료)

`GET /api/gifts`, `GET /api/gifts/:id` 응답에 `productId`, `canReview`(본인 수신+paid+used+리뷰 없음일 때 true), `reviewId`(hidden 포함, 없으면 null)가 추가됐습니다.

### 12-5. 관리자 모더레이션 연동

리뷰 상태 변경은 13장 관리자 API의 `PATCH /api/admin/reviews/:id/status`를 사용합니다.

상세: [리뷰 API 구현·검증](https://github.com/adapterz/wku-iksan-store-BE/blob/develop/docs/BE/REVIEWS.md), 스키마: [ERD.md 리뷰 테이블](https://github.com/adapterz/wku-iksan-store-BE/blob/develop/db/ERD.md#리뷰-테이블)

---

## 13. 관리자 API (추가 — 이슈 #90 / #97 / #138 / #139 / #140)

모든 관리자 API는 `requireLogin` → `requireAdmin` 순서로 인증합니다. 로그인만 하고 `role='user'`이면 `403 FORBIDDEN_NOT_ADMIN`. `users.role`은 `'user'`(기본) 또는 `'admin'`.

### 13-1. 회원 관리

| 메서드 | 경로 | 본문/쿼리 | 설명 |
| --- | --- | --- | --- |
| GET | `/api/admin/users?nickname={nickname}` | - | 닉네임으로 대상 계정 조회(제재/권한 화면용). 회원별 10분 `RATE_LIMIT_SEARCH_MAX`회 제한 공유 |
| PATCH | `/api/admin/users/:id/role` | `{role:'user'\|'admin'}` | 권한 승격/강등 |

- 응답 예: `200 ADMIN_USER_LOOKUP_SUCCESS` → `{userId, nickname, role}` (이메일 등 개인정보 미노출, 이슈 #97 BE-2).
- 역할 변경: **자기 자신을 강등하면 `403 CANNOT_DEMOTE_SELF`**(마지막 관리자가 실수로 권한을 잃는 상황 방지, #90 3-3), **자기 자신을 다시 admin으로 승격해도 `403 CANNOT_PROMOTE_SELF`**(이미 admin인데 "승격 완료" 토스트가 뜨는 혼동 방지, #138 2-1).
- 성공: `200 ADMIN_ROLE_UPDATE_SUCCESS` → `{userId, role}`.

### 13-2. 상품 관리

| 메서드 | 경로 | 본문 | 설명 |
| --- | --- | --- | --- |
| GET | `/api/admin/products?status=` | - | 상태 무관 전체 조회(고객용 API는 숨김/단종 상품을 안 보여주므로 별도 필요), status는 선택 필터(`active`/`hidden`/`discontinued`) |
| POST | `/api/admin/products` | `name, brand, price, categoryId` + 선택 필드 | 신규 등록 |
| PATCH | `/api/admin/products/:id` | 부분 필드 | 수정 (빈 본문은 `400 EMPTY_PRODUCT_UPDATE`) |
| PATCH | `/api/admin/products/:id/status` | `{status}` | 상태 변경(active/hidden/discontinued) |

- 선택 필드: `thumbnailUrl, description, descriptionImageUrl, validPeriod, usageMethod, exchangeLocation, caution` (각 컬럼 길이 제한은 `db/schema.sql`과 동일, 초과 시 `400 PRODUCT_FIELD_TOO_LONG`).
- 생성/수정/상태변경 성공 시 상품 랭킹·목록 Redis 캐시를 즉시 무효화합니다(3장 캐시와 연동).
- 성공 코드: `200 ADMIN_PRODUCT_LIST_SUCCESS`, `201 ADMIN_PRODUCT_CREATE_SUCCESS`, `200 ADMIN_PRODUCT_UPDATE_SUCCESS`, `200 ADMIN_PRODUCT_STATUS_UPDATE_SUCCESS`.

### 13-3. 카테고리 관리

| 메서드 | 경로 | 본문 | 설명 |
| --- | --- | --- | --- |
| POST | `/api/admin/categories` | `{name}` | 신규 생성(최대 50자, 중복 시 `409 CATEGORY_ALREADY_EXISTS`) |
| PATCH | `/api/admin/categories/:id` | `{name}` | 이름 변경(성공 시 상품 목록 캐시의 categoryName 무효화) |

### 13-4. 리뷰 모더레이션

| 메서드 | 경로 | 본문 | 설명 |
| --- | --- | --- | --- |
| PATCH | `/api/admin/reviews/:id/status` | `{status:'visible'\|'hidden'}` | 리뷰 숨김/복구 |

성공: `200 ADMIN_REVIEW_STATUS_UPDATE_SUCCESS`. 숨김 리뷰는 공개 목록·평균·개수에서 제외되고 복구하면 다시 포함됩니다.

### 13-5. 신고 처리, 13-6. 문의 처리, 13-7. 회원 제재, 13-8. 대시보드

각각 15장, 16장, 17장, 13-9절에서 다룹니다(관리자 전용 엔드포인트가 그 장들에 함께 정리되어 있습니다).

### 13-9. 대시보드

| 메서드 | 경로 | 설명 |
| --- | --- | --- |
| GET | `/api/admin/dashboard` | 관리자가 매일 보는 요약 화면 |

```json
{
  "status":200, "code":"ADMIN_DASHBOARD_SUCCESS", "message":null,
  "data":{
    "pendingActions":{ "reportCount":3, "inquiryCount":1, "activeSuspensionCount":2 },
    "products":{ "totalCount":40, "byBrand":[{"brand":"익산역점","count":5}], "hiddenCount":2, "discontinuedCount":1 }
  }
}
```

- `pendingActions`는 "지금 처리해야 할 것"(대기 중인 신고/문의 건수, 현재 활성 정지 인원), `products`는 "전체 현황"(상태별 상품 개수)입니다. 상세 목록은 각 기능의 기존 목록 API로 이동합니다.
- `activeSuspensionCount`는 SQL이 아닌 Node 시계로 `ends_at`을 비교해 계산합니다(서버-DB 타임존 오차 방지).

---

## 14. 장바구니 · 묶음주문 · 즉시구매 (추가 — 이슈 #94, #125)

모두 세션 로그인 필요, 개인화 응답은 `Cache-Control: private, no-store`.

### 14-1. 장바구니 CRUD

| 메서드 | 경로 | 본문 | 응답 |
| --- | --- | --- | --- |
| GET | `/api/cart-items` | - | 장바구니 항목 배열, 200 |
| POST | `/api/cart-items` | `{productId, quantity}` | 추가·합산된 항목, 201 CART_ADD_SUCCESS |
| PATCH | `/api/cart-items/:id` | `{quantity, version}` | 수정된 항목, 200 CART_UPDATE_SUCCESS |
| DELETE | `/api/cart-items/:id` | - | `{itemIds:[id]}`, 200 CART_REMOVE_SUCCESS |
| POST | `/api/cart-items/remove` | `{itemIds:[1,2]}` | 삭제한 IDs, 200 CART_REMOVE_SUCCESS |

같은 상품은 한 행의 수량으로 합칩니다. 조회 응답에는 현재 가격·판매 상태·수정 버전(`version`)이 포함됩니다.

```json
{
  "cartItemId": 1, "productId": 76,
  "name": "커피 교환권", "brand": "익산역 카페", "thumbnailUrl": "/images/product_76.png",
  "quantity": 2, "version": 1, "unitPrice": 4500, "subtotal": 9000,
  "productStatus": "active", "canOrder": true, "unavailableReason": null
}
```

제한(`constants/cart.js`): 장바구니 최대 30종, 상품당 수량 1~10개, 1회 주문 최대 50개.

### 14-2. 묶음주문 생성/조회

| 메서드 | 경로 | 헤더 | 설명 |
| --- | --- | --- | --- |
| POST | `/api/order-groups` | `Idempotency-Key` | 선택한 장바구니 항목들을 묶음 주문 |
| GET | `/api/order-groups/:id` | - | 본인이 보낸 묶음 상세 |
| POST | `/api/order-groups/direct` | `Idempotency-Key` | 장바구니를 거치지 않는 **즉시 구매**(#125) |

`Idempotency-Key`: `crypto.randomUUID()` 등 16~64자 영문·숫자·`_`·`-`.

```json
{
  "items": [
    {"cartItemId":1,"quantity":2,"version":1,"expectedUnitPrice":4500},
    {"cartItemId":2,"quantity":1,"version":1,"expectedUnitPrice":12000}
  ],
  "isSelfGift": false, "receiverId": 2, "message": "즐거운 하루 보내!"
}
```

즉시 구매(`/direct`)는 `cartItemId/version` 대신 `productId, quantity`(1~10, 생략 시 기본값 없음)를 직접 받습니다:

```json
{ "productId":3, "quantity":2, "expectedUnitPrice":1000, "isSelfGift":false, "receiverId":2, "message":"선물입니다" }
```

응답(둘 다 동일 형식, `201 ORDER_GROUP_CREATE_SUCCESS`):

```json
{
  "status":201, "code":"ORDER_GROUP_CREATE_SUCCESS", "message":null,
  "data":{
    "orderGroupId":10, "sender":{"userId":1,"nickname":"보낸 사람"}, "receiver":{"userId":2,"nickname":"받는 사람"},
    "isSelfGift":false, "message":"선물입니다", "totalPrice":2000, "totalQuantity":2, "paymentStatus":"paid",
    "createdAt":"2026-09-18T09:00:00.000Z",
    "items":[{ "productId":3,"name":"상품명","brand":"브랜드","thumbnailUrl":null,"quantity":2,"unitPrice":1000,"subtotal":2000,
      "units":[{"orderId":100,"giftId":200},{"orderId":101,"giftId":201}] }]
  }
}
```

- `expectedUnitPrice`는 FE가 확인한 **개당 가격**이며, 신뢰하는 결제 금액이 아니라 가격 변경 감지용입니다. 서버는 잠금 상태에서 실제 가격·판매 상태를 재확인합니다.
- 커피 2개 + 빵 1개 → `order_groups` 1건 + `orders` 3건 + `gifts` 3건. 개별 교환권은 각각 따로 사용·리뷰 작성 가능.
- 바코드는 crypto 기반 12자리 + DB UNIQUE, 충돌 시 최대 5회 재시도.
- 다른 회원의 묶음 조회는 존재 여부를 구분하지 않고 `404 ORDER_GROUP_NOT_FOUND`.
- PG 결제 없이 기존 단건 주문처럼 `paid`로 생성되는 **데모 주문**입니다.

### 14-3. 중복·동시 요청 처리

- 회원별 `idempotency_key` UNIQUE + 정규화한 요청 본문의 SHA-256 해시로 재시도를 식별합니다. 동일 키·동일 본문 재시도는 이미 성공한 결과를 그대로 반환(최초/재시도 모두 201).
- 동일 키에 **다른 본문**이 오면 `409 IDEMPOTENCY_KEY_REUSED`. 잠금 시간 초과/재시도 소진은 `409 CART_BUSY`.
- 장바구니 묶음주문과 즉시구매는 키 공간을 회원별로 공유하지만 서로 다른 경로의 키 재사용도 충돌로 처리합니다.

### 14-4. 오류 코드

| 상태 | 코드 | 의미 |
| --- | --- | --- |
| 400 | INVALID_CART_BODY / INVALID_ORDER_GROUP_BODY / INVALID_DIRECT_ORDER_BODY / INVALID_IDEMPOTENCY_KEY / INVALID_QUANTITY | 요청 형식 오류 |
| 400 | ORDER_QUANTITY_EXCEEDED | 1회 주문 수량(50개) 또는 상품당 수량(10개) 초과 |
| 401 | UNAUTHORIZED | 재로그인 필요 |
| 404 | CART_ITEM_NOT_FOUND / ORDER_GROUP_NOT_FOUND / RECEIVER_NOT_FOUND / PRODUCT_NOT_FOUND | 대상 없음 |
| 409 | CART_CHANGED / PRODUCT_PRICE_CHANGED / PRODUCT_UNAVAILABLE / INVALID_PRODUCT_PRICE | 목록·가격 재확인 필요 |
| 409 | CART_LIMIT_EXCEEDED / CART_QUANTITY_EXCEEDED | 장바구니 30종/상품당 10개 제한 |
| 409 | IDEMPOTENCY_KEY_REUSED / CART_BUSY | 키 충돌/잠금 재시도 소진 |
| 500 | INTERNAL_SERVER_ERROR | 성공 여부 불명 시 같은 키로 재시도 |

상세: [장바구니·묶음주문](https://github.com/adapterz/wku-iksan-store-BE/blob/develop/docs/BE/CART_ORDER_GROUPS.md), [즉시구매](https://github.com/adapterz/wku-iksan-store-BE/blob/develop/docs/BE/DIRECT_ORDER_GROUPS.md)

---

## 15. 신고 (추가 — 이슈 #90 6절)

리뷰만 신고 대상입니다(사용자·상품 신고는 범위 밖).

| 메서드 | 경로 | 권한 | 본문 | 성공 |
| --- | --- | --- | --- | --- |
| POST | `/api/reviews/:id/reports` | 인증 | `{reason}` | 201 REPORT_CREATE_SUCCESS |
| GET | `/api/admin/reports?status=&page=&limit=` | 관리자 | - | 200 ADMIN_REPORT_LIST_SUCCESS |
| PATCH | `/api/admin/reports/:id` | 관리자 | `{status:'dismissed'\|'actioned'}` | 200 ADMIN_REPORT_UPDATE_SUCCESS |

- `reason`: trim 후 1~500자, 없으면 `400 REQUIRED_REPORT_REASON`.
- 본인 리뷰는 `403 CANNOT_REPORT_OWN_REVIEW`로 거절하며 신고를 저장하지 않습니다(#152). 서버가 DB 작성자와 인증된 세션을 비교하므로 FE 버튼 노출과 무관하며, 숨김 상태의 본인 리뷰도 차단합니다. 작성자가 탈퇴한 타인 리뷰는 기존처럼 신고할 수 있습니다.
- 같은 회원이 같은 리뷰를 중복 신고하면 `409 REPORT_ALREADY_EXISTS`(`reports` UNIQUE(review_id, reporter_id)).
- 신고 접수 시점의 리뷰 내용·별점을 **스냅샷**으로 저장(`review_content_snapshot`, `review_rating_snapshot`) — 이후 리뷰가 삭제/변경돼도 관리자가 신고 내용을 볼 수 있음.
- `status='actioned'`로 처리하면 **신고된 리뷰를 자동으로 `hidden` 처리**(한 트랜잭션). 리뷰가 이미 삭제된 경우엔 신고 처리만 계속 진행.
- 회원별 10분 `RATE_LIMIT_REPORT_MAX`(기본 60)회 반복 요청 제한(리뷰 ID와 무관하게 합산).
- 신고자·리뷰 삭제/탈퇴 시 `reports.review_id`/`reporter_id`는 SET NULL(스냅샷은 유지).
- 관리자 목록 응답(`GET /api/admin/reports`)의 필드: `reportId`, `reviewId`, `reporterId`, **`authorId`**, `reviewContentSnapshot`, `reviewRatingSnapshot`, `reason`, `status`, `createdAt`. **`reporterId`(신고자)와 `authorId`(제재 대상이 될 리뷰 작성자)는 다른 값**이므로 FE는 제재 화면 연결 시 `authorId`를 사용해야 합니다. `authorId`는 리뷰가 남아있으면 현재 작성자(`reviews.user_id`), 리뷰가 삭제됐으면 신고 접수 시점 스냅샷(`review_author_id_snapshot`)으로 대체되며, **작성자 계정까지 탈퇴한 경우엔 FK `ON DELETE SET NULL`에 따라 `authorId`가 `null`**로 내려갈 수 있습니다.

---

## 16. 문의하기 (추가 — 이슈 #90 8절)

| 메서드 | 경로 | 권한 | 본문 | 성공 |
| --- | --- | --- | --- | --- |
| POST | `/api/inquiries` | 인증 | `{category?, content}` | 201 INQUIRY_CREATE_SUCCESS |
| GET | `/api/inquiries/me?page=&limit=` | 인증 | - | 200 MY_INQUIRY_LIST_SUCCESS |
| GET | `/api/admin/inquiries?status=&page=&limit=` | 관리자 | - | 200 ADMIN_INQUIRY_LIST_SUCCESS |
| PATCH | `/api/admin/inquiries/:id` | 관리자 | `{adminReply, sanctionId?}` | 200 ADMIN_INQUIRY_UPDATE_SUCCESS |

- `category`: `general`(기본) 또는 `sanction_appeal`(정지 이의제기) — 관리자가 큐에서 구분하는 용도.
- `content`: trim 후 1~1000자. `adminReply`도 최대 1000자.
- 답변 등록 시 상태가 자동으로 `answered`가 됩니다.
- **정지 이의제기 승인 연동(#90 7-4)**: `sanction_appeal` 문의를 답변할 때 `sanctionId`를 함께 보내면, **답변 저장과 해당 정지 해제를 같은 트랜잭션으로 처리**합니다. `general` 문의에 `sanctionId`를 보내면 `400 SANCTION_ID_NOT_ALLOWED`. 지정한 `sanctionId`가 해당 유저 것이 아니거나 존재하지 않으면 `404 SANCTION_NOT_FOUND`, `warning` 타입이면 `400 SANCTION_NOT_SUSPENSION`(경고는 이 API로 해제해도 효과 없음).
- 이미 답변된 문의에 **완전히 같은 답변(문구+sanctionId)** 으로 재요청하면 기존 결과를 그대로 반환(재시도 안전), 다르면 `409 INQUIRY_ALREADY_PROCESSED`.
- 회원별 10분 `RATE_LIMIT_INQUIRY_MAX`(기본 60)회 반복 요청 제한.
- 계정 삭제 시 문의 기록도 함께 삭제됩니다(`inquiries.user_id` CASCADE — 신고/제재와 달리 보존할 실익이 없는 개인 기록으로 판단).

---

## 17. 회원 제재 (추가 — 이슈 #90 7절)

### 17-1. 관리자용

| 메서드 | 경로 | 본문 | 성공 |
| --- | --- | --- | --- |
| POST | `/api/admin/users/:id/sanctions` | `{type:'warning'\|'suspension', reason, endsAt?}` | 201 ADMIN_SANCTION_CREATE_SUCCESS |
| GET | `/api/admin/users/:id/sanctions?page=&limit=` | - | 200 ADMIN_SANCTION_LIST_SUCCESS |
| PATCH | `/api/admin/sanctions/:id` | - | 200 ADMIN_SANCTION_LIFT_SUCCESS(조기 해제) |

- 자기 자신을 제재 대상으로 지정하면 `403 CANNOT_SANCTION_SELF`(#138 2-2).
- `warning`: `endsAt` 받지 않음(기능 제한이 없어 종료 시각 불필요). 이미 경고가 1건 이상 있는 유저에게 또 경고를 주려는 요청은 **애플리케이션 레벨에서 거부**(자동 격상 없음, 관리자가 명시적으로 `suspension`을 요청해야 함) → `409 WARNING_LIMIT_EXCEEDED`.
- `suspension`: `endsAt`(미래 시각) 필수, 없으면 `400 REQUIRED_ENDS_AT`, 과거/형식 오류면 `400 INVALID_ENDS_AT`.
- `reason`: trim 후 1~500자.

<a name="sanction-notifications"></a>

### 17-2. 회원 본인용 (알림함, 이슈 #97)

| 메서드 | 경로 | 설명 |
| --- | --- | --- |
| GET | `/api/users/me/sanctions?page=&limit=` | 200 MY_SANCTION_LIST_SUCCESS — 경고·정지 이력 전체 |
| GET | `/api/users/me/sanctions/unnotified` | 200 SANCTION_UNNOTIFIED_SUCCESS — `{count, sanctionIds}`, 최초 로그인 후 토스트 표시 판단용, 조회 자체는 확인 시각을 바꾸지 않음 |
| PATCH | `/api/users/me/sanctions/notify` | `{sanctionIds:[...]}` → 200 SANCTION_NOTIFY_SUCCESS — 토스트 확인 처리 |

**`unnotified`/`notify`는 `type='warning'`인 건만 대상입니다** — 정지(`suspension`)는 이 두 API로 조회·확인되지 않으며(위 `me/sanctions` 목록 조회만 경고·정지 전체를 다룹니다), 해제(`lifted`)된 경고도 `notified_at`이 비어 있으면 계속 미확인 대상에 포함됩니다. `notify` 요청에 정지 ID를 섞어 보내면 다른 유효하지 않은 ID와 마찬가지로 `404 SANCTION_NOTIFICATION_TARGET_NOT_FOUND`로 전체 거부됩니다.

`notify`의 `count`는 신규 갱신 건수가 아니라 **확인 완료된 요청 대상 수**(동일 재시도에도 같은 응답). 유효하지 않은 ID가 섞이면 `404 SANCTION_NOTIFICATION_TARGET_NOT_FOUND`.

- `status`: `active`/`lifted`. 정지의 자연 만료는 상태를 바꾸지 않고 **조회 시점에 `ends_at`으로 판단**합니다.
- 활성 정지 중에는 리뷰 작성·수정(12-3장)과 계정 삭제(2-2장)가 제한됩니다.

---

## 18. 인기 검색어 · 검색 로그 정책 보강 (추가 — 이슈 #136)

API 자체는 10-3장에서 다뤘습니다. 여기서는 데이터 수집·보관 정책을 정리합니다.

- 검색은 `search_logs`에 기록됩니다: `keyword`(**검색어 원문**, 노출용), `normalized_keyword`(trim+공백정리+소문자, 집계용), `result_count`, `client_hash`(**사용자 식별자는 해시 처리** — 로그인 회원은 `user_id` 기반, 비회원은 `IP+User-Agent` 기반 SHA-256 해시로 원본 IP/식별자는 저장하지 않음). 식별자만 비식별화되며, 검색어 자체는 원문 그대로 저장되므로 사용자가 검색창에 개인정보를 입력하면 그 내용이 그대로 남을 수 있습니다.
- 해시 salt는 `SEARCH_LOG_HASH_SALT` 환경변수. 운영에서 값이 없으면 서버가 시작을 거부합니다(`SESSION_SECRET`과 동일한 안전장치).
- **14일 보관**: 단일 BE 프로세스 내 `setInterval`로 하루 주기 삭제(전용 cron 인프라 없음). 집계 기간(7일)보다 여유를 둔 값.
- `blocked_keywords`: 관리자가 노출을 막고 싶은 정규화 키워드를 등록해두면 인기 검색어 집계에서 제외됩니다(현재 등록/조회 API는 없고 테이블만 존재 — 필요 시 직접 등록).

---

## 19. API 반복 요청 제한 정책 (추가 — 이슈 #121)

| 대상 | 키 | 시간 창 | 초기값 | 환경변수 |
| --- | --- | --- | --- | --- |
| POST /api/auth/login | IP | 15분 | 100 | RATE_LIMIT_LOGIN_MAX |
| POST /api/auth/signup | IP | 1시간 | 30 | RATE_LIMIT_SIGNUP_MAX |
| POST /api/inquiries | 회원 ID | 10분 | 60 | RATE_LIMIT_INQUIRY_MAX |
| POST /api/reviews/:id/reports | 회원 ID(리뷰 무관 합산) | 10분 | 60 | RATE_LIMIT_REPORT_MAX |
| GET /api/users/search, GET /api/admin/users | 회원 ID(같은 카운터 공유, 회원별 독립 집계) | 10분 | 60 | RATE_LIMIT_SEARCH_MAX |
| GET /api/products (keyword 있을 때만) | 회원/IP | 10분 | 60 | RATE_LIMIT_PRODUCT_SEARCH_MAX |

- 확정 운영값이 아닌 여유 있는 **초기값**입니다. 성공·실패 요청 모두 집계.
- 초과 시 `429 TOO_MANY_REQUESTS`, `Retry-After` 및 `RateLimit`/`RateLimit-Policy` 헤더 포함.
- `express-rate-limit` MemoryStore 기반 — 서버 재시작 시 초기화, 다중 프로세스 간 카운터 공유 안 됨.
- 표에 없는 조회·수정·삭제 API, 로그아웃·비밀번호 변경에는 위 제한을 적용하지 않습니다. `keyword` 없는 일반 상품 목록은 상품 검색 제한을 건너뜁니다.
- 인증 필수 API는 `requireLogin` 이후 서버 세션 `userId`를 사용합니다. 공개 상품 검색은 세션 `userId`가 있으면 회원 키, 없으면 IP 키를 사용하며 닉네임 검색과 별도 카운터입니다. 요청 본문의 `userId`는 신뢰하지 않습니다.

상세: [API 반복 요청 제한](https://github.com/adapterz/wku-iksan-store-BE/blob/develop/docs/BE/API_RATE_LIMITS.md)

---

## 20. 세션 무효화 — 비밀번호 변경 시 재로그인 (추가 — 이슈 #122)

- 비밀번호 변경 시 **현재 기기를 포함한 모든 기존 로그인**을 무효화합니다.
- `users.auth_version`(기본 1)을 로그인 시 세션에 저장하고, 비밀번호 변경마다 조건부 UPDATE(`WHERE id=? AND auth_version=?`)로 원자적으로 1 증가시킵니다. 같은 버전의 동시 변경은 하나만 성공합니다. 다른 요청은 인증 재검증에서 먼저 차단되면 `401 UNAUTHORIZED`, 조건부 UPDATE 경합으로 차단되면 `409 PASSWORD_CHANGE_CONFLICT`입니다.
- `requireLogin`은 매 요청 DB에서 최소 필드(id/auth_version)를 읽어 세션 값과 비교합니다. 불일치·탈퇴 시 `401 UNAUTHORIZED`, DB 장애 시 `500`.
- `POST /api/auth/logout`은 버전 검사를 하지 않습니다. 구버전 세션·세션 없음·반복 요청도 정상 정리 시 `200 LOGOUT_SUCCESS`이며, 세션 저장소 삭제 오류 시 쿠키 제거를 시도하고 `500 INTERNAL_SERVER_ERROR`를 반환합니다.
- FE 프로필 화면은 공통 오류 매핑으로 `PASSWORD_CHANGE_CONFLICT` 재로그인 안내를 제공합니다(11/9 코드 대조). 로그인 화면의 429 전용 안내는 별도 미보완 사항이며, 이번 문서 정리는 화면 재검증 결과가 아닙니다.

상세: [세션 무효화](https://github.com/adapterz/wku-iksan-store-BE/blob/develop/docs/BE/SESSION_INVALIDATION.md)

---

## 21. 신규 코드 목록 (M5 — 관리자/장바구니/신고/문의/제재/알림/검색로그/세션) (추가)

전체 목록은 [constants/responseCodes.js](https://github.com/adapterz/wku-iksan-store-BE/blob/main/constants/responseCodes.js)가 원본입니다. 이 표는 12장 이후 신규 기능에서 새로 추가된 코드만 모았습니다.

| 코드 | 구분 | 설명 |
| --- | --- | --- |
| CANNOT_DEMOTE_SELF / CANNOT_PROMOTE_SELF / CANNOT_SANCTION_SELF | 에러 403 | 관리자의 자기 자신 대상 조작 방지 |
| EMAIL_SAME_AS_CURRENT / PASSWORD_SAME_AS_CURRENT | 에러 409 | 변경 요청 값이 현재 값과 동일 |
| PASSWORD_CHANGE_CONFLICT | 에러 409 | 비밀번호 동시 변경 경합 |
| ACCOUNT_HAS_UNUSED_GIFTS / ACCOUNT_HAS_ACTIVE_SANCTION | 에러 409/403 | 계정 삭제 차단 조건 |
| FORBIDDEN_NOT_ADMIN | 에러 403 | 관리자 아님 |
| ADMIN_ROLE_UPDATE_SUCCESS / ADMIN_USER_LOOKUP_SUCCESS | 성공 | 회원 권한 관리 |
| ADMIN_PRODUCT_LIST/CREATE/UPDATE/STATUS_UPDATE_SUCCESS | 성공 | 상품 관리 |
| ADMIN_CATEGORY_CREATE/UPDATE_SUCCESS | 성공 | 카테고리 관리 |
| ADMIN_REVIEW_STATUS_UPDATE_SUCCESS | 성공 | 리뷰 모더레이션 |
| ADMIN_DASHBOARD_SUCCESS | 성공 | 대시보드 |
| CART_LIST/ADD/UPDATE/REMOVE_SUCCESS | 성공 | 장바구니 CRUD |
| ORDER_GROUP_CREATE/DETAIL_SUCCESS | 성공 | 묶음주문/즉시구매 |
| INVALID_CART_BODY / INVALID_CART_ID / CART_ITEM_NOT_FOUND / CART_CHANGED / CART_LIMIT_EXCEEDED / CART_QUANTITY_EXCEEDED / CART_BUSY | 에러 | 장바구니 검증 |
| INVALID_ORDER_GROUP_ID/BODY / INVALID_DIRECT_ORDER_BODY / INVALID_QUANTITY / ORDER_QUANTITY_EXCEEDED / INVALID_IDEMPOTENCY_KEY / IDEMPOTENCY_KEY_REUSED / ORDER_GROUP_NOT_FOUND / PRODUCT_PRICE_CHANGED / PRODUCT_UNAVAILABLE / INVALID_PRODUCT_PRICE | 에러 | 묶음주문/즉시구매 검증 |
| REPORT_CREATE_SUCCESS / ADMIN_REPORT_LIST/UPDATE_SUCCESS | 성공 | 신고 |
| INVALID_REPORT_ID/BODY / REQUIRED_REPORT_REASON / INVALID_REPORT_REASON / REPORT_REASON_TOO_LONG / REQUIRED_REPORT_STATUS / INVALID_REPORT_STATUS / REPORT_NOT_FOUND / REPORT_ALREADY_EXISTS | 에러 | 신고 검증 |
| INQUIRY_CREATE_SUCCESS / MY_INQUIRY_LIST_SUCCESS / ADMIN_INQUIRY_LIST/UPDATE_SUCCESS | 성공 | 문의하기 |
| INVALID_INQUIRY_ID/BODY/CATEGORY / REQUIRED_INQUIRY_CONTENT / INVALID_INQUIRY_CONTENT / INQUIRY_CONTENT_TOO_LONG / INVALID_INQUIRY_STATUS / REQUIRED_ADMIN_REPLY / INVALID_ADMIN_REPLY / ADMIN_REPLY_TOO_LONG / SANCTION_ID_NOT_ALLOWED / SANCTION_NOT_SUSPENSION / INQUIRY_NOT_FOUND / INQUIRY_ALREADY_PROCESSED | 에러 | 문의하기 검증 |
| ADMIN_SANCTION_CREATE/LIST/LIFT_SUCCESS / MY_SANCTION_LIST_SUCCESS / SANCTION_UNNOTIFIED_SUCCESS / SANCTION_NOTIFY_SUCCESS | 성공 | 회원 제재 |
| INVALID_SANCTION_ID/BODY / REQUIRED_SANCTION_TYPE / INVALID_SANCTION_TYPE / REQUIRED_SANCTION_REASON / INVALID_SANCTION_REASON / SANCTION_REASON_TOO_LONG / REQUIRED_ENDS_AT / INVALID_ENDS_AT / WARNING_LIMIT_EXCEEDED / SANCTION_NOT_FOUND / INVALID_SANCTION_IDS / SANCTION_NOTIFICATION_TARGET_NOT_FOUND | 에러 | 회원 제재 검증 |
| GIFT_UNNOTIFIED_SUCCESS / GIFT_NOTIFY_SUCCESS | 성공 | 선물 도착 알림 |
| INVALID_GIFT_IDS / GIFT_NOTIFICATION_TARGET_NOT_FOUND | 에러 | 선물 도착 알림 검증 |
| POPULAR_KEYWORDS_SUCCESS | 성공 | 인기 검색어 |
| TOO_MANY_REQUESTS | 에러 429 | 반복 요청 제한 초과 |

> `INVALID_PAGE`, `INVALID_LIMIT`, `USER_NOT_FOUND`, `INVALID_USER_ID`, `UNAUTHORIZED`, `INTERNAL_SERVER_ERROR`는 기존 코드를 재사용합니다.

---

## 22. 참고 — 실제 최신 설계 문서 위치 (추가)

기능별 상세 설명은 다음 프로젝트 문서에 있습니다. Wiki와 프로젝트 문서의 갱신 순서는 고정되어 있지 않습니다. 아래 링크는 main 기준입니다. [문서 보완 PR #157](https://github.com/adapterz/wku-iksan-store-BE/pull/157)은 develop 대상이므로, 병합 후에도 main에 별도로 반영하기 전까지 아래 문서는 이전 설명일 수 있습니다. 구현 확인 시 문서의 기준 커밋과 실제 코드를 함께 대조합니다.

- [db/ERD.md](https://github.com/adapterz/wku-iksan-store-BE/blob/develop/db/ERD.md) — 스키마 변경 종합
- [docs/BE/CART_ORDER_GROUPS.md](https://github.com/adapterz/wku-iksan-store-BE/blob/develop/docs/BE/CART_ORDER_GROUPS.md), [docs/BE/DIRECT_ORDER_GROUPS.md](https://github.com/adapterz/wku-iksan-store-BE/blob/develop/docs/BE/DIRECT_ORDER_GROUPS.md)
- [docs/BE/REVIEWS.md](https://github.com/adapterz/wku-iksan-store-BE/blob/develop/docs/BE/REVIEWS.md)
- [docs/BE/GIFT_NOTIFICATIONS.md](https://github.com/adapterz/wku-iksan-store-BE/blob/develop/docs/BE/GIFT_NOTIFICATIONS.md)
- [docs/BE/API_RATE_LIMITS.md](https://github.com/adapterz/wku-iksan-store-BE/blob/develop/docs/BE/API_RATE_LIMITS.md)
- [docs/BE/SESSION_INVALIDATION.md](https://github.com/adapterz/wku-iksan-store-BE/blob/develop/docs/BE/SESSION_INVALIDATION.md)

위 프로젝트 문서 링크는 develop에 병합된 설명 기준입니다. main 배포본과 문서 갱신 시점이 다를 수 있으므로 실제 동작은 해당 배포 커밋과 함께 확인합니다.
