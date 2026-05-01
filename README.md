# StudyMate

스터디/독서모임의 전 과정을 하나의 플랫폼에서 관리하는 올인원 도구

## 프로젝트 개요

StudyMate는 대학생과 취업 준비생을 위한 스터디 관리 플랫폼입니다.
모집, 일정, 출석, 과제, 벌금 정산까지 스터디 운영의 모든 과정을 체계적으로 관리합니다.

### 핵심 기능

- **QR 출석 체크**: QR + GPS + Device Fingerprint 기반 위변조 방지 출석 시스템
- **벌금/정산**: 불변 감사 로그 기반 투명한 벌금 관리, 카카오페이/토스 딥링크 정산
- **신뢰 점수**: 6항목 가중 평가 기반 신뢰 등급 (S/A/B/C/D)
- **커리큘럼**: 주차별 학습 계획 관리, 진도 대시보드
- **커뮤니케이션**: 공지, 게시판, FCM 알림 (Fan-out 3 Worker)

### 대상 사용자

| 역할 | 설명 |
|------|------|
| 스터디 리더 (OWNER) | 스터디 생성/운영, 출석/과제/벌금 관리 |
| 공동 운영자 (MANAGER) | 일정/출석/과제 관리 위임 |
| 참가자 (MEMBER) | 일정 확인, 출석, 과제 제출 |

## 기술 스택

| 구분 | 기술 |
|------|------|
| Backend | Spring Boot 4 (Java 21), Spring Modulith, Spring Security + OAuth2 |
| Frontend | Flutter 3.x (Android / iOS / Web) |
| Database | MySQL 8.0 (논리 스키마 분리) |
| Cache | Redis 7 (QR 코드, 세션, Rate Limit) |
| Message Broker | Kafka (비동기 이벤트) |
| Storage | MinIO / S3 (파일) + ClamAV (바이러스 스캔) |
| Monitoring | Prometheus + Grafana + ELK Stack |
| CI/CD | GitHub Actions |

## 아키텍처

Spring Modulith 기반 모듈러 모놀리스. 단일 JAR로 배포하되, `@ApplicationModule`로 도메인 경계를 선언하고 아키텍처 적합성 테스트로 경계 위반을 자동 감지합니다.

```
StudyMate Application (Spring Modulith)
├── auth/       - 인증/사용자 (OAuth2, JWT)
├── study/      - 스터디/일정/출석/과제
├── penalty/    - 벌금/정산 (INSERT-only 불변 감사 로그)
├── score/      - 신뢰 점수
├── notification/ - 알림 (FCM Fan-out)
└── admin/      - 관리자
```

## 개발 환경 설정

### 사전 요구사항

- JDK 21+
- Flutter SDK 3.x
- Docker & Docker Compose 2.20+
- Git 2.40+

### 로컬 실행

```bash
# 인프라 실행 (MySQL, Redis, Kafka, MinIO, ClamAV)
docker compose up -d

# 백엔드 실행
./gradlew bootRun

# 프론트엔드 실행
cd frontend && flutter run
```

환경별 상세 설정은 [환경 설정 템플릿](https://github.com/Public-Project-Area-Oragans/sme/wiki/docs/10_%ED%99%98%EA%B2%BD_%EC%84%A4%EC%A0%95_%ED%85%9C%ED%94%8C%EB%A6%BF) 참조.

## 프로젝트 문서

프로젝트 산출물은 [Wiki](https://github.com/Public-Project-Area-Oragans/sme/wiki)에서 관리합니다.

| # | 문서 | 설명 |
|---|------|------|
| 01 | 프로젝트 계획서 | 배경, 목표, KPI, 리스크 |
| 02 | ERD 문서 | 28개 테이블 + 인덱스 설계 |
| 03 | 아키텍처 정의서 | Spring Modulith, SSE, 불변 감사 로그 |
| 04 | API 명세서 | 50+ 엔드포인트, 에러 코드 |
| 05 | 화면 흐름 시퀀스 | 8개 핵심 플로우 |
| 06 | 화면 기능 정의서 | 34개 화면, 상태 테이블, 온보딩 |
| 07 | 요구사항 정의서 | FR/NFR, 우선순위, 추적 매트릭스 |
| 08 | 스토리 보드 | 페르소나 + Epic/Story/AC |
| 09 | Git 규칙 | GitHub Flow, 커밋 컨벤션 |
| 10 | 환경 설정 템플릿 | 환경별 .env, Docker Compose |
| 11 | 테스트 전략서 | 피라미드, 커버리지 목표, 보안/성능 테스트 |
| 12 | 코드 리뷰 규칙 | 역할, 체크리스트, SLA |
| 13 | 테스트 보고서 | 마일스톤별 테스트 결과 템플릿 |
| 14 | 배포 가이드 | CI/CD, Docker, Blue-Green |
| 15 | 사용자 메뉴얼 | OWNER/MEMBER 가이드 |
| 16 | 운영 메뉴얼 | 모니터링, 장애 대응 |
| 17 | 스케줄 | Phase별 주차 계획, Gantt |

## 개발 일정

| Phase | 기간 | 핵심 목표 |
|-------|------|----------|
| Phase 1: MVP | 4주 | 인증, 스터디 CRUD, QR 출석, 벌금/정산 |
| Phase 2: 확장 | 3주 | 과제, 커뮤니케이션, FCM 알림 |
| Phase 3: 고도화 | 3주 | 신뢰 점수, 커리큘럼, QA |
| Phase 4: 운영 | 지속 | Admin, 모니터링, 확장 |

## 디자인 시스템

Structured Academic 미학. Ink Blue `#1B4965` 단일 액센트.
상세는 [DESIGN.md](./DESIGN.md) 참조.

## 라이선스

Private
