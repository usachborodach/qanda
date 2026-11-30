# hostPath

- Что это
  - Тип тома в `spec.volumes[]` пода, а **не** отдельный API-объект.
  - Монтирует **путь с файловой системы ноды** внутрь контейнера.
  - Pod привязан к ноде, на которой физически существует этот путь.
  - Не является persistent storage в смысле «следует за подом при переносе на другую ноду» — данные остаются на **конкретной** ноде.
  - Namespaced-объекта нет — это часть Pod spec.
  - Может использоваться как backend для PV (`spec.hostPath`)

- Привязка пода к ноде
  - Мржно с помощью **`nodeSelector`** (простой случай) или **`nodeAffinity`** (гибкий) — «хочу на ноду X, где есть этот путь».
  - Без привязки под может уехать на ноду, где пути нет → ошибка или создание пустой директории (`DirectoryOrCreate`).
  - В managed-кластерах (EKS, GKE, AKS) hostPath часто **запрещён** или ограничен admission-политиками.

- Зачем нужен (легитимные сценарии)
  - **Системные компоненты**:
    - **CNI-плагины** (Calico, Cilium, Flannel) — монтируют `/etc/cni/net.d`, `/opt/cni/bin`, `/var/run/netns` с ноды.
    - **CSI-драйверы** (node-driver) — монтируют `/dev`, `/var/lib/kubelet`, `/var/lib/iscsi` и т.д.
    - **kube-proxy** — доступ к `/run/xtables.lock`, iptables.
    - **node-exporter** — `/proc`, `/sys`, `/` (readOnly).
    - **Fluent Bit, Filebeat, Loki promtail** — `/var/log/pods`, `/var/lib/docker/containers`.
    - **NVIDIA device plugin** — `/dev/nvidia*`.
  - **Dev-среда** — быстро смонтировать локальную папку с кодом, конфиги, логи.
  - **Однонодовые кластеры** (kind, minikube, k3s) — для тестов, чтения `/var/log`, `/etc/kubernetes`.
  - **Специфичное железо** — доступ к `/dev/kvm` для virt-драйверов, `/dev/fuse` для fuse-монтирований.

- Почему небезопасно
  - **Побег из контейнера** — если смонтировать `/`, `/etc`, `/var/run/docker.sock`, `/proc`, злоумышленник получает доступ к хосту.
  - **`/var/run/docker.sock`** — полный контроль над Docker на хосте = root на ноде.
  - **`/etc`** — можно изменить `/etc/passwd`, `/etc/shadow`, kubelet-конфиг, — всё, что угодно.
  - **`/dev`** — прямой доступ к дискам, можно смонтировать/записать в `/dev/sda`.
  - **`/proc`** — утечка информации о процессах, возможность инъекции.
  - **`/var/lib/kubelet`** — доступ к credentials kubelet, можно попытаться получить API-доступ.
  - **`/root`** — SSH-ключи, токены, конфиги.
  - **`/var/lib/docker`** — прямой доступ к образам, слоям, секретам.
  - **`/sys`** — ядерные параметры, cgroups.
  - **`/run/containerd/containerd.sock`** — аналог docker.sock для containerd.
  - **CVE** — некоторые CVE (например, CVE-2021-25741 в subPath) связаны с манипуляцией путями.
  - Итог: hostPath в руках злоумышленника = **compromise ноды и всех подов на ней**.

- Как ограничивать (не запрещать)
  - **Pod Security Standards (PSS)**:
    - `baseline` — не запрещает hostPath, но ограничивает.
    - `restricted` — **запрещает** hostPath.
  - **OPA/Gatekeeper** — политика, разрешать hostPath только для определённых namespaces/путей/SA.
  - **Kyverno** — политики в YAML, разрешать по whitelist
  - **`allowedHostPaths`** в PodSecurityPolicy (legacy, удалён в K8s 1.25) — был whitelist путей.
  - **`readOnly: true`** в `volumeMounts` — обязательно, если только чтение.
  - **`allowedHostPaths`** — whitelist конкретных путей, не «всё».
  - **Привязка к ноде** через `nodeSelector`/`nodeAffinity` — сужает область.
  - **Отдельные namespaces** для системных компонентов (`kube-system`), а в прикладных — запрет.
  - **RBAC** — не давать `create pods` тем, кто не должен использовать hostPath.
  - **Admission webhooks** — свой webhook для сложных проверок.

- hostPath в dev vs prod
  - **Dev** — ок: kind, minikube, k3d, локальная разработка, монтирование кода, логов.
  - **Prod** — **только для системных компонентов** (`kube-system`, CNI, CSI, node-exporter), с `readOnly`, whitelist путей, RBAC, admission-политикой.
  - **Не для приложений** — для данных использовать PVC, для конфигов ConfigMap/Secret, для логов — stdout + сборщик.
  - **Managed-кластеры** (EKS, GKE, AKS) — часто запрещают hostPath для прикладных подов или требуют PSS restricted.
