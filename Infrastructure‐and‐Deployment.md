# 인프라 & 배포

## 📋 목차
1. [서버 아키텍처](#서버-아키텍처)
2. [AWS 인프라 설정](#aws-인프라-설정)
3. [데이터베이스 마이그레이션](#데이터베이스-마이그레이션)
4. [CI/CD 파이프라인](#cicd-파이프라인)
5. [배포 프로세스](#배포-프로세스)

---

## 서버 아키텍처

### 초기 설정

Development 서버와 Batch 서버는 각각 **EC2 t3.medium** 인스턴스로 구성되어 있습니다.

```
Dev Server (EC2)      Batch Server (EC2)
   |                       |
   +-------+--------+-------+
           |
        RDS MySQL (db.t3.small)
        Redis (cache.t3.micro)
```

---

## AWS 인프라 설정

### EC2 인스턴스
- **AMI**: Ubuntu 22.04 LTS
- **타입**: t3.medium
- **스토리지**: 50GB (GP3 SSD)
- **보안 그룹**: 80, 443, 8080 인바운드

### RDS MySQL
- **버전**: MySQL 8.0
- **클래스**: db.t3.small
- **스토리지**: 100GB (GP3)
- **문자셋**: utf8mb4

### ElastiCache Redis
- **버전**: Redis 7.0
- **노드 유형**: cache.t3.micro
- **클러스터 모드**: 비활성

---

## 데이터베이스 마이그레이션

### Flyway 설정
마이그레이션 스크립트는 `src/main/resources/db/migration/` 디렉토리에 저장합니다.

**네이밍 규칙**: `V{version}__{description}.sql`

---

## CI/CD 파이프라인

GitHub Actions를 활용한 자동 배포 프로세스:

1. **Pull Request** - 코드 리뷰
2. **Merge to Main** - 자동 테스트
3. **Build** - Docker 이미지 생성
4. **Deploy** - AWS 배포

---

## 배포 프로세스

1. 모든 테스트 통과 확인
2. 배포 전 체크리스트 검증
3. Blue-Green 배포 또는 롤링 배포
4. 모니터링 대시보드 확인 (Grafana)
5. 문제 발생 시 롤백 계획 실행