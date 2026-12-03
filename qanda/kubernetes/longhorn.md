# Как сделать локальное хранилище через Longhorn?

## Что такое Longhorn
- **Распределённое блочное хранилище** для Kubernetes (CNCF graduated project), «как EBS, только для bare-metal».
- Каждый том — это **iSCSI-устройство**, собранное из **реплик**, разбросанных по нодам кластера.
- Данные реплицируются по **TCP** (userspace, не DRBD): запись в том → запись во все реплики.
- Компоненты (в namespace `longhorn-system`):
  - **instance-manager** (DaemonSet) — на каждой ноде, держит engine-контейнеры и replica-контейнеры.
  - **csi-driver / csi-provisioner** — подключаемся через StorageClass, как к любому CSI.
  - **longhorn-manager** — controller/operator, CRD `Volume`, `Replica`, `Engine`, `Node`.
  - **longhorn-ui** — веб-морда для управления.
- Фичи: репликация, снапшоты, **бэкапы в S3/NFS**, live expansion тома, live migration replica, балансировка, CRUD-REST API.

## Зачем на bare-metal
- В bare-metal нет cloud-CSI (EBS/Ceph не идёт «из коробки»), а hostPath/local PV — без отказоустойчивости (см. hostpath.md).
- Longhorn даёт **StatefulSets с RWO-томами**, которые переживают перезапуск пода и **переезжают на другую ноду** (re-attach).
- Даёт UI, снапшоты и бэкапы без разворачивания Ceph/Rook.

## Требования к нодам
- Linux, **iSCSI на каждой ноде**: `open-iscsi` (RHEL: `iscsi-initiator-utils`), `nfs-common` (для RWX-томов), `curl`, `kmod` (`lsmod` видит `iscsi_tcp`).
- Должен быть **свободный диск/раздел/директория** на каждой ноде — Longhorn пишет реплики как файлы `volume-xxx/replica-xxx/replica-data` в data-path.
- Разрешить порты между нодами: **10250** (manager), **10000/10020** (engine/replica listeners), **3260** (iSCSI target) — если CNI не пробрасывает.
- Гигантские страницы (hugepages) — опционально, ускоряют engine.
- **Не ставить workload и реплики на control-plane** — исключить ноды через `node.longhorn.io/create-default-disk: "false"` или exclude в UI.

## Установка
- Через **Helm** (предпочтительно, заметка helm.md):
  ```bash
  helm repo add longhorn https://charts.longhorn.io
  helm repo update
  helm install longhorn longhorn/longhorn \
    --namespace longhorn-system --create-namespace \
    --set defaultSettings.defaultNumberOfReplicas=2 \
    --set persistence.defaultClass.replicaAutoBalance=optimized
  ```
- Или one-liner манифест: `kubectl apply -f https://raw.githubusercontent.com/longhorn/longhorn/master/deploy/longhorn.yaml`.
- Ставим **не менее чем на 3 ноды** со свободным диском (для RWO с 3 репликами).
- Проверка: `kubectl -n longhorn-system get pods` — всё Running; UI: `kubectl -n longhorn-system port-forward svc/longhorn-frontend 8080:80`.

## Подключение дисков к нодам
- По умолчанию используется директория **`/var/lib/longhorn`** на каждой ноде (`default-data-path` setting).
- Выделенный диск монтируем в этот путь **до** установки (fstab, ext4/xfs):
  ```bash
  mkfs.ext4 /dev/sdb
  mkdir -p /var/lib/longhorn
  echo '/dev/sdb /var/lib/longhorn ext4 defaults 0 0' >> /etc/fstab
  mount -a
  ```
- Тонкая настройка: аннотация `node.longhorn.io/create-default-disk: 'config'` + `kubectl -n longhorn-system edit node.longhorn.io <node>` — задаём путь, `allowScheduling`, `evictionRequested`, лимит `storageReserved`.
- **storageOverProvisioningPercentage** (default 200%) — сколько «виртуального» места раздавать относительно физического; на bare-metal с одним диском лучше **100%**, иначе переподписка и переполнение диска.

## StorageClass
- При установке создаётся SC **`longhorn`** (provisioner `driver.longhorn.io`), можно сделать дефолтной (`defaultClass: true` в helm).
- Ключевые параметры:
  - **`numberOfReplicas`** — число копий (default 3 → нужно 3 ноды; для 2-нодового кластера = 2).
  - **`dataLocality`** — `disabled` (реплики где угодно), `best-effort` / `strict-local` (**локальная реплика на той же ноде, где под** — минимум сетевого трафика, см. ниже).
  - **`staleReplicaTimeout`** — минуты до очистки отставшей реплики.
  - `migratable: "true"` — разрешить live migration тома при перемещении пода.
- **`volumeBindingMode: WaitForFirstConsumer`** — обязательно, иначе том зарезервирован до планирования пода и планировщик может загнать под на ноду без реплики.
- **`allowVolumeExpansion: true`** — расширение тома «на живую».

## Варианты «локального» хранения
- **Реплицация (классика Longhorn)**: `numberOfReplicas: 2-3`, данные едут по сети, том выживает при смерти ноды.
- **Локальный том без репликации** (аналог local PV, но с managed-жизненным циклом):
  ```yaml
  parameters:
    numberOfReplicas: "1"
    dataLocality: "strict-local"   # реплика всегда на ноде пода
  volumeBindingMode: WaitForFirstConsumer
  allowVolumeExpansion: true
  ```
  - Плюс: нет сетевого оверхеда, максимальная латентность = локальный диск.
  - Минус: **смерть ноды = недоступность тома** до появления другой ноды (strict-local ждёт, пока реплика не переедет вместе с подом; данные теряются, если диск ноды умер).
- **RWX (read-write-many)**: Longhorn оборачивает том в **NFS (share-manager pod)** — `accessModes: [ReadWriteMany]`; требует `nfs-common`/`nfs-utils` на нодах.

## Использование
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-postgres-0
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: longhorn
  resources:
    requests:
      storage: 20Gi
```
- В StatefulSet — через `volumeClaimTemplates` (см. statefulset.md).
- Expansion: просто поднять `requests.storage` в PVC (SC с `allowVolumeExpansion`), затем resize FS внутри пода.

## Бэкапы и снапшоты
- **Снапшоты** — только в рамках кластера (на дисках реплик), откат через UI/CLI.
- **Backups** — в **S3/MinIO или NFS**: настраиваем Backupstore Target в UI/setting, в volume ставим `replica-replenishment-wait-interval` + recurring jobs (**Cron**-расписание снапшотов/бэкапов/очистки, теги `backup`, `snapshot`).
- **Recurring jobs** — CRD `RecurringJob` + аннотации на PVC:
  ```yaml
  metadata:
    annotations:
      recurring-job.longhorn.io/source: "true"
      recurring-job-group.longhorn.io/backup: "enabled"
  ```
- System backup (настройки/том-метаданные) — тоже в S3/NFS, для disaster recovery кластера.

## Эксплуатация (gotchas)
- **Производительность**: userspace-путь `под → engine → реплики по TCP` даёт оверхед; для latency-critical БД лучше `strict-local` или local PV.
- **Too many replicas / unschedulable**: диск ноды переполнен или не хватает нод → реплики в `ERR`. Лечится `storageReserved`, удалением старых снапшотов, `replicaSoftAntiAffinity`.
- **Нода упала** → volume в faulted state, Longhorn пересобирает том на выживших репликах; после возврата ноды идёт **rebuilding** (лимит: `restore-recurring-job`, `rebuilding-rate-limiter`).
- **Orphaned replica / attached volume** — чистим через UI или `kubectl -n longhorn-system delete volumeattachment`.
- **Upgrade**: по очереди, Longhorn поддерживает live upgrade engine; между минорными версиями — следовать compatibility matrix, перед апгрейдом — **backup**.
- **Не для больших объёмов**: на десятки ТБ и высокие IOPS лучше смотреть в сторону **LVM+local PV** или **Ceph (Rook)**; Longhorn оптимален в «среднем» кластере.
- **Разделение по StorageClass'ам**: отдельный SC с `dataLocality: strict-local` для latency-sensitive, обычный реплицированный SC для остального.

## Longhorn vs alternatives (bare-metal)
- **local-path-provisioner** — hostPath из коробки, без репликации и UI; только для dev/одиночных томов.
- **OpenEBS (LocalPV / Mayastor)** — аналог, Mayastor на SPDK, сложнее.
- **Rook/Ceph** — полный Ceph (block+fs+object), тяжелее в эксплуатации, лучше масштабируется.
- **Longhorn** — лучший баланс простоты и функциональности для small/medium bare-metal; всё через CSI, приложение ничего не знает о Longhorn.
