# 배포(Cloud) 담당 작업 기록 

> 이 문서는 다음에 배포 담당을 맡을 팀원이 처음부터 헤매지 않도록,
> 실제로 겪었던 과정·문제·해결법·느낀 점을 순서대로 남긴 기록입니다.

# 기본 정보

* **작성자:** Bio(조지혁)
* **내용 범위:** M0 -> M0-1 -> M1 -> M2
* **직무:** Cloud(배포)
---

## 1. 배포를 맡았을 때 실제로 어떤 일을 했는가

### 1) 레포 기본 세팅부터 시작

가장 먼저 GitHub 레포 상태를 점검했습니다. `.gitignore`가 비어있고 `.env`가 이미 git에 커밋돼 있는 걸 발견해서, `.gitignore`(node_modules, .env 등)를 채우고 `.env.example`(실제 값 없이 항목 이름만) 만드는 것부터 시작했습니다. 이 작업 하나도 `feature/deploy-env` 브랜치를 새로 만들어서 진행 → PR → 팀원 승인 → `develop` 머지 → 브랜치 삭제, 이 사이클을 그대로 따랐습니다.

### 2) AWS 인프라 준비

- EC2 인스턴스 1대 생성 (팀 전체가 공유하는 단일 서버 원칙)
- 보안그룹에서 SSH(22), 웹(3000), MySQL(3306), HTTP/HTTPS(80/443) 포트 개방
- EC2 안에 MySQL 8 설치 → 팀 공용 DB(`iksanshop`)와 계정(`teamuser`) 생성, 권한 부여
- 메모리 부족(911MB 중 여유 79MB)으로 SSH가 자주 끊기는 걸 확인하고 스왑 메모리 1GB 추가

### 3) 서버 실행 환경 구성

- EC2에 SSH로 접속해서 Node.js 24 LTS(NodeSource 저장소 이용), pm2를 설치
- `ecosystem.config.js` 작성(배포 담당 몫으로, `app.js`를 pm2가 관리하도록 하는 설정) → 별도 브랜치로 작업해서 PR·머지

### 4) 실제 배포 실행

- EC2에 레포를 `git clone`하고 `develop` 브랜치로 전환
- EC2 안에서 `.env` 파일을 직접 생성, `SESSION_SECRET`은 랜덤 문자열로 생성
- `npm install` → `pm2 start ecosystem.config.js` → `pm2 status`로 정상 기동 확인

### 5) 배포 확인 중 발견한 문제 대응

- 브라우저로 공인 IP 접속했을 때 "상품목록을 불러오는데 실패했습니다" 에러 확인
- `pm2 logs`로 실제 에러(`no such table`)를 확인해서, 서버 코드 문제가 아니라 DB 테이블 자체가 없다는 걸 원인으로 좁힘 → DB 담당에게 진행 상황 확인 요청

### 6) 안정성 작업

- `pm2 save` + `pm2 startup`으로 EC2 재부팅 시에도 서버가 자동으로 살아나도록 설정

### 7) 재배포 자동화

- `deploy.sh` 작성 — `git pull` + `npm install` + `pm2 restart`를 한 번에 실행
- 리뷰 반영: `set -e` 추가로 중간 실패 시 즉시 중단되도록 수정 (옛 코드로 잘못 재시작되는 문제 방지)
- 팀에서 "최종 배포는 main 브랜치만 사용"하기로 결정 → `deploy.sh`에 `git switch main` 추가, main이 develop보다 15개 커밋 뒤처져 있던 걸 먼저 확인하고 동기화 후 적용

### 8) 도메인 연결과 HTTPS 적용

- 가비아에서 구매한 `iksan.store` 도메인 네임서버를 Cloudflare로 전환
- Cloudflare API로 A 레코드 등록 (`iksan.store`, `www.iksan.store` → EC2 IP)
- DNS-01 방식(certbot + Cloudflare 플러그인)으로 SSL 인증서 발급 — 웹서버 설정 전에도 발급 가능한 방식이라 Nginx보다 먼저 진행
- Nginx 설치, 리버스 프록시 설정(80→443 리다이렉트, 443→3000 프록시)
- 발급·설정 도중 SSH가 여러 번 끊겨서, `nohup`으로 EC2 안에서 백그라운드 실행시켜 연결이 끊겨도 작업이 계속되도록 처리

### 9) 문서화로 마무리

- `README.md`에 접속·배포·`.env`·pm2·`deploy.sh`·도메인 연결까지 전체 절차를 팀원 누구나 따라할 수 있게 기록
- `docs/Cloud/DEVLOG.md`에 날짜별 작업 내용을 기록
- 이 인수인계 문서 작성

---

## 2. 전체 작업 순서 요약 (한눈에 보기)

1. GitHub 레포 정리 — `.gitignore`, `.env.example` 작성
2. AWS EC2 인스턴스 생성, 보안그룹 설정, 스왑 메모리 추가
3. EC2 안에 MySQL 8, Node.js, pm2 설치
4. `ecosystem.config.js` 작성 (pm2 실행 설정)
5. EC2에 레포 clone → `.env` 생성 → `npm install` → `pm2 start`
6. 배포 확인 중 DB 스키마 문제 발견·전달
7. `pm2 startup`/`save`로 재부팅 자동화
8. `deploy.sh` 작성 및 `set -e` 보완, `main` 브랜치 기준으로 전환
9. 도메인(`iksan.store`) 연결, SSL 인증서 발급, Nginx 리버스 프록시 설정
10. README·DEVLOG 문서화

---

## 3. 겪었던 문제와 해결

### 문제 1 — `.env`가 이미 git에 커밋되어 있었음

- **증상**: `.gitignore`가 비어있는 상태에서 `.env`가 이미 git 추적 중이었음
- **원인**: 레포 초기 스캐폴딩 때 `.gitignore` 설정 없이 전체 폴더를 커밋해버림
- **해결**: `.gitignore` 작성 후 `git rm --cached .env`로 추적만 해제(로컬 파일은 유지)
- **배운 점**: 레포를 처음 만들 때 `.gitignore`부터 세팅하지 않으면, 나중에 되돌리는 추가 작업이 필요해짐

### 문제 2 — SSH 연결이 반복적으로 끊김

- **증상**: Node 설치, certbot 실행 등 도중 `client_loop: send disconnect: Connection reset by peer` 반복 발생
- **원인**: 프리티어 인스턴스 메모리 부족(911MB 중 여유 79MB, 스왑 없음)
- **해결**: 스왑 메모리 1GB 추가. 그래도 끊기는 작업은 `nohup`으로 EC2 안에서 백그라운드 실행시켜, 연결이 끊겨도 작업 자체는 계속되게 처리
- **배운 점**: 프리티어에서는 연결 끊김을 전제로 작업 방식을 짜야 함 — 중요한 장시간 작업은 처음부터 `nohup`으로 돌리는 게 안전

### 문제 3 — 배포 후 "상품목록을 불러오는데 실패했습니다"

- **증상**: pm2로 서버는 정상 기동됐는데, 브라우저에서 상품 목록이 안 뜸
- **원인**: `pm2 logs`로 확인해보니 `no such table` — `db/schema.sql`이 빈 파일이라 DB에 테이블 자체가 없었음
- **해결**: DB 담당에게 진행 상황 확인 요청. 서버 코드가 완성돼도 DB 스키마가 없으면 동작 안 함을 확인
- **배운 점**: "배포됐다"와 "기능이 동작한다"는 다른 문제. `pm2 status`만으로 안심하지 말고 실제 API 호출 결과(`pm2 logs`)까지 확인해야 함

### 문제 4 — `main`과 `develop`이 어긋나 있었음

- **증상**: 팀 결정으로 "최종 배포는 main만" 사용하기로 했는데, `deploy.sh`를 바로 `main` 기준으로 바꾸려 하니 문제 발견
- **원인**: `main`이 `develop`보다 15개 커밋 뒤처져 있어서(로그인·회원가입 FE 등 최신 기능 다수 누락), 그 상태로 바로 전환하면 배포 사이트가 오히려 기능이 빠진 옛날 버전으로 후퇴할 뻔함
- **해결**: `develop → main` 동기화 PR을 먼저 merge해서 main을 최신화한 뒤 `deploy.sh` 변경사항 적용
- **배운 점**: 브랜치 전략이 바뀌면 "파일 수정"과 "실제 적용"을 분리해서 생각해야 함 — 전제 조건(브랜치 동기화)을 안 챙기면 오히려 배포가 후퇴할 수 있음

### 문제 5 — 도메인 네임서버 전환 직후 일부 네트워크에서 접속 불가

- **증상**: 본인 컴퓨터에서는 `https://iksan.store` 접속되는데, 같은 네트워크의 다른 사람은 `DNS_PROBE_FINISHED_NXDOMAIN` 에러
- **원인**: 네임서버를 가비아 → Cloudflare로 바꾼 직후라, 접속하는 네트워크(특히 학교망처럼 자체 DNS 서버를 쓰는 곳)가 아직 옛 정보를 캐싱하고 있었음. 개인 핫스팟(통신사 DNS)에서는 이미 정상 반영되어 접속됨
- **해결**: 서버 설정 문제가 아니라 DNS 전파 지연임을 확인 — 시간이 지나면 자동 해결되며, 급하면 DNS 서버를 수동으로 `1.1.1.1`/`8.8.8.8`로 바꿔서 우회 확인 가능
- **배운 점**: 도메인·DNS 관련 문제는 "내 컴퓨터에서 되니까 끝"이 아니라, 네트워크마다 전파 속도가 다르다는 걸 감안하고 판단해야 함. 성급하게 서버 설정을 다시 건드리지 않은 게 다행이었음

### 문제 6 — 3306 포트를 `0.0.0.0/0`으로 연 것이 위험해 보였음

- **증상**: 처음엔 MySQL 포트를 전 세계에 열어둔 게 보안 문제라고 판단해 닫으려 함
- **원인**: 사실은 팀 설계상 의도된 것 — DB 담당이 본인 로컬 컴퓨터에서 EC2의 MySQL로 직접 원격 접속해 스키마를 적용해야 하는 구조였음
- **해결**: 팀 가이드 문서를 재확인하고 오해를 정정
- **배운 점**: 보안 원칙이 항상 정답은 아니고, 팀의 실제 협업 구조를 먼저 파악한 뒤 판단해야 함

---

## 4. 앞으로 할 사람이 알아두면 좋은 것

- **EC2 재부팅/중지 시**: `pm2 startup` + `pm2 save`를 미리 해두면 재부팅돼도 서버가 자동으로 살아남음
- **퍼블릭 IP는 "중지 후 시작" 시 바뀔 수 있음**(재부팅은 유지) — Elastic IP로 고정해두는 걸 권장
- **`git pull`만으로는 DB에 반영 안 됨** — `db/schema.sql`, `db/seed.sql`은 직접 `mysql -h <IP> ... < 파일`로 실행해야 함
- **SQL 실행은 EC2 접속 없이도 가능** — 3306이 열려있어서 로컬에서 `-h <EC2 IP>`로 원격 실행 가능
- **DNS-01 방식 SSL 발급은 웹서버 없이도 가능** — Nginx 설정보다 인증서 발급을 먼저 해도 됨
- **인증서는 자동 갱신되지만 Nginx는 자동으로 재로드 안 됨** — 갱신 후 `reload` 필요, `--deploy-hook` 자동화 추천
- **메모리 부족 인스턴스에서는 장시간 작업을 `nohup`으로 돌리는 습관**을 들이면 SSH 끊김에 영향을 덜 받음
- **커밋 컨벤션**: `종류: 제목`(`chore:`, `docs:`, `fix:` 등) — 안 지키면 나중에 다시 고쳐야 함(경험담)

---

## 5. 느낀 점

- 배포는 "설정 한 번 하고 끝"이 아니라, 다른 역할(BE·DB)의 진행 상황과 팀의 의사결정(브랜치 전략 변경 등)에 따라 계속 재확인하고 조정해야 하는 작업이라는 걸 체감함
- 에러 메시지(`no such table`, `Connection reset by peer`, `DNS_PROBE_FINISHED_NXDOMAIN` 등)를 정확히 읽고 원인을 좁혀가는 게 결국 가장 빠른 해결법이었음 — 막연히 재설치·재설정부터 하지 않아서 시간을 아낌
- "파일을 수정하는 것"과 "실제로 적용하는 것"을 분리해서 생각하는 습관이 중요했음 — `main` 브랜치 전환 때 이걸 안 챙겼으면 배포가 후퇴할 뻔함
- 인프라 이슈(메모리 부족, DNS 전파 지연)는 코드 문제가 아니어서 처음엔 당황스러웠지만, 원인을 인프라 쪽으로 좁혀서 접근하니 오히려 명확하게 해결할 수 있었음
- 팀 문서·팀 결정을 먼저 확인하고 판단하는 습관이 중요함 — 보안그룹 포트 건을 지레짐작으로 처리했으면 팀 워크플로우 자체를 깨뜨릴 뻔함

---

# GPG 키 등록 → 공식 저장소 추가 → 설치
## 1. Docker 설치 (EC2)
```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [...] https://download.docker.com/linux/ubuntu ..." | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

## 2. Dockerfile 작성
```bash
FROM node:24
WORKDIR /app
COPY package*.json ./
RUN npm install --omit=dev
COPY . .
EXPOSE 3000
CMD ["node", "app.js"]
```
package.json 먼저 복사 → npm install 레이어 캐싱, 코드만 바뀌면 재빌드 빨라짐

## 3. Nginx 설정 레포화
EC2의 /etc/nginx/sites-available/iksan.store → nginx/iksan.store.conf로 git 편입
```bash
- proxy_pass http://localhost:3000/;
+ proxy_pass http://app:3000/;
```
## 4. docker-compose.yml 작성
```bash
services:
  app:
    build: .
    env_file: [.env]
    restart: unless-stopped
    extra_hosts: ["host.docker.internal:host-gateway"]
  nginx:
    image: nginx:latest
    ports: ["80:80", "443:443"]
    volumes:
      - ./nginx/iksan.store.conf:/etc/nginx/conf.d/default.conf:ro
      - /etc/letsencrypt:/etc/letsencrypt:ro
    depends_on: [app]
```
.env의 DB_HOST를 host.docker.internal로 변경

## 5. 단계별 검증
### app만 먼저 (포트 미노출, 컨테이너 내부에서 curl로 확인)
```bash
docker compose up -d --build app
```

### nginx는 임시 포트로 (라이브 사이트 안 건드림)
```bash
docker run -d -p 8080:80 -p 8443:443 ... nginx:latest
```
둘 다 정상 확인 후 실전환 진행

## 6. 실제 전환
```bash
sudo systemctl stop nginx && sudo systemctl disable nginx
docker compose up -d --build
pm2 stop wku-2026-2-kakao-shop && pm2 save
```

## 7. 인증서 갱신 훅 조정
/etc/letsencrypt/renewal/iksan.store.conf에 추가:
```bash
renew_hook = docker exec wku-2026-2-kakao-shop-nginx-1 nginx -s reload
```
## 8. CI/CD 적용
### deploy.sh
```bash
- docker compose up -d --build
+ docker compose pull
+ docker compose up -d
```
### docker-compose.yml
```bash
- build: .
+ image: ghcr.io/adapterz/wku-2026-2-kakao-shop:latest
```
.github/workflows/deploy.yml 작성 → main push 시 빌드+ghcr.io 업로드+EC2 SSH 자동배포

## 겪은 문제 & 해결

| 문제 | 해결 |
| --- | --- |
| workflow 파일 push 거부 | 토큰에 workflow 권한 추가 |
| docker pull unauthorized | sudo usermod -aG docker ubuntu (root/ubuntu 자격증명 불일치 해결) |
| 자동배포 반복 실패(local changes 충돌) | deploy.sh 실행권한을 git에 커밋 |

## 최종 구조
main push → GitHub Actions(빌드+ghcr.io 업로드) → EC2 SSH 자동 접속 → deploy.sh(pull+재시작)

## 결과
수동 SSH 배포 → **main 머지만으로 자동 배포** 완성

---

# iwinv 인프라 마이그레이션 & CI/CD 구축 정리

## 1. iwinv로 옮긴이유

기존에는 AWS EC2 **한 대** 안에 nginx 컨테이너, app 컨테이너(FE+BE 통합), MySQL(네이티브)이 전부 같이 돌아가고 있었습니다. 이번에 **iwinv(국내 VPS 호스팅) 서버 4대**로 분리해서, 보안과 역할 분리를 강화했습니다.

## 2. 서버 4대 구성

```
사용자 브라우저
      │  https://iksan.store
      ▼
[Nginx 서버] 49.247.137.232 (공인 IP, 유일한 외부 진입점)
      ├─ /api/*  → [BE 서버] 10.101.2.179:4000 (사설 IP)
      └─ 그 외    → [FE 서버] 10.101.2.77:3000 (사설 IP)
                          │
                    [DB 서버] 10.101.3.6:3306 (사설 IP, BE에서만 접근 가능)
```

- **Nginx**: 유일하게 공인 IP를 가진 서버. SSL 인증서 보관, 도메인 라우팅 담당
- **FE / BE / DB**: 전부 사설 IP만 가짐. 외부망에서 직접 접근 불가능

## 3. 접속 보안

### SSH 키 인증
- 비밀번호 로그인은 4대 전부 차단(`PasswordAuthentication no`)
- 개인 키는 4대 전체에 등록, CI/CD 전용 키는 Nginx/FE/BE 3대에 등록
- `~/.ssh/config`에 `nginx`/`fe`/`be`/`db` 별칭 + ProxyJump 설정 → `ssh db` 한 번이면 nginx→be→db 자동 경유
- 팀원이 특정 서버까지 SSH로 도달하려면 **경로상의 모든 서버에 그 사람 공개키가 등록**되어 있어야 함

### UFW 방화벽
- 원칙: 연결을 먼저 시작하는 쪽(경유지 서버)의 **아웃바운드**에 목적지를 열어줘야 함
- DB는 BE 사설 IP에서 오는 연결만 인바운드 허용, 그 외 전부 차단

### DNS
- Cloudflare에서 `iksan.store`/`www.iksan.store` A레코드를 Nginx 공인 IP(`49.247.137.232`)로 연결
- 반드시 **DNS only(회색 구름)**로 설정 — Proxied(주황 구름)로 두면 Cloudflare가 SSL을 대신 종료하려 해서 인증서 구조와 어긋남

## 4. 레포 구조 및 배포 파일

FE/BE는 별도 GitHub 레포(`wku-iksan-store-FE`, `wku-iksan-store-BE`)로 분리되어 있고, 배포 관련 인프라(Nginx 설정 포함)는 **BE 레포의 `infra/` 폴더**에 흡수되어 있습니다.

### 레포별 배포 파일

| 파일 | 역할 | 비고 |
|---|---|---|
| `Dockerfile` | 이미지 빌드 설계도 | BE는 `node:24`(bcrypt 네이티브 컴파일 때문), FE는 `node:24-alpine`(경량) |
| `docker-compose.yml` | 해당 서버에서 컨테이너 실행 설정 | FE/BE 각자 자기 서비스만 정의 |
| `deploy.sh` | 서버에서 재배포 시 실행하는 스크립트 | `git pull → docker compose pull → up -d` |
| `infra/nginx/docker-compose.yml`, `iksan.store.conf` | Nginx 전용 배포 파일(BE 레포 안) | Nginx는 이미지 빌드 없이 공식 `nginx:latest` 사용 |
| `.env` (git 미포함, 서버에서 직접 생성) | BE만 필요 (`DB_HOST`, `PORT` 등) | FE는 민감정보 없어서 `docker-compose.yml`에 직접 명시 |

### 포트 정리

| 서버 | 포트 | 비고 |
|---|---|---|
| FE | 3000 (배포), 8080 (로컬 개발 기본값) | 로컬에서 BE(3000)와 충돌 방지, 배포 이미지는 `Dockerfile`의 `ENV PORT=3000`으로 고정 |
| BE | 4000 (배포), 3000 (로컬 개발 기본값) | `.env`의 `PORT`로 배포 값 지정 |

## 5. CI/CD (GitHub Actions)

### 흐름

```
develop → main PR merge
      ↓ (push 이벤트 트리거)
GitHub Actions
      ├─ 이미지 빌드 → Docker Hub 푸시
      └─ Nginx 경유(SSH ProxyJump)해서 FE/BE 서버에 접속 → deploy.sh 실행
```

- **레지스트리**: Docker Hub (`biohyeok` 계정) 사용
- **Nginx 설정 배포**: BE 레포의 `infra/nginx/**` 경로가 바뀐 커밋에서만 별도 워크플로우(`deploy-nginx.yml`) 트리거 → scp로 설정 전송 → `nginx -t` 통과해야만 `nginx -s reload` 실행
- **BE/FE는 사설 IP라 GitHub Actions 러너가 직접 SSH 불가** → `appleboy/ssh-action`의 `proxy_host`(Nginx 경유) 옵션으로 우회

### GitHub Secrets (FE·BE 레포 각각 등록 필요)

`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`, `NGINX_HOST`, `NGINX_USER`, `CICD_SSH_KEY`(5개는 FE·BE 공통 값) + `BE_HOST`/`BE_USER`(BE만) 또는 `FE_HOST`/`FE_USER`(FE만)

## 6. 겪었던 문제와 해결

| 문제 | 원인 | 해결 |
|---|---|---|
| `deploy.sh: Permission denied` | Windows에서 파일을 만들어 커밋하면 실행권한(755)이 안 붙음 | `git update-index --chmod=+x deploy.sh`로 실행권한을 git에 직접 커밋 |
| 컨테이너 포트는 열려있는데 curl 응답이 영원히 없음 | UFW `deny (routed)` 기본값 + 도커 브리지 인터페이스 아웃바운드 미허용 | `DEFAULT_FORWARD_POLICY`를 `ACCEPT`로 변경 + `sudo ufw allow in/out on br-xxxxxxxx` |
| SSH 접속 갑자기 끊김 (UFW 켠 직후) | 경유지 서버(Nginx)의 아웃바운드에 목적지 포트를 안 열어둠 | Nginx에 FE/BE로 나가는 22·3000/4000 아웃바운드 규칙 추가 |
| 로컬 개발 시 DB 연결 타임아웃 | `.env`가 예전 AWS 서버 또는 새 DB 서버(사설 IP)를 가리킴 | 로컬은 각자 컴퓨터에 MySQL 설치 + `db/schema.sql`/`seed.sql` 적용 |
| Cloudflare Proxied 모드로 인한 인증서 이슈 가능성 | A레코드가 기본값(Proxied)으로 저장됨 | DNS only(회색 구름)로 변경 |

## 7. 현재 상태

`https://iksan.store` 실제 도메인 기준으로 FE 화면·BE API(DB 연동 포함)까지 전부 정상 동작 확인 완료. `main`에 merge되면 자동으로 빌드·배포되는 CI/CD 파이프라인도 검증 완료된 상태입니다.

---

# 서버 보안 강화 작업 정리 — Tailscale SSH 격리 & Portainer/Private Registry

## 1. Tailscale로 SSH 접속 격리

### 배경 및 목표

기존에는 Nginx 서버(유일하게 공인 IP를 가진 서버)를 경유하면 FE/BE/DB까지 SSH로 도달할 수 있는 경로가 있었습니다. Nginx가 뚫리면 그 경로를 타고 다른 서버까지 위험해질 수 있어서, FE/BE/DB의 SSH를 VPN(Tailscale)에 연결된 상태에서만 가능하도록 격리했습니다. Nginx는 웹 트래픽의 유일한 진입점 역할을 계속해야 하므로 SSH는 기존 방식(공인 IP + 키 인증) 그대로 유지했습니다.

### 적용 내용

**서버별 SSH 접속 방식**

| 서버 | 접속 방식 |
|---|---|
| Nginx | 변경 없음 (공인 IP + 키 인증) |
| FE, BE | Tailscale 연결 시에만 SSH 가능 |
| DB | Tailscale 연결 시에만 SSH 가능 |


**진행 단계**

1. FE/BE/DB 서버에 Tailscale 설치, 팀 계정으로 연결
2. 각 서버 UFW에 `tailscale0` 인터페이스로 들어오는 22번 포트 허용 규칙 추가
3. Tailscale IP로 접속 성공 확인
4. 기존 "Nginx발 22번" 허용 규칙 삭제 (DB는 즉시 삭제, FE/BE는 CI/CD 워크플로우 전환 후 삭제)

**CI/CD(GitHub Actions) 워크플로우 변경**

기존에는 GitHub Actions가 Nginx를 경유(`proxy_host`)해서 FE/BE에 SSH로 배포했는데, Tailscale 도입 후에는 GitHub 러너 자체를 tailnet에 합류시켜 직접 연결하도록 변경했습니다.

```yaml
deploy:
  needs: build-and-push
  runs-on: ubuntu-latest
  steps:
    - name: Tailscale 연결
      uses: tailscale/github-action@v2
      with:
        authkey: ${{ secrets.TS_AUTHKEY }}

    - name: BE 서버에 SSH 접속해 재배포
      uses: appleboy/ssh-action@v1
      with:
        host: ${{ secrets.BE_HOST }}
        username: ${{ secrets.BE_USER }}
        key: ${{ secrets.CICD_SSH_KEY }}
        script: |
          cd ~/wku-iksan-store-BE
          ./deploy.sh
```

바뀐 점:
- `tailscale/github-action@v2` 스텝 신규 추가 (SSH 스텝보다 먼저 실행)
- `proxy_host`, `proxy_username`, `proxy_key` 삭제 (Tailscale은 메쉬 네트워크라 Nginx 경유 불필요)
- `BE_HOST`/`FE_HOST` Secret 값을 사설 IP → Tailscale IP로 교체

**주의했던 부분**: 워크플로우 코드 변경과 Secret 값(IP) 변경은 반드시 같은 시점에 함께 적용해야 합니다. 한쪽만 먼저 바뀌면 그 사이에 배포가 깨집니다.

### 팀원이 알아야 할 것

DB(또는 FE/BE)에 개인적으로 SSH 접속해야 하는 경우:

1. Tailscale 설치 (tailscale.com/download)
2. 팀 계정으로 로그인
3. 접속 방식 변경
   ```bash
   # 기존 (더 이상 안 됨)
   ssh db

   # 앞으로
   ssh -i 키파일경로 ubuntu@100.100.1.1
   ```

실제 서비스(`https://iksan.store`)와 자동배포는 이 작업으로 영향받지 않습니다.

---

## 2. Portainer + Private Docker Registry 도입

### 배경 및 목표

기존에는 Docker Hub(공개 계정)에 이미지를 올리고 받아왔는데, 이를 자체 호스팅 Private Registry(`registry.iksan.store`)로 대체하고, Portainer로 컨테이너를 GUI에서 관리할 수 있게 했습니다.

### 구성

```
GitHub Actions
      │  이미지 빌드 → registry.iksan.store로 push
      ▼
[Nginx 서버]
      ├─ Portainer (9443, Tailscale 전용)
      └─ registry:2 컨테이너 (5000번, Nginx가 /v2/ 경로로 리버스 프록시)
              │
      FE/BE 서버가 배포 시 registry.iksan.store에서 pull
```

- Portainer는 `https://<Nginx Tailscale IP>:9443`으로 접속, 관리자 계정으로 로그인
- Portainer는 자신이 설치된 서버(Nginx)의 컨테이너만 보여줍니다. FE/BE는 별도의 Docker 데몬이라 이 화면에 안 나타납니다 (여러 서버를 한 화면에서 보려면 Agent 설치가 추가로 필요하지만, 지금은 Registry 관리가 목적이라 하지 않았습니다)

### 겪은 문제와 해결

Registry로 이미지를 push하는 과정에서 `unknown blob` 에러로 여러 차례 실패했고, 원인이 두 가지였습니다.

| 문제 | 원인 | 해결 |
|---|---|---|
| 이미지 업로드가 중간에 끊김 | nginx가 registry로 보내는 연결이 기본값 HTTP/1.0이라, Docker의 분할 업로드(chunked)를 처리 못 함 | `location /v2/`에 `proxy_http_version 1.1;` 추가 |
| 설정을 고쳤는데도 반영이 안 됨 | nginx 설정 파일이 컨테이너에 bind mount로 연결되어 있어서, 파일을 고치고 `nginx -s reload`만 하면 컨테이너가 여전히 옛날 파일을 붙잡고 있는 경우가 있음 | `docker compose down && up -d`로 완전히 재생성 후, `docker exec nginx nginx -T`로 실제 적용된 설정을 확인 |
| 업로드가 마지막 단계에서 계속 실패 | registry가 자신이 HTTPS 뒤에 있다는 걸 몰라서, 업로드 이어가기 주소를 `http://`로 잘못 생성 → nginx가 그 요청을 HTTPS로 리다이렉트(301)하는데 업로드 요청은 리다이렉트를 안 따라가서 조용히 실패 | `proxy_set_header X-Forwarded-Proto $scheme;`, `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;` 추가 |

**참고**: 두 번째 문제(bind mount 미반영)는 이전에도 겪었던 패턴입니다. 앞으로 nginx 설정을 고칠 때는 `reload`만으로 끝내지 말고, 반드시 `nginx -T`로 실제 반영 여부까지 확인하는 것을 권장합니다.

### 결과

`registry.iksan.store`로 이미지 push·pull이 정상 동작하는 것까지 확인했고, BE/FE의 `deploy.yml`·`docker-compose.yml`도 전부 이 레지스트리 기준으로 전환 완료되어 Docker Hub는 더 이상 사용하지 않습니다.