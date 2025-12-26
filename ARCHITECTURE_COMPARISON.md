# MSA vs Modular Monolith Architecture: 엔지니어링 관점 비교 분석

## 📌 Executive Summary

본 문서는 FinEdu-Backend 프로젝트의 아키텍처 선택과 구현을 통해 Microservices Architecture(MSA)와 Modular Monolith Architecture의 실무적 차이점을 분석합니다. 클라우드/백엔드 엔지니어의 관점에서 각 아키텍처의 장단점과 적용 시나리오를 비교합니다.

## 🏗️ 아키텍처 정의 및 핵심 차이점

### Microservices Architecture (MSA)
**정의**: 애플리케이션을 작은 독립적인 서비스들의 집합으로 구성하는 아키텍처 패턴

**핵심 특징**:
- 각 서비스는 독립적인 데이터베이스 보유
- 서비스 간 네트워크 통신 (REST API, gRPC, Message Queue)
- 독립적인 배포 라이프사이클
- 기술 스택의 다양성 허용 (Polyglot)

### Modular Monolith Architecture
**정의**: 단일 애플리케이션 내에서 모듈 단위로 명확하게 분리된 구조

**핵심 특징**:
- 단일 데이터베이스 공유
- 모듈 간 직접 메소드 호출
- 통합된 배포 단위 (일부 모듈별 배포 가능)
- 일관된 기술 스택

## 🔍 FinEdu-Backend의 Modular Monolith 구현 분석

### 1. 프로젝트 구조
```
FinEdu-Backend/
├── common/          # 공유 모듈
│   ├── entity/      # 공유 엔티티 (모든 모듈이 사용)
│   ├── repository/  # 공유 리포지토리
│   └── service/     # 공유 서비스 (OpenAI)
├── summarizer/      # 요약 모듈 (독립 실행 가능)
│   └── port: 8081
└── quiz/           # 퀴즈 모듈 (독립 실행 가능)
    └── port: 8082
```

### 2. 구현 특징 분석

#### 2.1 데이터베이스 레이어
```java
// common 모듈에 모든 엔티티 정의
@Entity
@Table(name = "news")
public class NewsEntity { ... }

@Entity
@Table(name = "news_summary")
public class NewsSummaryEntity { ... }

@Entity
@Table(name = "quiz")
public class QuizEntity { ... }
```

**특징**:
- ✅ **단일 스키마**: 모든 모듈이 동일한 MySQL 데이터베이스 사용
- ✅ **공유 엔티티**: common 모듈에 모든 JPA 엔티티 집중
- ✅ **직접 참조**: 외래키를 통한 직접적인 데이터 연결
- ❌ **격리 부재**: 모듈 간 데이터 격리 없음

#### 2.2 의존성 구조
```gradle
// summarizer/build.gradle
dependencies {
    implementation project(':common')  // 직접 의존
}

// quiz/build.gradle
dependencies {
    implementation project(':common')  // 직접 의존
}
```

**특징**:
- ✅ **컴파일 타임 의존성**: 모듈 간 직접 참조
- ✅ **타입 안정성**: 컴파일 시점에 타입 체크
- ❌ **강한 결합**: common 모듈 변경 시 모든 모듈 영향

#### 2.3 배포 구조
```dockerfile
# 각 모듈별 Dockerfile 존재
FROM eclipse-temurin:17
COPY common/ common/
COPY summarizer/ summarizer/
RUN ./gradlew :summarizer:build
```

**특징**:
- ✅ **독립 배포 가능**: 각 모듈을 별도 컨테이너로 배포
- ❌ **공유 의존성**: common 모듈이 항상 포함되어야 함
- ⚠️ **의사 MSA**: 독립 포트로 실행되지만 데이터는 공유

### 3. 모듈 간 통신 패턴

```java
// QuizService.java - 직접 Repository 접근
@Service
public class QuizService {
    private final NewsSummaryRepository summaryRepository;  // common 모듈
    private final QuizRepository quizRepository;           // common 모듈
    
    public QuizResponse generateQuiz(Long summaryId) {
        // 직접 데이터베이스 접근
        NewsSummaryEntity summary = summaryRepository.findById(summaryId)
            .orElseThrow();
        // ...
    }
}
```

**현재 구현**:
- Repository를 통한 직접 데이터 접근
- 트랜잭션 경계 공유 가능
- 메소드 호출 수준의 통신

**MSA였다면**:
```java
// REST API 호출 필요
RestTemplate restTemplate = new RestTemplate();
SummaryResponse summary = restTemplate.getForObject(
    "http://summarizer-service:8081/news/summary/" + summaryId,
    SummaryResponse.class
);
```

## ⚖️ 아키텍처 비교: 엔지니어링 관점

### 개발 복잡도

| 측면 | MSA | Modular Monolith | FinEdu 현재 상태 |
|------|-----|------------------|-----------------|
| **초기 설정** | 높음 (서비스별 인프라) | 낮음 (단일 프로젝트) | ✅ 낮음 |
| **로컬 개발** | 복잡 (여러 서비스 실행) | 간단 (단일 실행) | ⚠️ 중간 (2개 서비스) |
| **디버깅** | 어려움 (분산 트레이싱 필요) | 쉬움 (단일 스택 트레이스) | ✅ 쉬움 |
| **테스트** | 복잡 (통합 테스트 어려움) | 간단 (단위 테스트 용이) | ✅ 간단 |

### 운영 관점

| 측면 | MSA | Modular Monolith | FinEdu 현재 상태 |
|------|-----|------------------|-----------------|
| **배포** | 독립적, 복잡한 조율 | 단순하지만 전체 배포 | ⚠️ 모듈별 배포 가능 |
| **모니터링** | 분산 로깅/추적 필요 | 중앙화된 로깅 | ✅ 단순 로깅 |
| **장애 격리** | 우수 (서비스 단위) | 제한적 (전체 영향) | ❌ DB 공유로 제한적 |
| **스케일링** | 서비스별 독립 스케일 | 전체 스케일링 | ⚠️ 모듈별 스케일 가능 |

### 데이터 관리

| 측면 | MSA | Modular Monolith | FinEdu 현재 상태 |
|------|-----|------------------|-----------------|
| **트랜잭션** | 분산 트랜잭션 (복잡) | ACID 보장 (간단) | ✅ ACID 보장 |
| **데이터 일관성** | 최종 일관성 | 강한 일관성 | ✅ 강한 일관성 |
| **스키마 진화** | 독립적 | 조율 필요 | ❌ 전체 영향 |
| **데이터 격리** | 완전 격리 | 논리적 격리 | ❌ 격리 없음 |

## 💡 엔지니어링 Trade-offs

### MSA 선택 시나리오

**장점**:
```yaml
기술적 이점:
  - 서비스별 기술 스택 선택 자유
  - 장애 격리 및 복원력
  - 독립적인 스케일링
  - 팀별 독립적 개발/배포

조직적 이점:
  - Conway's Law 준수 (팀 구조 = 시스템 구조)
  - 명확한 소유권 경계
  - 병렬 개발 용이
```

**단점**:
```yaml
기술적 복잡도:
  - 네트워크 레이턴시 및 실패 처리
  - 분산 트랜잭션 관리
  - 서비스 디스커버리 필요
  - API 버저닝 관리

운영 복잡도:
  - 분산 로깅/모니터링 인프라
  - 복잡한 CI/CD 파이프라인
  - 높은 인프라 비용
  - DevOps 역량 요구
```

### Modular Monolith 선택 시나리오

**장점**:
```yaml
개발 효율성:
  - 빠른 초기 개발
  - 간단한 디버깅과 테스트
  - 트랜잭션 관리 용이
  - 낮은 운영 복잡도

비용 효율성:
  - 단순한 인프라
  - 낮은 네트워크 오버헤드
  - 적은 리소스 사용
```

**단점**:
```yaml
확장성 제약:
  - 전체 애플리케이션 스케일링
  - 기술 스택 통일 필요
  - 배포 시 전체 영향
  
팀 협업:
  - 코드베이스 충돌 가능성
  - 모듈 경계 침범 위험
  - 단일 장애점
```

## 🚀 FinEdu 프로젝트의 아키텍처 진화 전략

### 현재 상태 평가
```
Modular Monolith (현재)
├── ✅ 적절한 모듈 분리
├── ✅ 독립 실행 가능한 서비스
├── ⚠️ 데이터베이스 공유
└── ❌ 모듈 간 강한 결합 (common 의존)
```

### MSA 전환 로드맵 (필요 시)

#### Phase 1: 데이터 분리
```sql
-- 현재: 단일 스키마
CREATE DATABASE finedu;

-- 목표: 서비스별 스키마
CREATE DATABASE finedu_news;
CREATE DATABASE finedu_summarizer;
CREATE DATABASE finedu_quiz;
```

#### Phase 2: API 게이트웨이 도입
```yaml
API Gateway (Kong/Spring Cloud Gateway)
├── /news/** → summarizer-service:8081
├── /quiz/** → quiz-service:8082
└── 인증/인가, Rate Limiting, 로깅
```

#### Phase 3: 서비스 간 통신 전환
```java
// 현재: Repository 직접 접근
NewsSummaryEntity summary = summaryRepository.findById(id);

// 목표: API 통신
@FeignClient(name = "summarizer-service")
public interface SummarizerClient {
    @GetMapping("/news/summary/{id}")
    SummaryDTO getSummary(@PathVariable Long id);
}
```

#### Phase 4: 이벤트 기반 아키텍처
```java
// 비동기 통신 도입
@EventListener
public void handleNewsSummarized(NewsSummarizedEvent event) {
    // 퀴즈 생성 트리거
}
```

## 🎯 결론 및 권장사항

### FinEdu 프로젝트의 현재 선택 평가

**적절한 선택**:
- ✅ 초기 프로젝트로서 Modular Monolith는 합리적 선택
- ✅ 개발 속도와 단순성 확보
- ✅ 향후 MSA 전환 가능한 구조

**개선 필요 영역**:
- ⚠️ 모듈 간 경계 더 명확히 정의 필요
- ⚠️ 공통 모듈 의존성 최소화
- ⚠️ API 기반 통신 레이어 준비

### 엔지니어링 의사결정 프레임워크

```mermaid
graph TD
    A[프로젝트 시작] --> B{팀 규모?}
    B -->|소규모| C[Modular Monolith]
    B -->|대규모| D{도메인 복잡도?}
    D -->|높음| E[MSA]
    D -->|낮음| C
    C --> F{성장 단계}
    F -->|확장 필요| G[MSA 전환]
    F -->|안정적| C
```

### 핵심 교훈

1. **시작은 단순하게**: 대부분의 프로젝트는 Modular Monolith로 충분
2. **경계 설정이 핵심**: 모듈 간 명확한 경계가 향후 전환의 열쇠
3. **데이터 독립성**: 처음부터 데이터 격리를 고려하면 전환 비용 감소
4. **점진적 진화**: 필요에 따라 단계적으로 MSA로 전환

## 📚 참고 지표

### 아키텍처 선택 체크리스트

| 질문 | MSA 점수 | Monolith 점수 |
|-----|---------|--------------|
| 팀이 5개 이상인가? | +2 | -1 |
| 서비스별 독립 배포가 중요한가? | +2 | -1 |
| 서비스별 다른 기술 스택이 필요한가? | +2 | 0 |
| 트래픽이 서비스별로 크게 다른가? | +2 | -1 |
| 강한 데이터 일관성이 중요한가? | -2 | +2 |
| 빠른 개발 속도가 중요한가? | -1 | +2 |
| DevOps 역량이 충분한가? | +1 | 0 |
| 인프라 비용이 제약인가? | -2 | +1 |

**점수 해석**:
- 양수(+): MSA 고려
- 0 근처: Modular Monolith 시작, 필요시 전환
- 음수(-): Monolith 유지

---

*이 문서는 FinEdu-Backend 프로젝트의 아키텍처 분석을 통해 작성되었으며, 실무 엔지니어링 관점에서 아키텍처 선택의 trade-off를 다룹니다.*