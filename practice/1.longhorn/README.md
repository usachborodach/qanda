- я готовлюсь к собеседованиям на позицию devops, но у меня нет практического опыта в kubernetes. в остльном вроде всё ок.
- я хочу написать себе практические задания по разным темам. в качестве стенда использовать локальный minikube.
- давай поднимем миникластер kubernetes с longhorn
- напишем StorageClass, под с PVC и придумаем тест, который докаждет что мыв правильно всё выполнили
- будем двигаться по файлам вида "1.1_two_nodes_cluster.md"
- если в процессе в файле будут несоответствия - правь их. но не коммить, я буду проверять

# Longhorn: двухнодовый кластер

## Прогресс

- Практика: `practice/1.longhorn/1.1_two_nodes.cluster.md`, шаг **1.1.3** (создание ВМ на шаге 1.1.2 выполнено и проверено).
- На `kptp-gateway` образы из minikube скачаны в Docker; `~/k8s-lab/imgs.tar` уже собран (~3.1G). `pull.refs.txt` — очищенный список; в исходном `pull.txt` ещё есть некорректные строки `sha256:<ID>`.
- `debian-12.qcow2`, `node-1.qcow2`, `node-2.qcow2` и NoCloud seed ISO лежат в `/var/lib/libvirt/k8s-lab`. Overlay принадлежат `user:libvirt-qemu` (QEMU на gateway работает от `user` и должен писать в них); backing file относительный, поэтому три qcow2 файла нужно держать вместе.
- libvirt pool `k8s-lab` активен и имеет autostart. Пользователь `user` добавлен в `libvirt-admin` и `kvm` и перелогинен; `virsh` для pool работает без `sudo`.
- Конфиг libvirt оставлен без изменений: `access_drivers = [ "parsec" ]`, `security_driver = "parsec"`. Драйвер `nop` в этой сборке отсутствует — не использовать.
- Сеть `default` активна и имеет autostart. ВМ `node-1` и `node-2` запущены и пережили перезагрузку: `192.168.122.11`/`192.168.122.12`, hostname и вход `lab` по ключу работают, `cloud-init status: done`.
- Cloud-init подключён не через SATA CD, а как read-only virtio-disk `/dev/vdb`: `node-1-seed.iso` и `node-2-seed.iso` созданы `cloud-localds`, SMBIOS содержит `ds=nocloud`. В `node-1-user-data.yaml` дублированный `ssh-ed25519` исправлен; для `node-2` созданы свои user-data, net и meta-data.
- Записи `node-1`/`node-2` добавлены в `/etc/hosts` на gateway и в обеих ВМ.

## Промпт для новой сессии

```text
Продолжи практику в practice/1.longhorn/1.1_two_nodes.cluster.md с шага 1.1.3.
Шаг 1.1.2 уже полностью выполнен: ВМ node-1 и node-2 созданы, настроены через cloud-init и проверены после перезагрузки. Их пересоздавать не нужно.

Состояние на kptp-gateway: pool k8s-lab и сеть default активны, диски и seed ISO лежат в /var/lib/libvirt/k8s-lab, образы из minikube уже собраны в ~/k8s-lab/imgs.tar.

Сначала выполни проверки:
virsh -c qemu:///system list --all
ssh lab@node-1 'hostname; cloud-init status'
ssh lab@node-2 'hostname; cloud-init status'

Если обе ВМ доступны и cloud-init done, выполни шаг 1.1.3 на обеих нодах (open-iscsi, cryptsetup, модули ядра, sysctl и swap), затем переходи к шагу 1.1.4.
Не используй access_drivers=nop: оставь текущую конфигурацию parsec. Не перемещай backing-образ и overlay-диски по отдельности.
После изменений обнови README.md, закоммить изменения и отправить их в origin/main.
```

---

1.1.5

kubeadm join 192.168.122.11:6443 --token 58bnp8.ibmfwx735i577tbi \
	--discovery-token-ca-cert-hash sha256:7abd8de8c301c75c74b6b5c58d4edef75847dcf9b87360e329350911da2a22ac 

lab@node-1:~$ kubectl describe node node-1 | grep -A8 'Allocated resources'
kubectl describe node node-2 | grep -A8 'Allocated resources'
Allocated resources:
  (Total limits may be over 100 percent, i.e., overcommitted.)
  Resource           Requests    Limits
  --------           --------    ------
  cpu                950m (47%)  0 (0%)
  memory             290Mi (2%)  340Mi (2%)
  ephemeral-storage  0 (0%)      0 (0%)
  hugepages-1Gi      0 (0%)      0 (0%)
  hugepages-2Mi      0 (0%)      0 (0%)
Allocated resources:
  (Total limits may be over 100 percent, i.e., overcommitted.)
  Resource           Requests   Limits
  --------           --------   ------
  cpu                100m (5%)  0 (0%)
  memory             50Mi (0%)  0 (0%)
  ephemeral-storage  0 (0%)     0 (0%)
  hugepages-1Gi      0 (0%)     0 (0%)
  hugepages-2Mi      0 (0%)     0 (0%)
