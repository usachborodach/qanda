# Kubernetes. Что такое QoS?

- Что это
  - Классификация подов по **приоритету выживания** при нехватке ресурсов на ноде.
  - Определяется **автоматически** kubelet'ом на основе `requests`/`limits` контейнеров — нельзя задать в YAML вручную.
  - Три класса: **Guaranteed**, **Burstable**, **BestEffort**.
  - Влияет на **eviction** при `MemoryPressure`, `DiskPressure`, `PIDPressure`, `NodePressure`.
  - Влияет на **OOM score** — при OOM killer ядра первыми умирают поды с высоким OOM score (BestEffort).
  - **Не путать с PriorityClass**: PriorityClass — это **вручную задаваемый** приоритет для **scheduler'а** (кого планировать первым и кого preempt'ить). QoS — автоматическая классификация для **kubelet eviction** и **OOM killer**. Они работают вместе, но это разные механизмы.

- Три класса QoS

  - **Guaranteed** (самый высокий)
    - Условие: **у каждого** контейнера в поде заданы **и `requests`, и `limits`**, и для **каждого ресурса** (CPU, memory) они **равны** (`requests == limits`).
    - Все контейнеры в поде должны соответствовать — один «неправильный» контейнер понижает весь под.
    - Поды **выселяются последними** при нехватке ресурсов.
    - Самый низкий OOM score — OOM killer убивает их последними.
    - Для чего: **БД, критичные сервисы, stateful-нагрузки** — то, что не должно умирать.

  - **Burstable** (средний)
    - Условие: **хотя бы один** контейнер имеет `requests` или `limits`, но **не выполняется условие Guaranteed** (не все ресурсы заданы, или `requests != limits`).
    - Самый частый класс на практике — так работает большинство приложений.
    - Поды выселяются **после** BestEffort, но **до** Guaranteed.
    - Может использовать больше ресурсов, чем `requests`, если на ноде есть свободное место (до `limits`).
    - OOM score зависит от того, насколько фактическое использование превышает `requests`.

  - **BestEffort** (самый низкий)
    - Условие: **ни один** контейнер не имеет `requests` и `limits` (вообще ничего не задано).
    - Поды выселяются **первыми** при любом давлении на ноду.
    - Самый высокий OOM score — OOM killer убивает их первыми.
    - Может использовать сколько угодно ресурсов, если они свободны, но при конкуренции — страдает первым.
    - Для чего: dev, тесты, неважные batch-задачи.

- Как проверить класс
  ```bash
  kubectl get pod <pod> -o jsonpath='{.status.qosClass}'
  kubectl describe pod <pod> | grep -i qos
  ```

- Eviction — что происходит при нехватке ресурсов
  - Kubelet мониторит ноду: `MemoryPressure`, `DiskPressure`, `PIDPressure`.
  - При давлении начинает **eviction** подов, начиная с **BestEffort**, потом **Burstable**, **Guaranteed** — последними.
  - Внутри одного класса — сортировка по **потреблению относительно `requests`**: кто больше превышает — тот уходит первым.
  - **`ephemeral-storage`** (локальный диск) тоже участвует: если под забивает диск, он может быть выселен независимо от QoS.
  - **`evictionHard`** и **`evictionSoft`** в kubelet-конфиге задают пороги (например, `memory.available<100Mi`).
  - **`pod.terminationGracePeriodSeconds`** — сколько ждать graceful shutdown при eviction.
  - **`PodDisruptionBudget`** — ограничивает, сколько подов можно вывести **добровольно** (drain, eviction API), но **не** защищает от **вынужденного** eviction при давлении на ноду.

- QoS vs PriorityClass — не путать

| | QoS | PriorityClass |
|---|---|---|
| Как задаётся | автоматически по `requests`/`limits` | вручную в `spec.priorityClassName` |
| Кто использует | kubelet (eviction, OOM score) | scheduler (порядок планирования, preemption) |
| Классы | Guaranteed, Burstable, BestEffort | произвольные (например, `high-priority`, `low-priority`) |
| Влияет на | eviction при давлении на ноду | кого планировать первым, кого вытеснять при нехватке места на ноде |
| Когда срабатывает | когда нода уже под давлением | когда scheduler не может найти место для пода |
  - **PriorityClass** нужен, чтобы критичный под запланировался **первым** и вытеснил менее важные поды (preemption), если места нет.
  - **QoS** нужен, чтобы критичный под **выжил** при eviction на уже работающей ноде.
  - **Обычно используют вместе**: БД → `Guaranteed` + `PriorityClass: high`.
  - **Системные поды** (`kube-system`) имеют высокий PriorityClass (`system-cluster-critical`, `system-node-critical`), чтобы не быть вытесненными.

- Практические рекомендации
  - **БД, stateful, критичное**: `Guaranteed` — `requests == limits` для CPU и memory. Плюс `PriorityClass: high` для планирования.
  - **Обычные stateless-приложения**: `Burstable` — `requests` для планирования, `limits` для защиты от runaway.
  - **Dev, тесты, batch**: `BestEffort` — без ресурсов, чтобы не занимать место, но готовы к eviction.
  - **Не задавать `limits` для CPU** — CPU throttling может сильно замедлить приложение (особенно latency-sensitive). Для CPU лучше `requests` = гарантия, `limits` = потолок, но иногда без `limits` лучше (Burstable с высоким `requests`).
  - **Всегда задавать `requests`** — иначе scheduler не знает, сколько нужно, и под может попасть на перегруженную ноду.
  - **`limits` для memory обязательны** — иначе под может съесть всю память ноды и вызвать OOM killer для других.
  - **Guaranteed для БД** — обязательно, иначе при `MemoryPressure` под выселится и БД упадёт.
  - **Помнить про `ephemeral-storage`** — `requests.ephemeral-storage` и `limits.ephemeral-storage` тоже влияют на eviction по `DiskPressure`.

- Типичные ошибки
  - **Задать `requests` без `limits`** → Burstable, но не Guaranteed, при eviction уйдёт раньше критичных.
  - **Задать `limits` без `requests`** → Burstable, `requests` = `limits` по факту, но лучше задать явно.
  - **`requests != limits` для Guaranteed** → на самом деле Burstable, класс не тот.
  - **Один контейнер в поде без ресурсов** → весь под BestEffort, даже если остальные Guaranteed.
  - **Думать, что QoS защищает от OOM killer** → нет, OOM killer ядра использует OOM score, который зависит от QoS, но `limits` — главная защита.
  - **Думать, что PodDisruptionBudget защищает от eviction** → нет, только от **добровольного** disruption (drain, eviction API), не от вынужденного при давлении на ноду.
  - **Путать QoS с PriorityClass** → разные механизмы для разных фаз.

- Частые вопросы на собеседовании
  - **«Что такое QoS в Kubernetes?»** — Автоматическая классификация подов (Guaranteed, Burstable, BestEffort) на основе `requests`/`limits`. Определяет порядок eviction при нехватке ресурсов и OOM score.
  - **«Как получить Guaranteed?»** — `requests == limits` для **всех** ресурсов **всех** контейнеров в поде. Один контейнер без ресурсов → весь под не Guaranteed.
  - **«Чем QoS отличается от PriorityClass?»** — QoS — автоматическая классификация для kubelet (eviction, OOM). PriorityClass — вручную задаваемый приоритет для scheduler (порядок планирования, preemption).
  - **«Какой класс для БД?»** — Guaranteed (`requests == limits`) + `PriorityClass: high` для планирования. Иначе при `MemoryPressure` БД выселится.
  - **«Что происходит при eviction?»** — Kubelet выселяет поды, начиная с BestEffort, потом Burstable, Guaranteed — последними. Внутри класса — кто больше превышает `requests`.
  - **«Может ли QoS защитить от OOM killer?»** — Косвенно: Guaranteed имеет низкий OOM score, убивается последним. Но главная защита — `limits` на память.
  - **«Защищает ли PDB от eviction?»** — Нет, только от **добровольного** disruption (drain, eviction API). От вынужденного eviction при давлении на ноду — нет.
  - **«Почему `limits` для CPU опасны?»** — CPU throttling может сильно замедлить latency-sensitive приложения. Для CPU часто лучше `requests` без `limits` (Burstable), чтобы использовать свободные CPU.
  - **«QoS и ephemeral-storage?»** — `requests.ephemeral-storage`/`limits.ephemeral-storage` тоже влияют на eviction по `DiskPressure`.

- Короткий ответ на собеседовании
  - QoS в Kubernetes — это автоматическая классификация подов по приоритету выживания при нехватке ресурсов. Три класса: **Guaranteed** (`requests == limits` для всех ресурсов всех контейнеров), **Burstable** (хотя бы один `requests`/`limits`, но не Guaranteed), **BestEffort** (ничего не задано). Класс определяется kubelet'ом автоматически, вручную задать нельзя. При `MemoryPressure`/`DiskPressure` kubelet выселяет поды: BestEffort первыми, Burstable средними, Guaranteed последними. OOM score также зависит от QoS — BestEffort умирает первым. QoS не путать с PriorityClass: QoS — для kubelet eviction и OOM, PriorityClass — для scheduler (порядок планирования, preemption). Для БД и критичных сервисов — Guaranteed + PriorityClass high. Для обычных приложений — Burstable. Для dev — BestEffort. PodDisruptionBudget защищает только от добровольного disruption (drain), не от вынужденного eviction. `limits` на память обязательны, на CPU — осторожно (throttling).

- Что запомнить железно
  - **QoS — автоматическая классификация**, не задаётся вручную.
  - **Три класса**: Guaranteed, Burstable, BestEffort.
  - **Guaranteed** = `requests == limits` для **всех** ресурсов **всех** контейнеров.
  - **Eviction**: BestEffort → Burstable → Guaranteed (последними).
  - **OOM score**: BestEffort убивается первым, Guaranteed — последним.
  - **QoS ≠ PriorityClass**: QoS — kubelet (eviction/OOM), PriorityClass — scheduler (планирование/preemption).
  - **БД → Guaranteed + PriorityClass high.**
  - **Обычные приложения → Burstable.**
  - **Dev/тесты → BestEffort.**
  - **PDB не защищает от вынужденного eviction** — только от добровольного.
  - **`limits` на память обязательны**, на CPU — осторожно (throttling).
  - **Один контейнер без ресурсов → весь под BestEffort.**
  - **`ephemeral-storage`** тоже участвует в eviction по `DiskPressure`.
  - **Проверить**: `kubectl get pod <pod> -o jsonpath='{.status.qosClass}'`.
