# OOT (Outfit of Today) Wiki

## 📋 목차

### 1. [프로젝트 개요](#프로젝트-개요)
### 2. [팀 구성](#팀-구성)
### 3. [기술 스택](#기술-스택)
### 4. [아키텍처](#아키텍처)
### 5. [개발 가이드](Development-Guide)
### 6. [인프라 & 배포](Infrastructure-and-Deployment)
### 7. [API 문서](API-Documentation)
### 8. [트러블슈팅](Troubleshooting)

---

## 프로젝트 개요

**OOT**는 의류 기반 중고 거래 플랫폼과 디지털 옷장 관리 서비스를 결합한 풀스택 웹 애플리케이션입니다.

### 주요 기능
- 👔 **디지털 옷장 관리**: 개인 옷장을 디지털로 관리
- 🛒 **중고 거래**: 의류 중고 거래 플랫폼
- 📊 **대시보드**: 옷장 통계 및 추천 기능
- 🔐 **소셜 로그인**: 카카오, 네이버 로그인 지원

### 개발 기간
- 2025.10.13 ~ 2025.11.18 (5주)

---

## 팀 구성

### Backend
- Spring Boot 기반 REST API
- AWS EC2/RDS 인프라 관리
- Redis 캐싱 전략 구현
- Spring Batch 배치 처리

### Frontend
- React 기반 SPA
- 반응형 UI/UX

---

## 기술 스택

### Backend
- **Framework**: Spring Boot 3.x
- **Language**: Java 17
- **Database**: MySQL (AWS RDS)
- **Cache**: Redis
- **Batch**: Spring Batch
- **Build Tool**: Gradle

### Infrastructure
- **Cloud**: AWS (EC2, RDS, IAM)
- **Container**: Docker
- **CI/CD**: GitHub Actions
- **Monitoring**: Grafana, K6

### Tools
- **IDE**: IntelliJ IDEA
- **VCS**: Git, GitHub
- **API Testing**: Postman, K6
- **DB Client**: DBeaver

---

## 아키텍처

### 서버 구성
```
┌─────────────────┐
│  Development    │  - Spring Boot Application
│  Server (EC2)   │  - API 서버
└────────┬────────┘
         │
         ├─────────┐
         │         │
┌────────▼──────┐  │
│   Batch       │  │
│ Server (EC2)  │  │  - Spring Batch
└────────┬──────┘  │  - 통계 집계
         │         │
         │         │
    ┌────▼─────────▼───┐
    │   MySQL (RDS)    │
    └──────────────────┘
```

### 주요 특징
- **개발/배치 서버 분리**: EC2 인스턴스 2대로 서버 역할 분리
- **RDS 공유**: 단일 MySQL RDS를 두 서버가 공유
- **Redis 캐싱**: 대시보드 성능 최적화
- **Docker 컨테이너화**: 로컬 개발 환경 통일

---

## 빠른 시작

### 로컬 개발 환경 설정
```bash
# 1. 저장소 클론
git clone https://github.com/Princess-Maker-s-OOT/OOT-Outfit-of-Today.git
cd OOT-Outfit-of-Today

# 2. Docker 컨테이너 실행
docker-compose up -d

# 3. 애플리케이션 실행
./gradlew bootRun
```

### 환경 변수 설정
```properties
# application.yml 또는 .env
SPRING_DATASOURCE_URL=jdbc:mysql://localhost:3306/oot
SPRING_DATASOURCE_USERNAME=your_username
SPRING_DATASOURCE_PASSWORD=your_password
SPRING_DATA_REDIS_HOST=localhost
SPRING_DATA_REDIS_PORT=6379
```

---

## 문서 링크

### 개발 관련
- [개발 가이드](Development-Guide) - 코딩 컨벤션, Git 워크플로우
- [API 문서](API-Documentation) - REST API 명세

### 운영 관련  
- [인프라 & 배포](Infrastructure-and-Deployment) - AWS 설정, 배포 프로세스
- [트러블슈팅](Troubleshooting) - 자주 발생하는 문제 해결

---

## 참고 자료

- [GitHub Repository](https://github.com/Princess-Maker-s-OOT/OOT-Outfit-of-Today)
- [README](https://github.com/Princess-Maker-s-OOT/OOT-Outfit-of-Today/blob/main/README.md)
- [Issues](https://github.com/Princess-Maker-s-OOT/OOT-Outfit-of-Today/issues)
- [Pull Requests](https://github.com/Princess-Maker-s-OOT/OOT-Outfit-of-Today/pulls)