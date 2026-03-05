# neulsang-project

**Full Stack Observability**를 지향하는 마이크로서비스 프로젝트입니다. 사용자 경험부터 인프라까지 전 구간의 데이터(Logs, Metrics, Traces)를 통합적으로 모니터링하고 추적할 수 있는 환경을 구축하는 것을 핵심 목표로 합니다.

## 🌟 프로젝트 개요 및 목표

현대적인 백엔드 아키텍처는 수많은 마이크로서비스의 상호작용으로 이루어져 있기 때문에, 문제가 발생했을 때 병목이나 에러 지점을 빠르게 식별하는 관측 가능성(Observability)이 매우 중요합니다.
본 프로젝트는 특정 비즈니스 로직을 구현하는 것에 그치지 않고, **확장 가능하고 안정적인 인프라 환경 위에서 서비스가 어떻게 모니터링되고 추적되는지**를 실증하기 위해 시작되었습니다.

- **Microservices Architecture**: 모듈화된 레포지토리 운영을 통한 책임 분리 및 확장성 확보
- **Observability Driven**: OpenTelemetry 기반 표준화된 로깅과 트레이싱
- **Clean Architecture**: 비즈니스 로직과 외부 의존성(인프라, 프레임워크)의 완벽한 분리

## 💡 아키텍처 설계 의도

1. **마이크로서비스 분리 전략**:
   단일 모놀리스 대신 서비스를 분리하여, 향후 인증(Auth), 사용자(User) 등 새로운 도메인이 추가될 때 독립적인 배포와 확장이 가능하도록 레포지토리를 나누었습니다.
2. **VictoriaMetrics 스택 도입 이유**:
   전통적으로 널리 쓰이는 Prometheus 스택 대신 VictoriaMetrics(Metrics)와 VictoriaLogs(Logs)를 채택했습니다. 이는 적은 리소스로도 압도적인 성능과 압축률을 보여주며, 복잡한 인프라 구성 없이도 뛰어난 확장성을 제공합니다.
3. **OpenTelemetry 생태계 활용**:
   서비스 코드 내에 특정 벤더 종속성을 만들지 않기 위해 OpenTelemetry 표준 규격을 사용하여 Tracing 정보를 수집하고, Grafana Alloy로 통합 전송하도록 설계했습니다.

## 🏗️ 시스템 아키텍처

```mermaid
flowchart TB
    subgraph Apps ["Service Layer"]
        TodoApp["Go Todo Demo\n(8081)"]
    end

    subgraph Infra ["Infrastructure Layer"]
        subgraph Base ["Base"]
            DB[(PostgreSQL)]
        end
        subgraph Monitoring ["Monitoring (Victoria Stack)"]
            Alloy["Alloy Agent"]
            VM["VictoriaMetrics"]
            VL["VictoriaLogs"]
            Tempo["Tempo"]
            Grafana["Grafana"]
        end
    end

    TodoApp -->|OTLP| Alloy
    TodoApp --> DB
    Alloy --> VM & VL & Tempo
    Grafana --> VM & VL & Tempo
```

## 📦 레포지토리 구성

1. **[neulsang-infra](./neulsang-infra)**
   - 공유 DB 및 VictoriaMetrics 기반 모니터링 스택 (메트릭, 로그, 트레이스 통합 관리)
   - 모니터링과 인프라 프로비저닝의 복잡성을 별도로 관리합니다.
2. **[neulsang-todo-demo](./neulsang-todo-demo)**
   - Go + Clean Architecture + OpenTelemetry 예제 서비스
   - 비즈니스 로직에 관측 가능성을 부여하는 실제 애플리케이션 데모입니다.

## 🚀 통합 퀵스타트

```bash
# 1. 네트워크 및 인프라 실행
cd neulsang-infra
make init
make up-all

# 2. 애플리케이션 실행
cd ../neulsang-todo-demo
make docker-up

# 3. 데이터 생성 및 확인
make test-api
```

## 🔗 주요 서비스 주소

- **API**: [http://localhost:8081/todos](http://localhost:8081/todos)
- **Grafana**: [http://localhost:3000](http://localhost:3000)
- **SeaweedFS Filer**: [http://localhost:8888](http://localhost:8888)

## 🗺️ 향후 확장 계획 (Roadmap)

- [ ] **새로운 도메인 서비스 추가**: User 프로필 관리 서비스, 인증(Auth) 등 신규 서비스 확장
- [ ] **Grafana Dashboard 고도화**: 커스텀 메트릭 추가 및 서비스 간 병목 구간을 볼 수 있는 Service Graph 시각화
- [ ] **CI/CD 파이프라인 지속 개선**: 자동화된 테스트, 빌드 배포 및 무중단 배포(Zero-downtime deployment) 인프라 구축
