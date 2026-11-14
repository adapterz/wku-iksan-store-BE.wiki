# BE 구현 현황 및 마무리 기록

**팀 공용 정리입니다.** 2026-11-14 의존성 보안 패치의 배포·운영 확인 결과까지 갱신했습니다. 구현한 범위, 확인한 결과와 남겨 둔 사항을 구분합니다. 개인별 작업 과정은 [BE-Aon](BE-Aon)·[BE-Aon-v2](BE-Aon-v2)·[BE-Ethan](BE-Ethan), 인프라 기록은 [Cloud](Cloud)·[Cloud2](Cloud2)를 참고합니다.

**현재 구현 범위는 마무리하고 남은 항목은 [향후 개선 과제 #158](https://github.com/adapterz/wku-iksan-store-BE/issues/158)로 모읍니다.** 문서상 마감은 남은 문구·화면·운영 데이터까지 수정됐다는 뜻이 아닙니다. 최종 문서는 develop과 main에 반영했으며 코드·SQL·운영 데이터는 변경하지 않았습니다.

**보안 패치 완료:** 11/11의 열린 경고 12건은 패치 전 기록입니다. 운영·개발용 패치와 배포, 11/14 운영 설치 버전 확인을 마쳐 [#160](https://github.com/adapterz/wku-iksan-store-BE/issues/160)을 종료했습니다. 현재 열린 GitHub 경고는 개발용 deepmerge Low 1건이며 [#158](https://github.com/adapterz/wku-iksan-store-BE/issues/158)에서 후속 관리합니다. 모든 취약점이 해결됐거나 위험이 없다는 뜻은 아닙니다.

- [구현 범위](#implemented-scope)
- [배포·검증 및 알려진 사항](#verification)
- [향후 개선 과제](#future-improvements)
- [마무리 자료 확인](#handoff)

<a name="implemented-scope"></a>

## 1. 구현 범위

아래 기능 범위는 `develop c581069` 이후의 마무리 기록입니다. 11/14 최종 문서 반영 기준은 BE `develop dc14c86`·`main 8276ef8`입니다. 의존성 보안 패치와 최종 문서가 반영됐으며 두 브랜치의 파일 내용은 동일합니다. 기능 제공 범위가 모든 환경의 운영 QA 완료를 뜻하지는 않습니다.

| 영역 | 구현 내용 |
| --- | --- |
| 회원·인증 | 가입·로그인·프로필 변경·탈퇴, 비밀번호 변경 시 전체 세션 무효화, 탈퇴·선물 주문 동시성 보완 |
| 상품·검색 | 상품·카테고리·브랜드 조회, 검색·랭킹·인기 검색어, 상품 목록 캐시와 관심 수 표시 |
| 장바구니·주문 | 장바구니 관리, 묶음 주문·즉시 구매, 중복 요청 방지·전체 롤백 |
| 선물·교환권 | 수신 선물 조회·사용, 도착 안내, 수신자의 미사용 교환권 취소·취소 내역 |
| 리뷰·신고·문의 | 사용 완료 교환권 후기, 신고·본인 후기 신고 차단, 문의 등록·본인 내역 |
| 관리자·제재 | 상품·카테고리·회원 권한 관리, 신고·문의 처리, 리뷰 숨김, 경고·정지와 본인 제재 안내, 대시보드 |

**범위의 한계**

- 결제는 Mock입니다. 실제 PG 결제·금전 환불·정산·매장 POS 연동은 구현 범위에 포함하지 않습니다.
- 교환권 취소는 **수신자가 개별 미사용 교환권을 사용 불가 상태로 바꾸는 기능**입니다. 구매자 주문 전체 취소와 다르며, 그룹의 최초 금액·다른 교환권은 유지합니다.
- 유효기간 안내 문자열과 실제 만료 판정·만료 알림은 별개입니다.
- 최근 검색어는 FE의 브라우저 저장 방식이며, BE의 인기 검색어 집계 로그와 구분합니다.

세부 계약: [API 설계 v2](API-설계-v2) · [ERD 설계 v2](ERD-설계-v2)

문서에서는 사용자에게 제공하는 단위를 **교환권**, API·DB 명칭을 `gifts`로 표기합니다. **묶음 주문**은 여러 주문·교환권을 생성하는 동작이며, **주문 그룹(`order_groups`)**은 장바구니 체크아웃과 즉시 구매가 공유하는 저장·조회 단위입니다.

<a name="verification"></a>

## 2. 배포·검증 및 알려진 사항

### 교환권 취소 마무리

| 구분 | 확인 내용 |
| --- | --- |
| 구현·협업 | Ethan: BE 구현·검증 및 API·ERD 정리 / Bio: FE 화면·확인창 및 DB 마이그레이션 / Aon: 리뷰·운영 교차 확인 |
| DB 적용 | 11/7 Bio가 완료를 공유한 뒤 배포 진행. 담당자 공유 기준이며 이 문서 작성 중 DB를 직접 재조회한 것은 아님 |
| 배포 | [BE #156](https://github.com/adapterz/wku-iksan-store-BE/pull/156), [FE #129](https://github.com/adapterz/wku-iksan-store-FE/pull/129) main 병합 및 배포 완료 |
| 운영 확인 | Ethan: 취소·취소 내역 / Aon: 교환권 1건 취소·취소 내역·바코드 숨김·마이페이지 개수 정상 확인 |
| 문서 보완 시 회귀 확인 | 11/9 취소 관련 Jest 5개 suite·70건 통과. DB 모킹 결과이며 실제 DB·브라우저 검증과 별개 |

관련 구현: [BE #154](https://github.com/adapterz/wku-iksan-store-BE/pull/154) · [FE #127](https://github.com/adapterz/wku-iksan-store-FE/pull/127) · [FE #128](https://github.com/adapterz/wku-iksan-store-FE/pull/128)

### 검증 기록 모아 보기

| 날짜 | 검증 범위 | 기준 커밋·환경·명령 | 결과 | 미확인 사항 |
| --- | --- | --- | --- | --- |
| 11/9 | BE 전체 Jest | 구현 `develop c581069` / 문서 `f9071b2` 이후 설명 보완 / Node.js v24.11.1·기존 로컬 의존성 / `npm test -- --runInBand` | 54개 suite·889개 test 통과 | 실제 DB·브라우저·운영 환경 재검증은 아님 |
| 11/9 | 취소 관련 선행 회귀 | 같은 구현 기준 / 취소 관련 5개 Jest 파일 | 5개 suite·70개 test 통과. 전체 889개에 포함, 합산하지 않음 | 실제 DB 잠금 경합 검증은 아님 |
| 11/7 | DB 적용 공유·운영 화면 | 위 팀 확인 표 및 배포 [BE #156](https://github.com/adapterz/wku-iksan-store-BE/pull/156)·[FE #129](https://github.com/adapterz/wku-iksan-store-FE/pull/129) | Bio의 완료 공유 및 Ethan·Aon의 화면 확인 | 문서 갱신 중 DB·운영 테스트를 재실행하지 않음 |
| 11/11 | FE 전체 회귀·초기 뒤로가기 보완 확인 | FE `main 948ea29` / 로컬 `npm test` 및 공통 뒤로가기 함수의 격리 실행 | 기존 테스트 284건 통과. 별도 확인에서 클릭 1회당 뒤로가기 1회·히스토리 없을 때 홈 이동·상품의 중복 바인딩 제거 확인 | Node 기반 로컬 테스트이며 운영 브라우저·실기기 재검증은 아님 |
| 11/11 | BE 전체 회귀·문서 대조 | BE `develop 3b59864`에 문서 변경 / Node.js v24.11.1 / `npm test -- --runInBand` | 54개 suite·889개 test 통과. API v2의 HTTP 경로 56개(health 포함), ERD v2의 14개 테이블 컬럼명·명명된 제약 대조 | 실제 DB·브라우저·운영·모든 응답 필드의 동적 재검증 아님 |

실제 DB의 실행 방법은 [TESTING.md — develop](https://github.com/adapterz/wku-iksan-store-BE/blob/develop/docs/BE/TESTING.md), 취소 구현 당시 검증은 [#154](https://github.com/adapterz/wku-iksan-store-BE/pull/154)를 참고합니다. 취소 전용 실제 DB 재검증 스크립트는 아직 없습니다. [#126](https://github.com/adapterz/wku-iksan-store-BE/issues/126)은 **Ethan이 별도 확인·해결했다고 공유한 결과를 근거로 이번 QA 작업을 마감**합니다. 기존 환경별 체크리스트는 기록으로 보존하며 미확인 칸을 일괄 통과 처리하지 않습니다. [#138](https://github.com/adapterz/wku-iksan-store-BE/issues/138)의 해결된 보완과 후속 과제로 옮긴 항목도 구분합니다.

프로젝트 문서 보완 [PR #157](https://github.com/adapterz/wku-iksan-store-BE/pull/157)은 11/10 develop에 병합됐고, #159의 추가 정리까지 포함해 11/14 [PR #165](https://github.com/adapterz/wku-iksan-store-BE/pull/165)로 main에 반영했습니다.

추가 일관성 보완과 11/14 최종 상태 정리 [PR #159](https://github.com/adapterz/wku-iksan-store-BE/pull/159)는 develop 병합을 완료했습니다. [프로젝트 문서 목차](https://github.com/adapterz/wku-iksan-store-BE/blob/main/docs/README.md)·[마무리 기록](https://github.com/adapterz/wku-iksan-store-BE/blob/main/docs/BE/CLOSEOUT.md)은 main의 최종 문서로 연결합니다. 과거 장바구니 검증 상태와 관심 수 PR #144의 후속 DB 검증 근거를 보완했고, 최신 보안 패치·watch 실행 안내를 유지했습니다. 과거 인프라 보고와 현재 배포 파일의 차이를 구분했으며 운영 설정 전반을 재검증한 것은 아닙니다.

### 의존성 보안 패치 최종 확인 — 11/14

| 구분 | 결과·근거 |
| --- | --- |
| 운영용 패치 | [#161](https://github.com/adapterz/wku-iksan-store-BE/pull/161) → [#162](https://github.com/adapterz/wku-iksan-store-BE/pull/162) main 반영·배포 |
| 개발용 패치 | [#163](https://github.com/adapterz/wku-iksan-store-BE/pull/163) → [#164](https://github.com/adapterz/wku-iksan-store-BE/pull/164). glob·brace-expansion 보완, nodemon을 Node.js 내장 watch로 대체 |
| 로컬·CI | 격리 설치에서 전체 Jest·커버리지 각각 54 suites·889 tests, 보안 회귀 20건, watch 6건 통과. [CI](https://github.com/adapterz/wku-iksan-store-BE/actions/runs/43396101865)의 Linux 전체 테스트 및 Windows·Linux·macOS watch 통과 |
| 배포·운영 조회 | main `fd03aea`, 11/13 [배포 성공](https://github.com/adapterz/wku-iksan-store-BE/actions/runs/43418283339). 읽기 전용 운영 점검 33건과 재점검 통과. 운영 구매·취소·부하 테스트는 제외 |
| 운영 컨테이너 | 11/14 [Bio 확인](https://github.com/adapterz/wku-iksan-store-BE/issues/160#issuecomment-6875366369): express 4.22.3 / body-parser 1.20.9 / proxy-addr 2.0.8 / qs 6.16.2 / ip-address 10.7.6 / mysql2 3.24.6 / sql-escaper 1.5.2. 배포 lock과 일치 |
| 잔여 경고 | 패치 검증 환경의 운영 audit 0건. 11/14 GitHub 열린 경고는 개발용 deepmerge Low 1건. 전체 audit의 Low 5개 영향 패키지는 같은 원인에서 파생된 항목 |
| 마감 | #160 완료 종료. deepmerge는 해결 완료가 아니라 #158의 보류 과제로 유지 |

위 테스트는 보안 패치 당시의 확인 기록입니다. 아래의 문서 main 반영 후 점검과 시점을 구분합니다. 실행 방식·재검증 명령은 [개발용 의존성 보안 검토](https://github.com/adapterz/wku-iksan-store-BE/blob/main/docs/BE/DEV_DEPENDENCY_SECURITY.md)를 참고합니다.

### 최종 문서 main 반영 — 11/14

- **반영:** [#159](https://github.com/adapterz/wku-iksan-store-BE/pull/159) develop `dc14c86` → [#165](https://github.com/adapterz/wku-iksan-store-BE/pull/165) main `8276ef8`. 최종 파일 내용은 동일하며 main 대비 Markdown 27개만 변경했습니다.
- **검증:** PR 자동 검사 4개 통과. 프로젝트 문서 28개와 관련 Wiki 7개 페이지의 링크·명령·구조 대조 통과.
- **배포:** 기존 main push 자동화에 따라 [배포 실행 43583543207](https://github.com/adapterz/wku-iksan-store-BE/actions/runs/43583543207) 성공.
- **운영 점검:** 11/14 19:06 KST 읽기 전용 33건 통과. health, 상품·카테고리·브랜드·랭킹 조회, 입력 검증, 비로그인 접근 차단 및 HTML 문서 응답을 확인했습니다. 실제 로그인·구매·취소·브라우저 조작·부하 테스트는 제외했습니다.
- **후속 관리:** #158을 유지합니다. deepmerge와 알려진 문구·표시 문제를 해결 완료로 바꾸지 않습니다.

### 알려진 표시·안내 사항

취소 교환권 상세에서 상단 이름 자리에 **‘오류’**가 표시됩니다. 기존 FE 오류 표시 함수를 취소 안내에도 사용하기 때문입니다.
본문의 “취소된 교환권이라 사용할 수 없습니다” 안내와 사용 차단은 정상입니다. 이번에는 표시 문제로 기록하고, 이 문구만을 위한 재배포는 하지 않는 방향으로 정리했습니다.

| 남은 내용 | 현재 상태·후속 처리 |
| --- | --- |
| 상품 유의사항의 취소·환불 문구 | BE `db/seed.sql`에 ‘취소·환불이 가능’ 표현 33곳이 남아 있습니다. 실제 환불은 없는 구현과 다릅니다. 운영 상품의 문구 반영 여부는 이번에 확인하지 않았습니다. seed와 운영 상품은 각각 확인·수정해야 하며 운영 seed 재실행은 하지 않습니다. |
| 이용 정책·서비스 주체 안내 | FE `mypage.html`의 환불·배송·개인정보 안내, `order.html`의 카카오 판매 문구가 현재 서비스와 맞지 않습니다. 운영을 계속하거나 실제 서비스를 재개하기 전에 실제 기능·수집 정보에 맞게 정리해야 합니다. |
| 주문 오류의 행동 안내 | `PRODUCT_UNAVAILABLE`·`ORDER_QUANTITY_EXCEEDED`는 주문 화면에서 바로 할 수 없는 선택·수량 변경을 안내합니다. 이동할 화면 등 실제 가능한 다음 행동에 맞추는 문구 보완을 남깁니다. |

위 항목은 **문서화·후속 이관이며 수정 완료가 아닙니다.** 상세 근거와 범위는 [#158의 알려진 사항](https://github.com/adapterz/wku-iksan-store-BE/issues/158)에 모았습니다.

**검증 기록의 경계:** 위 결과는 확인한 기능·환경에 한정됩니다. 이슈 마감은 모든 운영 환경·실기기·실제 사용자 부하 검증을 새로 수행했다는 뜻이 아닙니다. 기존 QA 근거는 #126·#138에 보존하고, 추가 보완·검증은 #158에서 해당 항목과 연결합니다.

<a name="future-improvements"></a>

## 3. 향후 개선 과제

**후속 개발 시 검토할 후보이며, 이번 마무리의 필수 작업이나 확정 일정이 아닙니다.** 관리 이슈는 [향후 개선 과제 #158](https://github.com/adapterz/wku-iksan-store-BE/issues/158)입니다. #63·#114·#121·#138·#146·#153과 이 Wiki의 기존 제안을 합쳤습니다. 위의 실제 안내 불일치는 선택적인 기능 확장과 구분합니다.

개인 Wiki에 나뉘어 있던 제안을 이곳에서 통합 관리합니다. 착수 여부·담당·우선순위는 별도 합의가 필요하며, 연결된 이슈의 과거 진행률은 현재 상태와 다를 수 있습니다.

### 기존 기능 보완

| 후보 | 개선 방향·선행 조건 |
| --- | --- |
| 상태·오류 안내 구분 | 취소는 정상 상태 전환임을 유지하면서 상세 상단의 ‘오류’ 제목을 구분. 일반 알림과 오류 안내를 구별하고 요청 제한·입력 오류는 다음 행동을 알 수 있게 안내 |
| 로그인 유지·인증 조회 | 유지 시간과 쿠키·서버 세션 만료를 정하고 공개 페이지의 `/api/auth/me` 호출 축소 검토. 서버 인가·계정 전환 후 이전 응답 차단은 유지 |
| 요청 제한 확대 | 닉네임·계정 변경, 주문·장바구니·리뷰 등은 호출 빈도와 정상 재시도를 검토한 뒤 선택. 전체 API에 같은 카운터를 일괄 적용하지 않음 |
| 상품 목록 페이지네이션 | 필요한 구간만 조회하도록 정렬·필터·캐시·FE 더 보기와 응답 호환성을 함께 설계 |
| 차단 검색어 관리 | 기존 `blocked_keywords` 관리 API·화면 추가. 관리자 권한·정규화·캐시 반영 방식 정의 |
| DB 검증·변경 이력 관리 | 취소 경합의 실제 DB 검증을 격리된 테스트 DB에서 재실행 가능한 스크립트로 정리하고 마이그레이션 적용 이력 관리. 운영 자동 적용은 백업·실패 복구 절차를 별도 검토 |
| 세션 저장소 | 현재 메모리 세션은 서버 재시작 시 초기화되고 다중 서버에서 공유되지 않음. 로그인 유지·확장이 필요할 때 외부 저장소와 만료 정책을 함께 검토 |
| 소규모 화면 개선 | 기존 아이콘·완료 화면·구분선 등은 FE에서 필요 여부 재확인. 카테고리 뒤로가기가 이전 카테고리로 이동하는 것은 의도된 동작으로 구분 |
| 개발용 deepmerge 경고 | 공식 수정 버전·Jest 대응을 확인한 뒤 재검토. 외부 preset·설정을 검토 없이 실행하지 않으며 경고를 임의로 숨기지 않음. #160 패치 완료와 별개인 #158 보류 항목 |

### 사용자 기능 확장

| 후보 | 기능의 목적·선행 조건 |
| --- | --- |
| 통합 알림함 | 선물·제재 안내를 한곳에서 확인. 종류별 읽음 기준·보관 기간·이동 대상 정의. 기존 개별 API가 있어도 통합 기능까지 완료된 것은 아님 |
| 교환권 만료 예정 안내 | 사용 기한이 가까운 교환권을 사전 안내. 표시용 유효기간 문자열과 별도로 실제 만료일·기준 시간대·안내 시점·주기 작업·중복 방지 정책 정의 |
| 추천 상품 API | 카테고리·브랜드 등 설명 가능한 기준으로 연관 상품 제공. 판매 불가·빈 결과 처리 필요 |
| 관리자 판매량 통계 | 주문·사용·취소 현황 집계. 기간·단위·취소 반영 기준을 정의하고 Mock 주문을 실제 매출로 표현하지 않음 |

### 별도 기획이 필요한 확장

- **할인·포인트:** 계산 순서·사용/적립 이력·중복 처리·취소 시 복구 정책.
- **브랜드 계정·상품 승인:** 역할별 권한과 신청·검토·반려 흐름.
- **프로필 이미지 업로드:** 파일 형식·크기·저장 위치와 교체·탈퇴 시 삭제 정책.
- **실제 결제·환불:** 현재 Mock 주문·수신자 교환권 취소와 별개입니다. PG 승인·취소 결과, 구매자·수신자 권한, 부분 환불·실패 복구를 새로 설계해야 합니다. 기존 마무리 범위에서는 제외한 항목입니다.

후속 작업은 사용자에게 필요한 흐름을 기준으로 선택하고 화면·API·예외 처리·테스트까지 완결하는 방향을 제안합니다. 이 목록만으로 작업을 배정하거나 구현에 착수하지 않습니다.

<a name="handoff"></a>

## 4. 마무리 자료 확인

| 자료 | 위치·확인 기준 |
| --- | --- |
| API·DB 계약 | [API v2](API-설계-v2) · [ERD v2](ERD-설계-v2). 원본 설계는 역사적 기록으로 보존 |
| 실행·테스트·배포 절차 | [README — develop](https://github.com/adapterz/wku-iksan-store-BE/blob/develop/README.md). 실제 환경과 적용 이력 별도 확인 |
| 검증 결과·화면 증빙 | [#126](https://github.com/adapterz/wku-iksan-store-BE/issues/126)와 각 PR. 기준 커밋·환경·미확인 범위를 함께 기록 |
| 보완·보류 사항 | [#158](https://github.com/adapterz/wku-iksan-store-BE/issues/158)에서 관리. 과거 보완·검증 기록은 [#138](https://github.com/adapterz/wku-iksan-store-BE/issues/138)에 보존 |
| 의존성 보안 마감 | [#160](https://github.com/adapterz/wku-iksan-store-BE/issues/160): 패치·배포 완료, [Bio의 운영 버전 확인](https://github.com/adapterz/wku-iksan-store-BE/issues/160#issuecomment-6875366369). deepmerge는 #158로 이관 |
| 마무리 범위 기록 | [#146](https://github.com/adapterz/wku-iksan-store-BE/issues/146)의 최종 정리와 #158의 이관 범위. A/B안 모든 후보를 구현한 것은 아님 |

이슈는 구현 완료와 후속 이관을 구분해 종료합니다. 남은 항목은 새 이슈에서 확인할 수 있게 보존하며, 문서 정리만으로 실제 동작·운영 데이터까지 해결된 것으로 표시하지 않습니다.
