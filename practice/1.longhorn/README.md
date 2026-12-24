# Longhorn: двухнодовый кластер

## Где остановились

- Практика: `practice/1.longhorn/1.1_two_nodes.cluster.md`, шаг **1.1.3** (создание ВМ на шаге 1.1.2 выполнено и проверено).
- На `kptp-gateway` образы из minikube скачаны в Docker; `~/k8s-lab/imgs.tar` уже собран (~3.1G). `pull.refs.txt` — очищенный список; в исходном `pull.txt` ещё есть некорректные строки `sha256:<ID>`.
- `debian-12.qcow2`, `node-1.qcow2`, `node-2.qcow2` и NoCloud seed ISO лежат в `/var/lib/libvirt/k8s-lab`. Overlay принадлежат `user:libvirt-qemu` (QEMU на gateway работает от `user` и должен писать в них); backing file относительный, поэтому три qcow2 файла нужно держать вместе.
- libvirt pool `k8s-lab` активен и имеет autostart. Пользователь `user` добавлен в `libvirt-admin` и `kvm` и перелогинен; `virsh` для pool работает без `sudo`.
- Конфиг libvirt оставлен без изменений: `access_drivers = [ "parsec" ]`, `security_driver = "parsec"`. Драйвер `nop` в этой сборке отсутствует — не использовать.
- Сеть `default` активна и имеет autostart. ВМ `node-1` и `node-2` запущены и пережили перезагрузку: `192.168.122.11`/`192.168.122.12`, hostname и вход `lab` по ключу работают, `cloud-init status: done`.
- Cloud-init подключён не через SATA CD, а как read-only virtio-disk `/dev/vdb`: `node-1-seed.iso` и `node-2-seed.iso` созданы `cloud-localds`, SMBIOS содержит `ds=nocloud`. В `node-1-user-data.yaml` дублированный `ssh-ed25519` исправлен; для `node-2` созданы свои user-data, net и meta-data.
- Записи `node-1`/`node-2` добавлены в `/etc/hosts` на gateway и в обеих ВМ.

## Промпт для следующей сессии

```text
Продолжи практику в practice/1.longhorn/1.1_two_nodes.cluster.md с шага 1.1.3.
Состояние см. в practice/1.longhorn/README.md: pool k8s-lab и сеть default активны, обе ВМ запущены, диски и seed ISO лежат в /var/lib/libvirt/k8s-lab.
Сначала проверь доступность ВМ по SSH и применение cloud-init; не используй access_drivers=nop.
```
