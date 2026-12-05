# Балансировка с помощью MetalLB

## Что это и зачем
- **MetalLB** — реализация **`type: LoadBalancer` для bare-metal** кластеров, где нет cloud-controller-manager.
- Без него `LoadBalancer` навсегда висит в `PENDING` (external IP не выдать), и остаются только узкие пути: NodePort + внешний LB, hostNetwork, ingress на одной ноде.
- MetalLB **не балансирует трафик сам** — он только **выделяет внешний IP и объявляет его в сети** (ARP/BGP). Балансировка внутри кластера — стандартный kube-proxy/IPVS по EndpointSlice.
- Типовая связка на bare-metal: **MetalLB (L4) → Ingress-контроллер (L7, nginx/traefik) → сервисы**.

## Архитектура
- Неймспейс `metallb-system`, два компонента:
  - **controller** (Deployment) — webhook + allocation IP из пула.
  - **speaker** (DaemonSet) — на каждой ноде: объявляет IP в L2 (ARP) или завязывает BGP-сессии.
- Сервис `type: LoadBalancer` → контроллер берёт свободный IP из `address-pool` → пишет в `status.loadBalancer.ingress[].ip` → speaker'ы начинают его «рекламировать».

## Два режима (protocol)
- **Layer 2 (default)** — «одна нода владеет IP»:
  - **Владелец** отвечает на **ARP** за весь IP кластера (gratuitous ARP при смене владельца, ~10 c converge).
  - **Плюсы**: не нужен маршрутизатор с BGP, работает в любой VLAN/коммутаторной сети.
  - **Минусы**: **весь трафик на этот IP идёт через одну ноду-владельца** — нет активной балансировки входа, нода-владелец = единая точка (при падении IP переезжает на другую ноду, но это failover, не балансировка); проблемы с «who initiated» — source IP виден как IP роутера в режиме с NAT (у MetalLB L2 source IP сохраняется, client-source-ip-policy `Local` требует BGP).
- **BGP** — «все ноды объявляют префикс»:
  - speaker поднимает **BGP-сессию с роутером** (Cisco/Mikrotik/FRR/GoBGP), объявляет `/32` (или пул) с **ECMP** → роутер сам хеш-раскладывает поток по нодам.
  - **Плюсы**: активная балансировка входящего трафика по всем нодам (per-flow), отказоустойчивость без «переезда» IP.
  - **Минусы**: нужен **управляемый L3-коммутатор/роутер** с BGP, AS-номера, настройка на сетевом оборудовании; per-flow, а не per-packet → «слоны» могут перекосить одну ноду.
  - Альтернатива без BGP-роутера: **FRR Mode** — MetalLB сам поднимает встроенный FRR в speaker (в v0.13+ BGP mode по умолчанию именно FRR).

## Установка
- `kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.14.x/manifests/metallb-native.yaml` или Helm-чарт `metallb/metallb`.
- **Важно**: пул IP должен быть **из той же подсети, что и ноды** (L2), и **вне пула DHCP** и вне пула самого k8s — иначе конфликты ARP.
- Проверка: `kubectl -n metallb-system get pods` (speaker на всех нодах, `PPS`/memberlist работает между нодами: порт **7946 tcp+udp**, для BGP ещё **179/tcp** исходящие от нод).

## Конфигурация (v0.13+: CRD вместо configmap)
- **L2-пул**:
  ```yaml
  apiVersion: metallb.io/v1beta1
  kind: IPAddressPool
  metadata: { name: main, namespace: metallb-system }
  spec:
    addresses: ["192.168.1.240-192.168.1.250"]
    autoAssign: true
    avoidBuggyIPs: false
  ---
  apiVersion: metallb.io/v1beta1
  kind: L2Advertisement
  metadata: { name: l2, namespace: metallb-system }
  spec:
    ipAddressPools: ["main"]
    # nodes: [node1, node2]   # ограничить ноды-кандидаты
  ```
- **BGP**:
  ```yaml
  apiVersion: metallb.io/v1beta2
  kind: BGPPeer
  metadata: { name: router, namespace: metallb-system }
  spec:
    myASN: 65000        # ASN кластера
    peerASN: 65001      # ASN роутера
    peerAddress: 192.168.1.1
    sourceAddress: ""   # IP ноды-сессии (multi-hop)
    ebgpMultiHop: false
    nodeSelector: ...
  ---
  apiVersion: metallb.io/v1beta1
  kind: BGPAdvertisement
  metadata: { name: bgp, namespace: metallb-system }
  spec:
    ipAddressPools: ["main"]
    aggregationLength: 32      # /32 или агрегатировать /26 целиком
    communities: ["65010:30000"]  # для routing-policies роутера (no-export и т.п.)
  ```
- **BFD** (быстрый detect, ~мс вместо секунд TCP-timeout) — настраивается в BGPPeer (`bfdProfile`).

## Управление распределением
- **Несколько пулов** + `metallb.io/address-pool: pool-name` на сервисе — «внешний/внутренний», «prod/dev» пулы.
- `metallb.io/disable-external-lb: "true"` — запрет выдачи IP для ExternalTrafficPolicy-специфичных сценариев (anti-squatting).
- **`externalTrafficPolicy: Local`**:
  - сохраняет **source IP клиента** (важно для ingress, rate-limit, audit).
  - но порты открыты **только на нодах, где реально сидят поды** сервиса → MetalLB сам исключает ноды без подов из announce (L2) / объявляет только нужные (BGP). Требует **≥1 пода сервиса на ноде-кандидате** — иначе часть нод не принимает трафик.
  - По умолчанию `Cluster` — SNAT, любой узел проксирует дальше, балансировка равномернее.
- **`metallb.io/ip-avoid-global-proxy`**/`excludeCIDR` — не отдавать адреса, которые уже заняты (например, VIP из keepalived, см. keepalived.md).

## MetalLB + Ingress (типовой bare-metal вход)
- Ingress-контроллер (nginx) ставится как `type: LoadBalancer` → MetalLB даёт ему VIP → все L7-маршруты идут через него.
- Нюанс с **source IP за ingress**: `use-forwarded-headers`, `externalTrafficPolicy: Local` на svc ingress-controller.
- Если нужен **один VIP на несколько ingress-реплик** + own-healthcheck — вариант: keepalived VIP поверх NodePort (см. keepalived.md), MetalLB это заменяет проще.

## Эксплуатация и подводные камни
- **Смерть ноды-владельца (L2)**: IP переезжает через gratuitous ARP за ~10 c; в момент переключения — короткие потери соединений (TCP ретраят, long-connection — разрыв).
- **ARP-конфликт**: IP пула уже занят (DHCP-роутер выдал) — сети «плывут»; перед вводом проверьте `arping`/ping всего пула.
- **Switch с port-security / dynamic ARP inspection** может дропать ARP-ответы MetalLB — нужно разрешить или перейти на BGP.
- **LoadBalancerClass** (K8s 1.24+ / MetalLB 0.13+): в пуле можно объявить `protocol: layer2` и в сервисе `spec.loadBalancerClass: metallb.io/metallb` — MetalLB конкурирует с другим контроллером (например, cloud + bare-metal гибрид).
- **IPVS vs iptables** — на балансировку внутри кластера (см. kube-proxy, iptables.md) режим MetalLB не влияет.
- **Не путать**: MetalLB ≠ балансировка нагрузки приложения; это лишь **доставка входящего внешнего IP**. Горизонтальное масштабирование подов за этим IP — задача HPA/replicas, перекосы per-flow — задача ECMP-хеширования на роутере.
- **Мониторинг**: `metallb_frr_*` метрики speaker (FRR mode), `kubectl get svc -A` на `PENDING`/`<none>`, `kubectl -n metallb-system logs deploy/controller` при отказе allocation.

## Когда НЕ MetalLB
- Нужен **L7-балансировщик с TLS-терминацией** — сразу ingress/.gateway (см. ingress.md), а не LB.
- Нужен **внешний hardware LB / DNS round-robin** —MetalLB не нужен, отдавайте NodePort/ingress на нескольких VIP.
- **Облако** (EKS/GKE/...) — там `LoadBalancer` делает cloud-controller, MetalLB может конфликтовать.
- Огромные кластеры с many VIP и тонкими требованиями к traffic engineering — смотреть на **Cilium LoadBalancer IPAM / BGP** (см. bgp.md) или kube-vip.
