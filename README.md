<hr>

![header](https://capsule-render.vercel.app/api?type=transparent&color=black&height=300&section=header&text=HYXK&fontSize=70)

<hr>

사용자의 문제를 발견하고, 기술적 해결부터 서비스 운영까지 책임지는 **백엔드 개발자** 이강혁입니다.

<br>

## Work
- **flex** | Product Engineer Intern (2026.07 ~ 2026.10)
  - HR SaaS 근무 현황 공유 기능을 DB 스키마부터 Next.js UI까지 E2E로 개발
- **AhnLab** | 인공지능 개발실 AI 모델 개발팀 인턴 (2025.06 ~ 2025.12)
  - LLM 리소스 버전 관리 자동화, ArgoCD 기반 배포 후 검증 자동화

<br>

## Experience
- **NEXTERS** | 29기 Backend Engineer, 30기 CEO (2026.06 ~ )
- **Leets Makers** | 1·2기 Lead (2025.02 ~ 2026.02)
- **가천대학교 IT 학술 동아리 Leets** | 3·4기 Server (2024.03 ~ 2025.02)
- **가천대학교** | 컴퓨터공학과 (2020.03 ~ 2026.02)

<br>

## 📂 Key Projects

### 1. Weeth | 동아리 관리 플랫폼, 누적 사용자 250명 (2024.06 - 진행 중)
> **Role:** Lead, Backend Engineer
- **통합 인증 서버 구축**: Spring Authorization Server 기반 IdP를 구축하고 신규 서비스를 Resource Server로 표준화. 신규 서비스 인증 연동 기간 7일 → 1일
- **성능·운영 안정성 개선**: N+1 해결로 댓글 400개 기준 쿼리 402회 → 3회. Java → Kotlin 전환 중 파일 스토리지 의존성을 분리해 데이터 마이그레이션 없이 약 80분 만에 CDN 도입. Flyway와 Caddy 기반 Blue-Green 배포로 수동 DDL 반영과 배포 중 중단 제거
- **관측성 구축**: Prometheus/Grafana, Alloy/Loki/Tempo로 메트릭·로그·트레이스 통합 모니터링. 디스크 고갈 장애 원인을 분석해 데이터 보존 정책과 Slack 장애 알림 도입
- **사용자 행동 데이터 기반 제품 개선**: GA4·Clarity로 데스크톱 이용 비중 78%를 확인하고 마크다운 에디터, 데스크톱 UI, 글쓰기 진입 흐름을 개선. 전년도 같은 학기 첫 15주 대비 게시글 작성 수 2.4배(44 → 107건)
- **실시간 게임으로 신규 사용자 유입**: WebSocket 기반 실시간 게임을 8일 만에 출시. 550명 참여, 30명 이상 규모 학생회 1곳 신규 확보
- **AI 기반 개발·검증 환경**: Rules·Skills로 개발 규칙을 표준화하고 Konsist로 아키텍처 규칙 12개를 CI에서 자동 검증. 평가 에이전트로 36건 평가 중 PR 전 실제 결함 5건 발견

### 2. flex | Product Engineer Intern (2026.07 - 2026.10)
> **Role:** Product Engineer (Kotlin, Spring, Next.js, Kafka, K8s)
- **근무 현황 공유 기능 E2E 개발**: 근태 정보를 조직별 Slack 채널에 예약 공유하는 기능을 DB 스키마, API, 예약 발송, Next.js UI까지 구현. DM 중심이던 Kafka 메시지 구조를 확장해 채널 발송 지원
- **UT 기반 제품 방향 변경**: 출시 전 사내 UT를 직접 기획·진행하고, 관리자 중심 설정을 구성원 개인 설정 방식으로 바꾸자고 제안. PM·Lead와 합의 후 재구현

### 3. AhnLab 인공지능 개발실 | 인턴 (2025.06 - 2025.12)
> **Role:** LLM 리소스 관리, LLMOps (Python, K8s, ArgoCD)
- **LLM 리소스 버전 관리 자동화**: 리소스 간 버전 의존성 검증·동기화 도구를 개발해 버전 정합 작업 10분 → 1분
- **배포 후 적용·검증 자동화**: ArgoCD PostSync Hook으로 리소스 적용 Job을 실행하고, LLM–WAS–MCP Server 통합 테스트 도입
- **빌드 시간 단축**: pytest 병렬화와 불필요한 테스트 정리로 빌드 시간 8분 → 4분

### 4. Leenk | 네트워킹 강화 커뮤니티 서비스 (2025.03 - 2026.01)
> **Role:** Lead, Backend Engineer
- **공감 기능 동시성 문제 해결**: Testcontainers 재현 실험에서 동시 요청 150건 중 데드락 실패 144건 → 0건. InnoDB 잠금 구조와 SQL 실행 순서를 분석해 원인을 찾고, 비관적 락·낙관적 락·원자적 UPDATE의 처리량과 응답 시간 비교

<br>

## 🛠 Stack

### Languages
<p>
  <img src="https://img.shields.io/badge/kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white">
  <img src="https://img.shields.io/badge/java-007396?style=flat-square&logo=JAVA&logoColor=white">
  <img src="https://img.shields.io/badge/python-3776AB?style=flat-square&logo=python&logoColor=white">
</p>

### Frameworks & Libraries
<p>
  <img src="https://img.shields.io/badge/spring-6DB33F?style=flat-square&logo=spring&logoColor=white">
  <img src="https://img.shields.io/badge/springboot-6DB33F?style=flat-square&logo=springboot&logoColor=white">
  <img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white">
  <img src="https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white">
  <img src="https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white">
</p>

### Database & Caching
<p>
  <img src="https://img.shields.io/badge/mysql-4479A1?style=flat-square&logo=mysql&logoColor=white">
  <img src="https://img.shields.io/badge/mongodb-47A248?style=flat-square&logo=mongodb&logoColor=white">
  <img src="https://img.shields.io/badge/redis-DC382D?style=flat-square&logo=redis&logoColor=white">
  <img src="https://img.shields.io/badge/DynamoDB-4053D6?style=flat-square&logo=amazondynamodb&logoColor=white">
</p>

### Infrastructure & DevOps
<p>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white">
  <img src="https://img.shields.io/badge/docker-2496ED?style=flat-square&logo=docker&logoColor=white">
  <img src="https://img.shields.io/badge/kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white">
  <img src="https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white">
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white">
</p>

### Observability & Testing
<p>
  <img src="https://img.shields.io/badge/prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white">
  <img src="https://img.shields.io/badge/grafana-F46800?style=flat-square&logo=grafana&logoColor=white">
  <img src="https://img.shields.io/badge/Testcontainers-291A3F?style=flat-square&logo=testcontainers&logoColor=white">
</p>

<br>
