# Kiali

- Что это
  - UI и валидатор конфигурации для Istio (и других mesh).
  - Не хранит данные сам — читает из **Prometheus** (метрики), **Jaeger/Tempo/Zipkin** (трейсы), **Grafana** (дашборды), **Kubernetes API** (объекты).
  - Показывает **топологию сервисов**: кто с кем общается, какие ошибки, latency, throughput.
  - Health сервисов: error rate, request rate, latency — на основе метрик Istio (Envoy).
  - **Валидация конфигурации**: находит ошибки в VirtualService, DestinationRule, Gateway (аналог `istioctl analyze`, но в UI).
  - Показывает mTLS-статус между сервисами, какие политики применены.
  - Может открывать дашборды **Grafana** и трейсы **Jaeger** прямо из UI (deep links).
  - Установка: `istioctl dashboard kiali` или Helm-чарт `kiali-server`.
  - Аутентификация: через токен ServiceAccount, OIDC, OpenShift, LDAP.
  - **Не заменяет** Prometheus/Grafana/Jaeger — это **агрегатор и UI поверх них**.

- Что показывает
  - **Graph** — топология: nodes (сервисы, workloads, app), edges (трафик), с метриками на рёбрах (rps, error %, latency p50/p95/p99), mTLS-иконки.
  - **Applications / Workloads / Services** — списки с health, error rate, latency, throughput.
  - **Istio Config** — список VirtualService, DestinationRule, Gateway с валидацией: зелёный/жёлтый/красный.
  - **Traffic** — детализация по конкретному сервису: входящий/исходящий трафик, кто вызывает, кого вызывает.
  - **Workloads** — поды, их health, Envoy-конфигурация, логи.
  - **Mesh** — общая картина: control plane, data plane, mTLS.
  - **Validations** — все ошибки конфигурации в одном месте.
  - **Deep links** — в Grafana (дашборды), Jaeger (трейсы), Prometheus (метрики).

- Архитектура
  - **Kiali server** — Go-приложение, читает из Prometheus, Kubernetes API, Jaeger, Grafana.
  - **Kiali UI** — React SPA, общается с Kiali server.
  - **Auth** — token, OIDC, openshift, anonymous (для dev).
  - **Storage** — своего нет, всё из внешних источников.
  - **Требует** Prometheus с метриками Istio (Envoy → Prometheus).
  - **Требует** Jaeger/Tempo для трейсов (опционально — без них нет трейсов, но топология работает).

- Как Kiali и Jaeger работают вместе
  - **Kiali** читает метрики из **Prometheus** → строит топологию, health, error rate, latency.
  - **Kiali** читает трейсы из **Jaeger** → при клике на ребро/сервис открывает трейсы, связанные с этим трафиком.
  - **Jaeger** хранит спаны → UI показывает дерево запроса.
  - **Grafana** — дашборды (метрики), Kiali даёт deep link.
  - Цепочка: **Envoy → Prometheus (метрики) + Jaeger (спаны) → Kiali (UI) + Grafana (дашборды)**.
  - **Без Jaeger** Kiali работает (топология, health, config validation), но нет трейсов.
  - **Без Prometheus** Kiali не работает — метрики основа.
