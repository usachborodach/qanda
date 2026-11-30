# Kubernetes. Service

- Что это:
  - Объект API предоставляющий сетевой доступ к подам (внутри и снаружи)
  - **Service** — стабильный виртуальный IP (ClusterIP) + DNS-имя + балансировка на набор подов по selector.
  - **Реализуется kube-proxy** (или CNI): iptables/IPVS-правила на каждой ноде делают DNAT на поды.
  - **kube-proxy modes**:
    - **iptables** — default, правила iptables, O(n) при большом числе сервисов.
    - **IPVS** — быстрее и масштабируемее на больших кластерах (O(1) lookup), но требует модулей ядра.
    - **nftables** — новый режим (K8s 1.29+), замена iptables.
    - **userspace** — legacy, не использовать.
  - **Cilium может заменить kube-proxy** полностью (eBPF), без iptables/IPVS.

- Типы Service
  - **ClusterIP** (default) — виртуальный IP, доступен **только внутри кластера**. Не «ClusterApi», как в заметке — **ClusterIP**.
  - **NodePort** — открывает порт (30000–32767) на **каждой ноде**, трафик `NodeIP:NodePort` → Service → поды. Обращаться по адресам нод. Обычно используется как база для LoadBalancer или для dev.
  - **LoadBalancer** — облачный LB (AWS NLB/ALB, GCP LB, Azure LB), один внешний IP, трафик идёт на ноды → Service → поды. **Дороже** (каждый LB = деньги), cloud-controller-manager следит за нодами.
  - **ExternalName** — DNS CNAME на внешний сервис, без проксирования.
  - **Headless** (`clusterIP: None`) — без виртуального IP, DNS возвращает IP подов напрямую. Для StatefulSet, gRPC, когда нужен прямой доступ к конкретным подам.
