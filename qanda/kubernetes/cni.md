# Kubernetes. CNI

- **CNI** — спецификация и набор плагинов, которые настраивают сеть пода: создают veth, назначают IP, настраивают маршруты, DNS.
- Kubelet вызывает CNI-плагин при создании/удалении пода.
- **Популярные CNI**:
  - **Calico** — BGP или IP-in-IP, поддержка NetworkPolicy, eBPF-режим (Calico eBPF), часто choice для прода.
  - **Cilium** — eBPF-based, L3/L4/L7 policy, observability (Hubble), замена kube-proxy, современный фаворит.
  - **Flannel** — простой overlay (VXLAN), **не поддерживает NetworkPolicy**, хорош для простых кластеров.
  - **Weave Net** — overlay, простой, но менее популярен сейчас.
  - **Antrea** — на Open vSwitch, поддержка NetworkPolicy.
  - **kubenet** — встроенный в kubelet, простой, но не для прода.
- **Flannel как DaemonSet** — да, обычно запускается как DaemonSet на каждой ноде, создаёт интерфейс `flannel.1` (VXLAN) или `cni0` (bridge).
- **Команда `kubectl describe configmaps kube-flannel-cfg -A`** — устаревшая, в современных версиях Flannel конфиг лежит иначе (в Secret/ConfigMap с другим именем, зависит от манифеста). В новых установках смотреть `kubectl -n kube-flannel get cm,secret`.
- **Не путать:** CNI — только про сеть **подов**. Service — отдельный механизм, реализуется kube-proxy или CNI (Cilium eBPF).
