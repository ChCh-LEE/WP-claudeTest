# WordPress 개발환경

Docker를 사용한 WordPress 로컬 개발환경입니다.

## 구성 요소

- **WordPress**: 최신 버전
- **MySQL 8.0**: 데이터베이스
- **phpMyAdmin**: 데이터베이스 관리 도구

## 사전 요구사항

### Docker 설치

#### Windows
1. [Docker Desktop for Windows](https://docs.docker.com/desktop/install/windows-install/) 다운로드 및 설치
2. 설치 후 재부팅
3. Docker Desktop 실행

#### macOS
1. [Docker Desktop for Mac](https://docs.docker.com/desktop/install/mac-install/) 다운로드 및 설치
2. Docker Desktop 실행

#### Linux (Ubuntu/Debian)
```bash
# Docker 설치
sudo apt-get update
sudo apt-get install -y docker.io docker-compose

# Docker 서비스 시작
sudo systemctl start docker
sudo systemctl enable docker

# 현재 사용자를 docker 그룹에 추가 (sudo 없이 docker 명령 사용)
sudo usermod -aG docker $USER

# 재로그인 또는 다음 명령 실행
newgrp docker
```

## 설치 및 실행

### 1. 저장소 클론
```bash
git clone <repository-url>
cd WP-claudeTest
```

### 2. 환경 변수 설정
`.env` 파일이 이미 생성되어 있습니다. 필요시 수정하세요:

```bash
# .env 파일 수정 (선택사항)
nano .env
```

**기본 설정:**
- WordPress: http://localhost:8000
- phpMyAdmin: http://localhost:8080
- MySQL 데이터베이스: `wordpress`
- MySQL 사용자: `wpuser`

### 3. Docker 컨테이너 실행
```bash
# 컨테이너 빌드 및 시작 (백그라운드)
docker-compose up -d

# 로그 확인
docker-compose logs -f
```

### 4. WordPress 설치
1. 브라우저에서 http://localhost:8000 접속
2. WordPress 설치 마법사 진행:
   - 사이트 제목 입력
   - 관리자 사용자명 입력
   - 관리자 비밀번호 입력
   - 관리자 이메일 입력
   - "WordPress 설치" 클릭

### 5. 로그인
- **WordPress 관리자**: http://localhost:8000/wp-admin
- **phpMyAdmin**: http://localhost:8080
  - 사용자: `root`
  - 비밀번호: `.env` 파일의 `MYSQL_ROOT_PASSWORD` 값

## 유용한 명령어

### 컨테이너 상태 확인
```bash
docker-compose ps
```

### 컨테이너 중지
```bash
docker-compose stop
```

### 컨테이너 시작
```bash
docker-compose start
```

### 컨테이너 재시작
```bash
docker-compose restart
```

### 컨테이너 중지 및 제거
```bash
docker-compose down
```

### 컨테이너 및 볼륨 모두 제거 (데이터 초기화)
```bash
docker-compose down -v
```

### 로그 확인
```bash
# 모든 서비스 로그
docker-compose logs -f

# 특정 서비스 로그
docker-compose logs -f wordpress
docker-compose logs -f db
```

### WordPress 컨테이너 접속
```bash
docker-compose exec wordpress bash
```

### MySQL 컨테이너 접속
```bash
docker-compose exec db bash
```

## 디렉토리 구조

```
.
├── docker-compose.yml      # Docker Compose 설정
├── .env                     # 환경 변수 (Git에서 제외됨)
├── .env.example            # 환경 변수 예시
├── .gitignore              # Git 제외 파일 목록
├── README.md               # 이 파일
├── wordpress/              # WordPress 파일 (자동 생성)
└── wp-content/             # WordPress 콘텐츠 (자동 생성)
```

## 테마 및 플러그인 개발

### 테마 개발
테마 파일은 `./wp-content/themes/` 디렉토리에 저장됩니다.

```bash
# 새 테마 디렉토리 생성
mkdir -p wp-content/themes/my-theme
```

### 플러그인 개발
플러그인 파일은 `./wp-content/plugins/` 디렉토리에 저장됩니다.

```bash
# 새 플러그인 디렉토리 생성
mkdir -p wp-content/plugins/my-plugin
```

## 데이터베이스 백업

### 백업 생성
```bash
docker-compose exec db mysqldump -u root -p wordpress > backup.sql
# 비밀번호 입력: .env 파일의 MYSQL_ROOT_PASSWORD 값
```

### 백업 복원
```bash
docker-compose exec -T db mysql -u root -p wordpress < backup.sql
# 비밀번호 입력: .env 파일의 MYSQL_ROOT_PASSWORD 값
```

## 문제 해결

### 포트 충돌
다른 애플리케이션이 8000 또는 8080 포트를 사용 중이라면 `.env` 파일에서 포트 변경:

```env
WORDPRESS_PORT=8001
PHPMYADMIN_PORT=8081
```

변경 후 컨테이너 재시작:
```bash
docker-compose down
docker-compose up -d
```

### 권한 문제
Linux에서 파일 권한 문제가 발생하면:

```bash
sudo chown -R $USER:$USER wordpress/ wp-content/
```

### 컨테이너가 시작되지 않는 경우
```bash
# 로그 확인
docker-compose logs

# 컨테이너 완전 제거 후 재시작
docker-compose down -v
docker-compose up -d
```

## 보안 주의사항

- **프로덕션 환경**에서는 `.env` 파일의 비밀번호를 반드시 변경하세요
- `.env` 파일은 절대 Git에 커밋하지 마세요 (이미 `.gitignore`에 추가됨)
- WordPress 관리자 계정은 강력한 비밀번호를 사용하세요

## 라이센스

이 프로젝트는 개발 및 학습 목적으로 자유롭게 사용할 수 있습니다.
