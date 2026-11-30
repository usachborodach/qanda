# Service Mesh и Istio

- Что такое service mesh
  - Инфраструктурный слой для управления service-to-service коммуникацией.
  - Выносит из приложения: балансировку, mTLS, ретраи, таймауты, circuit breaking, rate limiting, метрики, трейсинг, health checks.
  - Реализуется через **sidecar-прокси** рядом с каждым подом (обычно Envoy) + **control plane**, который раздаёт конфигурацию прокси.
  - Приложение общается с localhost, прокси перехватывает трафик прозрачно (iptables, eBPF или userspace).
  - Зачем: единообразная безопасность (mTLS по умолчанию), observability без изменений кода, управление трафиком (canary, blue/green, A/B) на уровне инфраструктуры.

- Data plane vs Control plane
  - **Data plane** — сами прокси (Envoy) в подах. Они обрабатывают трафик: маршрутизация, TLS, метрики, ретраи.
  - **Control plane** — центральный компонент (istiod), который **раздаёт конфигурацию** прокси через **xDS API** (LDS, RDS, CDS, EDS, SDS). Прокси динамически подхватывают изменения, без рестарта.
  - **Почему Envoy, а не nginx**: Envoy изначально проектировался под динамическую конфигурацию через xDS, поддерживает hot reload без разрыва соединений, L7-фильтры, богатую observability. nginx исторически более статичен (reload конфига — отдельный процесс, есть нюансы с long-lived соединениями).

- Ключевые возможности
  - **mTLS** — автоматическое шифрование между подами, ротация сертификатов (через Citadel/SDS).
  - **Traffic management** — canary, blue/green, A/B, traffic mirroring (shadow), fault injection, retries, timeouts.
  - **Circuit breaking** — «предохранитель»: если сервис отвечает ошибками или таймаутами, mesh перестаёт слать ему трафик на время, чтобы не копить очередь и не ронять соседей. Быстрый fail вместо долгого ожидания.
  - **Observability** — метрики (Prometheus), трейсинг (Jaeger, Tempo), access-логи, Kiali (UI для topology).
  - **Security** — mTLS, авторизация (AuthorizationPolicy), аутентификация (RequestAuthentication), JWT.
  - **Load balancing** — round-robin, least-request, consistent hash, locality-aware (zone-aware), outlier detection.

- Популярные service mesh
  - **Istio** — самый богатый функционал, Envoy, свой control plane (istiod), CNCF. Не подходит для маленьких кластеров. Накладные расходы
  - **Linkerd** — легче Istio, свой Rust-прокси (linkerd2-proxy), проще в эксплуатации, меньше функций, CNCF.
  - **Consul Connect** (HashiCorp) — service mesh + service discovery, Envoy, интеграция с Vault.
  - **Kuma** (Kong) — на Envoy, мульти-zone, CNCF.
  - **Traefik Mesh** — проще, на Traefik.
  - **Cilium Service Mesh** — на eBPF, без sidecar (или с sidecar опционально), часть CNI Cilium.
  - **AWS App Mesh** — managed, Envoy, только AWS.
  - **Open Service Mesh (OSM)** — Microsoft, Envoy, но проект фактически передан сообществу и менее активен.
  - **Тренд**: sidecar-less (Cilium eBPF, Istio ambient mode) — меньше overhead.

- Архитектура Istio — актуальная (1.5+)
  - **istiod** — единый control plane. Внутри:
    - **Pilot** — раздаёт конфигурацию маршрутизации и балансировки через xDS.
    - **Citadel** — управление сертификатами для mTLS (выдача, ротация).
    - **Galley** — валидация и обработка конфигурации (в основном исторически, часть функций ушла в istiod).
    - **Mixer** — **удалён** с Istio 1.8, telemetry теперь в Envoy (WASM-фильтры).
  - **Istio CNI** — опциональный плагин, настраивает iptables без привилегий в поде (вместо `istio-init`).
  - **Ingress Gateway** — Envoy на входе в mesh (аналог Ingress Controller).
  - **Egress Gateway** — Envoy на выходе из mesh (контроль исходящего трафика).
  - **Sidecar (istio-proxy)** — Envoy-контейнер рядом с приложением.
  - **istio-init** — init-контейнер, который настраивает iptables для перехвата трафика (или заменяется на Istio CNI).
  - **Важно**: старые «Pilot, Citadel, Galley как отдельные поды» — **устаревшая архитектура** (до 1.5). Сейчас всё в одном `istiod`.

- Как Istio внедряется в поды (sidecar injection)
  - **Автоматическая инъекция** через mutating admission webhook: Istio смотрит на label namespace (`istio-injection=enabled`) или пода (`sidecar.istio.io/inject: "true"`).
  - В под добавляется **два контейнера**:
    - **`istio-init`** (init) — настраивает iptables, чтобы весь трафик шёл через sidecar. После этого завершается.
    - **`istio-proxy`** (sidecar) — сам Envoy, работает всё время жизни пода.
  - **Важно**: Envoy — **sidecar**, а не init. Init только подготавливает сеть.
  - Альтернатива: **Istio CNI** — настраивает iptables на уровне ноды, без `istio-init` (полезно, если запрещены privileged init-контейнеры).
  - **Ambient mode** (Istio 1.22+) — sidecar-less: ztunnel (L4) и waypoint proxy (L7) вместо sidecar в каждом поде. Меньше overhead, проще.

- Установка Istio — варианты
  - **`istioctl install`** — рекомендуемый способ. Делает **pre-check** (валидация кластера, версии K8s, конфликты), генерирует и применяет манифесты. Профили: `default`, `demo`, `minimal`, `ambient`, `empty`.
  - **`istioctl manifest generate` + `kubectl apply`** — генерирует манифесты, применяет вручную. **Pre-check нет**.
  - **Helm** — установка через чарты `istiod`, `istio-base`, `istio-ingressgateway`, `istio-egressgateway`. Гибко, но **pre-check нет**, нужно самому валидировать.
  - **Istio Operator** — CRD `IstioOperator`, контроллер в кластере, работает с повышенными правами. Удобно для GitOps, но добавляет свой контроллер. В новых версиях **deprecated** в пользу `istioctl` + Helm.
  - **Все варианты ставят компоненты в namespace `istio-system`** (по умолчанию).

- Ручная инъекция sidecar (для отладки)
  ```bash
  istioctl kube-inject -f pod.yaml -o pod-injected.yaml
  ```
  - **Важно**: не `> pod.yaml` (затрёт исходник), а `-o` или другой файл.
  - Обычно не нужно — работает автоматическая инъекция по label namespace.

- Включение инъекции на namespace
  ```bash
  kubectl label namespace default istio-injection=enabled
  ```
  - После этого все новые поды в namespace получат sidecar.
  - Существующие поды — только после пересоздания (`kubectl rollout restart`).
  - Точечно на под: аннотация `sidecar.istio.io/inject: "true"` или `"false"` (отключить).
  - В современных версиях также `istio.io/rev=<revision>` для canary-обновлений control plane.

- Управление трафиком (Istio CRD)
  - **VirtualService** — правила маршрутизации: host, path, headers, weights (canary), retries, timeouts, fault injection, mirroring.
  - **DestinationRule** — политики для destination: load balancing, connection pool, outlier detection (circuit breaking), TLS mode (ISTIO_MUTUAL), subsets.
  - **Gateway** — вход/выход трафика (L4/L6), порты, TLS, SNI.
  - **ServiceEntry** — добавить внешний сервис в mesh (например, внешний API), чтобы применять policy.
  - **Sidecar** — ограничить набор сервисов, которые видит прокси (производительность в больших кластерах).
  - **AuthorizationPolicy** — L4/L7 авторизация (кто к кому может).
  - **RequestAuthentication** — JWT-валидация.
  - **PeerAuthentication** — режим mTLS (STRICT, PERMISSIVE, DISABLE).

- Когда Istio, когда нет
  - **Istio**: много сервисов (десятки-сотни), нужен mTLS, canary, observability, есть команда, которая будет поддерживать.
  - **Linkerd**: нужен mTLS и базовые метрики, но проще и легче.
  - **Cilium Service Mesh**: уже используют Cilium как CNI, хотят sidecar-less.
  - **Без mesh**: мало сервисов, нет требований к mTLS, можно обойтись Ingress + Service + NetworkPolicy.

- Короткий ответ на собеседовании
  - Service mesh — это инфраструктурный слой, который выносит из приложений сетевые задачи: балансировку, mTLS, ретраи, circuit breaking, метрики, трейсинг. Реализуется через sidecar-прокси (обычно Envoy) в каждом поде и control plane, который раздаёт конфигурацию через xDS. Istio — самый функциональный mesh: control plane — **istiod** (внутри Pilot, Citadel, Galley — консолидированы с 1.5; Mixer удалён), data plane — Envoy как **sidecar-контейнер** `istio-proxy` (не init; init `istio-init` только настраивает iptables, или Istio CNI вместо него). Инъекция включается label namespace `istio-injection=enabled` или аннотацией пода. Traffic management — через VirtualService (маршрутизация, canary, retries) и DestinationRule (LB, outlier detection = circuit breaking, TLS). mTLS по умолчанию, сертификаты ротируются автоматически. Observability — Prometheus, Jaeger, Kiali. Установка: `istioctl install` (с pre-check, рекомендуется), Helm или `manifest generate` (без pre-check), Istio Operator (deprecated). Диагностика: `istioctl analyze`, `proxy-status`, `proxy-config`, Kiali. Overhead: +50–100 МБ RAM, +1–3 мс latency на sidecar; ambient mode (ztunnel + waypoint) уменьшает. Для маленьких кластеров mesh часто избыточен — Linkerd или Cilium Service Mesh проще.
