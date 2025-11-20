# 트러블슈팅

## 로컬 개발 문제

### Gradle 빌드 실패

남기: ./gradlew clean build

따른 단계: 남는 데이터 세트 제거 (

### Java 버전 불일치

문제: JDK 17+ 묨융

해결: IntelliJ Settings > Build > Gradle > Java 17

### MySQL 연결 실패

남기: docker-compose ps

```
docker-compose logs mysql
docker-compose down
docker-compose up -d
```

### Redis 연결 단즈

```bash
redis-cli ping
telnet localhost 6379
```

---

## 데이터베이스 문제

### 마이그레이션 조회

남기: src/main/resources/db/migration/

**팕완: V{version}__{description}.sql

### DB 리셋

남기: 
- spring.jpa.hibernate.ddl-auto=create-drop
- truncate table users/outfits/trades

---

## 디버깅

1. IDE 디버그 모드 실시
2. Breakpoint 설정 진도
3. Step Over/Into
4. DEBUG 로그 동재 (
logging.level.com.oot=DEBUG

---

## 메모리 문제

- OOM: -Xmx 낮추기
- 데이터 동놶: 캐시 제거

---

## 참고 도구

Gradle, Docker, Spring Boot 공식 문서 결롐