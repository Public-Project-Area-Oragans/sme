# CLAUDE.md - StudyMate

## Project Overview

StudyMate는 대학생/취준생을 위한 스터디 관리 플랫폼입니다.
Spring Boot 4 (Java 21) + Flutter 3.x + MySQL + Redis + Kafka 스택.
Spring Modulith 기반 모듈러 모놀리스 아키텍처.

## Architecture

- **단일 JAR 배포**: Spring Modulith `@ApplicationModule`로 도메인 경계 관리
- **모듈**: auth, study, attendance, assignment, penalty, score, notification, admin
- **비동기**: Kafka (spring-modulith-events-kafka 통합)
- **벌금**: INSERT-only 불변 감사 로그 (Event Sourcing 아님)
- **실시간**: SSE (하트비트 15초, 타임아웃 5분, 지수 백오프 재연결)

## Key Commands

```bash
# 로컬 인프라
docker compose up -d

# 백엔드 빌드 및 실행
./gradlew bootRun

# 프론트엔드 실행
cd frontend && flutter run

# 테스트
./gradlew test                    # Unit + Integration
cd frontend && flutter test       # Flutter Widget
```

## Design System

Always read `DESIGN.md` before making any visual or UI decisions.
All font choices, colors, spacing, and aesthetic direction are defined there.
Do not deviate without explicit user approval.
In QA mode, flag any code that doesn't match DESIGN.md.

- **Aesthetic**: Structured Academic (진지한 소프트웨어)
- **Primary Color**: Ink Blue `#1B4965`
- **Typography**: Pretendard Variable (display/body) + Geist Mono (data)
- **Spacing**: 8px base, Comfortable density

## Coding Conventions

### Backend (Java/Spring)

- 패키지 구조: `com.studymate.{module}.{layer}` (controller/service/domain/repository/dto)
- 네이밍: 클래스 PascalCase, 메서드/변수 camelCase
- DB 테이블: `{module}_{table}` (예: `study_session`, `penalty_penalty_log`)
- 마이그레이션: Flyway
- API: REST, `/api/v1/{resource}`, OpenAPI 3.0
- 인증: JWT Bearer Token (Access 1시간, Refresh 14일)

### Frontend (Flutter/Dart)

- 상태 관리: Riverpod 또는 Bloc
- 네트워크: Dio
- 구조: features/{module}/ (presentation/domain/data)
- QR 스캐너: mobile_scanner 패키지

## Testing

- **목표**: 80% 전체 커버리지, 85% 도메인 로직
- **단위 테스트**: JUnit 5 + Mockito (Given-When-Then)
- **통합 테스트**: Testcontainers (MySQL, Redis, Kafka)
- **성능 테스트**: k6 (API p95 < 300ms, QR p95 < 100ms)
- **보안 테스트**: OWASP ZAP (Phase 3)
- **Flutter**: Widget Test (lcov 70%) + integration_test
- **네이밍**: `{메서드명}_should_{기대결과}_when_{조건}`

## Domain Rules

- **신뢰 점수**: 07_요구사항_정의서.md FR-SCORE-001이 Single Source of Truth
- **GPS 좌표**: 출석 검증 후 즉시 폐기, distance_meters만 영구 보존 (NFR-PRIVACY-005)
- **벌금 로그**: INSERT-only, UPDATE/DELETE 금지
- **스터디 종료**: 미정산 금액 > 0이면 종료 차단 (FR-STUDY-012)

## Important Files

- `DESIGN.md` - 디자인 시스템 (색상, 폰트, 스페이싱)
- `wiki/docs/` - 프로젝트 산출물 17종
- `wiki/docs/07_요구사항_정의서.md` - 요구사항 SSOT

## Skill routing

When the user's request matches an available skill, invoke it via the Skill tool. When in doubt, invoke the skill.

Key routing rules:
- Product ideas/brainstorming -> invoke /office-hours
- Strategy/scope -> invoke /plan-ceo-review
- Architecture -> invoke /plan-eng-review
- Design system/plan review -> invoke /design-consultation or /plan-design-review
- Full review pipeline -> invoke /autoplan
- Bugs/errors -> invoke /investigate
- QA/testing site behavior -> invoke /qa or /qa-only
- Code review/diff check -> invoke /review
- Visual polish -> invoke /design-review
- Ship/deploy/PR -> invoke /ship or /land-and-deploy
- Save progress -> invoke /context-save
- Resume context -> invoke /context-restore
