# 인프라 고도화 정리 — 백업 · 모니터링 · 침입 탐지 · 캐싱

> 2026-09-28 기준으로 최신화했습니다. (기존 제목: DB 백업 자동화 & 모니터링 구축 정리)

> **아래 표와 절차는 9/28 당시 운영 보고입니다.** 2026-11-11 프로젝트 대조 시 BE의 `infra/nginx/iksan.store.conf`에는 `proxy_cache` 설정이 없습니다. 따라서 아래 `/api/products` 60초 캐시 설명을 현재 배포 파일의 동작으로 단정하지 않습니다. 실제 서버의 별도 설정·백업·모니터링 상태는 배포 담당자 확인이 필요하며 이번에 재검증하지 않았습니다. 현재 배포 파일 기준 절차는 [README](https://github.com/adapterz/wku-iksan-store-BE/blob/develop/README.md#배포)를 참고합니다.

## 현재 상태 한눈에 보기

| 항목 | 상태 | 비고 |
|---|---|---|
| DB 정기 백업 자동화 | ✅ 운영 중 | 매일 새벽 3시 `cron` |
| 백업 파일 암호화 | ✅ 운영 중 | `openssl` AES-256-CBC(pbkdf2) |
| 백업 오프사이트 전송 | ✅ 운영 중 | DB 서버 → Nginx 서버 `scp` |
| Prometheus + Grafana | ✅ 운영 중 | Nginx 서버 리소스 한계 주의 |
| docker compose healthcheck | ✅ 적용됨 | BE·FE `docker-compose.yml` |
| CrowdSec | ✅ 운영 중 | 실제 SSH 브루트포스 탐지·차단 검증 |
| Redis 상품 목록 캐시 | ✅ 운영 중 | `GET /api/products` |
| Nginx proxy_cache | ✅ 운영 중 | `/api/products` 60초 (2026-09-19 적용) |
| Cloudflare CDN | 📋 미착수 | 계획만 수립 |

---

## 1. DB 정기 백업 자동화

### 배경 및 목표

DB 서버(`iksanshop`)가 백업 없이 운영되고 있어서, 실수로 잘못된 쿼리를 실행하거나 서버 장애가 발생하면 데이터를 통째로 잃을 수 있는 상태였습니다. `mysqldump`로 DB를 SQL 파일로 내보내는 작업을 `cron`이 매일 자동 실행하도록 구성하는 것이 목표였습니다.

### 적용 내용

- 비밀번호를 스크립트에 평문 노출하지 않도록 `~/.my.cnf`에 인증정보 분리 저장(`chmod 600`)
- 최초 백업 스크립트(`~/scripts/backup_db.sh`). 이후 2·3단계에서 암호화·전송이 추가되며, 최종 형태는 3장에 정리했습니다.
  ```bash
  #!/bin/bash
  BACKUP_DIR="/home/ubuntu/backups"
  DATE=$(date +%F_%H%M)
  mysqldump --defaults-extra-file=/home/ubuntu/.my.cnf \
    --single-transaction --no-tablespaces --databases iksanshop > "$BACKUP_DIR/iksanshop_$DATE.sql"
  find "$BACKUP_DIR" -name "*.sql" -mtime +7 -delete
  ```
  - `--single-transaction`: InnoDB 테이블을 잠그지 않고 특정 시점 스냅샷을 떠서, 서비스 운영 중에도 안전하게 백업 가능
  - `-mtime +7 -delete`: 7일 지난 백업은 자동 삭제해 디스크 용량 관리
- `crontab`에 매일 새벽 3시 실행 등록: `0 3 * * * /home/ubuntu/scripts/backup_db.sh >> /home/ubuntu/backups/backup.log 2>&1`

### 겪은 문제와 해결

| 문제 | 원인 | 해결 |
|---|---|---|
| 최초 실행 시 `mysqldump`가 tablespace 관련 에러로 실패 | 백업 계정(`teamuser`)이 DB 단위 권한만 있어, 테이블스페이스 덤프에 필요한 `PROCESS` 권한이 없음 | `--no-tablespaces` 옵션 추가 |

**배운 점**: 자동화 스크립트는 로컬 환경과 서버 환경(MySQL 버전·권한 차이)에서 다르게 동작할 수 있어, 반드시 실제 서버에서 수동 실행 검증을 거쳐야 함

---

## 2. 백업 파일 암호화

### 배경 및 목표

백업 파일 안에는 회원정보·주문내역 등 민감데이터가 평문 SQL로 그대로 들어있어, 전송 과정이나 저장 서버가 뚫렸을 때 그대로 노출될 위험이 있었습니다. `openssl enc`로 백업 생성과 동시에 암호화하는 것이 목표였습니다.

### 적용 내용

- 암호화 키 최초 1회 생성: `openssl rand -base64 32 > ~/.backup_key` (`chmod 600`, 팀 비밀번호 관리자에도 별도 백업)
- `backup_db.sh`를 암호화까지 한 번에 처리하도록 수정 (덤프 결과를 파일로 저장하지 않고 바로 암호화로 넘겨, 평문 `.sql` 파일이 디스크에 남지 않음):
  ```bash
  mysqldump --defaults-extra-file=/home/ubuntu/.my.cnf \
    --single-transaction --no-tablespaces --databases iksanshop \
    | openssl enc -aes-256-cbc -pbkdf2 -salt -pass file:/home/ubuntu/.backup_key \
    -out "$BACKUP_DIR/iksanshop_$DATE.sql.enc"
  ```
- 산출물이 `.sql.enc`로 바뀌므로, 7일 지난 백업을 지우는 `find` 패턴도 `*.sql.enc`로 함께 맞춰야 함 (안 맞추면 암호화 백업이 삭제되지 않고 쌓임)
- 복호화 테스트로 정상 작동 검증:
  ```bash
  openssl enc -d -aes-256-cbc -pbkdf2 -pass file:$HOME/.backup_key \
    -in iksanshop_XXX.sql.enc -out decrypted.sql
  ```

### 겪은 문제와 해결

| 문제 | 원인 | 해결 |
|---|---|---|
| 복호화 테스트 시 키 파일을 못 읽는 에러 | `-pass file:~/.backup_key`처럼 `~`가 `file:` 뒤에 오면 bash가 홈 디렉터리로 확장하지 않음 | `~` 대신 `$HOME` 또는 절대경로 사용 |

**배운 점**: 암호화는 "만들었다"에서 끝내지 말고, 복호화해서 실제로 유효한 SQL(`-- MySQL dump` 헤더)이 나오는지까지 확인해야 함

---

## 3. 백업 파일 오프사이트 보관

### 배경 및 목표

백업이 DB 서버 로컬에만 있으면 DB 서버 자체 장애 시 백업도 함께 소실되는 문제("3-2-1 백업 원칙" 위반)가 있어, 이미 운영 중인 다른 서버(Nginx 서버)로 전송하도록 구성하는 것이 목표였습니다.

### 적용 내용

- Nginx 서버에 수신용 디렉토리 생성: `~/db-backups/`
- DB 서버에 전송 전용 SSH 키 생성(`~/.ssh/backup_key`) 후 Nginx 서버 `authorized_keys`에 등록
- 전송 대상은 Nginx 서버의 **사설 IP**(`10.101.2.106`)입니다. Tailscale IP가 아닙니다. Nginx 서버의 SSH 접속 방식은 Tailscale 도입 후에도 변경이 없어서 기존 사설망 경로가 그대로 유효합니다.
- 방화벽: DB 서버에서 Nginx 서버로 나가는 22번 아웃바운드, Nginx 서버에서 DB 서버로부터 들어오는 22번 인바운드 규칙을 추가
- 최종 `backup_db.sh` (덤프+암호화 → 전송 → 정리):
  ```bash
  #!/bin/bash
  BACKUP_DIR="/home/ubuntu/backups"
  DATE=$(date +%F_%H%M)
  OUT="$BACKUP_DIR/iksanshop_$DATE.sql.enc"

  # 1) 덤프 + 암호화
  mysqldump --defaults-extra-file=/home/ubuntu/.my.cnf \
    --single-transaction --no-tablespaces --databases iksanshop \
    | openssl enc -aes-256-cbc -pbkdf2 -salt -pass file:/home/ubuntu/.backup_key \
    -out "$OUT"

  # 2) 오프사이트 전송 (Nginx 서버)
  scp -i ~/.ssh/backup_key "$OUT" ubuntu@10.101.2.106:/home/ubuntu/db-backups/

  # 3) 로컬 7일 초과 백업 정리
  find "$BACKUP_DIR" -name "*.sql.enc" -mtime +7 -delete
  ```

### 겪은 문제와 해결

| 문제 | 원인 | 해결 |
|---|---|---|
| `cron` 자동 실행 시 전송이 멈출 위험 | DB 서버가 Nginx 서버에 처음 SSH 접속할 때 "이 호스트를 신뢰하겠는가"라는 대화형 확인이 뜨는데, `cron`은 무인 실행이라 이 질문에 응답 불가 | 최초 1회 사람이 직접 수동 실행해서 `yes`로 승인 → `~/.ssh/known_hosts`에 영구 등록되어 이후 자동 실행 시 재발 안 함 |
| DB → Nginx 서버 `scp`가 연결되지 않음 | 서버 방화벽(UFW)이 기본적으로 나가는 트래픽도 막고 있어서, 연결을 시작하는 DB 서버의 아웃바운드와 받는 Nginx 서버의 인바운드에 22번이 모두 필요함 | 양쪽에 22번 규칙 추가 |

**배운 점**: 무인 자동화 스크립트를 `cron`에 등록하기 전, 반드시 수동으로 최소 1회 실행해서 대화형 프롬프트가 남아있지 않은지 확인해야 함

### 결과 — 백업 파이프라인 전체 검증

1단계(백업 생성) → 2단계(암호화) → 3단계(오프사이트 전송)까지 전체 파이프라인 실제 동작을 검증했습니다.

```
백업 생성: iksanshop_2026-08-28_1145.sql.enc 생성 확인 (에러 없이 완료, tablespace 에러 재발 없음)
전송: scp 100% 45KB 35.2MB/s 00:00 완료
도착 확인: Nginx 서버 ~/db-backups/에 동일 파일(45K) 존재 확인
```

이후 매일 새벽 3시 `cron`이 무인으로 이 전체 과정을 자동 반복합니다.

---

## 4. 모니터링 — Prometheus + Grafana

### 배경 및 목표

서버가 느려지거나 완전히 죽어야만 문제를 알아채는 구조였습니다. CPU/메모리/디스크 추세를 미리 관찰해 장애를 예방하는 것이 목표였습니다.

### 적용 내용

- FE/BE/DB/Nginx 4대 서버 각각에 지표 수집 에이전트(`node_exporter`) 설치
  ```bash
  docker run -d --name node_exporter -p 9100:9100 prom/node-exporter
  ```
- 방화벽(수집 대상 서버): `ufw allow in on tailscale0 to any port 9100` — Tailscale VPN 연결에서만 접근 허용, 공인망 노출 없음
- 방화벽(Prometheus가 도는 Nginx 서버): FE/BE/DB의 Tailscale IP로 나가는 9100 아웃바운드 허용
  ```bash
  sudo ufw allow out to <FE Tailscale IP> port 9100
  sudo ufw allow out to <BE Tailscale IP> port 9100
  sudo ufw allow out to <DB Tailscale IP> port 9100
  ```
- Prometheus(`prometheus.yml`)가 4대 서버의 Tailscale IP(`9100` 포트)를 스크래핑 대상으로 등록
- Grafana에 Prometheus를 데이터 소스로 연결, 커뮤니티 대시보드 템플릿(ID `1860`, Node Exporter Full) 임포트

### 겪은 문제와 해결

| 문제 | 원인 | 해결 |
|---|---|---|
| Prometheus 대상(target)이 전부 DOWN, 에러 `context deadline exceeded` | Nginx 서버의 UFW 기본값이 `deny (outgoing)`라서, Prometheus에서 FE/BE/DB로 나가는 9100 연결이 막힘 (수집 대상 쪽 인바운드는 열려 있었음) | Nginx 서버에 FE/BE/DB Tailscale IP별 9100 아웃바운드 허용 3줄 추가 |
| Nginx 서버에서 `apt update` 중 SSH 세션이 멈추거나, Grafana에서 "Failed to fetch" 에러 발생 | Nginx·Portainer·Private Registry·Prometheus·Grafana·node_exporter·CrowdSec 등이 한 서버(RAM 1GB 미만, CPU 1코어)에 전부 몰려 CPU 병목 발생 | 스왑 메모리 1GB 추가로 완화 |

**배운 점**
- "포트는 열려 있는데 응답이 없다"는 증상은 받는 쪽 인바운드보다 **보내는 쪽 아웃바운드 규칙 누락**을 먼저 의심해야 함 (이 프로젝트에서 같은 패턴이 세 번 반복됨)
- 모니터링 도구 자체가 서버 리소스를 소비하므로, "관찰 대상 서버"와 "모니터링 도구가 도는 서버"를 분리하지 않고 한 서버에 전부 몰아넣으면 오히려 그 서버가 가장 먼저 병목 지점이 될 수 있음. 신규 도구 도입 전 반드시 현재 리소스 여유를 먼저 확인해야 함

### 결과 및 남은 과제

4대 서버 지표 수집 구성 완료, 리소스 병목 이슈는 스왑 추가로 완화했습니다. 다만 2026-09-19 실측 기준으로 Nginx 서버의 여유 메모리는 약 80MB 수준, 스왑도 약 500MB를 쓰고 있어 여전히 매우 빠듯합니다. 스왑은 메모리 부족으로 인한 완전 다운은 막아주지만 CPU 1코어 자체의 한계는 해결하지 못합니다.

- CPU 1 → 2코어 업그레이드 검토 (아직 결정 전)
- 대안: Prometheus·Grafana를 다른 서버로 분리 (논의만 됐고 미실행)
- Nginx 서버에 새 서비스를 추가하기 전에는 항상 현재 리소스 여유를 먼저 확인

---

## 5. docker compose healthcheck

### 배경 및 목표

컨테이너 프로세스가 떠 있어도 서비스가 정상이 아닐 수 있는 문제(예: 프로세스는 살아있지만 응답만 멈춘 상태)를 `docker ps` 기본 상태만으로는 잡을 수 없어, `healthcheck`로 실제 요청 응답 여부를 확인하도록 했습니다.

### 적용 내용

BE·FE 모두 `docker-compose.yml`에 반영되어 있습니다. 별도 도구 설치 없이 Node.js 내장 `http` 모듈로 응답 코드가 200인지 확인하는 방식입니다.

BE (`/api/health`, 포트 4000):

```yaml
services:
  be:
    healthcheck:
      test: ["CMD", "node", "-e", "require('http').get('http://localhost:4000/api/health', res => process.exit(res.statusCode === 200 ? 0 : 1)).on('error', () => process.exit(1))"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
```

FE는 같은 설정에서 확인 대상만 `http://localhost:3000/`(포트 3000, 루트 경로)로 다릅니다.

### 확인 방법

`docker ps`의 `STATUS` 컬럼에 `Up ... (healthy)`로 표시되면 정상입니다. 2026-09-23 배포 확인 때 BE 컨테이너가 healthy 상태임을 확인했습니다.

### 참고

healthcheck는 상태를 표시할 뿐, `unhealthy`가 된 컨테이너를 자동으로 재시작하지는 않습니다. `restart: unless-stopped`는 프로세스가 종료됐을 때만 동작하므로, "응답만 멈춘" 상태는 모니터링(4장)이나 수동 확인으로 잡아야 합니다.

---

## 6. CrowdSec — 침입 탐지·차단

### 배경 및 목표

SSH는 이미 Tailscale VPN과 키 인증으로 격리되어 있지만, 공인 IP로 직접 열려 있는 Nginx 서버(SSH·웹 트래픽)는 스캔·브루트포스 시도에 노출됩니다. SSH·Nginx 로그를 분석해 공격 패턴을 탐지하고 해당 IP를 자동으로 차단하는 체계를 구축하는 것이 목표였습니다.

### 적용 내용

- Nginx 서버 호스트에 CrowdSec을 직접 설치하고 `sshd`, `nginx` 컬렉션(탐지 시나리오 묶음)을 적용
- **선행 조건 해결**: Nginx는 Docker 컨테이너로 돌고 있어 접근 로그가 컨테이너 안에 갇혀 있었습니다. 호스트의 CrowdSec이 읽을 수 있도록 `infra/nginx/docker-compose.yml`에 로그 볼륨을 마운트했습니다 (PR `feature/nginx-log-volume`).
  ```yaml
  volumes:
    - /home/ubuntu/nginx/logs:/var/log/nginx
  ```
- 차단은 `crowdsec-firewall-bouncer-iptables`(bouncer)가 iptables 규칙으로 수행

### 검증

실제 SSH 느린 브루트포스(`crowdsecurity/ssh-slow-bf` 시나리오, 이벤트 27회 누적)를 CrowdSec이 탐지하고 자동 차단하는 것까지 확인했습니다. 계획 단계가 아니라 실제 공격을 막아낸 운영 상태입니다.

### 운영 명령

| 목적 | 명령 |
|---|---|
| 탐지 이력 확인 | `sudo cscli alerts list` |
| 현재 차단 목록 확인 | `sudo cscli decisions list` |
| 차단 해제 (오차단 시) | `sudo cscli decisions delete --ip <IP>` |

팀원 IP가 오차단되지 않도록 화이트리스트로 등록해 두는 것을 권장합니다.

### 겪은 문제와 해결

| 문제 | 원인 | 해결 |
|---|---|---|
| CrowdSec이 Nginx 접근 로그를 읽지 못함 | Nginx가 Docker 컨테이너라 로그 파일이 컨테이너 내부에만 존재 | 로그 디렉터리를 호스트로 볼륨 마운트 (PR `feature/nginx-log-volume`) |

**배운 점**: 컨테이너로 운영하는 서비스의 로그를 호스트 도구가 분석하려면, 도구 설치보다 먼저 "로그가 호스트에서 보이는가"를 확인해야 함. 또한 CrowdSec도 Nginx 서버의 리소스를 쓰므로 4장의 리소스 제약을 함께 고려해야 함

---

## 7. 캐싱

`GET /api/products`에 두 단계 캐시(애플리케이션 레벨 Redis, 웹서버 레벨 Nginx proxy_cache)를 적용했고, Cloudflare CDN은 아직 착수 전입니다.

### 7-1. Redis 상품 목록 캐시 (BE)

**배경 및 목표**: 상품 목록은 조회는 잦지만 자주 바뀌지 않는데, 매 요청마다 MySQL을 조회하면 DB 부하가 커집니다. 자주 조회되는 응답을 메모리에 캐싱해 DB 부하와 응답 시간을 줄이는 것이 목표였습니다.

**적용 내용** (BE PR #108 `feature/redis-product-list-cache`)

- `db/redisClient.js`로 Redis 클라이언트를 구성하고, `GET /api/products`에 Cache-Aside 패턴 적용 (캐시에 있으면 반환, 없으면 DB 조회 후 캐시에 저장). 상품이 변경되면 코드에서 캐시를 즉시 무효화
- BE `docker-compose.yml`에 `redis` 서비스 추가 (`redis:7-alpine`, `--requirepass`로 비밀번호 설정, 호스트 `127.0.0.1`에만 바인딩해서 외부 노출 없음)
- 운영 확인: 2026-09-23 BE 서버에서 Redis 컨테이너가 BE 앱 컨테이너와 함께 47시간째 정상 기동 중임을 확인

**참고**: Redis 장애 시 동작(DB 폴백, 재연결 안 함, 복구 방법)은 [Redis](Redis) 페이지에 정리되어 있습니다.

### 7-2. Nginx proxy_cache (Nginx 서버)

**배경 및 목표**: Redis가 BE 내부 캐시라면, 이번에는 Nginx가 응답 자체를 캐싱해서 같은 요청이 BE까지 가지 않고 Nginx에서 바로 응답하도록 했습니다. 대상은 `/api/products` 하나로 한정했습니다.

**적용 내용** (2026-09-19 적용)

`http` 컨텍스트(서버 블록 바깥)에 캐시 저장소를 정의하고, `/api/products` 전용 location을 기존 `/api/` location 위에 추가했습니다.

```nginx
proxy_cache_path /var/cache/nginx/api_cache
                 keys_zone=api_cache:5m
                 max_size=100m
                 inactive=10m
                 use_temp_path=off;

location /api/products {
    proxy_pass http://<BE 사설 IP>:4000;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    proxy_cache api_cache;
    proxy_cache_valid 200 60s;
    proxy_cache_key "$scheme$request_method$host$request_uri";
    add_header X-Cache-Status $upstream_cache_status;
}
```

- `keys_zone=api_cache:5m`: Nginx 서버 메모리 여유가 적어 키 저장 영역을 5MB로 최소화 (응답 본문은 디스크에 저장)
- `proxy_cache_valid 200 60s`: 성공(200) 응답만 60초 캐시. 처음엔 2분을 검토했지만 상품 정보 변경이 화면에 늦게 반영되는 체감을 줄이려고 60초로 조정
- `X-Cache-Status`: 응답 헤더로 `HIT`/`MISS`를 바로 확인하기 위한 값

**상품 목록을 캐싱해도 안전한 이유**

- 비로그인 `GET /api/products` 응답에는 `Set-Cookie`가 붙지 않고(`saveUninitialized: false`), 응답 내용에 사용자별 데이터가 없어 캐시를 공유해도 다른 사용자의 정보가 섞이지 않음
- 실제 주문 시에는 서버가 `productId`로 DB에서 가격을 다시 조회하므로, 캐시된 목록의 가격과 실제 결제 금액이 분리되어 있음
- 트레이드오프: Redis(즉시 무효화)와 달리 Nginx 캐시는 TTL 동안 옛 응답이 나갈 수 있어, 상품 변경이 화면에 최대 60초 늦게 반영될 수 있음

**검증**

```bash
curl -s -D - -o /dev/null https://iksan.store/api/products | grep -i x-cache-status
```

| 요청 | 결과 |
|---|---|
| `/api/products` 1번째 | `MISS` |
| `/api/products` 2번째 이후 (60초 이내) | `HIT` |
| `/api/products?categoryId=1` | 조건별로 캐시 키가 분리되어 별도로 `MISS` → `HIT` |
| 응답의 `Set-Cookie` 헤더 | 0개 |

적용 후 Nginx 서버 여유 메모리는 82MB로 적용 전(77MB)과 사실상 같은 수준이었습니다. 검증 시 `curl -I`(HEAD 요청)는 캐시 키의 `$request_method`가 GET과 달라 별개로 쌓이므로, GET으로 확인하는 위 명령을 사용합니다.

### 겪은 문제와 해결

| 문제 | 원인 | 해결 |
|---|---|---|
| 설정 파일을 수정하고 `nginx -s reload`까지 했는데 `X-Cache-Status` 헤더가 나오지 않음 | 에디터가 저장할 때 파일을 새 inode로 교체하는데, 컨테이너의 단일 파일 bind mount는 마운트 시점의 옛 파일을 계속 참조함 (호스트 파일 inode와 컨테이너가 보는 inode가 다름) | `docker compose up -d --force-recreate nginx`로 컨테이너를 재생성(수 초 다운타임)한 뒤, `docker exec <nginx 컨테이너> nginx -T`로 **실제 로드된 설정**을 확인 |

**배운 점**: Nginx 설정을 바꿀 때는 `reload`로 끝내지 말고, 호스트 파일이 아니라 `nginx -T`(실제 로드된 설정)로 반영 여부를 확인해야 함. 이 프로젝트에서 같은 함정(502 에러, registry 업로드 실패, 이번 캐시 설정)이 세 번 반복됨

### 7-3. Cloudflare CDN (미착수, 계획)

**목표**: Cloudflare 엣지 서버가 정적 파일(상품 이미지, JS/CSS 등)을 대신 서빙해서 리소스가 빠듯한 Nginx 서버의 부하를 줄임.

**계획 요약**

1. 캐싱 대상은 정적 자산(`/images/*`, JS/CSS/폰트)만. `/api/*`와 세션 쿠키가 포함된 응답은 캐싱 금지 ("Cache Everything" 사용 금지)
2. **Proxied 전환 전에 SSL/TLS 모드를 Full (strict)로 먼저 변경** (Nginx 원본에 Let's Encrypt 인증서가 이미 있어 모드만 바꾸면 됨. Flexible은 사용 금지)
3. 도메인 A레코드를 DNS only(회색) → Proxied(주황)로 전환
4. Cache Rules로 정적 경로만 캐싱, Nginx 정적 경로 응답에 `Cache-Control` 헤더 부여
5. FE 배포 후 옛 파일이 남지 않도록 캐시 무효화(purge) 방안 마련
6. `cf-cache-status` 헤더가 `MISS` → `HIT`로 바뀌는지 검증. 문제 시 구름 아이콘을 다시 회색으로 돌리면 즉시 복구

**전환 전 추가로 검토할 점**: Proxied로 바꾸면 Nginx가 보는 접속자 IP가 실제 방문자가 아니라 Cloudflare 엣지 IP가 됩니다. 이 경우 Nginx 로그를 읽는 CrowdSec(6장)과, BE의 `trust proxy: 1` 설정 및 IP 기준 요청 제한(rate limit)에 영향이 갈 수 있으므로, 전환 전에 `real_ip`(`CF-Connecting-IP`) 설정 필요 여부를 확인해야 합니다.
