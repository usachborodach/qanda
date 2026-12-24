# Longhorn: двухнодовый кластер

## Где остановились

- Практика: `practice/1.longhorn/1.1_two_nodes.cluster.md`, шаг **1.1.3** (создание ВМ на шаге 1.1.2 выполнено).
- На `kptp-gateway` образы из minikube скачаны в Docker; `~/k8s-lab/imgs.tar` уже собран (~3.1G). `pull.refs.txt` — очищенный список; в исходном `pull.txt` ещё есть некорректные строки `sha256:<ID>`.
- `debian-12.qcow2`, `node-1.qcow2` и `node-2.qcow2` перенесены в `/var/lib/libvirt/k8s-lab`, владелец — `libvirt-qemu`. Backing file относительный, поэтому все три файла нужно держать вместе.
- libvirt pool `k8s-lab` активен и имеет autostart. Пользователь `user` добавлен в `libvirt-admin` и `kvm` и перелогинен; `virsh` для pool работает без `sudo`.
- Конфиг libvirt оставлен без изменений: `access_drivers = [ "parsec" ]`, `security_driver = "parsec"`. Драйвер `nop` в этой сборке отсутствует — не использовать.
- Сеть `default` активна и имеет autostart. ВМ `node-1` и `node-2` запущены (`virsh list --all`: обе `работает`); cloud-init для обеих находится в `~/k8s-lab`.
- В `node-1-user-data.yaml` дублированный `ssh-ed25519` исправлен. Для `node-2` созданы `node-2-user-data.yaml` и `node-2-net.yaml` (`hostname: node-2`, IP `192.168.122.12`).

## Промпт для следующей сессии

```text
Продолжи практику в practice/1.longhorn/1.1_two_nodes.cluster.md с шага 1.1.3.
Состояние см. в practice/1.longhorn/README.md: pool k8s-lab и сеть default активны, обе ВМ запущены, диски лежат в /var/lib/libvirt/k8s-lab.
Сначала проверь доступность ВМ по SSH и применение cloud-init; не используй access_drivers=nop.
```
