# FinEdu-Backend 프로젝트 분석 보고서

## 📋 프로젝트 개요

FinEdu-Backend는 금융 교육 플랫폼의 백엔드 시스템으로, 모듈러 모놀리스(Modular Monolith) 아키텍처를 채택한 Spring Boot 기반 애플리케이션입니다. OpenAI API를 활용하여 금융 뉴스를 자동으로 요약하고 교육용 퀴즈를 생성하는 AI 기반 서비스를 제공합니다.

## 🏗️ 기술 스택

| 구분 | 기술 | 버전/설명 |
|------|------|----------|
| **Framework** | Spring Boot | 3.4.0 |
| **Language** | Java | 17 (Eclipse Temurin) |
| **Build Tool** | Gradle | Multi-module project |
| **Database** | MySQL | 8.0.33 |
| **ORM** | JPA/Hibernate | Spring Data JPA |
| **AI Integration** | OpenAI API | GPT-3.5-turbo |
| **Containerization** | Docker | ARM64 기반 |
| **Utilities** | Lombok | 보일러플레이트 코드 감소 |

## 🎯 핵심 기능

1. **뉴스 자동 요약**: 크롤링된 금융 뉴스를 AI로 200자 내외로 요약
2. **키워드 추출**: 각 뉴스에서 3개의 핵심 금융 키워드 자동 추출
3. **퀴즈 생성**: 요약된 내용을 기반으로 4지선다형 퀴즈 자동 생성
4. **실시간 처리**: 1분 주기의 스케줄러로 신규 뉴스 자동 처리

## 📁 프로젝트 구조

```
FinEdu-Backend/
├── common/                 # 공통 모듈 (공유 컴포넌트)
│   ├── entity/            # JPA 엔티티 클래스
│   ├── repository/        # JPA Repository 인터페이스
│   ├── service/           # OpenAI 통합 서비스
│   └── config/            # 설정 클래스
├── summarizer/            # 요약 서비스 (포트: 8081)
│   ├── controller/        # REST API 엔드포인트
│   ├── service/          # 비즈니스 로직
│   └── dto/              # 데이터 전송 객체
├── quiz/                  # 퀴즈 서비스 (포트: 8082)
│   ├── controller/        # REST API 엔드포인트
│   ├── service/          # 퀴즈 생성/검증 로직
│   └── dto/              # 요청/응답 DTO
└── Docker 설정 파일들
```

## 🗄️ 데이터베이스 스키마

### Entity Relationship Diagram

```
NewsEntity (1) ←→ (1) NewsSummaryEntity (1) ←→ (N) QuizEntity
```

### 테이블 구조

#### 1. news 테이블
- **news_id** (PK, BIGINT, AUTO_INCREMENT)
- news_title (VARCHAR 255)
- news_content (TEXT)
- original_url (VARCHAR 255)
- crawl_time (DATETIME)
- publish_time (DATETIME)

#### 2. news_summary 테이블
- **summary_id** (PK, BIGINT, AUTO_INCREMENT)
- news_id (FK → news.news_id, UNIQUE)
- summary_title (VARCHAR 255)
- summary_content (TEXT)
- keyword (VARCHAR 255)

#### 3. quiz 테이블
- **quiz_id** (PK, BIGINT, AUTO_INCREMENT)
- summary_id (FK → news_summary.summary_id)
- quiz_title (VARCHAR 255)
- question (TEXT)
- answer (INT) - 정답 옵션 번호
- explanation (TEXT)
- options (JSON) - 4개의 선택지

## 🔌 API 엔드포인트

### Summarizer Service (Port 8081)

| Method | Endpoint | 설명 | 파라미터 |
|--------|---------|------|----------|
| GET | `/news/summary` | 키워드로 랜덤 요약 조회 | keyword (query) |
| GET | `/news/summary/{summaryId}` | 특정 요약 조회 | summaryId (path) |

### Quiz Service (Port 8082)

| Method | Endpoint | 설명 | 요청/응답 |
|--------|---------|------|-----------|
| POST | `/quiz/generate` | 퀴즈 생성 | summaryId → QuizResponse |
| POST | `/quiz/{quizId}/answer` | 답안 제출 | userAnswer → QuizAnswerResponse |

## 🏛️ 아키텍처 패턴

### 1. Modular Monolith Architecture (모듈러 모놀리스)
- **모듈 분리**: 각 서비스(summarizer, quiz)는 독립적인 모듈로 분리
- **포트 분리**: 서비스별 고유 포트 사용 (8081, 8082)
- **공유 데이터베이스**: 모든 모듈이 단일 MySQL 데이터베이스 공유
- **공통 모듈**: 엔티티, 리포지토리를 common 모듈에서 공유
- **MSA와의 차이점**: 
  - 데이터베이스가 분리되지 않음 (MSA의 핵심 원칙 위배)
  - 모든 모듈이 동일한 데이터 스키마와 테이블 공유
  - 트랜잭션이 모듈 간 공유 가능

### 2. Layered Architecture
```
Controller Layer (REST API)
    ↓
Service Layer (Business Logic)
    ↓
Repository Layer (Data Access)
    ↓
Entity Layer (Domain Model)
```

### 3. Domain-Driven Design
- **Aggregate Root**: NewsEntity가 뉴스 도메인의 루트 엔티티
- **Value Objects**: DTO를 통한 데이터 캡슐화
- **Repository Pattern**: JpaRepository 인터페이스 활용

## 🤖 AI 통합 구조

### OpenAI 서비스 통합
```java
OpenAIService (common 모듈)
├── RestTemplate 기반 HTTP 통신
├── GPT-3.5-turbo 모델 사용
├── JSON 응답 파싱
└── 에러 처리 및 재시도 로직
```

### 프롬프트 엔지니어링
1. **요약 프롬프트**: 200자 내외, 3개 키워드 추출
2. **퀴즈 프롬프트**: 4지선다, 명확한 정답, 교육적 설명 포함

## 🔧 설정 관리

### 환경 변수 지원
```yaml
# 데이터베이스 설정
MYSQL_HOST: MySQL 서버 호스트
MYSQL_PORT: MySQL 서버 포트
MYSQL_DATABASE: 데이터베이스 이름
MYSQL_USERNAME: 사용자명
MYSQL_PASSWORD: 비밀번호

# API 키
OPENAI_API_KEY: OpenAI API 키

# 서버 설정
SERVER_PORT: 서비스 포트
```

## 🚀 배포 구조

### Docker 컨테이너화
- **Base Image**: eclipse-temurin:17 (ARM64)
- **Dockerfile 제공**: summarizer, quiz 각각 Dockerfile 포함
- **Multi-stage Build**: Gradle 빌드 후 JAR 실행
- **Python Integration**: cryptography 패키지 포함

### Kubernetes 지원 (계획/외부)
- README에 Kubernetes 구조가 언급되어 있으나 **실제 매니페스트 파일은 이 리포지토리에 없음**
- 상위 프로젝트 또는 별도 리포지토리에 존재할 것으로 추정

## 📈 성능 최적화

### 1. 데이터베이스 최적화
- **인덱싱**: keyword 필드 인덱스
- **Lazy Loading**: 연관 엔티티 지연 로딩
- **페이지네이션**: 대량 데이터 조회 시 페이징 처리

### 2. 스케줄링 최적화
- **Fixed Delay**: 처리 완료 후 1분 대기
- **개별 실패 처리**: 한 뉴스 실패가 전체 배치에 영향 없음
- **트랜잭션 분리**: 읽기/쓰기 트랜잭션 분리

## 🔒 보안 고려사항

### 현재 구현된 보안
1. **API 키 관리**: 환경 변수를 통한 민감 정보 외부화
2. **데이터베이스 암호화**: 비밀번호 환경 변수 처리
3. **에러 핸들링**: 민감 정보 노출 방지

### 개선 필요 사항
1. **인증/인가**: 현재 API 엔드포인트에 인증 없음
2. **CORS 설정**: Cross-Origin 요청 처리 미구현
3. **Rate Limiting**: API 호출 제한 없음
4. **입력 검증**: 보다 강화된 입력값 검증 필요

## 🎨 코드 품질

### 장점
1. **명확한 관심사 분리**: 레이어별 책임 명확
2. **재사용 가능한 컴포넌트**: common 모듈 활용
3. **일관된 코딩 스타일**: Lombok 활용
4. **에러 처리**: 적절한 예외 처리 구현

### 개선 제안
1. **테스트 코드**: 단위/통합 테스트 추가 필요
2. **문서화**: API 문서(Swagger) 추가 권장
3. **로깅 강화**: 구조화된 로깅 프레임워크 도입
4. **모니터링**: 메트릭 수집 및 모니터링 도구 통합

## 🔄 확장 가능성

### 수평 확장
- 모듈별 독립 배포로 서비스별 스케일링 가능
- Kubernetes HPA를 통한 자동 스케일링 지원
- 단, 데이터베이스가 공유되므로 DB 레벨 확장성에는 제약

### 기능 확장
- 새로운 서비스 모듈 추가 용이
- OpenAI 외 다른 AI 서비스 통합 가능
- 다양한 콘텐츠 타입(동영상, 이미지) 지원 가능

## 📝 사용 방법

### 1. 환경 설정
```bash
export MYSQL_HOST=localhost
export MYSQL_PORT=3306
export MYSQL_DATABASE=finedu
export MYSQL_USERNAME=root
export MYSQL_PASSWORD=password
export OPENAI_API_KEY=your-api-key
```

### 2. 빌드 및 실행
```bash
# 전체 프로젝트 빌드
./gradlew build

# Summarizer 서비스 실행
./gradlew :summarizer:bootRun

# Quiz 서비스 실행
./gradlew :quiz:bootRun
```

### 3. Docker 실행
```bash
# Summarizer 이미지 빌드
cd summarizer
docker build -t finedu-summarizer .

# Quiz 이미지 빌드
cd quiz
docker build -t finedu-quiz .
```

## 💡 핵심 인사이트

1. **모듈러 모놀리스 아키텍처**: 각 도메인(요약, 퀴즈)을 독립 모듈로 분리하되 데이터베이스는 공유
2. **AI 통합의 효율성**: OpenAI API를 중앙화하여 관리
3. **실시간 처리**: 스케줄러를 통한 자동화된 콘텐츠 처리
4. **확장 가능한 설계**: 새로운 기능 추가가 용이한 모듈 구조

## 🚨 주요 리스크 및 대응 방안

| 리스크 | 영향도 | 대응 방안 |
|--------|--------|-----------|
| API 키 노출 | 높음 | 환경 변수 사용, 시크릿 관리 도구 도입 |
| 인증 부재 | 높음 | JWT 기반 인증 시스템 구현 |
| OpenAI API 장애 | 중간 | 재시도 로직, 캐싱, 대체 AI 서비스 |
| 데이터베이스 부하 | 높음 | 공유 DB로 인한 병목 현상, DB 분리 또는 캐싱 필수 |
| 모듈 간 결합도 | 중간 | 공통 엔티티 사용으로 인한 종속성 |

## 🏁 결론

FinEdu-Backend는 잘 구조화된 모듈러 모놀리스 아키텍처를 기반으로 한 AI 통합 금융 교육 플랫폼입니다. MSA로 전환하려면 데이터베이스 분리가 필요하며, 현재는 모듈 간 높은 결합도를 가지고 있습니다. 명확한 도메인 분리, 효율적인 AI 활용, 확장 가능한 설계가 장점이나, 보안 강화와 테스트 커버리지 확대가 필요합니다. 전체적으로 프로덕션 준비를 위해서는 인증/인가 시스템 구현과 모니터링 도구 통합이 우선적으로 필요합니다.