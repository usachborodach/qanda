# Ingress

- Что такое Ingress (важное различие)
  - **Ingress — это API-объект** (YAML-правила): «host/path → Service». Сам по себе **ничего не делает**.
  - **Ingress Controller** — это **реальный прокси** (nginx, Traefik, HAProxy, Envoy), который читает Ingress-объекты и настраивает себя под них.
  - Без контроллера Ingress-объект — просто «мёртвый» YAML, никто его не исполняет.
  - Есть стандартный **API `networking.k8s.io/v1`** и разные контроллеры: `ingress-nginx` (community, SIG Network), NGINX Ingress Controller (F5/NGINX Inc), Traefik, HAProxy, Kong, ALB Ingress Controller, Istio Gateway, Contour, Skipper.

- Что умеет Ingress (L7)
  - **Маршрутизация по host** — `example.com` → один Service, `api.example.com` → другой.
  - **Маршрутизация по path** — `/api/*` → backend-api, `/static/*` → backend-static.
  - **Path types**: `Exact` (точное совпадение), `Prefix` (по префиксу), `ImplementationSpecific` (зависит от контроллера — например, regex в nginx через аннотации).
  - **TLS termination** — `spec.tls` + Secret с `tls.crt`/`tls.key`, HTTPS на Ingress, HTTP до пода (или re-encrypt).
  - **Rewrite URL** — через аннотации контроллера (`nginx.ingress.kubernetes.io/rewrite-target`), скрыть префикс от пода.
  - **Redirect** (HTTP → HTTPS, www → non-www), **CORS**, **rate limiting**, **auth** (basic, OAuth, JWT) — через аннотации или CRD контроллера.
  - **Default backend** — catch-all для несовпавших запросов (404 или fallback).
  - **Name-based virtual hosting** — много доменов на одном IP, через `Host`-заголовок и SNI.

- Что Ingress **не** умеет
  - **TCP/UDP** — Ingress только HTTP/HTTPS (L7). Для TCP/UDP — `Service type: LoadBalancer` или `NodePort`, или CRD контроллера (например, `TCPIngress` в Traefik, `configmap tcp-services` в ingress-nginx).
  - **L4-балансировка** — это Service.
  - **gRPC** — только через специальные аннотации контроллера (`grpc_pass` в nginx), не нативно.
  - **WebSocket** — работает через Upgrade-заголовки, но требует настройки таймаутов.
  - **mTLS** — через аннотации контроллера, не стандарт.
  - **Сложная маршрутизация** (header, method, query, weight) — частично через аннотации, но это уже не стандарт Ingress.

- Аннотации
  - Стандарт Ingress — **минимальный**. Всё остальное — через **аннотации**, специфичные для контроллера.
  - Примеры для `ingress-nginx`:
    - `nginx.ingress.kubernetes.io/rewrite-target` — переписать путь.
    - `nginx.ingress.kubernetes.io/ssl-redirect` — HTTP → HTTPS.
    - `nginx.ingress.kubernetes.io/proxy-body-size` — размер тела.
    - `nginx.ingress.kubernetes.io/limit-rps` — rate limit.
    - `nginx.ingress.kubernetes.io/auth-type`, `auth-secret` — basic auth.
    - `nginx.ingress.kubernetes.io/configuration-snippet` — вставить произвольный nginx-конфиг (мощно и опасно).
    - `cert-manager.io/cluster-issuer` — авто-выпуск TLS через cert-manager.
  - **Минус:** аннотации не переносимы между контроллерами — переезд с nginx на Traefik = переписать все аннотации.
  - **Это одна из причин, почему появился Gateway API**.

- Популярные Ingress Controllers
  - **ingress-nginx** (community, Kubernetes SIG Network) — самый распространённый, на nginx. **Важно:** проект **объявлен deprecated**, поддержка до марта 2026 — планируется миграция на Gateway API или Ingress NGINX от F5. Это стоит знать на собеседовании в 2025–2026.
  - **NGINX Ingress Controller** (F5/NGINX Inc) — коммерческая поддержка, NGINX Plus, HA, расширенные фичи. Платный.
  - **Traefik** — Go, нативный для K8s/Docker, автообнаружение, ACME «из коробки», canary через `TraefikService` (weighted), middleware CRD. Хорош для динамических окружений.
  - **HAProxy Ingress** — на HAProxy, быстрый, надёжный, меньше «фишечек», чем у nginx.
  - **Kong** — на OpenResty (nginx + Lua), богатая экосистема плагинов (auth, rate limit, logging, transformations), API Gateway-функции. Тяжелее, но мощнее.
  - **AWS Load Balancer Controller** — создаёт ALB/NLB по Ingress-объектам, нативный для AWS.
  - **Contour** — на Envoy, поддержка HTTPProxy CRD (богаче стандартного Ingress).
  - **Istio Gateway / VirtualService** — если уже есть service mesh, Ingress может быть заменён на Istio Gateway.
  - **Skipper** (Zalando) — для сложной маршрутизации.
  - **Cilium Ingress** — если Cilium как CNI, может быть Ingress-контроллером на eBPF.

- Ingress vs Gateway API (современный тренд)
  - **Ingress** — старый API, минимальный, всё через аннотации, не переносимо между контроллерами, нет TCP/UDP, нет сложной маршрутизации.
  - **Gateway API** — новый стандарт (K8s SIG Network), **роли** ( infra provider / cluster operator / app developer), **типизированные** ресурсы (`GatewayClass`, `Gateway`, `HTTPRoute`, `TCPRoute`, `GRPCRoute`, `TLSRoute`), **переносимые** между контроллерами, поддержка L4/L7, header/method/query matching, weights, traffic splitting.
  - **Gateway API — преемник Ingress**, в 2025–2026 активно мигрируют. `ingress-nginx` deprecated → миграция на Gateway API или Ingress NGINX (F5).
  - На собеседовании 2025+ стоит упомянуть, что Ingress — legacy, а Gateway API — современный стандарт.
