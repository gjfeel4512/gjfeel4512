<!-- Header -->
![header](https://capsule-render.vercel.app/api?type=waving&color=0:334155,100:64748b&height=160&section=header&text=Gamjung%20Pil&fontSize=40&fontColor=ffffff&desc=Data%20Engineering%20%7C%20Backend%20%7C%20Cloud&descSize=16&descAlignY=72)

## 안녕하세요, 필감중입니다

<p align="center">
  <b>공공기관 재무·결산 시스템에서 "숫자가 왜 맞는지"를 다루던 경험을 바탕으로,</b><br>
  <b>데이터가 신뢰할 수 있는 약속(계약)으로 흐르는 파이프라인을 설계하는 데이터 엔지니어를 지향합니다.</b>
</p>

3년 8개월간 공공 재무·결산 시스템(채권관리, 전력거래정산, 국가결산)을 Java/Spring으로 개발했고,
지금은 **데이터 계약 설계, Airflow/Spark 파이프라인, AWS 인프라, AI Agent 개발**로 영역을 넓히고 있습니다.

<p align="center">
  <a href="https://github.com/gjfeel4512"><img src="https://img.shields.io/badge/GitHub-gjfeel4512-334155?style=flat-square&logo=github&logoColor=white"/></a>
  <a href="mailto:gamjung0928@naver.com"><img src="https://img.shields.io/badge/Email-gamjung0928@naver.com-334155?style=flat-square&logo=maildotru&logoColor=white"/></a>
</p>

---

## Tech Stack

**Data Engineering** &nbsp;
![Python](https://img.shields.io/badge/Python-334155?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-334155?style=flat-square&logo=mysql&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-334155?style=flat-square&logo=apachespark&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-334155?style=flat-square&logo=oracle&logoColor=white)

**Pipeline & Orchestration** &nbsp;
![Airflow](https://img.shields.io/badge/Airflow-334155?style=flat-square&logo=apacheairflow&logoColor=white)
![Step Functions](https://img.shields.io/badge/Step_Functions-334155?style=flat-square&logo=amazonaws&logoColor=white)
![Lambda](https://img.shields.io/badge/Lambda-334155?style=flat-square&logo=awslambda&logoColor=white)

**Data Platform** &nbsp;
![S3](https://img.shields.io/badge/S3-334155?style=flat-square&logo=amazons3&logoColor=white)
![Glue](https://img.shields.io/badge/Glue-334155?style=flat-square&logo=amazonaws&logoColor=white)
![Athena](https://img.shields.io/badge/Athena-334155?style=flat-square&logo=amazonaws&logoColor=white)
![Iceberg](https://img.shields.io/badge/Iceberg-334155?style=flat-square&logo=apacheiceberg&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_/_pgvector-334155?style=flat-square&logo=postgresql&logoColor=white)

**Cloud & Infrastructure** &nbsp;
![AWS](https://img.shields.io/badge/AWS-334155?style=flat-square&logo=amazonaws&logoColor=white)
![EKS](https://img.shields.io/badge/EKS-334155?style=flat-square&logo=amazoneks&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-334155?style=flat-square&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-334155?style=flat-square&logo=docker&logoColor=white)
![CloudWatch](https://img.shields.io/badge/CloudWatch-334155?style=flat-square&logo=amazonaws&logoColor=white)

**AI / Agent** &nbsp;
![Bedrock](https://img.shields.io/badge/Bedrock-334155?style=flat-square&logo=amazonaws&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-334155?style=flat-square)
![Spec Kit](https://img.shields.io/badge/Spec_Kit_(SDD)-334155?style=flat-square)

**Application (경력)** &nbsp;
![Java](https://img.shields.io/badge/Java-334155?style=flat-square&logo=openjdk&logoColor=white)
![Spring](https://img.shields.io/badge/Spring-334155?style=flat-square&logo=spring&logoColor=white)
![WebSquare](https://img.shields.io/badge/WebSquare-334155?style=flat-square)
![Nexacro](https://img.shields.io/badge/Nexacro-334155?style=flat-square)

---

## Projects

### smokestack-guard — 굴뚝 배출가스 데이터 파이프라인·AI 사전경고 시스템
`2026.10 ~` · 최종 프로젝트 · [GitHub](https://github.com/SungChul23/smokestack-guard)

> SK플래닛 AI 데이터 엔지니어 부트캠프 기업연계 최종 프로젝트 (5인 팀)
> 미국 EPA·대만 CEMS·한국 TMS 데이터를 통합해, 배출 허용기준의 90%에 도달하기 60분 전 미리 경고합니다.
> 저는 **데이터 계약·Silver·ML-ready(C파트)** 를 담당했습니다.

**Data Contract & Silver**
- 형식이 다른 3개 소스를 공통 9컬럼 + 소스별 컬럼 계약으로 통합, ML-ready 37컬럼 스키마 확정
- 원본 데이터 정렬 미지정으로 발생한 중복·누락을 발견해 재수집 → 분류 학습 가능 행 **+43.6%**
- Apache Iceberg로 Silver 테이블을 원자적으로 교체(진행 중 재시작해도 반쪽 상태 노출 없음)

**Dual Implementation & Validation**
- 같은 정제 규칙을 pandas(기준)와 Spark(AWS Glue)에 이중 구현
- **36개월치** 데이터 키 단위 전수 비교 + 표본 1,000행 독립 재계산으로 일치 검증
- 매일 새벽 자동으로 규칙 이탈 여부를 감시하는 계약 검사 도구 구축

**Incident Response**
- 데이터 제공처의 **62시간** 공개 중단을 입력 부재로 정확히 진단(코드 결함 아님)
- 복구 확인 후 평가 구간에서 해당 시간대를 정확히 제외 처리

**Process**
- Spec Kit으로 spec → plan → tasks를 먼저 작성하는 SDD 방식으로 개발
- AI 코딩 도구(Claude Code) 활용, 계약 변경 시 PR로 팀 전체에 공지

`Python` `PySpark` `AWS S3` `Glue` `Step Functions` `Iceberg` `Terraform` `Spec Kit`

---

### AI_AGENT_PJT — DART 공시 기반 재무 분석 AI Agent
3인 팀 · [GitHub](https://github.com/gjfeel4512/AI_AGENT_PJT)

> 전체 88커밋 중 77커밋 담당
> DART(전자공시) 데이터를 근거로 재무 수치를 조회·분석하는 Claude 툴콜링 Agent

**Agent / Financial Logic**
- 재무비율 계산, 업종 평균 대비 이상치 탐지(z-score), ROE 듀폰 분해 등 분석 도구 5종 구현
- AWS Bedrock(Claude)과 연동한 툴콜링 Agent 본체 설계 (`agent/` 31커밋 중 30커밋 담당)
- Postgres 캐싱으로 DART 재조회 비용 절감, Airflow 배치 DAG로 파일럿 40개사 재무데이터 사전 적재

**Infrastructure**
- Terraform으로 네트워크·EKS·벡터DB(RDS+pgvector) 인프라 전체 구축 (`terraform/` 20커밋 전부 담당)
- 팀원 EKS 권한을 네임스페이스 단위로 분리, 자격증명 로그 노출·토큰 캐시 취약점 등 보안 이슈 수정

`Python` `AWS Bedrock` `Terraform` `EKS` `PostgreSQL/pgvector` `Airflow`

---

### Pipeline_pjt (GOLDLINE) — 유튜브 트렌드 데이터 파이프라인
4인 팀 · SK플래닛 부트캠프 · [GitHub](https://github.com/gjfeel4512/pipeline_pjt-portfolio)

> 유튜브 트렌드 영상 데이터를 Bronze → Silver → Gold로 가공하고 Step Functions로 전체 흐름 자동화

- Silver/Gold Airflow DAG 설계 및 Terraform 인프라(S3·Glue·IAM·CloudWatch·Step Functions) 구축
- Gold 테이블 파티션의 타임존 버그를 직접 추적해 수정
- 팀원과의 Terraform 리소스 중복 설계 충돌을 조율해 4단계 오케스트레이터로 통합

`Python` `Apache Airflow` `Terraform` `AWS Step Functions`

---

## Career

**주식회사 아이티아이즈** — SW 개발 (선임 → 책임) `2022.09 ~ 2026.05`

공공기관 전산시스템 개발 (전 프로젝트 Java 기반, 전력거래시스템에서 Spring 활용)

| 기간 | 프로젝트 |
|------|----------|
| 2022.09 ~ 2022.12 | 충청남도교육청 교육연수 플랫폼 (프론트엔드 — WebSquare·Nexacro) |
| 2023.01 ~ 2023.08 | 한국자산관리공사 차세대 채권관리시스템 |
| 2023.09 ~ 2024.07 | 전력거래시스템(MMS) 구축 사업 (DB 설계·회원관리·전력거래 업무) |
| 2024.10 ~ 2025.07 | 국가결산보고서 개편시스템 구축 사업 |
| 2025.08 ~ 2026.04 | 재정시스템 연계 기능개선·국가결산체계 개편 고도화 |

---

## Certifications

| 취득일 | 자격증 |
|--------|--------|
| 2024.09 | SQLD (SQL개발자) — 한국데이터산업진흥원(KDATA) |

<!-- Footer -->
![footer](https://capsule-render.vercel.app/api?type=waving&color=0:64748b,100:334155&height=90&section=footer)
