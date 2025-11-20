# 개발 가이드

## 📋 목차
1. [개발 환경 설정](#개발-환경-설정)
2. [코딩 컨벤션](#코딩-컨벤션)
3. [Git 워크플로우](#git-워크플로우)
4. [로컬 개발](#로컬-개발)
5. [테스팅](#테스팅)
6. [배포 전 체크리스트](#배포-전-체크리스트)

---

## 개발 환경 설정

### 필수 도구
- Java 17+
- Docker & Docker Compose
- Git
- IntelliJ IDEA (or VS Code)
- MySQL 8.0+
- Redis 7.0+

### 초기 설정

```bash
# 1. 저장소 클론
git clone https://github.com/Princess-Maker-s-OOT/OOT-Outfit-of-Today.git
cd OOT-Outfit-of-Today

# 2. Docker 환경 설정
docker-compose up -d

# 3. IDE에서 프로젝트 열기
# - Settings > Build, Execution, Deployment > Gradle > Gradle JVM > Java 17 선택
# - Gradle sync 실행

# 4. 애플리케이션 실행
./gradlew bootRun
```

### 환경 변수 설정

`application-dev.yml` 파일 생성:
```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/oot
    username: root
    password: password
    driver-class-name: com.mysql.cj.jdbc.Driver
  
  jpa:
    hibernate:
      ddl-auto: update
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQL8Dialect
        format_sql: true
  
  data:
    redis:
      host: localhost
      port: 6379
  
  servlet:
    multipart:
      max-file-size: 50MB
      max-request-size: 50MB

logging:
  level:
    com.oot: DEBUG
    org.springframework.web: DEBUG
```

---

## 코딩 컨벤션

### Java 코드 스타일

#### 네이밍 규칙
```java
// 클래스: PascalCase
public class UserService { }

// 메서드/변수: camelCase
private String getUserName() { }
private LocalDateTime createdAt;

// 상수: UPPER_SNAKE_CASE
private static final String DEFAULT_CHARSET = "UTF-8";

// 인터페이스: I + PascalCase
public interface IUserRepository { }
```

#### 클래스 구조
```java
public class User extends BaseEntity {
    // 1. 클래스 변수 (static)
    private static final String DEFAULT_NAME = "Unknown";
    
    // 2. 인스턴스 변수 (필드)
    private String name;
    private String email;
    private UserRole role;
    
    // 3. 생성자
    public User(String name, String email) {
        this.name = name;
        this.email = email;
    }
    
    // 4. 비즈니스 메서드
    public void updateProfile(String name) {
        this.name = name;
    }
    
    // 5. Getter/Setter
    public String getName() {
        return name;
    }
    
    public void setName(String name) {
        this.name = name;
    }
    
    // 6. equals & hashCode (if needed)
    @Override
    public boolean equals(Object o) { }
    
    @Override
    public int hashCode() { }
}
```

#### 주석 규칙
```java
/**
 * 사용자 정보를 업데이트합니다.
 * 
 * @param userId 사용자 ID
 * @param userDto 업데이트할 정보
 * @return 업데이트된 사용자 정보
 * @throws UserNotFoundException 사용자를 찾을 수 없을 때
 */
public UserResponse updateUser(Long userId, UserUpdateDto userDto) {
    // 구현
}

// TODO: 추후 개선 필요
// FIXME: 버그 수정 필요
// NOTE: 중요한 정보
```

### Commit 메시지 규칙

```
[Type] Scope: Subject

Body (optional)

Footer (optional)
```

#### Type 종류
- `[feat]` - 새로운 기능
- `[fix]` - 버그 수정
- `[refactor]` - 코드 리팩토링 (기능 변화 없음)
- `[style]` - 코드 스타일 변경
- `[docs]` - 문서 수정
- `[test]` - 테스트 코드 추가/수정
- `[chore]` - 빌드 설정, 의존성 등 변경
- `[infra]` - 인프라 관련 변경

#### 예시
```
[feat] user: 사용자 프로필 업데이트 기능 추가

- 사용자 정보 수정 API 구현
- 이미지 업로드 기능 추가

Closes #123
```

---

## Git 워크플로우

### 브랜치 전략 (Git Flow)

```
main (production)
  |
  +-- release/v1.0.0
  |
 develop (staging)
  |
  +-- feature/user-profile
  |
  +-- feature/dashboard
  |
  +-- hotfix/critical-bug
```

### 작업 흐름

1. **Feature 브랜치 생성**
```bash
# develop 브랜치에서 최신 코드 받기
git checkout develop
git pull origin develop

# feature 브랜치 생성
git checkout -b feature/feature-name
```

2. **작업 진행**
```bash
# 변경사항 커밋
git add .
git commit -m "[feat] scope: description"

# 주기적으로 원격에 push
git push origin feature/feature-name
```

3. **Pull Request 생성**
- GitHub에서 PR 생성
- 제목: `[feat] scope: description`
- 설명: 변경사항 상세 설명
- Reviewers 지정

4. **코드 리뷰 및 병합**
```bash
# 리뷰 완료 후 merge (squash 권장)
git checkout develop
git pull origin develop
git merge --squash feature/feature-name
git commit -m "[feat] scope: description"
git push origin develop
```

---

## 로컬 개발

### 디렉토리 구조
```
src/
├── main/
│   ├── java/com/oot/
│   │   ├── domain/          # 비즈니스 로직
│   │   │   ├── user/
│   │   │   ├── outfit/
│   │   │   └── trade/
│   │   ├── api/             # REST API 컨트롤러
│   │   ├── service/         # 비즈니스 서비스
│   │   ├── repository/      # 데이터 접근층
│   │   ├── dto/             # 데이터 전송 객체
│   │   ├── exception/       # 커스텀 예외
│   │   ├── config/          # 설정 클래스
│   │   └── common/          # 공통 유틸
│   └── resources/
│       ├── application.yml
│       ├── application-dev.yml
│       └── db/
│           └── migration/   # Flyway 마이그레이션
└── test/
    └── java/com/oot/        # 테스트 코드
```

### 주요 파일 수정 시 확인사항

#### Entity 수정
```java
// 1. @Entity 클래스 수정
// 2. Repository 인터페이스 확인
// 3. Service 로직 확인
// 4. DTO 생성 (필요시)
// 5. 마이그레이션 스크립트 작성 (DDL 변경 시)
```

#### API 추가
```java
// 1. Controller에 @PostMapping/@GetMapping 등 추가
// 2. Service에 비즈니스 로직 구현
// 3. Repository 메서드 추가 (필요시)
// 4. DTO 생성
// 5. Exception 처리
// 6. 테스트 코드 작성
```

---

## 테스팅

### 테스트 작성 원칙

```java
@SpringBootTest
@Transactional
public class UserServiceTest {
    
    @Autowired
    private UserService userService;
    
    @Autowired
    private UserRepository userRepository;
    
    // Arrange-Act-Assert 패턴
    @Test
    @DisplayName("사용자를 이름으로 조회할 수 있다")
    public void findUserByName() {
        // Arrange
        User user = new User("John", "john@example.com");
        userRepository.save(user);
        
        // Act
        User found = userService.findByName("John");
        
        // Assert
        assertThat(found.getName()).isEqualTo("John");
    }
}
```

### 테스트 실행
```bash
# 전체 테스트 실행
./gradlew test

# 특정 테스트 클래스만 실행
./gradlew test --tests UserServiceTest

# 특정 테스트 메서드만 실행
./gradlew test --tests UserServiceTest.findUserByName

# 커버리지 리포트 생성
./gradlew test jacocoTestReport
```

---

## 배포 전 체크리스트

배포 전에 다음 항목을 확인하세요:

- [ ] 모든 테스트 통과 (`./gradlew test`)
- [ ] 코드 리뷰 완료 및 승인됨
- [ ] SonarQube 코드 품질 체크 완료
- [ ] 데이터베이스 마이그레이션 스크립트 검증
- [ ] 환경 변수 설정 확인 (.env, secrets)
- [ ] 로깅 레벨 설정 확인 (PROD에서는 INFO 이상)
- [ ] 의존성 업데이트 보안 확인
- [ ] API 명세 문서 최신화
- [ ] 성능 테스트 완료 (K6)
- [ ] 롤백 계획 수립

---

## 문제 해결

### 자주 발생하는 문제

#### Gradle 빌드 실패
```bash
# 캐시 삭제 및 재빌드
./gradlew clean build

# 의존성 문제 시
./gradlew build --refresh-dependencies
```

#### 데이터베이스 연결 오류
```bash
# Docker 컨테이너 상태 확인
docker-compose ps

# 컨테이너 로그 확인
docker-compose logs mysql
```

더 많은 트러블슈팅은 [트러블슈팅](Troubleshooting) 페이지를 참고하세요.

---

## 참고 자료

- [Spring Boot 공식 문서](https://spring.io/projects/spring-boot)
- [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)
- [Git 브랜치 전략](https://nvie.com/posts/a-successful-git-branching-model/)