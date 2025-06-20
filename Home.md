
# Pipely Wiki

이 Wiki는 팀원들이 참고할 코딩 컨벤션, 스택 결정 사항, 협업 규칙 등을 정리해 둔 공간입니다.
프로젝트 초기 설정 시점에 합의된 내용과, 이후 보완/업데이트된 사항을 기록해주세요.

- [백엔드 스택](#백엔드-스택)
- [프론트엔드 스택](#프론트엔드-스택)
- [Git 워크플로우](#git-워크플로우)
- [CI/CD 구성](#cicd-구성)
- [아키텍처](#아키텍처)

---

## 백엔드 스택

### 1. 사용 언어 및 런타임
- **Java 버전**: Java 17 (LTS)
  - 개발/CI/배포 환경 모두 동일하게 Java 17 사용

### 2. 빌드 및 의존성 관리
- **빌드 툴**: Gradle
  - **Gradle Wrapper 버전**: 8.14
- **의존성 관리**:  
  - 루트 `build.gradle`에 공통 의존성 버전 관리  
  - 초기에는 단일 모듈로 개발, 이후 필요 시 멀티 모듈 전환  
  - 멀티 모듈 전환 시: settings.gradle 설정, 모듈별 build.gradle 분리

### 3. 프레임워크 버전
- **Spring Boot 버전**: 3.5.0

### 4. 데이터베이스
- **RDBMS**: MariaDB
- **커넥션 풀**: HikariCP 기본

### 5. 프로젝트 구조
- **모듈 구성**:  
  - 초기에는 **단일모듈**, 이후 필요 시 멀티모듈로 전환  
- **패키지 구조**: 도메인 기반  
  - 최상위 패키지: `com.mycompany.projectname`  
  - 예시:
    ```
    com.mycompany.projectname
    ├── user
    │   ├── controller
    │   ├── service
    │   ├── repository
    │   ├── dto
    │   ├── entity
    │   ├── exception
    │   └── ...
    ├── order
    │   ├── controller
    │   ├── service
    │   └── ...
    └── common (util, config 등)
    ```
  - 순환 참조 금지

### 6. 코드 스타일 / 포매터
- **포매터**: IntelliJ 내장 코드 스타일 사용
- **세부 스타일 합의**:
  - **Indentation**: 스페이스, 4칸
  - **중괄호 스타일**: K&R 스타일 (`if (cond) { ... }`)
  - **import 정렬 순서**:
    1. 표준 JDK (java.*, javax.*)
    2. 서드파티 (org.springframework.*, com.fasterxml.jackson.* 등)
    3. 내부 패키지 (com.mycompany.projectname.*)
    - wildcard import 금지
  - **라인 길이**: 최대 120자 권장
  - **Blank Lines**: 메서드/클래스 사이 빈 라인 최대 2줄
- **플러그인/툴 연동**:
  - IntelliJ Save Actions (Reformat, Optimize imports, Rearrange code)

### 7. 네이밍 컨벤션
- **클래스/인터페이스**: PascalCase
  - 예: `UserController`, `OrderService`
- **메서드/변수**: camelCase
  - 예: `getUserName()`, `orderRepository`
- **상수 (static final)**: UPPER_SNAKE_CASE
  - 예: `MAX_RETRY_COUNT`
- **DTO**:
  - 클래스명: 도메인 + Req/Res + Dto
    - 예: `UserRequestDto`, `OrderResponseDto`
- **엔티티**:
  - 클래스명: 단수형 PascalCase (`User`, `OrderItem`)
  - 테이블명 충돌 시 `@Table(name = "...")`로 명시

### 8. 컴포넌트 선언 및 DI
- **어노테이션**:  
  - `@RestController`, `@Service`, `@Repository`, `@Component`, `@Configuration`
- **의존성 주입**:  
  - Lombok `@RequiredArgsConstructor` + `private final` 필드

### 9. DTO-엔티티 매핑
- **빌더 패턴**: DTO 생성 시 Builder 사용 권장

### 10. 로깅 (SLF4J)
- **의존성**: Spring Boot 기본 Logback
- **로그 선언**:
  ```java
  @Slf4j
  public class SomeService { ... }
  ```
- **로그 레벨 가이드**:
  | 레벨  | 쓰는 상황                                             |
  | ----- | ----------------------------------------------------- |
  | ERROR | 처리할 수 없는 치명적 에러, 기능 중단 발생            |
  | WARN  | 주의가 필요한 상황. 복구 가능하지만 점검 필요         |
  | INFO  | 주요 트랜잭션 시작/종료, 정상 동작 흐름 정보          |
  | DEBUG | 개발/디버깅용 상세 정보 (SQL 쿼리, 내부 변수 값 등) |
  | TRACE | 극히 상세한 로깅 (대체로 사용 안 함)                 |

- **로그 메시지**:  
  - `log.info("Order {} created for user {}", orderId, userId);`

### 11. 예외 처리
- **전역 예외 핸들러**: `@ControllerAdvice` + `@ExceptionHandler`
- **에러 코드 관리**:
  - `enum ErrorCode {  VALIDATION_FAILED(HttpStatus.BAD_REQUEST, "V1", "Validation Failed"); }`
- **API 에러 응답 포맷**:
  ```json
  {
  "success": false,
  "data": null,
  "error": {
    "timestamp": "2025-06-19T12:34:56.789Z",
    "status": 400,
    "code": "V1",
    "message": "Validation Failed",
    "path": "/api/test/custom-error"
    }
  }
  ```
- **Validation**:
  - `@Valid` + JSR-303 (`@NotNull`, `@Size` 등)
  - `MethodArgumentNotValidException` 처리 규칙
- **CustomException 설계**:
  - 공통 슈퍼클래스(`BusinessException extends RuntimeException`)

### 12. 설정 파일 (application.yml)
- **파일 포맷**: YAML
  - **들여쓰기**: 2칸
- **프로파일 분리**:
  - `application.yml` (공통)
- **환경변수 사용**:
  - `${SPRING_DATASOURCE_URL}`, `${SPRING_DATASOURCE_USERNAME}`, `${SPRING_DATASOURCE_PASSWORD}`
- **예시**:
  ```yaml
  spring:
    datasource:
      url: ${SPRING_DATASOURCE_URL}
      username: ${SPRING_DATASOURCE_USERNAME}
      password: ${SPRING_DATASOURCE_PASSWORD}
  logging:
    level:
      root: INFO
      com.mycompany.projectname: DEBUG
  ```

### 13. 보안 (Spring Security)
- **인증/인가 방식**:
  - JWT 기반 인증
  - Spring Security 설정 문서화
- **암호화**: `BCryptPasswordEncoder`
- **CORS**: 프론트 도메인 허용 정책
- **시크릿 관리**: 환경변수 또는 Vault

### 14. 테스트
- **단위 테스트**: JUnit 5, Mockito
  - 메서드명 패턴: `given_when_then`
- **통합 테스트**: SpringBootTest, Testcontainers MariaDB
- **API 테스트**: MockMvc 또는 RestAssured
- **CI 연동**: PR 시 자동 실행, 커버리지 리포트
- **테스트 데이터 관리**: 팩토리 메서드, Builder 패턴 활용

### 15. 로깅/모니터링/추적
- **로깅 포맷**: JSON 로그 설정 (Logback)
- **Metrics**: Spring Boot Actuator + Prometheus
- **추적**: Grafana

### 16. CI/CD 및 배포
- **CI 도구**:
  - Jenkinsfile
  - 주요 단계: 빌드 → 테스트 → 린트/포맷 검사 → Docker 이미지 빌드 → Docker hub에 등록 → Kubernetes 배포
- **배포 환경**:
  - Kubernetes 배포, Helm Chart 관리 여부
- **롤백 전략**: Front → Canary/Back → Blue-Green 배포
- **버전 관리**: Git, 태그로 관리
- **Dockerfile**: 멀티스테이지 빌드, 경량화 이미지

### 17. 문서화
- **API 문서**: springdoc-openapi 설정, URL(`/swagger-ui.html`)
- **Javadoc**: 공개 API나 복잡 로직 주석
- **README**:
  - 프로젝트 개요
  - 빌드/실행/테스트 방법
  - 환경변수 목록 및 예시
- **아키텍처**: ERD, 시퀀스 다이어그램, 시스템 흐름도

---

## 프론트엔드 스택

### 1. 프레임워크 / 언어 / 런타임
- **프레임워크**: Vue 3.x
- **언어**: JavaScript
- **Node.js 버전**: LTS (예: v18.x) 
- **패키지 매니저**: npm

### 2. 프로젝트 초기화 도구
- **Vite**: Vite 4.x
  - `npm init vite@latest`로 초기화

### 3. IDE 및 개발 환경
- **IDE**: VS Code
- **설정 공유**:
  - `.vscode/settings.json`에 ESLint/Prettier 자동 포맷 on save 설정
  - EditorConfig(`.editorconfig`) 기본 규칙: indent_style=space, indent_size=2, end_of_line=lf 등

### 4. 폴더/파일 구조
- **루트 구조**:
  ```
  frontend/
  ├── package.json
  ├── vite.config.js
  ├── src/
  │   ├── assets/
  │   │   ├── images/
  │   │   ├── fonts/
  │   │   ├── icons/
  │   ├── pages/
  │   ├── components/
  │   │   ├── common/
  │   │   ├── <도메인별 폴더>/
  │   ├── router/
  │   ├── store/ (Pinia)
  │   ├── apis/
  │   ├── composables/
  │   ├── utils/
  │   ├── styles/
  │   └── main.js
  └── README.md
  ```

### 5. 네이밍 컨벤션
- **폴더**: kebab-case
- **컴포넌트 파일**: PascalCase (`MyComponent.vue`)
- **JS 파일**: camelCase 또는 kebab-case(팀 합의)
- **Composable**: `useSomething`
- **Store 모듈**: `userStore`
- **CSS 클래스**: snake_case

### 6. 컴포넌트 개발 규칙
- **단일 책임**: 컴포넌트 역할 분리
- **SFC 구조**:
  ```vue
  <script setup>
  </script>
  <template>
  </template>
  <style scoped>
  </style>
  ```
  - 순서: script → template → style
- **Props/Events**:
  - Prop: camelCase(JS) / kebab-case(template)
  - Emit 이벤트: 일관된 네이밍
- **상태 관리**: Pinia
  - 모듈별 구조, 액션명 `fetchUsers`, `createOrder`
- **라우팅**: Vue Router 4
  - name, path 설계, Lazy-loading, Guard 문서화
- **API 호출**: Axios 인스턴스 공통 설정

### 7. 스타일링 / 포맷터
- **Prettier**:
  - Print Width: 120
  - Indentation: 2칸
  - Single Quote: true
  - `.prettierrc` 예시:
    ```json
    {
      "printWidth": 120,
      "tabWidth": 2,
      "singleQuote": true,
      "trailingComma": "es5",
      "semi": true
    }
    ```
- **ESLint**:
  - `eslint-plugin-vue`, `eslint-config-prettier`
  - `.eslintrc.js` 예시
- **EditorConfig**:
  - indent_size=2, max_line_length=120
- **VSCode 설정**:
  ```json
  {
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
      "source.fixAll.eslint": true
    },
    "eslint.validate": ["javascript", "vue"],
    "prettier.singleQuote": true,
    "prettier.printWidth": 120
  }
  ```

### 8. 테스트
- **Unit Test**: Jest + Vue Test Utils, 파일명 `ComponentName.spec.js`, 커버리지 80% 목표
- **E2E Test**: Cypress, 테스트 환경 URL 문서화
- **CI 연동**: PR 시 자동 실행

### 9. 빌드/배포
- **빌드**: `npm run build` → `dist/`

### 10. 로깅/모니터링


---

## Git 워크플로우

### 1. 레포지토리 구조
- **Monorepo**:
  ```
  /pipely (git root)
  ├── backend/
  ├── frontend/
  ├── docs/
  ├── .gitignore
  ├── README.md
  └── .github/
  ```

### 2. 브랜치 전략
- **주요 브랜치**:
  - `main`: 안정된 릴리즈 코드만 머지
  - `develop`: 개발 중인 코드 통합 브랜치
- **기능 브랜치**:
  - `feature/123-설명`, `bugfix/456-설명`, `hotfix/789-설명`

### 3. 커밋 메시지 컨벤션
- **Conventional Commits**: feat, fix, docs, style, refactor, perf, test, chore
- 형식:
  ```
  <type>: <한줄 요약>

  <본문>

  관련 이슈: #123
  ```

### 4. PR 템플릿
- `.github/PULL_REQUEST_TEMPLATE.md`
- 내용: 변경 요약, 배경, 테스트 방법, 관련 이슈 등

### 5. 이슈 템플릿
- `.github/ISSUE_TEMPLATE/bug_report.md`, `feature_request.md`

### 6. 프로젝트 보드
- 칼럼: 📝 Todo, 🚧 In Progress, ✅ Done

### 7. CI/CD 개요
- **백엔드**: Checkout → JDK 설치 → `./gradlew` → Docker 빌드 → 푸시 → 배포
- **프론트엔드**: Checkout → Node 설치 → `npm i` → `npm run lint` → `npm run test` → `npm run build` → 배포
- 개발: develop 브랜치 배포, 운영: main 브랜치 배포

### 8. 배포 방식
- **개발**: 내부 테스트 서버 배포
- **운영**: 자동 배포
- **Docker & Kubernetes**: Dockerfile 멀티스테이지, Helm Chart 관리
- **마이그레이션**: 배포 시 DB 마이그레이션 실행 정책

### 9. 협업 도구 연동
- PR/배포 상태 알림: Slack/Teams
- Issue 트래킹: GitHub Issues
- 문서 호스팅: Wiki
