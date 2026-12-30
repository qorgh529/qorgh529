[![Notion Portfolio](https://img.shields.io/badge/Notion_Portfolio-000000?style=for-the-badge&logo=notion&logoColor=white)](https://discovered-echinodon-22b.notion.site/7f606eb186c183f0bf3c01738996c796)
[![GitHub-qorgh529](https://img.shields.io/badge/GitHub-qorgh529-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/qorgh529)
[![Gmail-qorgh529@gmail.com](https://img.shields.io/badge/Gmail-qorgh529%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:qorgh529@gmail.com)
[![Kakao-qorgh529@kakao.com](https://img.shields.io/badge/Kakao-qorgh529%40kakao.com-FFCD00?style=for-the-badge&logo=kakaotalk&logoColor=black)](mailto:qorgh529@kakao.com)

## 👋 About Me

> **"클라우드를 안정적으로 운영하고, 반복되는 장애와 위협을 자동화로 해결하는 엔지니어 김성현입니다."**

- **멀티클라우드 운영 및 무장애 이관**: 실무에서 **MS Azure · AWS · NCP** 환경을 동시에 운영하며, 5개 라이브 게임 서비스(VM 약 150대)의 **AWS·NCP → Azure 이관**에 참여했습니다. 그중 2개 서비스(약 60대)를 맡아 MSP 담당자, 상사와 함께 재구축하고 장애 없이 전환했습니다.
- **클라우드 보안 및 대응 자동화**: 방화벽·NSG·VPN 등 네트워크 접근 제어를 직접 관리하고, L7(Application Gateway) 앞단의 비정상 대량 접속을 **1분 주기 스크립트로 탐지·자동 차단**하여 야간·주말 보안 공백을 해소했습니다.
- **컨테이너 & 멀티클라우드 아키텍처 확장**: **베스핀글로벌 멀티클라우드(AWS·Azure·GCP·NCP) 부트캠프(1,000시간)를 수료**하고 **Azure Fundamentals(AZ-900)** 를 취득했습니다. 개인 **홈랩 Kubernetes(GitOps)**, Amazon EKS, AWS–GCP 재해 복구(DR) 프로젝트로 경험을 넓혔습니다.

## 🏆 Key Achievements

| 핵심 영역 | 주요 성과 및 지표 | 적용 환경 · 기술 |
| :--- | :--- | :--- |
| **무장애&nbsp;클라우드&nbsp;이관** | 라이브 게임 서비스 5개(VM 약 150대) **AWS·NCP → Azure 무장애 전환**<br><sub>• 담당 2개 서비스(VM 약 60대)를 MSP 담당자, 상사와 함께 재구축하고 이관 일정 조율</sub> | `MS Azure` `AWS` `NCP` |
| **인프라&nbsp;비용&nbsp;최적화** | VM 배치 구조를 분석해 **Azure Dedicated Host 도입, 이관 전보다 월 비용 25% 절감** | `Azure Dedicated Host` `VM` |
| **보안&nbsp;위협&nbsp;자동&nbsp;차단** | IP당 1분 500회 이상 비정상 요청 탐지 시 **NSG Deny 자동 등록 및 메일 알림** 구현 | `Application Gateway` `Azure CLI` `NSG` |
| **접근&nbsp;통제&nbsp;강화** | 서버 접근을 **VPN 경유로 통일**하고 Azure 구독을 팀별 3개로 분리해 **접근 계정 20개 → 5개 축소** | `SoftEther VPN` `Azure RBAC` |
| **고가용성&nbsp;·&nbsp;관측성** | 멀티존 MIG 오토스케일링(2→4대 확장 검증) 및 **DB `DELETE` 감사 로그 실시간 Slack 알림** | `GCP Compute Engine` `Cloud Monitoring` |
| **EKS&nbsp;무중단&nbsp;운영** | 카나리 배포·graceful shutdown으로 **롤링 재시작 중 요청 실패 0건(923건)**, 450 req/s 부하에서 **KEDA·Karpenter 자동 확장(was 2→8, 노드 2→5)·5xx 0건** | `Amazon EKS` `Karpenter` `KEDA` `Gateway API` |
| **가상화&nbsp;·&nbsp;GitOps** | 사내 가상화 서버 **23대 운영** 및 홈랩 **K8s + Gitea + ArgoCD 자동 배포 파이프라인** 구축 | `VMware` `Proxmox` `Kubernetes` `ArgoCD` |

## 🛠️ Tech Stack

### Cloud & Virtualization
![Microsoft Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Amazon AWS](https://img.shields.io/badge/Amazon_AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Naver Cloud](https://img.shields.io/badge/Naver_Cloud-03C75A?style=flat-square&logo=naver&logoColor=white)
![VMware](https://img.shields.io/badge/VMware-607078?style=flat-square&logo=vmware&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=flat-square&logo=proxmox&logoColor=white)

### Container & GitOps
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Amazon EKS](https://img.shields.io/badge/Amazon_EKS-FF9900?style=flat-square&logo=amazoneks&logoColor=white)
![Karpenter & KEDA](https://img.shields.io/badge/Karpenter_%26_KEDA-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Gitea](https://img.shields.io/badge/Gitea-609926?style=flat-square&logo=gitea&logoColor=white)
![Nginx Ingress](https://img.shields.io/badge/Nginx_Ingress-009639?style=flat-square&logo=nginx&logoColor=white)
![cert-manager](https://img.shields.io/badge/cert--manager-326CE5?style=flat-square&logo=letsencrypt&logoColor=white)

### Network, Security & Monitoring
![Azure Firewall & NSG](https://img.shields.io/badge/Azure_Firewall_%26_NSG-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![SoftEther VPN](https://img.shields.io/badge/SoftEther_VPN-00599C?style=flat-square&logo=wireguard&logoColor=white)
![Azure Monitor](https://img.shields.io/badge/Azure_Monitor-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Cloud Monitoring](https://img.shields.io/badge/Cloud_Monitoring-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![CloudWatch](https://img.shields.io/badge/CloudWatch-FF4F8B?style=flat-square&logo=amazoncloudwatch&logoColor=white)
![Athena](https://img.shields.io/badge/Athena-8C4FFF?style=flat-square&logo=amazonaws&logoColor=white)
![Nagios](https://img.shields.io/badge/Nagios-000000?style=flat-square&logo=nagios&logoColor=white)
![Prometheus & Grafana](https://img.shields.io/badge/Prometheus_%26_Grafana-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white)

### OS, Middleware & Automation
![Rocky Linux & Ubuntu](https://img.shields.io/badge/Rocky_Linux_%26_Ubuntu-FCC624?style=flat-square&logo=linux&logoColor=black)
![Windows Server (IIS)](https://img.shields.io/badge/Windows_Server_%28IIS%29-0078D6?style=flat-square&logo=windows&logoColor=white)
![Apache & Tomcat](https://img.shields.io/badge/Apache_%26_Tomcat-F8DC75?style=flat-square&logo=apachetomcat&logoColor=black)
![PowerShell & Shell](https://img.shields.io/badge/PowerShell_%26_Shell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Azure CLI](https://img.shields.io/badge/Azure_CLI-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Git & GitHub](https://img.shields.io/badge/Git_%26_GitHub-F05032?style=flat-square&logo=git&logoColor=white)

<details>
<summary><b>📊 기술별 실무 숙련도 및 활용 근거 펼쳐보기 (Click)</b></summary>
<br>

| 기술 분야 | 숙련도 · 기간 | 핵심 실무 및 프로젝트 적용 내역 |
| :--- | :---: | :--- |
| **MS&nbsp;Azure** | **상**&nbsp;(30개월) | • VM · NSG · Application Gateway · Monitor 운영 및 AWS·NCP → Azure 이관<br>• Azure Dedicated Host 도입으로 월 25% 비용 절감 및 클라우드 보안 점검 |
| **네트워크&nbsp;접근&nbsp;보안** | **상**&nbsp;(28개월) | • NSG · 방화벽 정책 · 접근 제어 관리 및 오픈소스 VPN 경유 구성<br>• Application Gateway(L7) 비정상 접속 자동 차단 및 패킷·침해사고 분석 |
| **AWS&nbsp;·&nbsp;NCP** | **중**&nbsp;(28개월) | • 라이브 게임 서버 인프라 운영 및 Azure 환경으로의 단계적 무장애 이관<br>• Amazon EKS 기반 3-Tier 서비스 구축·운영 (VPC·RDS Multi-AZ·WAF·IRSA·CodeBuild를 스크립트로 재현) |
| **VMware&nbsp;·&nbsp;Proxmox** | **중**&nbsp;(28개월) | • 사내 가상화 서버 23대 운영 관리 및 Proxmox 기반 개발·테스트 환경 구축 |
| **GCP&nbsp;·&nbsp;Kubernetes** | **중**&nbsp;(집중&nbsp;과정) | • GCP 3-Tier 고가용성 아키텍처 구축, AWS–GCP 멀티클라우드 DR 최종 프로젝트(VetCore) 완료<br>• 홈랩 Kubernetes + Gitea + ArgoCD 기반 GitOps 자동 배포 파이프라인 구축 |

</details>

## 🚀 Featured Projects

### 1. Amazon EKS 기반 3-Tier 서비스 운영 (`eks-petclinic-3tier`)
- **Repository**: [github.com/qorgh529/eks-petclinic-3tier](https://github.com/qorgh529/eks-petclinic-3tier)
- **기간 및 규모**: `2026.10` (10-22 ~ 10-28) · 1인 개인 프로젝트 (베스핀글로벌 부트캠프 중간프로젝트 II)
- **개요**: WAR 기반 Spring PetClinic을 컨테이너로 만들어 AWS 서울 리전 **EKS 1.36**에 올리고, 고가용성·자동 확장·보안·관측성·무중단 배포·백업·비용 관리를 **VPC부터 배포까지 스크립트와 매니페스트로 재현 가능하게** 구축
- **아키텍처 흐름**: `사용자 → Route 53 → WAF · ALB(HTTPS) → NGINX Gateway Fabric(HTTPRoute 카나리 90:10) → web(Nginx) → was(Tomcat 11) → RDS MySQL 8.4 Multi-AZ(TLS)`

<details>
<summary><b>🔍 핵심 구현 및 검증 결과 보기 (Click)</b></summary>

- **카나리 배포**: 0%에서 `X-Canary` 헤더로 web → was → DB 경로를 검증한 뒤 개방, 비율 변경만으로 **약 3초 롤백** → 잘못된 이미지 배포 2회를 사용자 영향 없이 차단
- **자동 확장**: was는 KEDA(요청률), web은 HPA(CPU), 노드는 Karpenter(On-Demand 우선·Spot 확장) → **k6 450 req/s에서 was 2→8개, 노드 2→5대, 276,139건 중 5xx 0건, p95 48 ms**
- **보안**: WAF 관리형 규칙 + 직원 경로 IP 허용(우회 시도 5종 모두 403), 컨트롤러별 IRSA로 정적 키 제거, NetworkPolicy 기본 차단, DB 계정 3분리, Secrets Manager + ESO
- **관측성**: Prometheus·Grafana·Alertmanager(Slack), OpenTelemetry → Tempo 분산 트레이싱으로 stable/canary 버전별 RED 비교
- **주요 트러블슈팅 (19건 중)**:
  1. **롤링 재시작 중 502/504**: Pod 종료와 EndpointSlice 제외 사이 틈을 `preStop` 15초로 메워 **요청 실패 707건 중 2건 → 923건 중 0건**
  2. **롤아웃 후 Pod가 한 AZ로 쏠림**: 분산 계산에 구버전 Pod가 포함되는 문제를 `matchLabelKeys: [pod-template-hash]` 로 해결
  3. **404에 5xx 오경보**: Tomcat `errorCount` 가 4xx까지 세는 것을 확인하고 OTel 상태 코드 기반 규칙 + promtool 테스트로 교체

</details>

### 2. VetCore: AWS–GCP 멀티클라우드 DR (최종 프로젝트)
- **Repository**: [core-app](https://github.com/qorgh529/core-app) · [core-infra](https://github.com/qorgh529/core-infra) · [core-gitops](https://github.com/qorgh529/core-gitops) (팀 원본: [bespin-CORE](https://github.com/bespin-CORE))
- **기간 및 규모**: `2026.11–2026.12` · 5인 팀 프로젝트 (**담당: CI/CD · GitOps · 모니터링 · 로그 · 알림**, 비용 관리는 공동)
- **개요**: 희귀질환 반려동물 진료 예약 플랫폼

<details>
<summary><b>🔍 담당 구현 및 팀 결과 보기 (Click)</b></summary>

- **CI/CD · GitOps**: GitHub Actions에서 한 번 빌드한 이미지를 ECR과 Artifact Registry에 같은 커밋 태그로 push하고, 태그 PR과 Argo CD로 배포
- **인증**: OIDC·WIF 인증으로 장기 키 제거
- **모니터링 · 알림**: Grafana 대시보드 6개와 알림 규칙 11개, Slack 4채널 구성, 알림 시험 18건 통과
- **로그**: Athena 저장 쿼리 6종, 스캔 1GB 상한
- **팀 결과**: 목표 1,200 RPS 부하 테스트 에러율 0% · RTO 33분 20초 · RPO 0.1초 미만

</details>

### 3. GCP 3-Tier 구축 프로젝트 NOVA (PROFIT 동물병원 Lift & Shift)
- **Repository**: [github.com/bespin-nova/WAS](https://github.com/bespin-nova/WAS) · [github.com/bespin-nova/WEB](https://github.com/bespin-nova/WEB)
- **기간 및 규모**: `2026.09–2026.10` · 4인 팀 프로젝트 (**본인 역할: WAS 및 모니터링 담당**)
- **아키텍처 흐름**: `사용자 → Cloud Armor · External HTTPS LB · Cloud CDN → WEB MIG(Apache) → Internal NLB(8080) → WAS MIG(Tomcat) → PSC → Cloud SQL HA` (SSH는 IAP 전용, 방화벽 태그+CIDR 최소 권한 허용)

<details>
<summary><b>🔍 핵심 구현 및 트러블슈팅 상세 보기 (Click)</b></summary>

- **고가용성 WAS 구성**: Tomcat 골든 이미지 제작 및 멀티존(Zone A·C) MIG 구성, 오토스케일링(2~6대) 및 오토힐링 적용 → **부하 테스트 시 2대에서 4대로 자동 확장 검증**
- **관측성 및 Slack 실시간 알림 4종**: WAS 5xx 에러 급증, WAS 애플리케이션 오류, Cloud SQL Failover, **감사 로그 기반 DB `DELETE` 쿼리 실행 감지 시 실행 계정·쿼리·복구 절차를 Slack으로 즉시 전송**
- **트러블슈팅**: 배포 후 모바일 환경에서 메뉴가 동작하지 않는 원인이 Bootstrap 3와 jQuery 3.5.1 간 버전 비호환임을 규명하고, jQuery 1.9.1로 변경하여 정상화

</details>

### 4. 홈랩 Kubernetes & ArgoCD GitOps 파이프라인 (`homelab-k8s`)
- **Repository**: [github.com/qorgh529/homelab-k8s](https://github.com/qorgh529/homelab-k8s)
- **기간 및 규모**: `2026.04 시작` (현재 운영 종료) · 1인 개인 구축 프로젝트
- **환경**: Docker Desktop 내장 Kubernetes (웹 포털 코드는 AI 도움을 받아 작성)
- **아키텍처 흐름**: `사용자 → 라우터(80/443 포트포워딩) → Nginx Ingress Controller (cert-manager Let's Encrypt TLS) → hub / web-portal(FastAPI · PostgreSQL PVC) / gitea / argocd`

<details>
<summary><b>🔍 핵심 구현 및 주요 트러블슈팅(18건 중 대표 사례) 보기 (Click)</b></summary>

- **End-to-End GitOps**: 자체 호스팅 Gitea 저장소 및 레지스트리와 ArgoCD를 연동하여 `git push` 시 자동 동기화·배포 파이프라인 완성
- **보안 및 이상 감지 알림**: 로그인 API 분당 5회 Rate Limit 적용으로 브루트포스 방어, APScheduler 기반 Pod 상태(1분 주기)·인증서 만료(24시간 주기) 감시 및 Discord/Gmail 알림 연동
- **주요 트러블슈팅**:
  1. **헤어핀 NAT 환경에서 cert-manager 인증서 발급 실패**: 내부 클러스터에서 외부 도메인 접근 시 루프백 실패 원인을 분석하여 **CoreDNS에 내부 도메인을 등록**해 HTTP-01 챌린지 해결
  2. **Backend Pod CrashLoopBackOff**: DB 연결을 기다리는 동안 liveness probe가 먼저 실패하는 것을 확인하고, `initialDelaySeconds: 60` · `failureThreshold: 5`로 조정해 해결
  3. **Ingress host+path 충돌**: 기존 Ingress가 `/` 경로를 점유해 새 Ingress 생성이 거부되는 것을 확인하고, 포털을 `/portal` 경로로 먼저 옮겨 해결

</details>

### 5. Kubernetes Pod 생성 내부 동작 시각화 (`kube`)
- **Repository**: [github.com/qorgh529/kube](https://github.com/qorgh529/kube)
- **개요**: `kubectl`로 Pod 6개를 배포할 때 클러스터 내부 컴포넌트(`kube-apiserver`, `etcd`, `Deployment/ReplicaSet Controller`, `kube-scheduler`, `kubelet`, `CRI/CNI/CSI`, `cloud-controller-manager`)가 상호작용하는 **11단계 메커니즘을 Draw.io 다이어그램과 인터랙티브 HTML로 시각화**한 학습 레포지토리

## 💼 Work Experience & Education

### Work Experience

| 기간 | 회사&nbsp;·&nbsp;직무 | 주요 수행 업무 및 성과 |
| :---: | :--- | :--- |
| `2025.12–2026.03` | **(주)유성씨앤아이**<br><sub>SE&nbsp;·&nbsp;대리</sub> | • 범정부통합창구 2차 사업의 공공 클라우드 네트워크 자원 신청·구성 상태 모니터링<br>• MSP·대외기관과 협업해 연계 장애 대응 |
| `2025.02–2025.04` | **오엠티아이코리아(주)**<br><sub>SE&nbsp;·&nbsp;인턴(수습)</sub> | • 사내 인프라 및 Azure 클라우드 보안 점검 수행<br>• VM마다 따로 보던 MSSQL 로그인 실패 로그를 Azure Portal에서 한 번에 확인하도록 통합 |
| `2022.02–2024.06` | **(주)무브인터렉티브**<br><sub>SE&nbsp;·&nbsp;사원</sub> | • 5개 라이브 게임 서비스 AWS·NCP → Azure 이관 참여(2개 서비스 담당), 접근 계정 20개 → 5개 축소, 월 비용 25% 절감<br>• L7 비정상 접속 자동 차단 구축 및 사내 가상화 서버(23대)·헬프데스크 운영 |

### Education & Training

| 기간 | 교육기관&nbsp;·&nbsp;과정 | 주요 학습 및 수행 내용 |
| :---: | :--- | :--- |
| `2026.06–2026.12` | **베스핀글로벌**<br><sub>멀티클라우드&nbsp;부트캠프&nbsp;5회차&nbsp;(1,000h)&nbsp;·&nbsp;수료</sub> | • AWS · Azure · GCP · NCP 멀티클라우드 인프라 구축 및 운영<br>• GCP 3-Tier 아키텍처 구축 팀 프로젝트, Amazon EKS 3-Tier 개인 프로젝트 수행, AWS–GCP 멀티클라우드 DR 최종 팀 프로젝트(VetCore) 완료 |
| `2020.03–2020.09` | **코리아AI아카데미**<br><sub>정보시스템&nbsp;보안&nbsp;운영·사고분석&nbsp;(868h)</sub> | • Linux/Windows 서버 운영 및 네트워크(VLAN·라우팅·Wireshark 패킷 분석)<br>• 모의해킹·취약점·침해사고 분석 및 보안 솔루션(Firewall·VPN) 운영 |
| `2016.03–2020.02` | **인하공업전문대학**<br><sub>금속재료과&nbsp;·&nbsp;전문학사&nbsp;졸업</sub> | • 금속재료 전공 |

### Certification

| 취득 | 자격명 | 발급기관 |
| :---: | :--- | :--- |
| `2026.12` | **Microsoft Certified: Azure Fundamentals (AZ-900)** | Microsoft |

## 💡 How I Work (Learn · Do · Share)

- **반복되는 수작업은 스크립트로 자동화합니다**: 야간·주말마다 수동으로 IP를 차단하던 비효율을 없애기 위해, 임계치(1분 500회) 기준 정의부터 Azure CLI 스크립트 기반 NSG 자동 차단·알림까지 파이프라인으로 만들었습니다.
- **장애와 해결 과정을 누구나 재현할 수 있게 기록합니다**: 홈랩 Kubernetes 구축 과정에서 겪은 18건의 트러블슈팅과 사내 인프라 가이드를 `증상 → 원인 → 해결` 순서로 문서화하여 팀과 커뮤니티가 같은 문제를 빠르게 해결할 수 있도록 공유합니다.
- **알림에는 반드시 '확인 순서와 복구 절차'를 담습니다**: 단순 경고에 그치지 않고, DB `DELETE` 감지 알림처럼 실행 계정·쿼리·복구 절차를 함께 전달해 담당자가 즉시 조치할 수 있는 관측성을 지향합니다.
- **기술 일정만큼 서비스와 현업의 일정을 존중합니다**: 150대 규모의 라이브 게임 서버를 이관할 때 각 게임 PD 및 유관 부서와 점검 일정을 조율하며 약 1년 1개월간 두 환경을 병행 운영했고, 장애 없이 전환을 마쳤습니다.

## 📊 GitHub Stats

<p align="center">
  <img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=qorgh529&theme=tokyonight" alt="GitHub Stats" />
  <img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=qorgh529&theme=tokyonight" alt="Most Commit Language" />
</p>

## 📫 Contact

- **Email**: [qorgh529@gmail.com](mailto:qorgh529@gmail.com) / [qorgh529@kakao.com](mailto:qorgh529@kakao.com)
- **Portfolio**: [Notion 포트폴리오 바로가기](https://discovered-echinodon-22b.notion.site/7f606eb186c183f0bf3c01738996c796)
- **GitHub**: [github.com/qorgh529](https://github.com/qorgh529)
