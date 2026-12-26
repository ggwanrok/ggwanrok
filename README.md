# 문관록

**Backend & Infra Developer**

백엔드 개발과 인프라 운영을 맡아 온 문관록입니다.

백엔드 프로젝트에 CI/CD를 구축하면서 서비스가 실행되는 환경에 관심을 갖게 됐습니다.<br>
그 뒤로 클라우드를 공부하며, EC2 배포에서 시작해 Kubernetes와 GitOps, 모니터링까지 다루는 범위를 넓혀 왔습니다.

문제가 생기면 애플리케이션과 실행 환경을 함께 살펴 원인을 찾습니다.

새로운 기술과 환경을 빠르게 익히며, 팀원의 강점과 협업 흐름을 파악해 원활하게 결과를 만들어갑니다.

[![Portfolio](https://img.shields.io/badge/Portfolio-2C4FA8?style=flat-square&logo=vercel&logoColor=white)](https://moongr.vercel.app)
[![Velog](https://img.shields.io/badge/Velog-20C997?style=flat-square&logo=velog&logoColor=white)](https://velog.io/@klmcw1004/series)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:gwanrok@gmail.com)

---

## Technologies

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white)

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS%20EC2-FF9900?style=flat-square)
![AWS EKS](https://img.shields.io/badge/AWS%20EKS-FF9900?style=flat-square)

![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

---

## Projects

### ArchiPedia (2026.11 - 2026.12)

**과거 설계 사례를 근거로 RFP의 아키텍처 초안을 만드는 AI 설계 지원 서비스**

<a href="https://youtu.be/iXefixnYsQo"><img src="https://img.youtube.com/vi/iXefixnYsQo/maxresdefault.jpg" alt="ArchiPedia 소개 영상" width="480"></a>

새 제안요청서(RFP)를 받을 때마다 설계 담당자가 과거 사례와 제약사항을 직접 찾아야 해, 시간이 오래 걸리고 근거를 남기기 어렵다는 문제에서 출발했습니다. 과거 사례를 지식으로 쌓고 이를 근거로 초안을 만드는 서비스를 개발했으며, 5인 팀에서 백엔드와 인프라를 맡았습니다.

**핵심 기여**

- **SSE 재연결 폭주로 발생한 502 장애 대응**<br>
  DB 커넥션 풀 고갈로 보이던 장애의 원인을 SSE 재연결에서 찾았습니다. 연결 한도를 넘어 끊긴 탭이 자동 재연결로 다른 탭을 밀어내고, 재연결마다 목록 조회가 뒤따라 부하가 증폭되고 있었습니다. 커넥션 풀을 늘리는 대신 원인인 연결 한도를 조정했습니다.

- **Redis Pub/Sub 기반 SSE 팬아웃**<br>
  SSE 연결은 인스턴스 메모리에 묶여 수평 확장을 어렵게 합니다. 이벤트를 Redis Pub/Sub으로 모든 인스턴스에 전파하고, 각 인스턴스가 자기 연결에만 전달하도록 설계했습니다. 이벤트는 변경 신호로만 쓰고 상태는 API에서 다시 읽어, 전달을 보장하지 않는 Pub/Sub의 한계를 보완했습니다.

- **네임스페이스 권한만으로 구성한 모니터링**<br>
  CRD와 ClusterRole을 쓸 수 없는 공유 EKS 클러스터에서 Operator 없이 Prometheus와 Grafana를 구성했습니다. API는 요청량, 오류율, 지연 시간을, 비동기 AI 작업은 처리 건수와 소요 시간을 지표로 구현했습니다.

- **GitOps 기반 CI/CD**<br>
  GitHub Actions는 이미지를 빌드해 매니페스트의 버전만 갱신하고, 클러스터 반영은 ArgoCD가 Git의 선언 상태를 동기화하는 pull 방식으로 구성했습니다. CI에는 클러스터 권한을 두지 않았습니다.

**그 밖에 한 일**: 화면설계서 작성, Vue 3 기반 프론트엔드 개발

**기술**: Python, FastAPI, PostgreSQL, Redis, Docker, Kubernetes (EKS), AWS ECR, AWS S3, GitHub Actions, ArgoCD, Prometheus, Grafana

### [숭민청원](https://github.com/SoongMinChungWon/SoongMin_spring_server) (2025.03 - 2025.08)

**학생 의견 접수부터 행정 답변까지 연결한 대학생 청원 플랫폼**

<a href="https://youtu.be/lQNtFkVswys"><img src="https://img.youtube.com/vi/lQNtFkVswys/maxresdefault.jpg" alt="숭민청원 시연 영상" width="480"></a>

학생의 의견이 게시되는 데서 끝나지 않고 실제 담당 부서의 답변까지 이어질 수 있도록, 청원 등록과 참여부터 담당 부서 전달, 회신 수집, 답변 반영까지의 행정 처리 흐름을 자동화한 서비스를 개발했습니다.

**핵심 기여**

- **청원 상태 전이와 메일 연동으로 행정 처리 자동화**<br>
  담당 부서 전달 이후의 수작업을 줄이기 위해, 참여 기준 충족부터 담당 부서 전달, 답변 대기, 답변 반영까지의 흐름을 청원 상태와 연결했습니다. Spring Mail(SMTP) 자동 발송과 Jakarta Mail(IMAPS) 회신 수집을 구현해 답변 저장 및 상태 갱신까지 자동화했습니다.

- **제한된 EC2 환경에서 인증 기능 운영 기반 구성**<br>
  Docker에서 Chrome과 ChromeDriver를 사용하는 인증 환경을 기존 애플리케이션과 함께 실행할 때의 메모리 부족 가능성에 대비했습니다. 서버 증설에 따른 지속 비용과 가용 디스크 공간을 고려해 Swap 영역을 선제적으로 구성했습니다.

- **반복 배포 작업을 줄이는 CI/CD 구축**<br>
  반복되는 빌드와 배포 작업을 자동화하기 위해 Docker Compose로 실행 환경을 구성하고, GitHub Actions 기반 CI/CD 파이프라인을 AWS EC2 배포 환경과 연결했습니다.

**성과**: 제15회 숭실대학교 캡스톤디자인 경진대회 장려상 수상

**기술**: Java, Spring Boot, Spring Mail (SMTP), Jakarta Mail (IMAPS), MySQL, Qdrant, Docker, Docker Compose, GitHub Actions, AWS EC2

### Other Projects

- **[SolveSync](https://solve-sync.vercel.app)** (2026) | 1인 기획, 개발, 운영 | [소개 영상](https://youtu.be/dpDNLZbdnY4)<br>
  프로그래머스와 백준에서 문제를 맞히면 크롬 확장이 풀이를 자동으로 기록하고, 그 기록으로 친구나 스터디와 함께 목표를 관리하는 코딩테스트 스터디 서비스입니다.

- **[LexGuard](https://github.com/ggwanrok/lexguard_rag)** (2025) | RAG 서버와 검색 파이프라인 담당 | [소개 영상](https://youtu.be/a1vg1WrbpxE)<br>
  계약서를 올리면 조항마다 법률 위험을 찾아 근거와 수정안까지 제시하는 AI 계약서 검토 서비스입니다.

- **[Minion 3D Modeling](https://github.com/ggwanrok/computer_graphics_project_minion)** (2025) | 개인 프로젝트<br>
  OpenGL로 미니언즈 캐릭터를 만들고 시점과 조명을 구현한 3D 모델링 프로젝트입니다.

- **[Pledge](https://github.com/ggwanrok/TeamProjects)** (2023) | 화면 구성과 로그인 담당 (3인 팀)<br>
  약속을 만들고, 약속에 참여한 사람들의 위치를 지도에서 확인하는 안드로이드 앱입니다.

---

## Education

- **SKALA (SK AI Leader Academy) 4기** | AI 서비스 개발 트랙 수료 | 2026.07 - 2026.12
- **숭실대학교 컴퓨터학부** | 2020.03 - 2026.08 | Overall GPA 3.91 / 4.5, Major GPA 4.25 / 4.5

## Awards

- **한이음 드림업(ICT멘토링) 공모전 창의 도전형 동상** | 과학기술정보통신부 | 2025.11.19
- **제15회 숭실대학교 캡스톤디자인 경진대회 장려상** | 숭실대학교 | 2025.10.01
- **숭실대학교 프로그래밍 대회 SCON 은상** | 숭실대학교 | 2025.05.17
- **Co-op AI 클라우드 트랙 우수 이수자 선발** | 숭실대학교 | 2025.12.20

## Certifications

- **정보처리기사** | 한국산업인력공단 | 2025.12.24
- **SQLD** | 한국데이터산업진흥원 | 2026.03.27
- **인공지능 Fundamental (숭실대학교)** | 한국공학교육인증원 | 2026.06.25
- **TOPCIT Level 3** | 정보통신기획평가원 | 2025.12.01
- **SAP Certified Associate - Back-End Developer - ABAP Cloud** | SAP | 2024.12.21 (2025.12.22 만료)

## Activities

- **Co-op AI 클라우드 트랙 수료** | 2025.09.01 - 2025.12.16
- **Co-op 클라우드트랙(AI-PaaS기초) 교과목 조교** | 2025.12.22 - 2026.01.14
- **숭실튜터링 36기 선형대수 튜터** | 2025.03.31 - 2025.06.06
- **숭실대학교 컴퓨터학부 문제해결 소모임 SCCC** | 2025 - 2026

[![Solved.ac Profile](http://mazassumnida.wtf/api/v2/generate_badge?boj=s090710s)](https://solved.ac/s090710s)
