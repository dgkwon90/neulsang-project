# ADR 0001: VictoriaMetrics 채택

## 상태
승인됨 (Accepted)

## 맥락 (Context)
관측 가능성(Observability) 구축을 위해 메트릭 저장소가 필요함. 
1인 개발자 환경 및 소규모 서버 환경에서 리소스 효율성이 매우 중요함.

## 결정 (Decision)
표준 Prometheus 대신 VictoriaMetrics를 채택함.

## 근거 (Rationale)
1. **리소스 효율성**: 임베디드 개발 경험을 바탕으로 할 때, 리소스 최적화는 시스템 안정성의 핵심임. VictoriaMetrics는 Prometheus 대비 RAM 및 CPU 사용량이 현저히 적음.
2. **높은 호환성**: Prometheus의 PromQL 및 Remote Write API를 그대로 지원하므로 학습 비용이 낮고 대체가 용이함.
3. **운영 간소화**: 단일 바이너리(Single Binary) 형태로 운영이 매우 간편함.

## 결과 (Consequences)
- 서버 비용 절감 및 안정적인 메트릭 수집 가능.
- 추후 수평 확장(Scaling) 필요 시 Cluster 버전으로의 전환이 용이함.
