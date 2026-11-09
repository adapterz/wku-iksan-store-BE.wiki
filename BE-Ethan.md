# 📚 직무별 작업 프로세스 문서

> **목적**
>
> 해당 직무를 맡게 될 팀원이 이전 작업자의 경험을 참고하여 빠르게 작업을 진행할 수 있도록 작성하는 문서입니다.
>
> 실제 작업 과정, 발생했던 문제, 해결 방법, 작업하면서 느낀 점 등을 기록합니다.

---

# 기본 정보

- **작성자**: Ethan(장원영)
- **내용 범위**: 2026.07.20 ~ 2026.11.09
- **최근 현황 확인**: 2026.11.09 · GitHub PR 상태, 현재 구현 및 팀의 운영 확인 기록 기준
- **직무**: BE(Backend)
- **참여 시점**: 기존 2팀 프로젝트 완료 이후 추가 개선 단계부터 합류

## 문서 안내

- [현재 작업 현황·남은 작업](#current-status)
- [최종 보완·배포 기록 — 10/2~11/9](#final-work)
- [향후 개선 과제 — 이번 범위에서 남긴 사항](#future-improvements)
- [이전 구현·문제 해결 기록 — 9/13~10/1](#recent-work)
- [이전 구현 기록 — 8/11~9/12](#previous-work)
- [초기 작업 과정·회고 — 7/20~8/10](#initial-work)

최근 작업은 바로 확인할 수 있으며, 이전 상세 기록은 각 구간의 **펼쳐보기**를 누르면 볼 수 있습니다. 과거 기록의 진행 상태는 당시 기준입니다.

---

<a name="current-status"></a>

# 현재 작업 현황 · 2026.11.09

> **구현·develop 머지, 로컬 검증, 최종 화면 승인, 운영 반영은 별개입니다.** 아래 완료 표시는 해당 범위의 완료이며, 운영 배포 완료를 의미하지 않습니다. 기존 상세 기록은 당시의 진행 상태를 보존했습니다.

| 작업 | Ethan의 작업 범위 | 현재 상태 / 남은 부분 | 근거 |
| --- | --- | --- | --- |
| 미사용 교환권 취소 | 수신자 권한·사용/취소 경합·취소 내역 API, DB 변경·문서 | **main 배포 및 운영 취소·내역 확인 완료**. 상세 상단 ‘오류’ 표시는 알려진 사항으로 기록 | [BE #154](https://github.com/adapterz/wku-iksan-store-BE/pull/154), [FE #127](https://github.com/adapterz/wku-iksan-store-FE/pull/127), [FE #128](https://github.com/adapterz/wku-iksan-store-FE/pull/128) |
| 탈퇴·선물 주문 경합 | 미사용 선물 검사와 탈퇴를 회원 잠금·같은 트랜잭션으로 처리 | 머지 완료. 실제 로컬 MySQL 경합 검증 기록 있음 | [BE #151](https://github.com/adapterz/wku-iksan-store-BE/pull/151) |
| 본인 후기 신고 차단 | DB 작성자와 로그인 회원 비교, 본인 신고 403·미저장 | 머지 완료. API 구조·DB 스키마 변경 없음 | [BE #152](https://github.com/adapterz/wku-iksan-store-BE/pull/152) |
| 실행·테스트 문서 | 로컬 준비·실행·테스트, Bio가 공유한 배포 절차 반영 | 머지 완료. 배포 설정의 실제 적용 여부와 문서 안내를 구분 | [BE #150](https://github.com/adapterz/wku-iksan-store-BE/pull/150) |
| 세션 보안·반복 요청 제한 | 비밀번호 변경 시 전체 세션 무효화, 주요 API 제한·검증 | develop 머지 완료. 당시 로컬 DB 검증 기록 있음 | [BE #124](https://github.com/adapterz/wku-iksan-store-BE/pull/124) |
| 즉시 구매 주문 그룹 | 신규 API, 재시도·동시 요청·전체 롤백, API 문서 | develop 머지 완료. 기존 단건·장바구니 API 유지 | [BE #128](https://github.com/adapterz/wku-iksan-store-BE/pull/128) |
| 상품 목록 캐시 경합 | 무효화 이후 이전 조회 결과가 다시 사용되지 않도록 세대 분리 | develop 머지 완료. 실제 Redis·운영 부하 검증은 별도 | [BE #142](https://github.com/adapterz/wku-iksan-store-BE/pull/142) |
| 찜 목록 관심 수 | 기존 API에 상품별 전체 찜 개수 추가 | 10/2 머지 완료. 당시 검증 결과는 PR 기록 참고 | [BE #144](https://github.com/adapterz/wku-iksan-store-BE/pull/144) |
| 계정 전환 후 정보 정리 | 찜·선물함·알림·주문 완료의 이전 정보와 늦은 응답 정리 | develop 머지 완료. 실제 BE 두 계정 연동 재확인은 별도 | [FE #107](https://github.com/adapterz/wku-iksan-store-FE/pull/107) |
| 프로필 오류 안내 | 인증 충돌·요청 제한의 기존 메시지 매핑 보완 | develop 머지 완료. 전체 알림 체계 개편은 아님 | [FE #108](https://github.com/adapterz/wku-iksan-store-FE/pull/108) |
| 주문 완료 표시 | 단건 합계·수량 표시, 유효기간 안내 통일 | 두 PR 모두 10/3 머지 완료 | [FE #115](https://github.com/adapterz/wku-iksan-store-FE/pull/115), [FE #116](https://github.com/adapterz/wku-iksan-store-FE/pull/116) |
| 운영 상품 데이터 | 설명 이미지 18개 연결·사용방법 10개 보완 | **운영 데이터 적용·확인 완료**. 변경안·증빙 문서 PR도 10/3 머지 완료 | [BE #143](https://github.com/adapterz/wku-iksan-store-BE/pull/143#issuecomment-5889788581) |
| QA·협업 문서 | 항목별 검증 방법·결과, 보완 목록·담당·진행 상태 정리 | 실행한 범위와 미검증 범위를 구분하여 후속 갱신 | [검증 #126](https://github.com/adapterz/wku-iksan-store-BE/issues/126), [보완 #138](https://github.com/adapterz/wku-iksan-store-BE/issues/138) |

리뷰·정지 회원 리뷰 제한·선물 도착 알림·장바구니 최초 구현·검색/랭킹·공통 주소 처리 등 이전 작업은 아래 **8/11~9/12 기록**에 유지합니다. 이후 정식 장바구니·bottom-sheet를 연결한 로컬 검증은 #126에 기록했으므로, 과거의 “샘플만 구현” 상태를 현재 상태로 해석하지 않습니다.

## 남은 작업과 협업 경계

- **기존 검토 대기 해소:** BE #143·#144, FE #115·#116은 머지 완료로 갱신했습니다. 아래 과거 기록의 미검증·대기 표시는 당시 기준입니다.
- **신고 목록 혼합:** Bio의 [FE #118](https://github.com/adapterz/wku-iksan-store-FE/pull/118)에서 보완되어 10/1 머지됐습니다. Ethan의 직접 구현이 아니라 검토·검증한 협업 항목입니다.
- **교환권 취소:** 구현·배포와 확인한 운영 흐름은 마무리했습니다. 상세 상단 ‘오류’ 표시는 기능 차단 문제가 아닌 알려진 표시 사항으로 남깁니다. 이번 Wiki 갱신에서 재배포하거나 DB를 변경하지 않습니다.
- **실제 환경 검증:** 계정 전환·주문 완료·캐시 보완은 각 PR의 모의/로컬 검증과 실제 BE·브라우저·운영 확인을 구분합니다. 담당 범위의 1차 검증을 마쳤더라도 전체 운영 QA 완료로 표시하지 않습니다.
- **운영 DB 이력:** [#132](https://github.com/adapterz/wku-iksan-store-BE/issues/132)의 사전 목록과 [#137](https://github.com/adapterz/wku-iksan-store-BE/pull/137)의 적용 보고를 구분합니다. #126에는 12개 SQL 적용·검증 완료 보고가 연결돼 있으므로, 과거의 적용 요청만 보고 재실행하지 않습니다. 신규 변경은 별도로 일정·백업·적용 여부를 확인합니다.
- **정책·후속 제안:** 요청 제한 확대와 오류 안내 체계 등은 [#121](https://github.com/adapterz/wku-iksan-store-BE/issues/121)에서 관리합니다. 팀 제안·다른 담당자의 구현을 Ethan의 완료 작업으로 기록하지 않습니다.

---

<a name="final-work"></a>

# 최종 보완·배포 기록 · 10/2~11/9

## 1. 탈퇴와 선물 주문의 동시 처리

- **문제:** 탈퇴 전 미사용 선물을 확인한 직후 다른 요청이 선물을 생성하면, 확인 당시에는 없던 선물이 수신자를 잃을 수 있었습니다.
- **보완:** 회원 행 잠금 → 미사용 선물·활성 정지 확인 → 계정 삭제를 같은 트랜잭션으로 묶었습니다. 주문 경로와 같은 회원 잠금을 사용해 먼저 완료된 결과를 이후 요청이 확인하도록 했습니다.
- **검증:** 실제 로컬 MySQL에서 주문 선행·탈퇴 선행을 나누고, 회원 행 잠금 대기를 확인했습니다. 단건·즉시 구매·장바구니 경로와 두 격리 수준을 검증했으며, 운영 동시 부하 테스트와는 구분합니다.

근거: [BE #151](https://github.com/adapterz/wku-iksan-store-BE/pull/151) · [탈퇴 동시성 문서](https://github.com/adapterz/wku-iksan-store-BE/blob/develop/docs/BE/ACCOUNT_WITHDRAWAL.md)

## 2. 본인 후기 신고 차단

- FE에서 신고 버튼을 숨겨도 API를 직접 호출할 수 있어 서버 검사를 추가했습니다.
- DB에서 읽은 작성자와 세션 회원이 같으면 `403 CANNOT_REPORT_OWN_REVIEW`로 거절하고 신고를 저장하지 않습니다. 숨김 상태의 본인 리뷰도 동일하며, 타인 리뷰·중복 신고 등 기존 동작은 유지합니다.
- 자동 회귀·로컬 DB 검증을 진행했습니다. 새 API나 DB 컬럼은 추가하지 않았습니다.

근거: [BE #152](https://github.com/adapterz/wku-iksan-store-BE/pull/152) · [리뷰 검증 문서](https://github.com/adapterz/wku-iksan-store-BE/blob/develop/docs/BE/REVIEWS.md)

## 3. 수신자 미사용 교환권 취소

**구현 범위**

- `PATCH /api/gifts/:id/cancel`: 실제 수신자가 결제 완료·미사용 교환권을 취소합니다. 타인에게 받은 선물과 나에게 선물 모두 대상입니다.
- 개별 주문과 교환권 상태를 같은 트랜잭션으로 바꾸고 최초 취소일을 저장합니다. 재요청해도 최초 시각을 유지하며 사용과 취소가 동시에 성공하지 않도록 잠금 안에서 검사합니다.
- 취소 내역 조회와 `cancelledAt`을 추가했습니다. 취소 상세는 바코드를 숨기고 사용·후기 작성을 막습니다. 그룹 최초 금액·다른 교환권은 유지합니다.
- 실제 환불·구매자 전체 주문 취소·발신자 알림·자동 만료는 포함하지 않습니다. Mock 결제의 개별 교환권 취소입니다.

**협업·검증**

- Ethan이 BE 구현·검증, API·ERD 문서화를 진행했습니다. Bio는 FE 취소 화면·페이지 내 확인창과 DB 마이그레이션을 담당했고 Aon은 검토·운영 교차 확인을 진행했습니다.
- Bio가 보완한 계정 전환 처리는 유지하면서, 이전 계정의 취소 요청에서 늦게 도착한 401이 새 계정을 로그인 화면으로 보내는 예외를 Ethan이 추가 보완했습니다. 공통 API 자체는 변경하지 않았습니다.
- 11/7 Bio의 마이그레이션 완료 공유 후 BE·FE main 배포를 진행했습니다. Ethan이 운영 취소·취소 내역을, Aon이 취소·내역·바코드 숨김·마이페이지 개수를 확인했습니다. 운영의 모든 경계 조건을 검증했다는 의미는 아닙니다.
- 11/9 문서 대조 시 취소 관련 Jest 5개 suite·70개 test 통과. DB 모킹 기반 결과이며 새로운 실제 DB·운영 검증 결과로 간주하지 않습니다.

**알려진 표시 사항:** 취소 교환권 상세는 기존 오류 표시 함수를 재사용해 상단 이름이 `오류`로 나옵니다. 본문의 취소 안내·사용 차단은 정상입니다. 이번에는 문서에 기록하고 해당 표시만을 위한 재배포는 하지 않는 방향으로 정리했습니다.

근거: [설계 #153](https://github.com/adapterz/wku-iksan-store-BE/issues/153) · [BE #154](https://github.com/adapterz/wku-iksan-store-BE/pull/154) · [FE #127](https://github.com/adapterz/wku-iksan-store-FE/pull/127) · [FE #128](https://github.com/adapterz/wku-iksan-store-FE/pull/128) · 배포 [BE #156](https://github.com/adapterz/wku-iksan-store-BE/pull/156) / [FE #129](https://github.com/adapterz/wku-iksan-store-FE/pull/129)

## 4. 실행 안내·설계 문서 정리

- README와 로컬 실행·테스트 안내를 정리하고 Aon의 포트 안내 의견, Bio가 공유한 배포 절차를 반영했습니다([BE #150](https://github.com/adapterz/wku-iksan-store-BE/pull/150)).
- Wiki [API 설계 v2](API-설계-v2)·[ERD 설계 v2](ERD-설계-v2)에 후속 구현을 대조했습니다. 문서 수정·SQL 작성·운영 DB 적용을 같은 완료 상태로 취급하지 않습니다.
- 과거 구현 기록은 보존하고 상단 현황을 갱신합니다. 다른 팀원의 구현은 Ethan의 직접 구현과 구분합니다.

---

<a name="future-improvements"></a>

# 향후 개선 과제

팀 공용 정리는 [BE 구현 현황 및 마무리 기록](BE-구현-현황-및-마무리-기록#future-improvements)에서 확인합니다. 아래는 개인 작업 기록에 연결한 제안입니다.

**현재 구현한 기능을 마무리한 뒤, 프로젝트를 이어간다면 검토할 후보입니다.** 이번 작업의 미완료 목록이나 다음 개발 일정이 아니며, 착수 여부·담당·우선순위는 별도 합의가 필요합니다.
기존 [마무리 범위 #146](https://github.com/adapterz/wku-iksan-store-BE/issues/146)과 [개선 제안 #121](https://github.com/adapterz/wku-iksan-store-BE/issues/121)을 바탕으로 기능의 목적과 선행 조건을 정리했습니다. 이슈의 과거 진행률은 현재 상태와 다를 수 있습니다.

## 1. 기존 기능을 더 다듬는 작업

| 후보 | 개선 방향 | 먼저 확인할 내용 |
| --- | --- | --- |
| 상태·오류 안내 구분 | 취소 상세의 상단 ‘오류’를 상태에 맞는 제목으로 바꾸고, 일반 알림과 오류 안내를 구분 | 취소는 정상 상태 전환임을 유지. 요청 제한·입력 오류 등은 사용자가 다음 행동을 알 수 있게 안내 |
| 상품 목록 페이지네이션 | 상품이 늘어도 한 번에 전체 목록을 받지 않고 필요한 구간을 조회 | 정렬·필터·캐시 키·FE 더 보기 동작을 함께 맞추고 기존 응답과의 호환성 검토 |
| 차단 검색어 관리 | 기존 `blocked_keywords`를 관리자 화면에서 관리 | 관리자 권한, 입력 정규화, 변경 후 인기 검색어 캐시 반영 방식 정의 |
| DB 검증·변경 이력 관리 | 취소 동시 요청 등 실제 DB 검증을 재실행 가능한 스크립트로 남기고, 마이그레이션 적용 이력 관리 | 격리된 테스트 DB 사용. 운영 자동 적용은 별도 검토하며 백업·실패 복구 절차 선행 |

## 2. 사용자 흐름을 확장하는 기능

| 후보 | 기능의 목적 | 이번에 확정하지 않은 부분 |
| --- | --- | --- |
| 통합 알림함 | 따로 제공되는 선물·제재 안내를 한 화면에서 확인 | 알림 종류별 읽음 기준·보관 기간·이동 대상. 기존 API가 있다고 통합 기능까지 완료된 것은 아님 |
| 교환권 만료 예정 안내 | 사용 기한이 가까운 교환권을 미리 알려 사용 기회를 놓치지 않도록 지원 | 표시용 유효기간 문자열과 별도로 실제 만료일·기준 시간대·안내 시점·중복 방지 정의 |
| 추천 상품 API | 현재 상품과 연관된 상품을 탐색할 수 있도록 연결 | 우선 카테고리·브랜드 등 설명 가능한 기준부터 검토. 판매 불가 상품 제외와 추천 결과가 없을 때의 처리 필요 |
| 관리자 판매량 통계 | 상품별 주문·사용·취소 현황 파악 | 집계 단위·기간·취소 반영 기준. Mock 주문 통계를 실제 매출로 표현하지 않음 |

## 3. 별도 기획이 필요한 확장

- **할인·포인트:** 계산 순서, 사용·적립 이력, 중복 처리와 취소 시 복구 정책까지 함께 설계해야 합니다.
- **브랜드 계정·상품 승인:** 역할별 권한과 상품 신청·검토·반려 흐름이 필요합니다.
- **프로필 이미지 업로드:** 파일 형식·크기 제한, 저장 위치, 교체·탈퇴 시 삭제 정책이 필요합니다.
- **실제 결제·환불:** 현재 Mock 주문 및 수신자 교환권 취소와 별개입니다. PG 승인·취소 결과, 구매자와 수신자의 권한, 부분 환불·실패 복구 등을 다시 설계해야 하며 기존 마무리 범위에서는 제외했습니다.

이번에는 교환권 취소의 합의된 범위와 검증·문서화를 마무리하고, 위 후보는 확장 가능성과 남은 한계로 기록합니다. 후속 개발 시에는 기능 수보다 사용자에게 필요한 흐름을 기준으로 선택하고, 선택한 범위의 화면·API·예외 처리·테스트까지 완결하는 방향을 제안합니다.

---

<a name="recent-work"></a>

# 이전 구현 및 문제 해결 기록 · 9/13~10/1

> 테스트 수치는 **각 PR 작성·보완 당시의 결과**입니다. 이번 문서 갱신에서 테스트를 재실행한 것은 아니며, 서로 다른 브랜치의 전체 테스트 수를 합산하지 않습니다.

## 1. 비밀번호 변경 후 전체 세션 무효화·요청 제한

**문제:** 비밀번호만 바꾸면 다른 기기에 남아 있는 기존 세션을 계속 사용할 수 있습니다. 동시에 비밀번호를 변경하는 요청과 세션 삭제 실패도 고려해야 했습니다.

**해결 방법**

- `users.auth_version`을 추가하고 로그인 시 세션에 인증 버전을 저장합니다. 비밀번호·인증 버전을 조건부 UPDATE로 함께 변경하여 이전 인증 상태의 동시 변경을 막습니다.
- 보호 API에서 DB와 세션 버전을 비교합니다. 현재 기기는 세션·쿠키를 정리하고, 다른 기기는 **다음 보호 API 요청부터** 재로그인이 필요합니다. 화면 실시간 전환이나 이미 시작한 요청 취소 기능은 아닙니다.
- 비밀번호 변경 후 세션 삭제가 실패해도 DB 버전으로 이전 세션의 접근을 차단합니다. 로그아웃 자체는 버전 검사에서 제외해 오래된 세션도 정리할 수 있게 했습니다.
- 로그인·회원가입은 IP, 문의·리뷰 신고 등록은 인증 회원 ID 기준으로 요청을 제한하고 `429 TOO_MANY_REQUESTS`와 재시도 정보를 반환합니다. 초기값은 환경변수로 조정 가능하며 로그아웃은 제한하지 않습니다.

**검증·범위**

- 당시 자동 테스트 47개 스위트·711건, 실제 로컬 MySQL 인증/마이그레이션 16항목, 장바구니 54항목·리뷰 74항목 및 선물 알림 회귀 검증을 통과했습니다.
- FE 확인은 최소 DOM/응답 대역이며 실제 브라우저 E2E·운영 Nginx/HTTPS·부하 검증은 아닙니다.
- `auth_version` 컬럼 마이그레이션이 필요한 변경입니다. 버전 검사 없는 구 코드로 되돌리면 세션 무효화 보장이 사라지는 점도 문서화했습니다.
- 요청 카운터는 단일 프로세스 메모리 기반입니다. 서버 재시작 시 초기화되며 다중 서버에서 전역 제한을 하려면 공유 저장소가 필요합니다.

근거: [BE #124](https://github.com/adapterz/wku-iksan-store-BE/pull/124) · [세션 설계](https://github.com/adapterz/wku-iksan-store-BE/blob/develop/docs/BE/SESSION_INVALIDATION.md) · [요청 제한](https://github.com/adapterz/wku-iksan-store-BE/blob/develop/docs/BE/API_RATE_LIMITS.md)

## 2. 즉시 구매에도 주문 그룹 적용

**문제:** 기존 단건 주문 계약을 유지하면서, 상품 상세에서 선택한 수량만큼 교환권을 만들고 재시도 시 중복 생성을 막아야 했습니다.

**해결 방법**

- #125에서 합의한 B안으로 `POST /api/order-groups/direct`를 추가했습니다. 상품 1종·수량 1~10개를 처리하며 수량 1개도 그룹 경로를 사용합니다.
- 주문 그룹은 장바구니 전용 데이터가 아니라 **한 번에 주문한 상품·교환권 묶음**으로 사용합니다. 그룹 저장 코드는 공유하지만 즉시 구매는 장바구니 항목을 변경하지 않습니다.
- `Idempotency-Key`와 서버 계산 요청 해시로 동일 주문의 재시도·동시 요청을 구분합니다. 회원·상품 잠금 안에서 수신자·판매 상태·예상 가격을 확인하고 전체 주문·교환권을 한 트랜잭션으로 생성합니다.
- 금액은 서버 가격으로 계산합니다. 화면에서 확인한 단가와 달라지면 `409 PRODUCT_PRICE_CHANGED`로 중단하고 재확인을 요구합니다.

**검증·범위**

- 당시 Jest 50개 스위트·782건, 실제 MySQL 즉시 구매 55항목·기존 장바구니 회귀 54항목 통과.
- 동일 키 5건 동시 요청의 단일 그룹 생성, 중간 저장 실패의 전체 롤백, 바코드 충돌 재시도, 기존 단건 응답·장바구니 불변을 확인했습니다.
- 기존 `POST /api/orders`·장바구니 API와 DB 구조를 유지했습니다. **신규 API는 있으나 추가 마이그레이션은 없으며**, 기존 주문 그룹 관련 DB 변경은 전제입니다.
- 실제 PG 결제 연동이 아니라 기존 데모 주문 처리입니다. BE PR 당시 FE 브라우저 검증과 운영 배포는 포함하지 않았고, 이후 연동 결과는 #126에서 별도 관리했습니다.

근거: [BE #128](https://github.com/adapterz/wku-iksan-store-BE/pull/128) · [API·재시도 계약](https://github.com/adapterz/wku-iksan-store-BE/blob/develop/docs/BE/DIRECT_ORDER_GROUPS.md)

## 3. 상품 목록 캐시의 늦은 재저장 경합

**재현·원인:** 이전 DB 조회가 진행되는 동안 상품이 변경돼 캐시를 지워도, 그 조회가 늦게 끝나면 오래된 결과를 다시 저장할 수 있었습니다. 단순 삭제는 진행 중인 조회의 후속 저장까지 막지 못했습니다.

**해결 방법**

- Redis에 공유 세대(UUID)를 두고 목록 키에 포함합니다. 상품·카테고리·찜 변경 시 새 세대로 전환하고, 조회는 시작 당시 세대에만 저장합니다.
- 이전 결과가 늦게 저장돼도 이후 요청은 새 세대를 사용합니다. 필터별 구분·300초 TTL·검색 기록·Redis 장애 시 DB 대체 조회는 유지했습니다.
- `KEYS`/`DEL`로 전체 목록 키를 찾고 지우는 대신 세대 키를 갱신합니다. 별도 런타임 파일·패키지는 추가하지 않았습니다.

**검증·한계**

- 신규 회귀 24건, 당시 전체 52개 스위트·855건 통과. DB 조회와 캐시 저장을 각각 지연시켜 순서를 제어하고, 공유 세대·초기화 경합·실패 경로를 확인했습니다.
- 상태형 Redis/DB 대역 기반이며 실제 Redis·다중 프로세스·운영 부하 검증은 별도입니다. 이미 시작된 응답 자체를 최신 값으로 바꾸는 기능은 아닙니다.
- DB 변경 후 무효화가 실패하면 최신성을 완전히 보장하지 않습니다. 과거 세대는 TTL까지 남고, 캐시 적중 시 Redis 조회가 한 번 추가됩니다.
- Aon 리뷰를 반영해 **구·신버전의 키 공간/무효화 방식이 다른 배포 주의사항**을 추가했습니다. 장기간 혼용하지 않으며 전체 Redis 삭제를 해결책으로 삼지 않습니다.
- FE·API 계약·DB/ERD·마이그레이션·환경변수 변경 없음. develop 머지 완료.

근거: [BE #142](https://github.com/adapterz/wku-iksan-store-BE/pull/142) · [캐시 설계·배포 참고](https://github.com/adapterz/wku-iksan-store-BE/blob/develop/docs/BE/PRODUCT_LIST_CACHE.md)

## 4. 찜 목록의 상품별 관심 수 누락

**원인:** 기존 찜 목록 응답에 `wishlistCount`가 없어, 실제 관심 수와 무관하게 FE 카드의 기본값 `관심 0`이 표시됐습니다.

**해결 방법·범위**

- `GET /api/wishlists`의 `data[].product.wishlistCount`에 본인을 포함한 해당 상품의 전체 찜 개수를 숫자로 추가했습니다.
- 목록 자체는 본인의 찜 상품만 반환합니다. 다른 회원 정보는 노출하지 않으며, 한 번의 목록 SQL 안에서 상품별 집계를 수행합니다.
- 기존 FE 목록 변환·공통 카드가 필드를 지원해 FE 제품 코드 변경은 하지 않았습니다. 새 API·DB 스키마·마이그레이션·환경변수 변경도 없습니다.

**검증·남은 확인**

- 관련 테스트 34건, 당시 전체 52개 스위트·860건 통과. 실제 BE 응답 생성→기존 FE 목록 변환→카드 함수 연결도 DB/DOM 대역으로 4가지 값을 확인했습니다.
- 실제 MySQL 집계·인덱스 실행 계획·브라우저·운영 검증은 미실행입니다. 별도 DB 요청을 반복하지 않는다는 사실만으로 SQL 내부 비용이 일정하다고 판단하지 않습니다.
- 여러 회원의 찜/해제 후 집계와 본인 목록 분리, 실제 카드 표시를 후속 확인합니다. 홈·랭킹·다중 탭 수치의 실시간 일치까지 보장하는 작업은 아닙니다.

근거: [BE #144 — 검토 대기](https://github.com/adapterz/wku-iksan-store-BE/pull/144)

## 5. BE 연동 과정에서 확인한 FE 보완

BE의 권한·계산이 정상이어도 화면에 이전 정보나 잘못된 기본값이 남는 문제를 구분하여 직접 보완했습니다.

| 작업 | 원인 → 해결 | 당시 검증과 경계 |
| --- | --- | --- |
| 계정 전환 정보 정리 | 다른 탭에서 계정을 바꿔도 이전 목록·알림·주문 결과가 남음 → 계정 ID·조회 세대로 화면 소유자 관리, 복귀/조작 전 재확인, 이전 정보·늦은 응답 정리 | [FE #107](https://github.com/adapterz/wku-iksan-store-FE/pull/107). 브라우저+모의 API 검증. 실제 BE 두 계정 확인은 별도이며 서버의 요청별 소유권 검사를 대체하지 않음 |
| 프로필 오류 안내 | 서버 오류 코드가 공통 매핑에 없어 일반 문구로 바뀜 → 409 재로그인·429 재시도 안내 추가 | [FE #108](https://github.com/adapterz/wku-iksan-store-FE/pull/108). 자동 88건 통과. 기존 인라인 안내를 유지하고 로그인 이동·재요청 로직은 변경하지 않음 |
| 단건 주문 합계 | 상품 2종 이상에만 요약 표시 → 상품이 있는 단건·그룹 모두 표시 | [FE #115](https://github.com/adapterz/wku-iksan-store-FE/pull/115). 해당 브랜치 자동 135건 통과. API의 주문 총액 사용, 현재 상품 가격으로 재계산하지 않음. 금액 누락과 0원 구분 |
| 유효기간 안내 | 단건 자유입력 값과 그룹의 365일 기본값이 불일치 → 합의된 1년 안내로 통일 | [FE #116](https://github.com/adapterz/wku-iksan-store-FE/pull/116). 해당 브랜치 자동 135건 통과. **표시 보완이며 실제 만료 계산·사용 차단 구현은 아님** |

네 작업 모두 BE API·DB 변경 없이 FE 범위에서 진행했습니다. #115·#116은 같은 파일의 다른 부분이며 당시 패치 적용 검사에서 충돌은 없었지만, 두 변경을 합친 실제 화면 검증까지 통과했다는 의미는 아닙니다.

## 6. 운영 상품 설명 이미지·사용방법 연결

**확인한 문제:** 설명 이미지 파일과 FE 표시 코드는 있었지만 운영 공개 상품 18개(ID 76–93)의 `descriptionImageUrl`이 비어 있었습니다. 상단 썸네일이 아니라 하단 상품설명 이미지가 나오지 않는 문제였습니다.

**진행 과정**

1. 공개 상품 API 값과 배포된 이미지 경로를 대조하고, 상품별 변경 전후 문서·JSON을 준비했습니다.
2. 사용방법 10개에서 기존 정책과 맞지 않는 30일·배송 표현을 정리하고 교환 안내를 보완했습니다. 모든 문구 제안을 필수 버그 수정으로 분류하지 않았습니다.
3. 서비스 관리자 권한을 받은 뒤 기존 상품 수정 화면으로 이미지 18개·문구 10개를 반영했습니다. 서버/DB 관리 권한을 받은 작업은 아닙니다.
4. 공개 API의 변경 값과 대상 외 필드 보존을 비교하고, 실제 상세 화면에서 18개 이미지 표시를 확인했습니다. 설명글과 이미지가 함께 보이는 결과 화면도 남겼습니다.

**경계:** Aon 담당 유효기간 필드와 상품명·가격 등은 변경하지 않았습니다. FE/BE 실행 코드·스키마·마이그레이션 변경이나 운영 seed 재실행 없이 **운영 데이터만 적용 완료**했습니다. 기록용 PR #143의 머지 여부와 데이터 적용 여부는 별개입니다.

근거: [변경안 PR #143](https://github.com/adapterz/wku-iksan-store-BE/pull/143) · [실제 적용 결과·화면](https://github.com/adapterz/wku-iksan-store-BE/pull/143#issuecomment-5889788581)

## 7. 검증 기록·버그 관리·팀원 작업 검토

- **#126 — 무엇을 어떻게 확인했는지:** 변경 PR·기준 커밋과 테스트 항목을 연결하고, 담당 범위의 선물·주문·상품·찜·주소·추천·배치 주문 검증 결과와 재현/2차 확인 방법을 기록했습니다. 격리 로컬 DB, 모의 API/Redis, 운영 공개 조회, 실제 기기 미확인을 구분했습니다.
- **#138 — 무엇을 고쳐야 하는지:** 검증에서 발견한 보완점을 중복 없이 모으고 담당·범위·수정 방향을 정리했습니다. 10/1에는 1~9번 체크리스트를 추가해 구현 완료와 검토/실제 환경 확인 대기를 구분했습니다. 6번은 BE 응답 보완 후 FE 확인, 7번만 Bio에게 요청할 FE 구현으로 정정했습니다.
- **#132 — DB 적용 준비:** 흩어진 마이그레이션 목록·주의사항과 담당자 확인을 연결했습니다. 문서 정리와 Bio의 실제 운영 적용은 별개로 기록하며, 일회성 선물 알림 백필을 무심코 재실행하지 않도록 했습니다.
- **API·ERD v2 대조:** Aon 작성 문서를 코드와 대조해 누락·오해 가능 표현을 피드백하고 수정본을 재확인했습니다. 문의 응답 캐시 차단 [BE #141](https://github.com/adapterz/wku-iksan-store-BE/pull/141)은 Aon 구현이며 Ethan은 검토를 수행했습니다.
- **팀원 PR 교차검증:** 관리자 화면·이미지 예외 처리·검색·배너 PR의 변경 경로와 회귀 가능성을 검토했습니다. 아래 직접 수정한 부분과 단순 검토를 구분하며, 팀원 기능 전체를 Ethan이 구현한 것으로 기록하지 않습니다.

### 팀원 PR에서 직접 이어서 보완한 범위

| PR | Ethan이 직접 수정한 내용 | 기여 범위·근거 |
| --- | --- | --- |
| [FE #99 — 장바구니·주문 화면](https://github.com/adapterz/wku-iksan-store-FE/pull/99) | 주문 계정 검증·결과 복원·담기 재확인, 장바구니 주문 재확인과 UI 회귀 보완 및 관련 테스트 | Miku의 기본 구현을 이어받아 보완한 작업. [첫 보완 커밋](https://github.com/adapterz/wku-iksan-store-FE/commit/7bd667976cd72eca046555b07693cdde4692598f) · [추가 보완 커밋](https://github.com/adapterz/wku-iksan-store-FE/commit/3762f34adf995169df8c0da5d1999b9a37c2f637) |
| [BE #133 — 배치 주문 처리](https://github.com/adapterz/wku-iksan-store-BE/pull/133) | 변경된 배치 처리에 맞춰 실제 DB 검증 스크립트 `scripts/test-direct-orders-db.js` 보완 | 배치 처리 제품 코드는 Aon 구현. Ethan은 ID 연결·롤백·DB 설정 전제를 검토하고 **DB 테스트 코드 보완**을 직접 수행. [보완 커밋](https://github.com/adapterz/wku-iksan-store-BE/commit/1a30a130da27265faa6f0d9ed883ea3c56ce2e18) |

이후 로컬 FE·BE 연동 및 배치 주문 회귀 결과는 #126에 기록했습니다. 커밋 수정 이력과 당시 검증 결과를 연결하되, 운영 성능 개선 수치나 전체 기능의 단독 구현 실적으로 확대하지 않습니다.

관련 문서: [통합 QA #126](https://github.com/adapterz/wku-iksan-store-BE/issues/126) · [버그 모음 #138](https://github.com/adapterz/wku-iksan-store-BE/issues/138) · [마이그레이션 #132](https://github.com/adapterz/wku-iksan-store-BE/issues/132) · [API 설계 v2](https://github.com/adapterz/wku-iksan-store-BE/wiki/API-설계-v2) · [ERD 설계 v2](https://github.com/adapterz/wku-iksan-store-BE/wiki/ERD-설계-v2)

## 이번 보완에서 남긴 기준

- 기능 성공, 자동 테스트 통과, 실제 DB 검증, 운영 반영은 서로 다른 증거입니다. 실행한 환경과 남은 확인을 함께 적습니다.
- 캐시 삭제·요청 취소만으로 동시성 문제가 모두 해결되지는 않습니다. 조회 시작 시점의 세대·계정·필터와 응답 반영 시점을 함께 검증합니다.
- 새 기능을 추가하기 전에 API 응답 누락, FE 표시 조건, 운영 데이터 연결 중 어디가 원인인지 구분합니다. 기존 코드로 해결되면 불필요한 API·DB·파일 분리를 늘리지 않습니다.
- 인수인계 문서에는 코드 설명뿐 아니라 배포 전제, 되돌릴 때의 한계, 후속 확인 방법까지 남깁니다.

---

<a name="previous-work"></a>

# 추가 구현 및 문제 해결 기록 · 8/11~9/12

> **아래는 9/12 당시 기록입니다.** 운영 적용 대기·후속 작업 등의 표현은 당시 상태를 보존한 것이며, 현재 상태는 상단 현황과 9/13~10/1 기록을 우선합니다.

<details>
<summary>8/11~9/12 상세 기록 펼쳐보기 — 검색·세션·리뷰·선물 알림·장바구니</summary>

## 1. 검색·브랜드·랭킹 개선

**문제**

검색 결과의 관련도와 여러 단어 입력 처리, 브랜드 조회 범위, FE 브랜드 검색 상태와 진행 중 요청의 일치 여부를 보완할 필요가 있었습니다.

**해결 방법 및 결과**

- 상품 검색 관련도 정렬·다중 단어 검색 보완: [BE #48](https://github.com/adapterz/wku-iksan-store-BE/pull/48).
- 브랜드용 시드 상품 보강 및 전체 브랜드 조회 제한 제거: [BE #44](https://github.com/adapterz/wku-iksan-store-BE/pull/44), [BE #80](https://github.com/adapterz/wku-iksan-store-BE/pull/80).
- 랭킹 5분 공통 캐시 및 FE 계산 시각·브랜드 캐시 연동: [BE #51](https://github.com/adapterz/wku-iksan-store-BE/pull/51), [FE #41](https://github.com/adapterz/wku-iksan-store-FE/pull/41).
- 브랜드 페이지·홈 진입점과 검색 상태 동기화 구현: [FE #39](https://github.com/adapterz/wku-iksan-store-FE/pull/39), [FE #42](https://github.com/adapterz/wku-iksan-store-FE/pull/42), [FE #58](https://github.com/adapterz/wku-iksan-store-FE/pull/58).
- 위 PR은 모두 병합 완료했습니다. 운영 반영 여부와 시드 재실행 여부를 이 기록만으로 판단하지 않습니다.

## 2. 세션·쿠키 처리 보완

**문제 → 해결 방법**

- 로그인 전후 세션 식별자 및 로그아웃 정리가 필요해 세션 재발급·쿠키 제거를 구현했습니다: [BE #64](https://github.com/adapterz/wku-iksan-store-BE/pull/64).
- 개발용 쿠키 설정을 운영 환경에 그대로 사용하지 않도록 HTTPS 프록시·쿠키 보안 설정을 적용했습니다: [BE #70](https://github.com/adapterz/wku-iksan-store-BE/pull/70).
- 계정 삭제 이후 세션 쿠키 제거를 보장하도록 보완했습니다: [BE #84](https://github.com/adapterz/wku-iksan-store-BE/pull/84).

세 PR은 병합 완료했습니다. 다만 로그인 유지 시간 정책과 인증 상태 요청 최적화까지 전부 완료한 것은 아니며 [BE #63](https://github.com/adapterz/wku-iksan-store-BE/issues/63)에서 남은 범위를 관리합니다.

## 3. 리뷰 API와 화면 연동

**문제**

사용 완료 선물의 리뷰 자격·중복 작성·수정/삭제 권한을 서버에서 보장하고, BE 구현 후 FE 최종 작업을 기다리지 않고 실제 화면에서 검증할 필요가 있었습니다.

**해결 방법**

- 리뷰 API·DB 스키마와 권한·자격 검증을 구현하고, 관리자 숨김·복구와 공개 리뷰 통계 연계를 확인했습니다: [BE #91](https://github.com/adapterz/wku-iksan-store-BE/pull/91).
- 동작하는 리뷰 화면을 제작해 BE와 연동한 뒤 develop에 반영했습니다: [FE #63](https://github.com/adapterz/wku-iksan-store-FE/pull/63).
- 주소가 노출되는 브라우저 기본 확인창을 사이트 내부 삭제 확인 모달로 변경했습니다: [FE #64](https://github.com/adapterz/wku-iksan-store-FE/pull/64).
- 화면 초안은 최종 디자인 기준이나 새로 만들어달라는 참고 이미지가 아니라, 실제 기능 검증에 사용한 구현물입니다. 이후 FE 담당자가 디자인·사용성을 보완하는 방식으로 진행했습니다.

**정지 회원 연동**

[BE #107](https://github.com/adapterz/wku-iksan-store-BE/pull/107)에서 활성 정지 회원의 작성·수정을 `403 SUSPENDED_FROM_REVIEWS`로 차단했습니다. 경고만 있는 회원은 차단하지 않으며 조회·본인 삭제는 기존 권한대로 유지합니다.

- 기존 `getActiveSuspension`을 재사용하고 SQL `NOW()` 대신 Node 시계로 만료를 판단합니다.
- 합의한 컨트롤러 사전 확인 방식이며, 정지 등록과 리뷰 쓰기 전체를 하나의 원자적 작업으로 변경한 것은 아닙니다.
- 당시 자동 테스트 573건, 실제 MySQL 검증 74항목 및 Node `TZ=UTC`에서 74항목 통과를 PR에 기록했습니다. 현재 모든 코드의 테스트 수를 뜻하지 않습니다.
- 신규 마이그레이션은 없지만 운영 배포 전 기존 제재 테이블 적용 여부를 확인해야 합니다.

## 4. 선물 도착 안내와 개별 열람 구분

**문제**

미확인 선물을 전부 확인 처리하면 안내가 열린 뒤 새로 도착한 선물까지 사용자가 보지 못한 채 처리될 수 있습니다. 또한 도착 안내를 확인한 것과 선물 내용을 개별로 읽은 것은 다릅니다.

**해결 방법**

- `GET /api/gifts/unnotified`에서 `{ count, giftIds }`를 반환하고 `PATCH /api/gifts/notify`는 해당 ID만 확인 처리합니다.
- 수신자 소유권·대상 검증과 갱신을 같은 트랜잭션에서 수행하고, 부적격 ID 혼합 시 전체 거부합니다.
- 같은 확인 요청을 재시도해도 최초 `notified_at`을 유지합니다.
- `notified_at`은 도착 안내 확인 기록입니다. 개별 읽음·NEW 표시는 이번 구현에 포함하지 않았습니다.

**검증·운영 상태**

[BE #106](https://github.com/adapterz/wku-iksan-store-BE/pull/106) 구현 및 FE 모달과의 로컬 연동을 완료했습니다. 새 선물 제외·중복 확인·롤백·기존 선물 API 회귀를 검증했습니다. 운영 적용 방법은 [PR 코멘트](https://github.com/adapterz/wku-iksan-store-BE/pull/106#issuecomment-5616587718)로 공유했습니다.

`db/migrate_gift_notifications.sql`의 기존 선물 초기화는 최초 적용 전용입니다. 반복 실행하면 새 알림까지 안내 대상에서 빠질 수 있으므로 실제 적용 이력을 먼저 확인합니다. 요청 전달과 실제 운영 적용 완료는 구분합니다.

## 5. 장바구니·묶음 선물 구현

**문제 → 해결 방법**

| 문제 | 적용한 해결 방법 |
| --- | --- |
| 여러 상품 중 일부 교환권만 생성되는 부분 성공 | 묶음 주문·개별 주문·교환권 발급·선택 장바구니 삭제를 한 트랜잭션으로 처리 |
| 응답을 못 받아 재시도했을 때 주문 중복 생성 | 동일 요청 키·본문은 기존 결과 반환, 같은 키의 다른 본문은 충돌 처리 |
| 담은 이후 가격·판매 상태·수량이 변경됨 | 회원·장바구니·상품 잠금 및 최신 값 검증 후 주문 처리 |
| 숨김·단종 상품을 주문할 수 있음 | 장바구니에는 상태를 표시하되 주문은 차단 |
| 계정 전환 후 이전 계정 화면·요청이 섞임 | 계정 전환·로그인 만료 상황의 화면 상태와 요청 흐름을 보완하고 연동 검증 |
| 기존 선물 기능과 묶음 선물의 호환 | 묶음 주문과 개별 교환권을 구분하고 기존 조회·사용·리뷰 흐름 유지 |

예: 커피 2개와 빵 1개를 한 번에 보내면 묶음 주문은 1건, 개별 주문·교환권은 3건입니다. 선택하지 않은 상품은 장바구니에 남습니다. 실제 PG 결제가 없는 데모이며 보낸 선물 전용 목록·배송·취소·환불은 이번 범위가 아닙니다.

**반영 및 검증**

- [BE #110](https://github.com/adapterz/wku-iksan-store-BE/pull/110)과 [FE #84](https://github.com/adapterz/wku-iksan-store-FE/pull/84) 병합 완료.
- 9/12 최신 develop 조합의 로컬 기록: FE 자동 테스트 55건, BE 642건, 장바구니 DB 검사 54항목, 브라우저 연동 15개 시나리오 통과. 이번 Wiki 수정 중 테스트를 재실행한 것은 아닙니다.
- 담기·변경·삭제·묶음 선물·완료 결과 복원과 기존 선물 기능 연계, 가격 변경 차단·재시도·계정 전환·로그인 만료를 확인했습니다. 확인한 범위에서 신규 오류는 발견하지 못했습니다.
- 상품당 10개·30종 보관·주문당 교환권 50개는 구현 초안이며 확정 판매 정책이 아닙니다. [FE #86](https://github.com/adapterz/wku-iksan-store-FE/issues/86)에서 다른 서비스 사례와 함께 후속 검토합니다.

**운영 반영 주의**

`db/migrate_cart_items.sql` → `db/migrate_order_groups.sql` → `db/migrate_gift_barcode_unique.sql`의 적용 이력·기존 데이터·중복 바코드를 확인해야 합니다. 단건 주문도 추가 컬럼을 사용하므로 필요한 DB 변경 없이 코드만 배포하지 않습니다. 운영에서 `schema.sql`·`seed.sql`을 재실행하지 않으며, 실제 적용은 Bio와 별도로 조율합니다.

세부 문서: [구현·API·운영 안내](https://github.com/adapterz/wku-iksan-store-BE/blob/develop/docs/BE/CART_ORDER_GROUPS.md), [검증 기록](https://github.com/adapterz/wku-iksan-store-BE/blob/develop/docs/BE/CART_VERIFICATION.md), [설계 #94](https://github.com/adapterz/wku-iksan-store-BE/issues/94).

## 6. 공통 주소 처리와 반복된 테스트 환경 오류

**문제 → 해결 방법**

- `.html` 없는 주소를 공통 처리하도록 [FE #70](https://github.com/adapterz/wku-iksan-store-FE/pull/70)을 구현했습니다. 상품 ID 등 조회에 필요한 쿼리 정보는 유지합니다.
- 여러 PR 검토 중 URL 테스트가 공통 화면 코드도 실행하면서, 테스트용 DOM·`window` 모형에 없는 기능 때문에 실패했습니다. 이것만으로 실제 사이트의 주소 처리 오류라고 판단하지 않았습니다.
- [FE #78](https://github.com/adapterz/wku-iksan-store-FE/pull/78), [FE #92](https://github.com/adapterz/wku-iksan-store-FE/pull/92)에서 필요한 모형을 보완했습니다. URL 검증을 삭제하거나 실제 찜 이벤트 기능을 제거하지 않았습니다.
- 현재는 별도 운영 JS 파일로 분리하지 않았습니다. 재발 시 구버전 브랜치인지, 새로운 공통 코드 의존성인지 먼저 확인하고 테스트 실행 범위나 파일 분리 필요성을 팀에 설명한 뒤 판단합니다.

## 7. 팀원 구현에 대한 리뷰와 회귀 검증

직접 작성한 기능과 팀원이 구현한 기능의 리뷰를 구분합니다. 제재·문의·계정 삭제·대시보드·Redis·관리자 상품 정보 및 FE 화면 연동 PR을 검토하며 입력 오류, 동시 요청, 재시도, 테스트 의존성, 캐시 갱신 등 간접 경로도 확인했습니다.

최근 [FE #90](https://github.com/adapterz/wku-iksan-store-FE/pull/90)에서는 찜 변경 후 카드 표시뿐 아니라 메모리·저장소 캐시와 중복 카드 요청도 검토했습니다. 보완 후 페이지 재이동·새로고침·실패 재시도 동작을 확인했습니다. 이 검증은 브라우저와 모의 API를 사용한 범위이며 실제 운영 DB 검증과 구분합니다.

---

</details>

<a name="initial-work"></a>

# 기존 작업 프로세스 · 7/20~8/10

> 아래는 당시 작성한 상세 기록입니다. '아직 구현 전' 등의 표현은 당시 상태이며, 현재 진행 상태는 상단 현황과 이후 PR을 기준으로 확인합니다.

<details>
<summary>7/20~8/10 상세 기록 펼쳐보기 — 초기 구현·문제 해결·회고·주의사항</summary>

## 1. FE·BE 분리 저장소 구조 파악

### 작업 내용

- 기존 통합 저장소와 새로 분리된 FE·BE 저장소 구조 확인
- BE 서버 실행 구조, 라우터, 미들웨어, DB 연결 코드 검토
- FE와 BE 연결에 필요한 설정 항목 정리

### 진행 과정

1. 기존 통합 저장소의 API 설계서와 ERD 확인
2. 분리된 FE·BE 저장소의 `app.js` 및 폴더 구조 비교
3. FE와 BE가 각각 별도 서버로 실행되는 구조 확인
4. Nginx의 `/`, `/api` 요청 분기 필요성 확인
5. CORS, 세션 쿠키, 포트 및 환경변수 설정 항목 정리
6. 로컬·테스트 서버·운영 서버의 검증 범위 구분

### 결과

- FE·BE 저장소 분리 이후의 전체 요청 흐름 파악
- 서버 연결 전후에 필요한 작업과 직무별 연계 항목 정리
- 로컬 테스트와 테스트 배포 서버의 역할 차이 확인

---

## 2. FE 공통 API 요청 함수 구현

> **관련 PR**
>
> [FE PR #1 - FE API 요청 공통 함수 적용](https://github.com/adapterz/wku-iksan-store-FE/pull/1)

### 작업 내용

- 각 화면에서 반복되던 `fetch` 요청 처리 공통화
- 세션 쿠키, JSON 변환, HTTP·네트워크 오류 처리 통합

### 진행 과정

1. FE 화면별 JavaScript 파일의 직접 `fetch` 호출 확인
2. 총 19곳의 반복 요청 처리 구조 분석
3. `public/js/api.js`에 `requestJson()` 함수 구현
4. HTTP 오류 정보를 전달하는 `ApiError` 객체 구현
5. 홈, 로그인, 회원가입, 상품, 주문, 결제 완료, 선물함, 선물 사용, 마이페이지에 공통 함수 적용
6. 화면마다 다른 알림, 이동, 렌더링 처리는 기존 코드에 유지
7. 공통 함수의 역할을 이해할 수 있도록 주석 추가

### 공통 처리 항목

- `credentials: 'include'`를 통한 세션 쿠키 전달
- 요청 본문 `JSON.stringify()` 처리
- `Content-Type: application/json` 설정
- 응답 JSON 변환
- 4xx·5xx HTTP 오류 감지
- 네트워크 오류와 잘못된 JSON 응답 구분
- 오류의 `status`, `code`, `data`를 화면 코드에 전달

### 결과

- 각 화면에서 반복되던 API 요청 코드 감소
- 세션 쿠키 및 오류 처리 누락 가능성 감소
- 이후 API가 추가되어도 동일한 요청 방식을 사용할 수 있는 기반 마련
- PR 검토 후 `develop` 브랜치 병합 완료

---

## 3. BE 공통 API 응답 함수 구현

> **관련 PR**
>
> [BE PR #1 - BE API 응답 공통 함수 적용](https://github.com/adapterz/wku-iksan-store-BE/pull/1)

### 작업 내용

- 각 라우터에서 반복되던 성공·오류 응답 생성 코드 공통화
- API 응답 구조를 `status`, `code`, `message`, `data` 형식으로 통일

### 진행 과정

1. 인증·상품·사용자·주문·선물 라우터의 응답 코드 확인
2. `routes/api.js`에 공통 응답 함수 구현
3. 성공 응답을 위한 `sendSuccess()` 구현
4. 오류 응답을 위한 `sendError()` 구현
5. 인증 미들웨어와 전체 라우터에 공통 함수 적용
6. 기존 HTTP 상태 코드와 응답 데이터가 변경되지 않도록 유지
7. 함수의 역할과 기본값을 설명하는 주석 추가

### 공통 응답 구조

    {
      "status": 200,
      "code": "SUCCESS_CODE",
      "message": null,
      "data": {}
    }

### 검증 내용

- 수정된 JavaScript 파일 문법 확인
- 모듈 `require` 오류 확인
- 로컬 서버 기동 확인
- `GET /api/health` 정상 응답 확인
- 빈 회원가입 요청의 400 응답 확인
- 미로그인 세션 확인 API의 401 응답 확인

### 결과

- 라우터별로 반복되던 `res.status().json()` 코드 감소
- API 응답 형식의 일관성 확보
- 새로운 API에서도 동일한 응답 함수를 재사용할 수 있는 기반 마련
- PR 검토 후 `develop` 브랜치 병합 완료

---

## 4. 응답 상태·코드 상수화 PR 검토

> **관련 PR**
>
> [BE PR #3 - 응답 status/code 상수화](https://github.com/adapterz/wku-iksan-store-BE/pull/3)

### 작업 내용

- 공통 응답 함수 적용 이후 추가된 응답 코드 상수화 작업 검토
- 리팩터링 전후 API 응답값 보존 여부 확인

### 진행 과정

1. 새로 추가된 `constants/responseCodes.js` 확인
2. 인증·상품·사용자·주문·선물 라우터의 변경 전후 비교
3. `SUCCESS`, `ERROR` 상수의 HTTP 상태와 코드 확인
4. 회원가입과 주문 생성의 201 상태가 유지되는지 확인
5. 오류 발생 조건과 응답 데이터 구조가 변경되지 않았는지 확인
6. `requireLogin` 미들웨어의 인증 응답 확인

### 구조 정리

- `routes/api.js`: 응답을 어떤 형식으로 보낼지 담당
- `constants/responseCodes.js`: 사용할 HTTP 상태와 응답 코드를 정의
- 각 라우터: 언제 해당 성공·오류 응답을 사용할지 결정

### 결과

- 기능 변경 없는 순수 리팩터링으로 확인
- 기존 API의 `status`, `code`, `message`, `data` 유지 확인
- 반복 문자열과 응답 코드 오타 가능성 감소
- 공통 응답 함수 작업에서 제외되었던 상태·코드 관리 부분 보완 확인
- PR 승인 및 `develop` 브랜치 병합 완료

---

## 5. 회원가입 검증 및 보안 규칙 설계·구현

> **관련 Issue·PR**
>
> [BE Issue #2 - 회원가입 검증 및 보안 규칙 강화](https://github.com/adapterz/wku-iksan-store-BE/issues/2)
>
> [BE PR #8 - 회원가입·로그인 입력값 검증 강화](https://github.com/adapterz/wku-iksan-store-BE/pull/8)
>
> [BE PR #10 - 이메일 검증 순서를 정책 문서와 일치](https://github.com/adapterz/wku-iksan-store-BE/pull/10)
>
> [FE Issue #7 - 회원가입 오류 안내 및 비밀번호 강도 표시](https://github.com/adapterz/wku-iksan-store-FE/issues/7)

### 작업 내용

- 기존 회원가입 API의 입력 검증 범위 분석
- 실제 웹 서비스에 가까운 회원가입 검증 규칙 제안
- 확정된 규칙을 회원가입·로그인·닉네임 검색 API에 구현
- FE·BE·API 설계서의 변경 범위 정리 및 후속 작업 공유

### 진행 과정

1. 현재 회원가입 코드의 필수값·중복 검사 확인
2. 이메일·비밀번호·닉네임별 추가 검증 항목 정리
3. 입력값 타입, 공백, 형식, 최소·최대 길이 기준 검토
4. 팀 논의를 통해 적용 규칙과 제외 범위 확정
5. 회원가입·로그인 이메일 정규화 기준 통일
6. 닉네임 대소문자 중복 처리와 DB collation 적용 방향 검토
7. DB 중복 오류를 원인에 맞는 409 응답으로 변환하는 흐름 정리
8. 변경 예상 파일과 FE·API 설계서 연계 범위 정리
9. 결정 과정과 근거를 GitHub Issue에 기록
10. `validators/authValidator.js`에 공통 검증 함수 구현
11. 인증·유저 라우터에 검증 결과와 오류 코드 연결
12. `constants/responseCodes.js`에 신규 오류 코드 추가
13. 이메일 검증 순서를 정책 문서의 형식 검사 → 길이 검사 순서와 일치하도록 보완
14. FE 오류 안내와 비밀번호 규칙·강도 표시 작업을 별도 Issue로 공유

### 참고 기준

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [NIST SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html)

### 제안한 주요 검증 항목

- 이메일: 회원가입·로그인 모두 앞뒤 공백 제거 및 소문자 통일
- 이메일: 형식과 최대 255자 검사
- 비밀번호: 공백 포함 시 거부, 8~15자, 흔한 비밀번호 차단
- 닉네임: 공백 포함 시 거부, 2~8자, 한글·영문·숫자 허용
- 닉네임: 원본 표기는 저장하되 영문 대소문자를 구분하지 않고 중복 처리
- DB: `users.nickname`에 대소문자 비구분 collation 적용 방향 검토
- 동시 중복 요청: `ER_DUP_ENTRY` 원인을 구분하여 이메일·닉네임별 409 응답 처리
- 형식·타입·길이별 오류 코드 추가 및 API 설계서·FE 안내 문구 갱신
- 비밀번호 강도 표시는 FE에서 처리

### 결과

- 구현 전에 팀이 검증 규칙과 적용 범위를 논의할 수 있는 기준 마련
- 실제 서비스 수준의 인증 보안 기준 학습
- 이메일·비밀번호·닉네임의 적용 규칙과 직무별 연계 범위 확정
- 이메일 인증·비밀번호 재설정·요청 횟수 제한은 현재 프로젝트 범위에서 제외
- BE PR #8을 통해 회원가입·로그인·닉네임 검색 검증 규칙 구현 및 병합 완료
- BE PR #10을 통해 이메일 검증 순서와 정책 문서의 기준 통일
- API 재설계 초안에 검증 정책과 신규 오류 응답 반영
- FE 후속 작업을 Issue #7로 정리하여 담당자에게 공유

---

## 6. 주문·선물 생성 트랜잭션 적용

> **관련 PR**
>
> [BE PR #4 - 주문·선물 생성을 DB 트랜잭션으로 처리](https://github.com/adapterz/wku-iksan-store-BE/pull/4)

### 작업 내용

- 주문 생성과 선물 발급을 하나의 DB 트랜잭션으로 처리
- 두 작업이 모두 성공하면 저장하고, 하나라도 실패하면 전체 취소
- 기존 API 요청·응답과 DB 스키마는 그대로 유지

### 기존 문제

기존에는 주문과 선물을 별도 쿼리로 차례대로 저장했습니다.

    orders INSERT
    → gifts INSERT

선물 저장이 실패하면 API는 오류를 반환하지만, 먼저 생성된 주문 데이터만 DB에 남을 수 있었습니다.

### 변경 후 흐름

    DB 연결 하나 확보
    → BEGIN
    → orders INSERT
    → gifts INSERT
    → 모두 성공하면 COMMIT
    → 하나라도 실패하면 ROLLBACK
    → 연결 반환

### 진행 과정

1. `db/models/orderModel.js`의 주문·선물 생성 함수 구조 확인
2. `pool.getConnection()`으로 동일한 DB 연결 확보
3. `createOrderWithGift()`에서 `beginTransaction()`, `commit()`, `rollback()` 적용
4. 성공·실패와 관계없이 `finally`에서 연결을 반환하도록 구성
5. `routes/orders.js`를 통합 함수 호출 방식으로 변경
6. 기존 `orderId`, `giftId` 응답 구조 유지 확인

### 검증 내용

- `node --check db/models/orderModel.js` 통과
- `node --check routes/orders.js` 통과
- `git diff --check` 통과
- 리뷰 과정에서 로컬 DB의 정상 `COMMIT`과 실패 시 `ROLLBACK` 재현 확인
- 최종 PR에는 별도 자동화 테스트 폴더와 `npm test` 스크립트를 포함하지 않음

### 결과

- 주문과 선물 데이터가 일부만 저장되는 문제 방지
- 여러 DB 작업에서 같은 연결을 사용해야 하는 이유 확인
- API·ERD 변경 없이 내부 데이터 정합성 강화
- PR 검토 후 `develop` 브랜치 병합 완료

---

## 7. M3 API 재설계 초안 검토

> **관련 Issue**
>
> [BE Issue #7 - M3 검색·카테고리·찜 구현 전 보완 사항](https://github.com/adapterz/wku-iksan-store-BE/issues/7)

### 작업 내용

- 검색·카테고리·찜 API 초안을 기존 DB, ERD 및 FE 상품 캐시 구조와 대조
- 요청받은 검색 범위, 역할 분담 및 응답 코드 네이밍 검토
- 실제 구현 전에 확정해야 할 데이터·검증 기준 정리

### 요청 항목 검토 결과

- 상품명과 브랜드명을 함께 검색하는 방향 사용 가능
- FE가 기존 상품의 카테고리 분류안을 정리하고 팀 확인 후 BE가 마이그레이션하는 방식 사용 가능
- `WISHLIST_CREATE_SUCCESS`, `PRODUCT_ALREADY_WISHED` 등 신규 코드는 기존 응답 코드 규칙과 일치

### 추가 검토 항목

- 공개 상품 정보와 사용자별 `isWished` 상태의 조회·캐시 기준
- `wishlists.user_id`, `product_id`를 기존 PK와 동일한 `BIGINT`로 통일
- 검색 SQL의 바인딩 및 `LIKE` 특수문자 처리
- `keyword`, `categoryId`, `productId` 입력값 검증
- 카테고리 컬럼 길이, NULL, 정렬, 삭제 및 마이그레이션 정책

### 결과

- M3 구현 전에 문서에서 먼저 결정할 항목을 Issue로 공유
- 기술적으로 문제가 없는 결정과 보완이 필요한 설계를 구분
- API·ERD·FE 캐시를 함께 검토해야 하는 이유 확인
- 검토 의견과 팀 논의 결과를 API 재설계 초안에 반영
- 검색·카테고리·찜 구현 전에 필요한 API·DB 기준 확정

---

## 8. 상품 목록 로딩 최적화

> **관련 PR**
>
> [FE PR #5 - sessionStorage 기반 상품 목록 캐시 적용](https://github.com/adapterz/wku-iksan-store-FE/pull/5)

### 작업 내용

- 홈 화면의 공개 상품 목록을 브라우저 `sessionStorage`에 5분간 캐시
- 같은 탭에서 반복 접속할 때 동일한 상품 API 요청과 로딩 화면 감소
- 인증·주문·선물 등 사용자별 데이터는 캐시 대상에서 제외

### 진행 과정

1. 홈 화면이 접속할 때마다 `GET /api/products`를 다시 호출하는 구조 확인
2. `public/js/cache.js`에 상품 데이터와 저장 시각을 관리하는 공통 캐시 함수 구현
3. 캐시 키를 `iksanstore:products:v1`, 유효시간을 5분으로 설정
4. 유효한 캐시가 있으면 즉시 렌더링하고, 없거나 만료되면 기존 API 호출
5. 손상되거나 접근할 수 없는 캐시는 삭제하고 기존 API 요청으로 복구
6. `index.html`에서 `cache.js`가 `home.js`보다 먼저 로드되도록 순서 조정

### 결과

- 같은 탭에서 홈 화면 재접속 시 불필요한 상품 API 요청 감소
- 캐시가 있으면 상품 목록을 바로 표시하여 반복되는 로딩 화면 감소
- 캐시 오류가 발생해도 기존 `requestJson()` 요청 흐름 유지
- FE PR #5 검토 후 `develop` 브랜치 병합 완료

---

## 9. API 설계 문서와 실제 코드 정합성 점검

> **관련 문서·PR**
>
> [당시 API 설계 기록 — 현재 보존된 문서](https://github.com/adapterz/wku-iksan-store-BE/wiki/API-설계)
>
> 당시 사용한 'API 재설계 초안' 주소는 현재 남아 있지 않아 보존된 API 설계 문서로 연결합니다. 최신 명세는 [API 설계 v2](https://github.com/adapterz/wku-iksan-store-BE/wiki/API-설계-v2)를 참고합니다.
>
> [BE PR #10 - 이메일 검증 순서를 정책 문서와 일치](https://github.com/adapterz/wku-iksan-store-BE/pull/10)

### 작업 내용

- API 재설계 초안과 실제 라우터·검증 코드·응답 필드 비교
- 회원가입·로그인·닉네임 검색 검증 정책과 오류 코드 문서화
- 코드와 문서가 다른 부분은 설계를 기준으로 구현 또는 문서 수정

### 진행 과정

1. 인증·유저 항목에 PR #8의 검증 정책과 신규 오류 코드 반영
2. 문서 라벨을 기존 기준인 `변경 없음`, `확장`, `신규`로 통일
3. 오류 코드 네이밍 목록에 길이·흔한 비밀번호 오류 유형 추가
4. 이메일 검증 순서가 문서와 구현에서 다른 것을 확인하고 PR #10으로 구현 수정
5. 받은 선물 조회에 누락된 `brand`, `usedAt` 응답 필드 추가
6. 선물 상세 조회에 누락된 `isSelfGift` 응답 필드 추가

### 결과

- 구현된 API와 재설계 문서의 검증 규칙·오류 코드 일치
- 선물 조회 응답 예시를 실제 camelCase 응답 구조와 일치시킴
- 문서를 기준으로 개발·테스트할 때 실제 동작을 다르게 이해할 가능성 감소

---

## 10. 닉네임 collation 변경 및 로컬 DB 검토

> **관련 PR**
>
> [BE PR #9 - users.nickname collation 환경별 통일](https://github.com/adapterz/wku-iksan-store-BE/pull/9)

### 작업 내용

- 영문 닉네임의 대소문자 비구분 중복을 DB에서도 보장하는 변경 검토
- 신규 DB와 기존 DB의 적용 방법 구분
- 로컬 MySQL 환경에서 최신 `develop` 기준 기능 확인

### 진행 과정

1. `users.nickname`의 대소문자 비구분 collation과 UNIQUE 제약 확인
2. 신규 DB는 `db/schema.sql`, 기존 DB는 마이그레이션 SQL을 사용하도록 구분
3. 컬럼 구성과 테이블 관계는 유지되어 ERD 구조 변경이 없음을 확인
4. 로컬 MySQL에 스키마와 초기 데이터를 적용하여 개발 환경 구성
5. FE·BE를 로컬에서 실행하고 최신 `develop`의 기본 기능 확인

### 결과

- 사용자 입력 표기는 유지하면서 대소문자만 다른 닉네임 중복을 DB에서 차단
- 스키마 정의와 기존 운영 DB 변경 작업의 차이 이해
- 공용 DB에 직접 연결하지 않고 로컬 DB에서 먼저 검증하는 개발 흐름 확인

---

## 11. 친구 선물 본인 수신자 예외 처리

> **관련 PR**
>
> [BE PR #11 - 친구 선물의 본인 수신자 오류 응답 추가](https://github.com/adapterz/wku-iksan-store-BE/pull/11)

### 작업 내용

- 친구 선물 요청에서 본인을 수신자로 지정한 경우의 잘못된 오류 응답 개선
- 실제 실패 원인에 맞는 별도 오류 코드 추가

### 기존 문제

    isSelfGift: false
    + receiverId: 로그인 사용자 ID
    → 404 / RECEIVER_NOT_FOUND

본인은 실제로 존재하는 사용자이므로 `RECEIVER_NOT_FOUND`는 실패 원인을 정확하게 설명하지 못했습니다.

### 변경 후 흐름

    isSelfGift: false
    + receiverId: 로그인 사용자 ID
    → 400 / CANNOT_GIFT_TO_SELF

### 진행 과정

1. `constants/responseCodes.js`에 `CANNOT_GIFT_TO_SELF` 추가
2. `routes/orders.js`에서 본인 수신자 여부를 별도로 검사
3. 불필요한 상품·사용자 DB 조회 전에 오류 반환
4. 정상적인 본인 선물과 친구 선물 흐름은 기존대로 유지
5. API 재설계 초안의 주문 설명과 오류 응답 갱신

### 결과

- 존재하는 본인 계정을 없는 사용자로 안내하던 의미상 오류 수정
- 클라이언트가 실패 원인에 맞는 안내 메시지를 표시할 수 있는 기반 마련
- DB·ERD 변경 없이 라우터와 응답 코드만 수정
- 로컬 동작·문법 검사 후 PR 승인 및 `develop` 브랜치 병합 완료

---

## 12. M3 응답 코드 및 API 기본 구조 준비

> **관련 PR**
>
> [BE PR #13 - M3 응답 코드 상수 추가](https://github.com/adapterz/wku-iksan-store-BE/pull/13)
>
> [BE PR #14 - M3 카테고리·찜 API 스켈레톤 추가](https://github.com/adapterz/wku-iksan-store-BE/pull/14)

### 작업 내용

- M3 카테고리·찜 기능에서 사용할 성공·오류 응답 코드 추가
- 최종 설계 확정 전에 재작업 위험이 적은 모델·라우터 기본 구조 준비
- 기존 프로젝트의 응답 상수와 라우터 형식에 맞춰 신규 파일 구성

### 진행 과정

1. API 재설계 초안의 카테고리·찜 응답 코드 목록 확인
2. `constants/responseCodes.js`에 기존 형식과 동일하게 상수 추가
3. `categoryModel.js`, `wishlistModel.js`에 예정된 함수의 이름과 매개변수 정의
4. `categories.js`, `wishlists.js`에 설계된 HTTP 메서드와 경로 등록
5. `app.js`에서 신규 라우터 연결
6. 미구현 API가 정상 응답으로 오해되지 않도록 공통 `NOT_IMPLEMENTED` 응답 사용
7. 리뷰를 반영하여 라우터에서도 문자열을 직접 작성하지 않고 응답 코드 상수를 사용하도록 수정

### 결과

- M3 구현 전에 공통 응답 코드와 파일 구조를 먼저 준비
- `app.js → route → controller/model`로 이어지는 후속 구현 위치 명확화
- 기존 코드 형식과 신규 M3 코드의 일관성 유지
- PR #13·#14 병합 완료

---

## 13. 자동 테스트·CI 및 라우터 계층 분리 작업 검토

> **관련 PR**
>
> [BE PR #16 - 기존 라우터 테스트 환경 구축](https://github.com/adapterz/wku-iksan-store-BE/pull/16)
>
> [BE PR #18 - PR 자동 테스트 워크플로 추가](https://github.com/adapterz/wku-iksan-store-BE/pull/18)
>
> [BE PR #19 - 기존 라우터 테스트 범위 보강](https://github.com/adapterz/wku-iksan-store-BE/pull/19)
>
> [BE PR #20 - 라우터·컨트롤러 로직 분리](https://github.com/adapterz/wku-iksan-store-BE/pull/20)

### 작업 내용

- 기존 인증·사용자·상품·주문·선물 라우터 테스트 구조 검토
- PR 생성 시 GitHub Actions가 자동으로 회귀 테스트를 실행하는 흐름 확인
- 라우터와 비즈니스 로직을 컨트롤러로 분리한 리팩터링 검토

### 주요 검토 내용

- DB 모델을 Mock으로 대체한 라우터 테스트의 범위와 한계 확인
- 로그인 필요 경로의 `401 / UNAUTHORIZED` 테스트 누락 여부 점검
- 주문·선물·상품·사용자 API의 성공·실패·필터 전달 케이스 확인
- 테스트 결과가 PR의 자동 검사 항목으로 표시되는지 확인
- 리팩터링 후 `app.js → route → controller → db/model` 호출 흐름 확인
- 응답 status·code·data와 인증 미들웨어 적용 여부가 유지되는지 확인

### 결과

- 기존 기능을 수정할 때 자동으로 회귀 여부를 확인할 수 있는 기반 마련
- 자동 테스트만으로 실제 DB 연결과 모든 인증 경로를 보장할 수 없다는 한계 확인
- 라우터는 경로와 미들웨어, 컨트롤러는 요청 처리, 모델은 DB 접근을 담당하도록 역할 분리
- 기능 구현 시 자동 테스트와 로컬 DB 통합 테스트를 함께 사용해야 하는 기준 정리

---

## 14. M3 API·ERD 확정 및 카테고리 작업 검토

> **관련 Issue·PR**
>
> [BE Issue #22 - API·ERD 재설계 초안 검토](https://github.com/adapterz/wku-iksan-store-BE/issues/22)
>
> [BE PR #23 - 상품명·브랜드 collation 명시](https://github.com/adapterz/wku-iksan-store-BE/pull/23)
>
> [BE PR #24 - 미사용 WISHLIST_NOT_FOUND 코드 제거](https://github.com/adapterz/wku-iksan-store-BE/pull/24)
>
> [BE PR #25 - 카테고리 마이그레이션 및 조회 API 구현](https://github.com/adapterz/wku-iksan-store-BE/pull/25)

### 작업 내용

- 팀 피드백이 반영된 M3 API·ERD 재설계 초안 재검토
- 검색 collation, 찜 해제 멱등 처리, 카테고리 관계와 마이그레이션 순서 확인
- 카테고리 DB 변경 및 조회 API PR 검토와 운영 반영 범위 공유

### 진행 과정

1. 상품 검색 범위가 상품명과 브랜드명으로 정리됐는지 확인
2. `products.name`, `products.brand`의 대소문자 비구분 collation 명시 검토
3. 이미 해제된 찜을 다시 해제해도 성공으로 처리하는 멱등 설계 확인
4. 사용하지 않게 된 `WISHLIST_NOT_FOUND` 응답 코드 제거 확인
5. `categories` 테이블과 `products.category_id`의 PK·FK 타입 및 제약 확인
6. 기존 상품 18개의 카테고리 매핑과 `NULL → NOT NULL` 전환 순서 확인
7. 카테고리 조회의 `ORDER BY id ASC`와 삭제 시 `RESTRICT` 정책 확인
8. 운영 반영 후 카테고리·상품 API의 외부 응답과 미매핑 데이터 확인 방법 공유

### 결과

- M3 구현 기준이 API·ERD·실제 스키마에서 일치하도록 정리
- 카테고리 6개와 기존 상품의 관계를 적용할 수 있는 마이그레이션 기반 마련
- API 조회 결과와 DB 내부 FK·미매핑 여부를 구분하여 검증하는 방법 정리
- PR #23·#24·#25 검토 및 병합 완료

---

## 15. M3 찜 API 및 DB 마이그레이션 구현

> **관련 PR**
>
> [BE PR #27 - M3 찜 API 구현](https://github.com/adapterz/wku-iksan-store-BE/pull/27)
>
> [BE PR #28 - M3 찜 테이블 마이그레이션 추가](https://github.com/adapterz/wku-iksan-store-BE/pull/28)

### 작업 내용

- 로그인 사용자의 찜 등록·해제·목록 조회 API 구현
- 찜 관계를 DB에서 관리하기 위한 `wishlists` 테이블과 기존 DB용 마이그레이션 작성
- API·ERD 설계를 기준으로 입력 검증, 중복 처리, 응답 구조 및 테스트 구성

### 구현한 API

    POST   /api/wishlists
    DELETE /api/wishlists/:productId
    GET    /api/wishlists

### 주요 구현 내용

- `requireLogin`을 적용하여 세션 사용자 기준으로 처리
- `productId`의 필수값과 양의 정수 여부 검증
- 존재하지 않는 상품은 `PRODUCT_NOT_FOUND` 반환
- 중복 찜 등록은 `409 / PRODUCT_ALREADY_WISHED` 반환
- 이미 해제된 찜을 다시 요청해도 성공으로 처리하는 멱등 삭제 적용
- 찜 목록에 상품명·브랜드·가격·이미지·카테고리 정보 포함
- `wishlists(user_id, product_id)` UNIQUE 제약으로 동시 중복 등록 차단
- 사용자·상품 삭제 시 관계 데이터가 함께 정리되도록 FK `CASCADE` 적용
- 모델·라우터 테스트 추가 및 전체 자동 테스트 통과 확인

### 결과

- 브라우저에만 저장하던 찜 상태를 회원별 DB 데이터로 관리할 수 있는 BE 기반 완성
- API 구현과 DB 마이그레이션을 별도 PR로 분리하여 배포 순서 명확화
- 신규 DB는 `schema.sql`, 기존 DB는 마이그레이션 SQL을 사용하는 기준 유지
- PR #27·#28 병합 완료

---

## 16. M3 상품 검색 API 및 상품 ID 검증 구현

> **관련 PR**
>
> [BE PR #29 - M3 상품 검색 API 구현](https://github.com/adapterz/wku-iksan-store-BE/pull/29)
>
> [BE PR #30 - 상품 상세 ID 입력값 검증](https://github.com/adapterz/wku-iksan-store-BE/pull/30)

### 작업 내용

- 상품명·브랜드명 부분 검색과 카테고리 필터를 기존 상품 목록 API에 확장
- 검색어와 카테고리 ID 검증, SQL 바인딩 및 LIKE 특수문자 이스케이프 적용
- API 설계에는 있었지만 실제 코드에서 빠져 있던 상품 상세 ID 검증 보완

### 주요 구현 내용

- `GET /api/products?keyword=...&categoryId=...` 지원
- `keyword` 앞뒤 공백 제거 후 빈 값 거부
- `categoryId`, 상품 상세 `id`는 양의 정수만 허용
- 상품명과 브랜드명을 `OR` 조건으로 검색
- `?` 파라미터 바인딩으로 사용자 입력을 SQL 문자열에 직접 연결하지 않음
- `%`, `_`, `\\`를 이스케이프하여 입력값이 의도하지 않은 와일드카드가 되지 않도록 처리
- 존재하지 않는 카테고리나 검색 결과 없음은 오류가 아닌 `200 / []` 반환
- `/api/products/abc`와 같은 잘못된 상세 ID는 `400 / INVALID_PRODUCT_ID` 반환
- 모델·라우터 테스트를 추가하고 GitHub Actions 통과 확인

### 결과

- 기존 상품 목록 API를 유지하면서 검색·카테고리 필터 기능 확장
- SQL Injection 방지뿐 아니라 LIKE 검색 의미가 입력값 때문에 바뀌는 문제도 보완
- 문서와 구현의 입력 검증 기준 불일치 수정
- PR #29·#30 병합 완료

---

## 17. FE 찜 API 연동 검토 및 로컬 통합 테스트

> **관련 PR**
>
> [FE PR #21 - 찜 기능 localStorage에서 API로 전환](https://github.com/adapterz/wku-iksan-store-FE/pull/21)

### 작업 내용

- FE 찜 연동 코드가 BE API·ERD 설계와 일치하는지 검토
- 상품 캐시와 사용자별 찜 상태가 섞이지 않도록 상태 관리 방식 점검
- 최신 `develop` 기준으로 로컬 FE·BE·MySQL을 연결하여 실제 동작 확인

### 주요 검토 내용

- 상품 목록·상세 응답의 `isWished`에 의존하지 않고 `GET /api/wishlists`를 기준으로 판단
- 상품 정보는 `sessionStorage`에 유지하되 찜 목록은 로그인 사용자 기준으로 별도 관리
- 동일 상품이 홈의 여러 영역에 표시될 때 모든 찜 아이콘이 함께 갱신되는지 확인
- 찜 등록·해제 후 별도 재조회 없이 FE 캐시가 정상 갱신되는지 확인
- 동시에 여러 상품 상태를 확인해도 진행 중인 찜 목록 요청 하나를 공유하는지 확인
- 로그인 변경이나 API 오류 시 이전 사용자의 찜 상태가 남지 않는지 검토

### 로컬 통합 테스트

1. 별도 로컬 MySQL 테스트 DB 생성
2. 최신 `schema.sql`, `seed.sql` 적용
3. FE·BE 서버와 로컬 DB 연결
4. 실제 화면에서 회원가입·로그인 진행
5. 홈과 상품 상세에서 찜 등록·해제 확인
6. 같은 상품의 중복 카드 아이콘 동시 변경 확인
7. 새로고침 후 찜 상태 유지 확인
8. `GET /api/wishlists`의 상품·카테고리 응답과 화면 상태 대조
9. 브라우저 콘솔 오류가 없는지 확인

### 결과

- FE 화면, BE 찜 API, DB 데이터가 동일하게 변경되는 것을 확인
- 찜 목록 조회 API는 정상 동작하지만 FE의 찜 전용 목록 화면은 아직 구현 전임을 구분
- 자동 테스트가 없는 FE 변경은 실제 브라우저와 로컬 DB를 연결해 확인해야 한다는 기준 정리
- FE PR #21 검토·병합 및 관련 브랜치 정리 완료

---

## 18. 운영 개선 사항 제안 및 문서화

> **관련 Issue**
>
> [BE Issue #17 - 이메일 주소 검증 방식 보완](https://github.com/adapterz/wku-iksan-store-BE/issues/17)
>
> [FE Issue #12 - 서비스 파비콘 적용 제안](https://github.com/adapterz/wku-iksan-store-FE/issues/12)

### 작업 내용

- 당장 구현하지 않더라도 추후 논의가 필요한 개선 사항을 Issue로 기록
- FE·BE·DB·Cloud의 영향 범위와 적용 가능한 요소를 비교
- 서비스 일정과 M3·M4 우선순위를 고려하여 현재 적용 범위와 장기 검토 범위를 구분

### 주요 내용

- 이메일 앞부분과 도메인 입력 영역을 FE에서 분리하되 기존 API 요청 형식은 유지
- 자주 발생하는 도메인 오타는 FE 안내만 제공하고 가입 차단은 하지 않는 방향 정리
- 이메일 인증, DNS 확인, 로그인 ID 분리는 후순위 검토 항목으로 구분
- 기본 지구본 아이콘 대신 서비스 성격에 맞는 파비콘 적용 제안
- 브라우저 탭과 웹 바로가기에서 동일한 서비스 아이콘을 사용할 수 있는 방향 공유

### 결과

- 기술적인 개선 사항을 즉시 구현하지 않고도 팀이 이후 다시 검토할 수 있는 기록 마련
- 현재 마일스톤과 충돌하지 않는 작업과 API·ERD 변경이 필요한 큰 작업을 구분
- FE 파비콘 적용 PR 검토와 병합 완료

---

# 작업 중 발생한 이슈

## 문제 1. FE 화면마다 API 요청 처리가 반복됨

### 상황

각 화면에서 `fetch`, 세션 쿠키, JSON 변환, HTTP 오류 처리를 직접 작성하고 있었습니다.

### 원인

API 요청을 담당하는 공통 함수가 없어 각 화면이 요청 전 과정을 개별적으로 처리하고 있었습니다.

### 해결 방법

- `public/js/api.js`에 `requestJson()` 구현
- 반복되는 직접 `fetch` 호출을 공통 함수 호출로 변경
- 네트워크·HTTP·JSON 오류를 `ApiError`로 통합
- 화면별 알림과 이동 처리는 기존 코드에 유지

### 느낀 점

공통 함수는 실행 속도를 크게 높이는 기능이라기보다 중복을 줄이고, 새로운 화면이나 API를 추가할 때 동일한 실수가 반복되지 않도록 하는 유지보수 구조라는 점을 이해했습니다.

---

## 문제 2. BE 라우터마다 응답 생성 코드가 반복됨

### 상황

각 라우터에서 `res.status().json()`을 직접 작성하고 있어 응답 구조를 반복해서 입력해야 했습니다.

### 원인

성공·오류 응답을 생성하는 공통 계층이 없었습니다.

### 해결 방법

- `sendSuccess()`와 `sendError()` 구현
- 공통 응답 필드를 한 함수에서 생성
- 라우터는 응답 코드와 데이터만 전달하도록 변경
- 이후 별도 PR에서 응답 상태·코드도 상수화

### 느낀 점

응답 형식, 응답 코드, 오류 발생 조건은 각각 역할이 다르므로 한 함수에 모두 넣기보다 계층별로 분리하는 것이 더 관리하기 좋다는 것을 알게 되었습니다.

---

## 문제 3. FE·BE 분리 후 API 요청 경로가 명확하지 않음

### 상황

FE와 BE가 서로 다른 서버와 포트로 분리되었지만, FE는 기존처럼 `/api/...` 상대 경로를 사용하고 있었습니다.

### 원인

기존 통합 서버에서는 하나의 Express 앱이 정적 화면과 API를 함께 제공했지만, 분리 이후에는 FE 요청을 BE 서버로 전달하는 설정이 필요해졌습니다.

### 해결 방향

- 로컬에서는 프록시 또는 `API_BASE_URL` 검토
- 운영 환경에서는 Nginx에서 `/`는 FE, `/api`는 BE로 전달
- 세션 쿠키를 위해 `credentials`, CORS, `secure`, `sameSite` 설정 확인
- 실제 서버 배치와 EC2 역할 확정 후 최종 연결

### 느낀 점

저장소와 서버를 분리하는 것은 단순히 파일을 나누는 작업이 아니라, API 주소·인증 쿠키·프록시·배포 환경을 함께 설계해야 하는 작업이라는 것을 알게 되었습니다.

---

## 문제 4. 주문 생성 성공 후 선물 생성만 실패할 수 있음

### 상황

주문과 선물 생성이 서로 다른 `pool.query()`로 실행되어 선물 생성 실패 시 주문만 남을 가능성이 있었습니다.

### 원인

두 INSERT가 하나의 작업 단위로 묶이지 않았고, 서로 다른 DB 연결에서 실행될 수도 있었습니다.

### 해결 방법

- 풀에서 연결 하나를 직접 확보
- 주문과 선물 생성을 하나의 트랜잭션으로 처리
- 성공 시 `COMMIT`, 실패 시 `ROLLBACK`
- `finally`에서 연결을 반드시 반환

### 느낀 점

여러 테이블의 변경이 하나의 기능을 구성할 때는 API 호출 순서만 맞추는 것으로 부족하며, DB에서도 전체 성공과 전체 실패가 보장되어야 한다는 점을 알게 되었습니다.

---

# 작업하면서 알게 된 점

- FE와 BE의 공통 함수는 코드 중복뿐 아니라 누락과 오타를 줄이기 위한 구조입니다.
- API 응답 형식과 응답 코드, 오류 발생 조건은 서로 다른 책임으로 분리할 수 있습니다.
- 로컬 테스트와 테스트 배포 서버는 서로 대체하는 관계가 아니라 단계별로 다른 문제를 확인하는 환경입니다.
- 보안 규칙은 개인적인 기준보다 OWASP·NIST와 같은 자료를 참고하여 근거를 남기는 것이 좋습니다.
- 서로 연관된 여러 DB 변경은 같은 연결과 트랜잭션에서 처리해야 데이터 정합성을 유지할 수 있습니다.
- 신규 기능 설계는 API 문서만 보는 것이 아니라 기존 스키마와 FE 상태·캐시 방식까지 함께 확인해야 합니다.
- API 문서는 실제 라우터·모델·응답 코드와 주기적으로 대조해야 최신 상태를 유지할 수 있습니다.
- 오류 응답은 단순히 요청을 차단하는 것뿐 아니라 실제 실패 원인을 정확하게 설명해야 합니다.
- 브라우저 캐시는 공개 데이터와 사용자별 상태를 구분하고 만료·복구 흐름까지 함께 설계해야 합니다.
- API·ERD 설계가 확정되기 전에도 응답 상수와 파일 구조처럼 재작업 위험이 적은 범위는 먼저 준비할 수 있습니다.
- 자동화 테스트는 회귀를 빠르게 확인하는 수단이며, 실제 DB 제약과 FE·BE 연동은 별도의 통합 테스트가 필요합니다.
- 찜처럼 사용자마다 달라지는 상태는 공개 상품 캐시와 분리하여 관리해야 계정 전환과 새로고침 이후에도 정확한 상태를 표시할 수 있습니다.
- 검색 SQL은 파라미터 바인딩뿐 아니라 `%`, `_` 같은 LIKE 와일드카드의 처리 기준도 함께 정해야 합니다.
- 신규 DB 생성용 `schema.sql`과 기존 운영 DB 변경용 마이그레이션 SQL은 목적과 적용 시점이 다릅니다.

---

# 작업 Tip

- FE API 요청은 직접 `fetch`를 반복하기보다 공통 요청 함수를 사용합니다.
- BE 응답은 `sendSuccess()`, `sendError()`를 사용합니다.
- 새로운 응답 코드는 `constants/responseCodes.js`에 먼저 추가합니다.
- API 동작을 변경할 때는 API 설계서와 FE 오류 처리 범위를 함께 확인합니다.
- PR 검토 시 설명뿐 아니라 실제 변경 파일과 diff를 확인합니다.
- 기능 구현 전에 DB·API·FE 영향 범위를 먼저 구분합니다.
- 서버 분리 이후에는 포트뿐 아니라 Nginx, CORS, 쿠키 설정을 함께 확인합니다.
- 여러 쿼리를 하나의 트랜잭션으로 처리할 때는 `pool.query()`를 반복하지 않고 연결 하나를 확보합니다.
- 트랜잭션 연결은 성공·실패 여부와 관계없이 `finally`에서 반환합니다.
- API 문서의 응답 예시는 라우터가 최종 반환하는 camelCase 필드를 기준으로 확인합니다.
- 상품 캐시는 DevTools의 Network와 Session Storage에서 API 재요청·만료 여부를 확인합니다.
- 기존 DB를 변경할 때는 `schema.sql` 수정과 마이그레이션 SQL 적용을 구분합니다.
- PR 자동 테스트가 통과해도 변경된 경로의 입력 검증과 인증 미들웨어 테스트가 실제로 포함됐는지 확인합니다.
- 사용자별 API 상태는 화면, API 응답, DB 데이터를 함께 대조하면 캐시나 동기화 문제를 찾기 쉽습니다.
- 검색 조건을 추가할 때는 빈 검색어, 잘못된 ID, 결과 없음의 응답 기준을 문서에서 먼저 구분합니다.
- 이미 삭제된 자원을 다시 삭제하는 요청처럼 반복될 수 있는 동작은 멱등 처리 여부를 설계 단계에서 정합니다.

---

# 주의사항

- `.env`와 실제 DB 접속 정보는 Git에 커밋하지 않습니다.
- 새로운 오류 코드를 기존 상수에 무리하게 맞추지 않고 의미가 다르면 별도 코드로 정의합니다.
- 클라이언트가 전달한 가격이나 권한 관련 값을 서버가 그대로 신뢰하지 않습니다.
- 회원가입 규칙은 팀 합의와 API 설계서 갱신 후 구현합니다.
- BE 응답 필드가 변경되면 FE 화면에 미치는 영향을 반드시 확인합니다.
- 테스트 서버를 사용하더라도 로컬 검증을 생략하지 않습니다.
- 자동화 테스트가 최종 브랜치에 포함되지 않았다면 PR과 문서에 실제 검증 범위를 정확히 구분해 기록합니다.
- 존재하는 사용자를 정책상 수신할 수 없는 경우 `NOT_FOUND`와 별도의 오류로 구분합니다.
- PR이 병합된 뒤에는 관련 API 문서와 직무별 작업 기록도 함께 최신화합니다.
- DB 마이그레이션이 필요한 기능은 테이블 적용 후 API 배포 순서를 지켜 운영 서버의 `500` 오류를 방지합니다.
- FE 상품 데이터에 사용자별 `isWished` 상태를 함께 캐시하지 않고 찜 목록 API를 별도로 사용합니다.
- 검색어를 SQL에 직접 연결하지 않으며, 파라미터 바인딩과 LIKE 특수문자 이스케이프를 함께 적용합니다.

</details>
