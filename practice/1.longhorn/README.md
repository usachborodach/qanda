# Longhorn: двухнодовый кластер

## Где остановились

- Практика: `practice/1.longhorn/1.1_two_nodes.cluster.md`, шаг **1.1.2**.
- На `kptp-gateway` образы из minikube скачаны в Docker; `~/k8s-lab/imgs.tar` уже собран (~3.1G). `pull.refs.txt` — очищенный список; в исходном `pull.txt` ещё есть некорректные строки `sha256:<ID>`.
- `debian-12.qcow2`, `node-1.qcow2` и `node-2.qcow2` перенесены в `/var/lib/libvirt/k8s-lab`, владелец — `libvirt-qemu`. Backing file относительный, поэтому все три файла нужно держать вместе.
- libvirt pool `k8s-lab` активен и имеет autostart. Пользователь `user` добавлен в `libvirt-admin` и перелогинен; `virsh` для pool работает без `sudo`.
- Конфиг libvirt восстановлен: `access_drivers = [ "parsec" ]`. Драйвер `nop` в этой сборке отсутствует — не использовать.
- ВМ пока не созданы (`virsh list --all` пуст). В `~/k8s-lab` есть cloud-init для `node-1`; YAML для `node-2` ещё не созданы.
- **Перед запуском node-1** исправь `node-1-user-data.yaml`: в `ssh_authorized_keys` сейчас дублируется `ssh-ed25519 ssh-ed25519 ...`. Должна быть одна запись `ssh-ed25519 AAAA...`.

## Промпт для следующей сессии

```text
Продолжи практику в practice/1.longhorn/1.1_two_nodes.cluster.md с шага 1.1.2.
Состояние см. в practice/1.longhorn/README.md: pool k8s-lab уже активен, диски лежат в /var/lib/libvirt/k8s-lab, ВМ ещё нет.
Сначала исправь дублированный ssh-ed25519 в ~/k8s-lab/node-1-user-data.yaml, затем запусти node-1 через virt-install с диском /var/lib/libvirt/k8s-lab/node-1.qcow2 и cloud-init из ~/k8s-lab. Проверь virsh list --all.
Для node-2 создай node-2-user-data.yaml и node-2-net.yaml (hostname node-2, IP 192.168.122.12) и запусти аналогичную ВМ с диском node-2.qcow2.
Не используй access_drivers=nop. Если обнаружишь неточности в practice/1.longhorn/1.1_two_nodes.cluster.md — исправляй их, коммить и пуш.
```
