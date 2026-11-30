# Jaeger
- Что это:
  - **Распределённый трейсинг** (distributed tracing): показывает путь одного запроса через цепочку сервисов.
  - CNCF graduated (изначально Uber, 2017).
  - Реализация идей **Dapper** (Google) и **OpenTracing**.
  - **С 2023** — Jaeger объединён с OpenTelemetry: Jaeger больше не развивает свои клиенты (jaeger-client), использует **OTel SDK** для инструментации. Jaeger остаётся **backend** и **UI** для трейсов.
  - Собирает спаны от инструментированных приложений и от Envoy (Istio).

- Ключевые понятия:
  - **Span** — единица операции: один вызов, одна функция, один HTTP-запрос. Содержит: `trace_id`, `span_id`, `parent_span_id`, имя, start time, duration, tags (key-value), logs (events), status.
  - **Trace** — коллекция спанов одного запроса, связанных через `parent_span_id`. Образует **дерево** (или DAG) — от корневого спана до листьев.
  - **Context propagation** — передача `trace_id`/`span_id` между сервисами через заголовки: **W3C Trace Context** (`traceparent`, `tracestate`) — современный стандарт; **B3** (Zipkin) — старый, но всё ещё распространён; **Jaeger** (`uber-trace-id`) — legacy.
  - **Sampling** — не все трейсы сохраняются (иначе объём взорвётся). Стратегии: probabilistic (1%), rate-limiting, adaptive (Jaeger adaptive sampling), tail-based (по результату — сохранить только ошибки/медленные).
  - **Tags** — метаданные спана: `http.method`, `http.status_code`, `db.statement`, `peer.service`.
  - **Logs** — события внутри спана (например, exception).

- Архитектура (актуальная)
  - **Jaeger Collector** — принимает спаны (по OTLP, Jaeger thrift, Zipkin), валидирует, пишет в storage.
  - **Jaeger Query** — API и UI для чтения трейсов из storage.
  - **Jaeger UI** — веб-интерфейс: поиск по trace_id, сервису, операции, тегам, длительности; просмотр дерева спанов, таймингов, tags, logs.
  - **Storage** — **Elasticsearch/OpenSearch** (production), **Cassandra** (production), **Badger** (local/dev), **встроенная память** (только для тестов). **Не** хранит данные в самом Jaeger.
  - **Agent** — **deprecated** с Jaeger 1.46+, удалён в 2.x; приложения шлют спаны напрямую в collector по OTLP.
  - **Jaeger v2** (2024+) — построен на OpenTelemetry Collector: единый бинарь collector + query + UI, конфигурация через OTel Collector config.
  - **Ingester** (Kafka-based) — для масштабирования, читает спаны из Kafka, пишет в storage.

- Как работает с Istio
  - Envoy sidecar **инструментирован** для трейсинга: генерирует спаны на каждый HTTP/gRPC-запрос, передаёт контекст через заголовки.
  - Istio настраивается на отправку спанов в Jaeger (`meshConfig.defaultConfig.tracing`).
  - Приложение **не обязано** быть инструментировано — Envoy даёт «чёрный ящик» трейсинг между сервисами. Но для **внутренних** операций приложения (БД, вызовы внутри) нужна инструментация через OTel SDK.
  - **Sampling** задаётся в Istio: `pilot.traceSampling` (например, 1%).
  - **Headers**: Istio поддерживает B3, W3C, Jaeger — настраивается через `meshConfig.defaultConfig.tracing`.

- Zipkin, Jaeger, OpenTelemetry — как соотносятся
  - **Zipkin** — старейший open-source трейсинг (Twitter, 2012, на идеях Dapper). Свой формат, свой UI, **B3** propagation. Сейчас менее активен, но всё ещё используется.
  - **Jaeger** — Uber, 2017, CNCF. Изначально свой формат (thrift), свой UI, свой клиент. С 2023 — **backend для OTel**, свои клиенты deprecated.
  - **OpenTelemetry (OTel)** — CNCF, объединение OpenTracing + OpenCensus (2019). **Стандарт** для инструментации, сбора и экспорта телеметрии (traces, metrics, logs). Не backend — SDK + Collector + протокол **OTLP**. Jaeger, Tempo, Zipkin, Datadog, New Relic — все принимают OTLP.
  - **Тренд**: инструментировать через **OTel SDK**, отправлять по **OTLP** в backend (Jaeger, Tempo, Datadog). Jaeger-клиенты и OpenTracing — legacy.
  - **Grafana Tempo** — альтернатива Jaeger от Grafana Labs: дешёвое хранение трейсов в object storage (S3), интегрируется с Grafana. Часто используется вместо Jaeger.
