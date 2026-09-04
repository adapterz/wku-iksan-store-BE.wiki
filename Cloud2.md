# DB 백업 자동화 & 모니터링 구축 정리

## 1. DB 정기 백업 자동화

### 배경 및 목표

DB 서버(`iksanshop`)가 백업 없이 운영되고 있어서, 실수로 잘못된 쿼리를 실행하거나 서버 장애가 발생하면 데이터를 통째로 잃을 수 있는 상태였습니다. `mysqldump`로 DB를 SQL 파일로 내보내는 작업을 `cron`이 매일 자동 실행하도록 구성하는 것이 목표였습니다.

### 적용 내용

- 비밀번호를 스크립트에 평문 노출하지 않도록 `~/.my.cnf`에 인증정보 분리 저장(`chmod 600`)
- 백업 스크립트(`~/scripts/backup_db.sh`):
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
| 최초 실행 시 `mysqldump`가 tablespace 관련 에러로 실패 | 옵션 미비 | `--no-tablespaces` 옵션 추가 |

**배운 점**: 자동화 스크립트는 로컬 환경과 서버 환경(MySQL 버전·권한 차이)에서 다르게 동작할 수 있어, 반드시 실제 서버에서 수동 실행 검증을 거쳐야 함

---

## 2. 백업 파일 오프사이트 보관

### 배경 및 목표

백업이 DB 서버 로컬에만 있으면 DB 서버 자체 장애 시 백업도 함께 소실되는 문제("3-2-1 백업 원칙" 위반)가 있어, 이미 운영 중인 다른 서버(Nginx 서버)로 전송하도록 구성하는 것이 목표였습니다.

### 적용 내용

- Nginx 서버에 수신용 디렉토리 생성: `~/db-backups/`
- DB 서버에 전송 전용 SSH 키 생성(`~/.ssh/backup_key`) 후 Nginx 서버 `authorized_keys`에 등록
- `backup_db.sh` 마지막에 전송 명령 추가:
  ```bash
  scp -i ~/.ssh/backup_key "$BACKUP_DIR/iksanshop_$DATE.sql.enc" \
    ubuntu@10.101.2.106:/home/ubuntu/db-backups/
  ```
  (`10.101.2.106`은 Nginx 서버의 Tailscale 사설 IP)

### 겪은 문제와 해결

| 문제 | 원인 | 해결 |
|---|---|---|
| `cron` 자동 실행 시 전송이 멈출 위험 | DB 서버가 Nginx 서버에 처음 SSH 접속할 때 "이 호스트를 신뢰하겠는가"라는 대화형 확인이 뜨는데, `cron`은 무인 실행이라 이 질문에 응답 불가 | 최초 1회 사람이 직접 수동 실행해서 `yes`로 승인 → `~/.ssh/known_hosts`에 영구 등록되어 이후 자동 실행 시 재발 안 함 |

**배운 점**: 무인 자동화 스크립트를 `cron`에 등록하기 전, 반드시 수동으로 최소 1회 실행해서 대화형 프롬프트가 남아있지 않은지 확인해야 함

---

## 3. 백업파일 암호화

### 배경 및 목표

백업 파일 안에는 회원정보·주문내역 등 민감데이터가 평문 SQL로 그대로 들어있어, 전송 과정이나 저장 서버가 뚫렸을 때 그대로 노출될 위험이 있었습니다. `openssl enc`로 백업 생성과 동시에 암호화하는 것이 목표였습니다.

### 적용 내용

- 암호화 키 최초 1회 생성: `openssl rand -base64 32 > ~/.backup_key` (`chmod 600`, 팀 비밀번호 관리자에도 별도 백업)
- `backup_db.sh`를 암호화까지 한 번에 처리하도록 수정:
  ```bash
  mysqldump --defaults-extra-file=/home/ubuntu/.my.cnf \
    --single-transaction --no-tablespaces --databases iksanshop \
    | openssl enc -aes-256-cbc -pbkdf2 -salt -pass file:/home/ubuntu/.backup_key \
    -out "$BACKUP_DIR/iksanshop_$DATE.sql.enc"
  ```
- 복호화 테스트로 정상 작동 검증:
  ```bash
  openssl enc -d -aes-256-cbc -pbkdf2 -pass file:~/.backup_key \
    -in iksanshop_XXX.sql.enc -out decrypted.sql
  ```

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
- 방화벽: `ufw allow in on tailscale0 to any port 9100` — Tailscale VPN 연결에서만 접근 허용, 공인망 노출 없음
- Prometheus(`prometheus.yml`)가 4대 서버의 Tailscale IP(`9100` 포트)를 스크래핑 대상으로 등록
- Grafana에 Prometheus를 데이터 소스로 연결, 커뮤니티 대시보드 템플릿(ID `1860`, Node Exporter Full) 임포트

### 겪은 문제와 해결

| 문제 | 원인 | 해결 |
|---|---|---|
| Nginx 서버에서 `apt update` 중 SSH 세션이 멈추거나, Grafana에서 "Failed to fetch" 에러 발생 | Nginx·Portainer·Private Registry·Prometheus·Grafana·node_exporter가 한 서버(RAM 1GB 미만, CPU 1코어)에 전부 몰려 CPU 병목 발생 | 스왑 메모리 1GB 추가로 완화 |

**배운 점**: 모니터링 도구 자체가 서버 리소스를 소비하므로, "관찰 대상 서버"와 "모니터링 도구가 도는 서버"를 분리하지 않고 한 서버에 전부 몰아넣으면 오히려 그 서버가 가장 먼저 병목 지점이 될 수 있음. 신규 도구 도입 전 반드시 현재 리소스 여유를 먼저 확인해야 함. (메모리 부족으로 인한 완전 다운 위험은 스왑으로 해소되었으나, CPU 1코어 자체의 한계는 스왑으로 해결되지 않아 순간적인 부하 시 여전히 취약함에 유의)

### 결과

4대 서버 지표 수집 구성 완료, 리소스 병목 이슈는 스왑 추가로 완화.

---

## 5. docker compose healthcheck (검토)

컨테이너 프로세스가 떠 있어도 서비스가 정상이 아닐 수 있는 문제(예: 프로세스는 살아있지만 응답만 멈춘 상태)를 `docker ps` 기본 상태만으로는 잡을 수 없어, `healthcheck`로 실제 요청 응답 여부를 확인하는 방법을 검토했습니다.

```yaml
services:
  be:
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:4000/api/health"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
```

⚠️ 이 항목은 방법론만 정리된 상태이며, 실제로 `docker-compose.yml`에 반영·배포되어 동작 중인지는 별도 확인이 필요합니다.
