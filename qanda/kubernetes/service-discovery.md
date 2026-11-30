# Service Discovery в Kubernetes

Service Discovery (обнаружение сервисов) — это механизм, который позволяет компонентам системы находить друг друга **без жёсткого знания IP-адресов и портов**. В Kubernetes эта задача решается на нескольких уровнях: поды получают стабильные DNS-имена, Service даёт стабильный виртуальный IP, а CoreDNS автоматически обновляет записи при изменении состава подов. Без service discovery пришлось бы вручную прописывать IP в конфиги, что не работает в динамической среде, где поды постоянно создаются и удаляются. Kubernetes использует **два подхода** — **DNS-based** (основной) и **env-based** (legacy, ограниченный), плюс механизмы для stateful-сервисов (headless Service) и внешних сервисов (ExternalName, Endpoints).

- Что это и зачем нужен
  - **Проблема**: в K8s поды эфемерны — создаются, умирают, пересоздаются с **новыми IP**. Если клиент знает только IP пода, он сломается при пересоздании.
  - **Решение**: стабильная точка входа (Service) + автоматическое обновление DNS-записей.
  - **Что даёт**:
    - Клиент обращается к **имени** (`my-svc`), а не к IP.
    - Балансировка нагрузки между репликами.
    - Автоматическое обновление при scale up/down, rolling update, пересоздании подов.
    - Абстракция от конкретных подов — клиент не знает, где они.
  - **Два подхода в K8s**: DNS-based (основной) и env-based (legacy).

- DNS-based service discovery (основной)
  - **CoreDNS** — DNS-сервер в кластере (Deployment в `kube-system`, обычно 2 реплики). Резолвит имена сервисов и подов.
  - **Kubelet** настраивает `/etc/resolv.conf` в каждом поде так, чтобы DNS-запросы шли в CoreDNS (через `nameserver` = ClusterIP CoreDNS).
  - **Формат DNS-имён**:
    - `<service>.<namespace>.svc.cluster.local` — полное (FQDN).
    - `<service>.<namespace>` — из другого namespace.
    - `<service>` — из своего namespace (короткое имя).
  - **Примеры**:
    - `my-svc.default.svc.cluster.local`
    - `my-svc.default` — из другого namespace.
    - `my-svc` — из того же namespace.
  - **Для чего**: клиент делает `curl http://my-svc:8080`, CoreDNS резолвит имя в ClusterIP Service, kube-proxy DNAT'ит на под.
  - **`search`-домены в resolv.conf**: позволяют короткие имена:
    ```
    search default.svc.cluster.local svc.cluster.local cluster.local
    nameserver 10.96.0.10
    options ndots:5
    ```
  - **`ndots:5`** — если в имени ≥5 точек, сначала пробуется абсолютное имя; иначе — с search-доменами. Отсюда иногда лишние DNS-запросы.

- Service — стабильная точка входа
  - **ClusterIP** (default) — виртуальный IP, стабильный, доступен только внутри кластера.
  - **Headless Service** (`clusterIP: None`) — без виртуального IP, DNS возвращает **IP подов напрямую** (A/AAAA-записи на каждый под). Для StatefulSet и клиентов, которым нужен прямой доступ к конкретным подам.
  - **NodePort** — порт на каждой ноде, доступ снаружи.
  - **LoadBalancer** — облачный LB с внешним IP.
  - **ExternalName** — CNAME на внешнее DNS-имя (без проксирования).
  - **Селектор** (`spec.selector`) — какие поды попадают в Service (по labels).
  - **Endpoints / EndpointSlice** — список IP подов, которые соответствуют селектору. Обновляется автоматически при изменении подов (через Endpoint Controller).
  - **kube-proxy** — на каждой ноде читает Endpoints и настраивает iptables/IPVS-правила для DNAT на поды.
  - **Readiness probe** — под попадает в Endpoints только когда `Ready=true`. Без readiness трафик может идти на неготовый под.

- Headless Service — для stateful
  - **`clusterIP: None`** — DNS возвращает **IP каждого пода** как отдельные A/AAAA-записи.
  - **DNS-имена**:
    - `<pod-name>.<service>.<namespace>.svc.cluster.local` — конкретный под (для StatefulSet: `pg-0.pg.default.svc.cluster.local`).
    - `<service>.<namespace>.svc.cluster.local` — все поды (round-robin на уровне DNS).
  - **Зачем**:
    - **StatefulSet** — клиенту нужен доступ к **конкретному** поду (`pg-0` — primary, `pg-1` — replica).
    - **Клиентская балансировка** — gRPC, базы данных, где нужен прямой контроль над соединениями.
    - **Service Mesh** — sidecar знает IP подов.
  - **Без headless** Service даёт виртуальный ClusterIP, и клиент не может обратиться к конкретному поду.

- Env-based service discovery (legacy)
  - **Как работает**: kubelet при создании пода **внедряет переменные окружения** для каждого Service, существующего **на момент старта пода**.
  - **Формат**:
    - `MY_SVC_SERVICE_HOST` — ClusterIP.
    - `MY_SVC_SERVICE_PORT` — порт.
    - `MY_SVC_PORT_8080_TCP`, `MY_SVC_PORT_8080_TCP_ADDR`, `MY_SVC_PORT_8080_TCP_PORT`, `MY_SVC_PORT_8080_TCP_PROTO` — детали по портам.
  - **Ограничения**:
    - Только Service, существующие **до** старта пода — новые не появятся.
    - Не работает для headless Service с несколькими подами (только ClusterIP).
    - Загромождает env, конфликты имён.
  - **Не рекомендуется** — DNS-based предпочтительнее.
  - **Отключить**: `enableServiceLinks: false` в Pod spec.

- CoreDNS — детали
  - **Deployment** в `kube-system`, обычно 2 реплики, Service `kube-dns` (историческое имя).
  - **ConfigMap** `coredns` — конфигурация (Corefile): плагины, зоны, forwarders.
  - **Плагины**:
    - `kubernetes` — резолвит Service и Pod в кластере.
    - `forward` — форвардит внешние запросы на upstream DNS (например, `8.8.8.8`).
    - `cache` — кэш DNS-ответов.
    - `prometheus` — метрики.
    - `loop` — защита от петель.
  - **Проверить**:
    ```bash
    kubectl get pods -n kube-system -l k8s-app=kube-dns
    kubectl get svc -n kube-system kube-dns
    kubectl get cm -n kube-system coredns -o yaml
    ```
  - **Кастомные DNS-записи**: через ConfigMap `coredns` (плагин `hosts`) или через `Service` с `ExternalName`.
  - **NodeLocal DNSCache** — DaemonSet на каждой ноде, кэширует DNS локально, снижает нагрузку на CoreDNS и latency.

- Как это работает — пошагово
  ```
  1. Клиент в поде: curl http://my-svc:8080
  2. Приложение (libc) читает /etc/resolv.conf → nameserver = CoreDNS ClusterIP
  3. DNS-запрос: my-svc.default.svc.cluster.local → CoreDNS
  4. CoreDNS (плагин kubernetes) смотрит Service my-svc в namespace default → возвращает ClusterIP
  5. Приложение подключается к ClusterIP:8080
  6. kube-proxy на ноде (iptables/IPVS) DNAT'ит ClusterIP → IP одного из подов
  7. Запрос идёт на под
  ```
  - Всё прозрачно для приложения — оно видит только `my-svc:8080`.

- Service discovery для внешних сервисов
  - **ExternalName** — CNAME на внешнее имя:
    ```yaml
    kind: Service
    metadata:
      name: my-db
    spec:
      type: ExternalName
      externalName: db.example.com
    ```
    - DNS-запрос к `my-db` → CNAME → `db.example.com`.
    - Без проксирования, без ClusterIP.
  - **Service без селектора + Endpoints вручную** — для внешних IP:
    ```yaml
    kind: Service
    metadata:
      name: external-svc
    spec:
      ports:
      - port: 80
    ---
    kind: Endpoints
    metadata:
      name: external-svc
    subsets:
    - addresses:
      - ip: 192.0.2.10
      ports:
      - port: 80
    ```
    - Позволяет обращаться к внешним ресурсам через привычный Service.
  - **ServiceEntry (Istio)** — для service mesh, добавляет внешний сервис в mesh.

- Service discovery и StatefulSet
  - **StatefulSet** требует **headless Service** (`serviceName` в StatefulSet).
  - **DNS-имена**:
    - `pg-0.pg.default.svc.cluster.local` — конкретный под.
    - `pg-1.pg.default.svc.cluster.local` — другой.
  - **Операторы** (CNPG, Percona) используют эти имена для:
    - Определения primary/replica.
    - Failover (повышение реплики).
    - Клиентских подключений (read/write split).
  - **Без headless** StatefulSet не даёт стабильной сетевой идентичности.

- Service discovery в service mesh
  - **Istio/Linkerd** — sidecar-прокси перехватывают DNS и трафик.
  - **Istio** использует **свой DNS-прокси** (Istio DNS Proxy) для ускорения и контроля.
  - **Cilium** — eBPF, может заменять kube-proxy и CoreDNS (Cilium DNS proxy).
  - **Зачем**: mTLS, observability, traffic management, L7 routing.
  - Service discovery остаётся, но добавляется слой прокси.

- Плюсы DNS-based service discovery
  - **Автоматическое обновление** — при изменении подов DNS обновляется.
  - **Стабильные имена** — клиент не знает IP.
  - **Простота** — `curl http://my-svc`.
  - **Стандарт** — работает с любым приложением, поддерживающим DNS.
  - **Короткие имена** через search-домены.
  - **Интеграция с StatefulSet** через headless Service.

- Минусы и подводные камни
  - **CoreDNS — критический компонент**: если CoreDNS упал, весь кластер теряет DNS → каскадные сбои. Нужны 2+ реплики, PodDisruptionBudget, приоритетный PriorityClass (`system-cluster-critical`).
  - **`ndots:5`** — лишние DNS-запросы для внешних имён (`api.example.com` сначала пробуется как `api.example.com.default.svc.cluster.local` и т.д.). Отсюда latency. Решение: `ndots:2` или FQDN с точкой в конце.
  - **Кэширование DNS** — приложение может кэшировать IP дольше, чем живёт под. Нужны короткие TTL или клиентская библиотека с обновлением.
  - **Headless Service и клиентская балансировка** — DNS возвращает все IP подов, но клиент должен сам выбирать. gRPC, например, требует специальной настройки.
  - **Env-based discovery устарел** — не использовать для новых приложений.
  - **CoreDNS latency** — при большом кластере и высокой нагрузке DNS может тормозить. NodeLocal DNSCache решает.
  - **`hostNetwork: true`** — поды вне CNI, DNS может работать иначе.
  - **`dnsPolicy`** — `ClusterFirst` (default), `Default`, `ClusterFirstWithHostNet`, `None` (свой DNS).
  - **`dnsConfig`** — кастомные `nameservers`, `searches`, `options` в Pod spec.
  - **CoreDNS loop** — при неправильной настройке `forward` может быть петля, плагин `loop` её ловит.
  - **Кастомные DNS-записи** — только через ConfigMap CoreDNS или ExternalName, не через обычные Service.

- `dnsPolicy` и `dnsConfig` в Pod
  - **`ClusterFirst`** (default) — сначала CoreDNS, потом upstream. Для подов в кластере.
  - **`Default`** — наследует DNS от ноды. Для подов с `hostNetwork: true`.
  - **`ClusterFirstWithHostNet`** — CoreDNS, но с учётом hostNetwork.
  - **`None`** — свой DNS через `dnsConfig.nameservers`.
  - **`dnsConfig`** — можно задать `nameservers`, `searches`, `options` для конкретного пода.
  - Пример:
    ```yaml
    spec:
      dnsPolicy: None
      dnsConfig:
        nameservers: ["1.1.1.1"]
        searches: ["example.com"]
        options:
        - name: ndots
          value: "2"
    ```

- NodeLocal DNSCache
  - **DaemonSet** на каждой ноде, слушает на `169.254.20.10`.
  - **Кэширует** DNS-ответы локально, снижает нагрузку на CoreDNS.
  - **Снижает latency** — запрос не идёт через сеть до CoreDNS.
  - **Устойчивость** — если CoreDNS недоступен, локальный кэш продолжает работать.
  - **Включается** в GKE, EKS, AKS (опционально), или вручную через DaemonSet.
  - **Минус**: дополнительный компонент, нужно обновлять.

- Полезные команды
  ```bash
  # DNS-запрос из пода
  kubectl exec <pod> -- nslookup my-svc
  kubectl exec <pod> -- nslookup my-svc.default.svc.cluster.local
  kubectl exec <pod> -- dig my-svc.default.svc.cluster.local
  kubectl exec <pod> -- cat /etc/resolv.conf

  # Service и Endpoints
  kubectl get svc
  kubectl get endpoints <svc>
  kubectl get endpointslices
  kubectl describe svc <svc>

  # CoreDNS
  kubectl get pods -n kube-system -l k8s-app=kube-dns
  kubectl logs -n kube-system -l k8s-app=kube-dns
  kubectl get cm -n kube-system coredns -o yaml

  # Headless Service DNS
  kubectl exec <pod> -- nslookup pg-0.pg.default.svc.cluster.local

  # Отладка DNS
  kubectl run -it --rm debug --image=busybox --restart=Never -- nslookup kubernetes.default
  kubectl run -it --rm debug --image=nicolaka/netshoot --restart=Never -- dig my-svc
  ```

- Частые вопросы на собеседовании
  - **«Что такое service discovery в K8s?»** — Механизм, позволяющий находить сервисы по имени, а не по IP. Основной подход — DNS через CoreDNS: `<svc>.<ns>.svc.cluster.local` → ClusterIP.
  - **«Как под находит другой под?»** — Через Service: клиент обращается к `my-svc`, CoreDNS резолвит в ClusterIP, kube-proxy DNAT'ит на под. Или через headless Service — DNS возвращает IP подов напрямую.
  - **«Как работает DNS в K8s?»** — CoreDNS — DNS-сервер в кластере. Kubelet настраивает `/etc/resolv.conf` в подах на CoreDNS. CoreDNS резолвит Service и Pod через плагин `kubernetes`.
  - **«Service vs Headless Service?»** — Обычный Service даёт виртуальный ClusterIP (балансировка через kube-proxy). Headless (`clusterIP: None`) — DNS возвращает IP подов напрямую, клиент сам балансирует. Для StatefulSet и клиентов, которым нужен прямой доступ.
  - **«Что такое Endpoints / EndpointSlice?»** — Список IP подов, соответствующих селектору Service. Обновляется автоматически. kube-proxy использует для iptables/IPVS-правил. EndpointSlice — новый API (K8s 1.21+ stable) для масштабируемости.
  - **«Как работает service discovery для StatefulSet?»** — Через headless Service: `pg-0.pg.default.svc.cluster.local` — стабильное DNS-имя для конкретного пода.
  - **«Env-based discovery?»** — Legacy: kubelet внедряет env-переменные `MY_SVC_SERVICE_HOST`/`PORT` для Service, существующих на момент старта пода. Ограничен, не рекомендуется.
  - **«Что такое `ndots:5`?»** — Если в имени <5 точек, сначала пробуются search-домены (`default.svc.cluster.local`), потом абсолютное имя. Отсюда лишние DNS-запросы для внешних имён.
  - **«Что будет, если CoreDNS упадёт?»** — DNS в кластере перестанет работать → каскадные сбои. Нужны 2+ реплики, PDB, `system-cluster-critical` PriorityClass, NodeLocal DNSCache.
  - **«Как обратиться к внешнему сервису через Service?»** — `ExternalName` (CNAME) или Service без селектора + Endpoints вручную. Или `ServiceEntry` в Istio.
  - **«Что такое NodeLocal DNSCache?»** — DaemonSet на каждой ноде, кэширует DNS локально, снижает latency и нагрузку на CoreDNS.
  - **«Как отладить DNS?»** — `nslookup`/`dig` из пода, `cat /etc/resolv.conf`, логи CoreDNS, `kubectl run netshoot`.

- Короткий ответ на собеседовании
  - Service discovery в Kubernetes — это механизм, позволяющий находить сервисы по **имени**, а не по IP. Основной подход — **DNS через CoreDNS**: kubelet настраивает `/etc/resolv.conf` в каждом поде на CoreDNS, который резолвит `<svc>.<ns>.svc.cluster.local` в ClusterIP Service. Дальше kube-proxy на ноде DNAT'ит ClusterIP на IP подов через iptables/IPVS. Service даёт стабильную точку входа: клиент обращается к `my-svc:8080`, а не к IP пода, и Service автоматически обновляет Endpoints при изменении подов. Для **StatefulSet** и клиентов, которым нужен прямой доступ к конкретному поду, используется **headless Service** (`clusterIP: None`) — DNS возвращает IP подов напрямую, с именами вида `pg-0.pg.default.svc.cluster.local`. Есть legacy **env-based discovery** (переменные `MY_SVC_SERVICE_HOST`), но он ограничен и не рекомендуется. Для внешних сервисов — `ExternalName` (CNAME) или Service без селектора + Endpoints вручную. **CoreDNS — критический компонент**: если упал, весь кластер теряет DNS, поэтому нужно 2+ реплики, PDB, `system-cluster-critical` PriorityClass, а для снижения latency — **NodeLocal DNSCache**. Подводные камни: `ndots:5` (лишние запросы для внешних имён), кэширование DNS в приложении (может держать старый IP), headless Service требует клиентской балансировки.

- Что запомнить железно
  - **Service discovery = DNS через CoreDNS** (основной), env-based — legacy.
  - **Формат**: `<svc>.<ns>.svc.cluster.local`.
  - **Короткое имя** `<svc>` работает **только из своего namespace**.
  - **CoreDNS** — критический компонент, 2+ реплики, `system-cluster-critical`.
  - **Headless Service** (`clusterIP: None`) — DNS возвращает IP подов, для StatefulSet.
  - **StatefulSet** требует headless Service: `pg-0.pg.default.svc.cluster.local`.
  - **Endpoints / EndpointSlice** — список IP подов по селектору, обновляется автоматически.
  - **kube-proxy** DNAT'ит ClusterIP на поды через iptables/IPVS.
  - **Readiness probe** — под попадает в Endpoints только когда `Ready=true`.
  - **`ndots:5`** — лишние DNS-запросы для внешних имён.
  - **`dnsPolicy`**: `ClusterFirst` (default), `Default`, `ClusterFirstWithHostNet`, `None`.
  - **NodeLocal DNSCache** — кэш на ноде, снижает latency.
  - **Внешние сервисы**: `ExternalName` (CNAME) или Service без селектора + Endpoints.
  - **Env-based discovery** — `MY_SVC_SERVICE_HOST`, но ограничен (только Service до старта пода).
  - **`enableServiceLinks: false`** — отключить env-based discovery в поде.
