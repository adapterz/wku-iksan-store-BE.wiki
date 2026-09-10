## Redis 장애 시 자동 복구 안 됨 (의도된 설계)

GET /api/products에는 Redis를 이용한 Cache-Aside 캐싱이 적용되어 있지만, Redis 연결이 한 번 끊기면 be 프로세스는 재연결을 시도하지 않습니다.

### 현재 설계

db/redisClient.js의 클라이언트 설정:

maxRetriesPerRequest: 1,
commandTimeout: 1000,      // 응답이 1초 넘게 없으면 타임아웃 처리
retryStrategy: () => null  // 최초 연결 실패/연결 종료 후 재시도 안 함

- Redis 장애 시 API가 멈추지 않고 항상 DB 조회로 빠르게 폴백하도록 의도적으로 이렇게 설정했습니다.
- 대신 그 대가로, 한 번 연결이 끊기면(Redis 재시작, 네트워크 순단 등) 그 이후로는 재연결을 스스로 시도하지 않습니다.

### 운영 시 영향

| 상황 | 결과 |
| --- | --- |
| Redis가 잠깐 재시작되거나 네트워크가 끊겼다 복구됨 | be는 계속 살아있지만, 캐싱은 그 이후로 계속 꺼진 상태로 남음 |
| 서비스 자체 정상 동작 여부 | 영향 없음 (DB 폴백으로 정상 응답, 다만 캐싱 효과만 사라짐) |
| 자동 복구 여부 | 안 됨 — be 컨테이너를 재시작해야만 캐싱이 다시 활성화됨 |

### 감지 방법

be 컨테이너 로그에서 아래 메시지가 반복적으로 남으면 이 상태를 의심합니다.

Redis 연결 에러: ...

### 복구 방법

be 서버에 SSH 접속 후 프로젝트 디렉터리에서 아래 순서대로 진행합니다.

cd ~/wku-iksan-store-BE

1) Redis 서비스가 먼저 정상(Up) 상태인지 확인
   docker compose ps

2) be 컨테이너 재시작 (컨테이너 이름이 아니라 서비스 이름 be를 사용)
   docker compose restart be

3) be가 다시 Up (healthy) 상태인지 확인
   docker compose ps

4) Redis 연결 에러 로그가 더 이상 찍히지 않는지 확인
   docker compose logs be --tail 50

주의: 1번에서 redis 서비스 자체가 아직 비정상이면, be를 재시작해도 다시 연결 실패 → 폴백 상태로 돌아갑니다. Redis가 먼저 정상화된 뒤에 be를 재시작해야 합니다.
