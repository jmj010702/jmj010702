# 정명진 · Jeong Myoungjin

**Backend Engineer**

[Study Archive](https://github.com/jmj010702/STUDY) · [Email](mailto:bnm070289@gmail.com)

> 대안을 비교하고 판단하는 백엔드 개발자입니다.
> 단순히 사용하는 것을 넘어 왜 사용하는지 고민합니다.
> MSA·실시간 서비스, LLM 기반 서비스 개발에 관심이 많습니다.

## Tech Stack

| **Backend** | ![Java](https://img.shields.io/badge/Java_17-007396?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white) ![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-59666C?style=flat-square&logo=hibernate&logoColor=white) ![Spring Kafka](https://img.shields.io/badge/Spring_Kafka-6DB33F?style=flat-square&logo=spring&logoColor=white) ![WebSocket STOMP](https://img.shields.io/badge/WebSocket_STOMP-010101?style=flat-square&logo=socketdotio&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) |
| --- | --- |
| **Data & Messaging** | ![MySQL](https://img.shields.io/badge/MySQL_8-4479A1?style=flat-square&logo=mysql&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis_7-FF4438?style=flat-square&logo=redis&logoColor=white) ![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white) ![Debezium CDC](https://img.shields.io/badge/Debezium_CDC-4000BF?style=flat-square) ![MinIO S3](https://img.shields.io/badge/MinIO_%C2%B7_S3-C72E49?style=flat-square&logo=minio&logoColor=white) |
| **AI & Search** | ![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white) ![Hybrid Search](https://img.shields.io/badge/Hybrid_Search_BM25+kNN+RRF-005571?style=flat-square) ![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white) ![EXAONE](https://img.shields.io/badge/EXAONE_3.5_%C2%B7_Ollama-A50034?style=flat-square) ![RAG](https://img.shields.io/badge/RAG-4B32C3?style=flat-square) ![pgvector ChromaDB](https://img.shields.io/badge/pgvector_%C2%B7_ChromaDB-4169E1?style=flat-square&logo=postgresql&logoColor=white) |
| **Infra & CI/CD** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Kubernetes EKS](https://img.shields.io/badge/Kubernetes_EKS-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![nginx Ingress](https://img.shields.io/badge/nginx_Ingress-009639?style=flat-square&logo=nginx&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) ![JMeter](https://img.shields.io/badge/JMeter-D22128?style=flat-square&logo=apachejmeter&logoColor=white) |
| **Frontend & Tools** | ![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Postman Apidog](https://img.shields.io/badge/Postman_%C2%B7_Apidog-FF6C37?style=flat-square&logo=postman&logoColor=white) ![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white) |

## Projects

| 프로젝트 | 설명 | 주요 역할 | 기술 |
| --- | --- | --- | --- |
| **[PeopleCore](https://github.com/beyond-sw-camp/be23-fin-2team-PeopleCore-be)** | 인사·결재·근태를 하나로 통합한 MSA 기반 B2B HR SaaS | 5개 마이크로서비스·Gateway/Eureka 아키텍처 설계, 하이브리드 검색·민감도 기반 LLM 라우팅 구조 설계, 전자결재·휴가·근태 도메인 구현, 운영 자동화 배치, AWS 배포 | `Spring Boot` `Kafka` `Elasticsearch` `Claude·EXAONE` `AWS EKS` |
| **[Pocha On](https://github.com/beyond-sw-camp/be23-2nd-team2-Pocha_On-be)** | 실시간 테이블 주문·채팅을 통합한 B2B POS SaaS | Kafka 이벤트 기반 실시간 주문 처리, 비관적 락 기반 FIFO 재고 관리, Toss Payments 결제·취소·환불, SSE+Redis Pub/Sub 실시간 알림, 테이블 간 실시간 채팅 | `Spring Boot` `Kafka` `WebSocket/STOMP` `Redis` `AWS EKS` |

> 📁 설계 의도와 트러블슈팅 과정은 **[포트폴리오](https://github.com/jmj010702/Portfolio)** 에 정리했습니다. <!-- TODO: 포트폴리오 레포 만들면 링크 확인 -->

## Currently

- **AX 서비스 개발 중** — LLM 연동 백엔드 설계·구현 <!-- TODO: 프로젝트명 정해지면 교체 -->

## Contributions

![contribution graph](https://ghchart.rshah.org/jmj010702)
