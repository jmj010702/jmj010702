# 정명진 · Jeong Myoungjin

**Backend Engineer**

[Study Archive](https://github.com/jmj010702/STUDY) · [Email](mailto:bnm070289@gmail.com)

> 대안을 비교하고 판단하는 백엔드 개발자입니다.
> 단순히 사용하는 것을 넘어 왜 사용하는지 고민합니다.
> MSA·실시간 서비스, LLM 기반 서비스 개발에 관심이 많습니다.

## Tech Stack

**Language & Backend**

<table>
  <tr>
    <td align="center" width="72"><img src="https://skillicons.dev/icons?i=java" width="44"/><br><sub>Java</sub></td>
    <td align="center" width="72"><img src="https://skillicons.dev/icons?i=python" width="44"/><br><sub>Python</sub></td>
    <td align="center" width="72"><img src="https://skillicons.dev/icons?i=spring" width="44"/><br><sub>Spring</sub></td>
    <td align="center" width="72"><img src="https://skillicons.dev/icons?i=fastapi" width="44"/><br><sub>FastAPI</sub></td>
  </tr>
</table>

`Spring Kafka` `WebSocket/STOMP` `SSE`

**Database & Messaging**

<table>
  <tr>
    <td align="center" width="72"><img src="https://skillicons.dev/icons?i=mysql" width="44"/><br><sub>MySQL</sub></td>
    <td align="center" width="72"><img src="https://skillicons.dev/icons?i=postgres" width="44"/><br><sub>PostgreSQL</sub></td>
    <td align="center" width="72"><img src="https://skillicons.dev/icons?i=redis" width="44"/><br><sub>Redis</sub></td>
    <td align="center" width="72"><img src="https://skillicons.dev/icons?i=kafka" width="44"/><br><sub>Kafka</sub></td>
  </tr>
</table>

`Debezium CDC` `MinIO/S3`

**AI & Search**

<table>
  <tr>
    <td align="center" width="72"><img src="https://skillicons.dev/icons?i=elasticsearch" width="44"/><br><sub>Elasticsearch</sub></td>
  </tr>
</table>

`Hybrid Search (BM25+kNN+RRF)` `Claude` `EXAONE/Ollama` `RAG` `pgvector/ChromaDB`

**Infra & DevOps**

<table>
  <tr>
    <td align="center" width="72"><img src="https://skillicons.dev/icons?i=docker" width="44"/><br><sub>Docker</sub></td>
    <td align="center" width="72"><img src="https://skillicons.dev/icons?i=kubernetes" width="44"/><br><sub>Kubernetes</sub></td>
    <td align="center" width="72"><img src="https://skillicons.dev/icons?i=aws" width="44"/><br><sub>AWS</sub></td>
    <td align="center" width="72"><img src="https://skillicons.dev/icons?i=nginx" width="44"/><br><sub>Nginx</sub></td>
    <td align="center" width="72"><img src="https://skillicons.dev/icons?i=githubactions" width="44"/><br><sub>Actions</sub></td>
    <td align="center" width="72"><img src="https://skillicons.dev/icons?i=prometheus" width="44"/><br><sub>Prometheus</sub></td>
    <td align="center" width="72"><img src="https://skillicons.dev/icons?i=grafana" width="44"/><br><sub>Grafana</sub></td>
  </tr>
</table>

`JMeter`

**Frontend & Tools**

<table>
  <tr>
    <td align="center" width="72"><img src="https://skillicons.dev/icons?i=vue" width="44"/><br><sub>Vue.js</sub></td>
    <td align="center" width="72"><img src="https://skillicons.dev/icons?i=react" width="44"/><br><sub>React</sub></td>
    <td align="center" width="72"><img src="https://skillicons.dev/icons?i=ts" width="44"/><br><sub>TypeScript</sub></td>
    <td align="center" width="72"><img src="https://skillicons.dev/icons?i=git" width="44"/><br><sub>Git</sub></td>
    <td align="center" width="72"><img src="https://skillicons.dev/icons?i=github" width="44"/><br><sub>GitHub</sub></td>
    <td align="center" width="72"><img src="https://skillicons.dev/icons?i=postman" width="44"/><br><sub>Postman</sub></td>
    <td align="center" width="72"><img src="https://skillicons.dev/icons?i=figma" width="44"/><br><sub>Figma</sub></td>
    <td align="center" width="72"><img src="https://skillicons.dev/icons?i=notion" width="44"/><br><sub>Notion</sub></td>
  </tr>
</table>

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
