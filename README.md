<!-- Header -->
![header](https://capsule-render.vercel.app/api?type=waving&color=0:1d4ed8,100:0ea5e9&height=200&section=header&text=Gamjung%20Pil&fontSize=48&fontColor=ffffff&animation=twinkling&desc=Java%20Backend%20%7C%20Data%20Pipeline%20%7C%20Cloud&descSize=20&descAlignY=75)

<br>

## 👋 안녕하세요, 필감중입니다

<p align="center">
  <b>공공기관 재무·결산 시스템에서 "숫자가 왜 맞는지"를 다루던 경험을 바탕으로,</b><br>
  <b>데이터 파이프라인으로 영역을 확장하는 Java 백엔드 개발자입니다.</b>
</p>

<br>

3년 8개월간 공공 재무·결산 시스템(채권관리, 전력거래, 국가결산)을 Java/Spring으로 개발했고,
지금은 **데이터 계약 설계, Airflow/Spark 파이프라인, AWS 인프라, AI Agent 개발**로 영역을 넓히고 있습니다.

<p align="center">
  <a href="https://github.com/gjfeel4512">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  &nbsp;
  <a href="mailto:gamjung0928@naver.com">
    <img src="https://img.shields.io/badge/gamjung0928@naver.com-03C75A?style=for-the-badge&logo=naver&logoColor=white"/>
  </a>
</p>

---

## 🛠 Tech Stack

### Data Engineering
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=mysql&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=flat&logo=oracle&logoColor=white)

### Pipeline & Orchestration
![Apache Airflow](https://img.shields.io/badge/Apache_Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white)
![AWS Step Functions](https://img.shields.io/badge/Step_Functions-FF4F8B?style=flat&logo=amazonaws&logoColor=white)
![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-FF9900?style=flat&logo=awslambda&logoColor=white)

### Data Platform
![Amazon S3](https://img.shields.io/badge/Amazon_S3-569A31?style=flat&logo=amazons3&logoColor=white)
![AWS Glue](https://img.shields.io/badge/AWS_Glue-8C4FFF?style=flat&logo=amazonaws&logoColor=white)
![Amazon Athena](https://img.shields.io/badge/Amazon_Athena-232F3E?style=flat&logo=amazonaws&logoColor=white)
![Apache Iceberg](https://img.shields.io/badge/Apache_Iceberg-0B6EF6?style=flat&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL%20%2F%20pgvector-4169E1?style=flat&logo=postgresql&logoColor=white)

### Cloud & Infrastructure
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)
![EKS](https://img.shields.io/badge/EKS-FF9900?style=flat&logo=amazoneks&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![CloudWatch](https://img.shields.io/badge/CloudWatch-FF4F8B?style=flat&logo=amazonaws&logoColor=white)

### AI / Agent
![Amazon Bedrock](https://img.shields.io/badge/Amazon_Bedrock-8b5cf6?style=flat&logo=amazonaws&logoColor=white)
![Claude](https://img.shields.io/badge/Claude_Code-D97757?style=flat&logoColor=white)
![Spec Kit](https://img.shields.io/badge/Spec%20Kit%20(SDD)-111827?style=flat&logoColor=white)

### Application (경력)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring](https://img.shields.io/badge/Spring-6DB33F?style=flat&logo=spring&logoColor=white)
![WebSquare](https://img.shields.io/badge/WebSquare-004C97?style=flat&logoColor=white)
![Nexacro](https://img.shields.io/badge/Nexacro-00457C?style=flat&logoColor=white)

---

## 🚀 Data Engineering Project

### [최종 프로젝트] 🏭 smokestack-guard — 굴뚝 배출가스 데이터 파이프라인·AI 사전경고 시스템 `2026.10 ~`

[![Repo](https://img.shields.io/badge/GitHub-smokestack--guard-181717?style=flat&logo=github)](https://github.com/SungChul23/smokestack-guard)

> SK플래닛 AI 데이터 엔지니어 부트캠프 기업연계 최종 프로젝트 (5인 팀)
> 대만 CEMS로 학습해 국내 TMS에 적용하며, 60분 안에 배출허용기준 90%에 닿을 굴뚝을 미리 경고합니다.
> 저는 **데이터 계약·Silver·ML-ready(C파트)** 를 담당했습니다.

#### Data Contract & Silver
- 형식이 다른 데이터 소스를 공통 9컬럼 + 소스별 컬럼 계약으로 통합, ML-ready 37컬럼 스키마 확정
- 원본 데이터 정렬 미지정으로 발생한 중복·누락을 발견해 재수집 → 분류 학습 가능 행 **+43.6%**
- Apache Iceberg로 Silver 테이블을 원자적으로 교체(진행 중 재시작해도 반쪽 상태 노출 없음)

#### Dual Implementation & Validation
- 같은 정제 규칙을 pandas(기준)와 Spark(AWS Glue)에 이중 구현
- **36개월치** 데이터 키 단위 전수 비교 + 표본 1,000행 독립 재계산으로 일치 검증
- 매일 새벽 자동으로 규칙 이탈 여부를 감시하는 계약 검사 도구 구축

#### Incident Response
- 데이터 제공처의 **62시간** 공개 중단을 입력 부재로 정확히 진단(코드 결함 아님)
- 복구 확인 후 평가 구간에서 해당 시간대를 정확히 제외 처리

#### Process
- Spec Kit으로 spec → plan → tasks를 먼저 작성하는 SDD 방식으로 개발
- AI 코딩 도구(Claude Code) 활용, 계약 변경 시 PR로 팀 전체에 공지

`Python` `PySpark` `AWS S3` `Glue` `Step Functions` `Iceberg` `Terraform` `Spec Kit`

---

### 💰 AI_AGENT_PJT — DART 공시 기반 재무 분석 AI Agent

[![Repo](https://img.shields.io/badge/GitHub-AI__AGENT__PJT-181717?style=flat&logo=github)](https://github.com/gjfeel4512/AI_AGENT_PJT)

> 3인 팀 프로젝트, 전체 88커밋 중 77커밋 담당
> DART(전자공시) 데이터를 근거로 재무 수치를 조회·분석하는 Claude 툴콜링 Agent

#### Agent / Financial Logic
- 재무비율 계산, 업종 평균 대비 이상치 탐지(z-score), ROE 듀폰 분해 등 분석 도구 4종 구현
- AWS Bedrock(Claude)과 연동한 툴콜링 Agent 본체 설계 (`agent/` 31커밋 중 30커밋 담당)
- Postgres 캐싱으로 DART 재조회 비용 절감, Airflow 배치 DAG로 파일럿 40개사 재무데이터 사전 적재

#### Infrastructure
- Terraform으로 네트워크·EKS·벡터DB(RDS+pgvector) 인프라 전체 구축 (`terraform/` 20커밋 전부 담당)
- 팀원 EKS 권한을 네임스페이스 단위로 분리, 자격증명 로그 노출·토큰 캐시 취약점 등 보안 이슈 수정

`Python` `AWS Bedrock` `Terraform` `EKS` `PostgreSQL/pgvector` `Airflow`

---

### 📺 Pipeline_pjt (GOLDLINE) — 유튜브 트렌드 데이터 파이프라인

[![Repo](https://img.shields.io/badge/GitHub-pipeline__pjt--portfolio-181717?style=flat&logo=github)](https://github.com/gjfeel4512/pipeline_pjt-portfolio)

> SK플래닛 부트캠프 팀 프로젝트 (4인 팀)
> 유튜브 트렌드 영상 데이터를 Bronze → Silver → Gold로 가공하고 Step Functions로 전체 흐름 자동화

- Silver/Gold Airflow DAG 설계 및 Terraform 인프라(S3·Glue·IAM·CloudWatch·Step Functions) 구축
- Gold 테이블 파티션의 타임존 버그를 직접 추적해 수정
- 팀원과의 Terraform 리소스 중복 설계 충돌을 조율해 4단계 오케스트레이터로 통합

`Python` `Apache Airflow` `Terraform` `AWS Step Functions`

---

## 💼 Career

### 주식회사 아이티아이즈 — SW 개발 (선임 → 책임) `2022.09 ~ 2026.05`

공공기관 전산시스템 개발 (전 프로젝트 Java 기반, 전력거래시스템에서 Spring 활용)

| 기간 | 프로젝트 |
|------|----------|
| 2022.09 ~ 2022.12 | 충청남도교육청 교육연수 플랫폼 (홈페이지 화면 개발 — Java·PostgreSQL·HTML/CSS) |
| 2023.01 ~ 2023.08 | 한국자산관리공사 차세대 채권관리시스템 |
| 2023.09 ~ 2024.07 | 전력거래시스템(MMS) 구축 사업 (회원관리·시장운영지원, 권한관리 DB 설계 지원) |
| 2024.10 ~ 2025.07 | 국가결산보고서 개편시스템 구축 사업 |
| 2025.08 ~ 2025.11 | 한국재정정보원 재정시스템 연계 기능개선 |
| 2026.01 | 한국주택금융공사 국가결산체계 개편 연계시스템 |
| 2026.02 ~ 2026.04 | 농협중앙회 결산시스템 고도화 |

---

## 🏅 Certifications

| 취득일 | 자격증 |
|--------|--------|
| 2024.09 | SQLD (SQL개발자) — 한국데이터산업진흥원(KDATA) |

---

## 📊 GitHub

<p align="center">
  <img
    src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=gjfeel4512&theme=default"
    height="165"
  />
  <img
    src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=gjfeel4512&theme=default"
    height="165"
  />
</p>

<p align="center">
  <img
    src="https://ghchart.rshah.org/1d4ed8/gjfeel4512"
    alt="contribution graph"
  />
</p>

<p align="center">
  <img
    src="https://streak-stats.demolab.com?user=gjfeel4512&hide_border=true&theme=transparent"
    height="165"
  />
</p>

<p align="center">
  <img
    src="https://komarev.com/ghpvc/?username=gjfeel4512&style=flat-square&color=1d4ed8"
    alt="profile views"
  />
</p>

<p align="center">
  <b>Backend · Data Engineering · Cloud</b>
</p>

<!-- Footer -->
![footer](https://capsule-render.vercel.app/api?type=waving&color=0:0ea5e9,100:1d4ed8&height=120&section=footer)
