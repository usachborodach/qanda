# Kubernetes. Что такое PriorityClass?

- Что это
  - **Cluster-scoped** (не namespaced) объект API `scheduling.k8s.io/v1`.
  - Сопоставляет **имя класса** (например, `high-priority`) с **целым числом** — приоритетом.
  - **Чем выше число — тем выше приоритет.**
  - Под получает приоритет, если в его `spec.priorityClassName` указано имя PriorityClass.
  - **Напрямую `spec.priority` задавать нельзя** — он вычисляется из PriorityClass.
  - Feature state: **Stable** с Kubernetes v1.14.

- Зачем нужен
  - **Порядок планирования**: scheduler ставит поды с более высоким приоритетом **впереди** в очереди ожидания.
  - **Preemption (вытеснение)**: если под не может быть запланирован, scheduler **вытесняет** поды с более низким приоритетом, чтобы освободить место.
  - **Защита критичных нагрузок**: БД, ingress, мониторинг, DNS — должны планироваться первыми и не страдать от «голодных» batch-задач.
  - **Отличие от QoS**: QoS работает **после** планирования (eviction на ноде при давлении). PriorityClass работает **до** планирования (preemption для освобождения места).

- Как работает preemption (пошагово)
  1. Под с высоким приоритетом не может быть запланирован — на всех нодах недостаточно ресурсов.
  2. Scheduler ищет ноду, с которой можно **вытеснить** поды с **более низким приоритетом**, чтобы освободить достаточно места.
  3. Выбирает **набор жертв** с **наименьшим приоритетом** (QoS при этом **не учитывается** в выборе жертв — только PriorityClass).
  4. Вытесняемым подам отправляется **graceful termination** (SIGTERM, ожидание `terminationGracePeriodSeconds`).
  5. После освобождения места высокоприоритетный под планируется.
  5. **Preemption respects graceful termination, но не гарантирует соблюдение PodDisruptionBudget**.

- Ключевые поля PriorityClass
  - **`value`** (обязательное) — целое число, **чем больше, тем выше**. Диапазон: **-2,147,483,648 … 1,000,000,000** (32-bit signed, но значения >1 млрд зарезервированы за встроенными системными классами).
  - **`globalDefault`** (опционально) — если `true`, этот класс применяется к подам **без `priorityClassName`**. В кластере может быть **только один** такой класс.
  - **`description`** (опционально) — произвольная строка для документации: когда использовать класс.
  - **`preemptionPolicy`** (опционально) — `PreemptLowerPriority` (по умолчанию) или `Never` (не вытеснять других).

- Встроенные PriorityClass
  - Kubernetes уже содержит два класса для **критичных системных компонентов**:
    - **`system-cluster-critical`** — критичные для кластера add-on'ы (DNS, metrics-server, ingress и т.д.). Значение: **2,000,000,000**.
    - **`system-node-critical`** — **самый высокий** доступный приоритет, даже выше cluster-critical. Значение: **2,000,001,000**.
  - Поды с этими классами **гарантированно планируются первыми** и не должны вытесняться.
  - **Важно**: приоритет не предотвращает eviction полностью — он гарантирует, что под **будет пересоздан** и не останется навсегда недоступным.

- Пример PriorityClass
  ```yaml
  apiVersion: scheduling.k8s.io/v1
  kind: PriorityClass
  metadata:
    name: high-priority
  value: 1000000
  globalDefault: false
  description: "Для критичных сервисов (БД, ingress)"
  ```
  Применение к поду:
  ```yaml
  spec:
    priorityClassName: high-priority
    containers: ...
  ```

- PriorityClass vs QoS — не путать

| | PriorityClass | QoS |
|---|---|---|
| Как задаётся | **вручную** в `spec.priorityClassName` | **автоматически** по `requests`/`limits` |
| Кто использует | **scheduler** (порядок планирования, preemption) | **kubelet** (eviction при давлении, OOM score) |
| Когда срабатывает | когда под **не может быть запланирован** | когда нода **уже под давлением** ресурсов |
| Что делает | вытесняет низкоприоритетные поды, чтобы освободить место | выселяет поды с низким QoS при нехватке ресурсов на ноде |
| Учитывается ли при выборе жертв preemption | **Да** (только он) | **Нет** (QoS не учитывается в preemption) |
| Для БД | `high` + `Guaranteed` | `Guaranteed` (requests==limits) |
  - **Scheduler учитывает PriorityClass раньше, чем QoS**.
  - Обычно **используют вместе**: БД → PriorityClass `high` + QoS `Guaranteed`.

- Практические рекомендации
  - **Не создавать слишком много классов** — 3–5 достаточно (critical, high, normal, low, batch).
  - **Не давать `system-*` классы пользовательским подам** — только для системных add-on'ов.
  - **`globalDefault: true`** — удобно для дефолтного приоритета, но помнить: в кластере может быть **только один** такой класс.
  - **Preemption может «шуметь»**: вытесняемые поды перезапускаются, это может вызывать каскадные эффекты. Для batch-задач — рассмотреть `preemptionPolicy: Never` или низкий приоритет.
  - **Защита от злоупотреблений**: в недоверенном кластере пользователь может создать под с максимальным приоритетом и вытеснить всё. Использовать **ResourceQuota** и **RBAC**, чтобы ограничить, кто может создавать поды с высокими PriorityClass.
  - **Preemption не гарантирует PDB** — если критично, использовать `PodDisruptionBudget` для **добровольных** disruption'ов (drain), но preemption его **не соблюдает**.
  - **Мониторинг**: отслеживать события `Preempted`, `FailedScheduling` с указанием приоритета.

- Типичные ошибки
  - **Путать PriorityClass и QoS** — разные механизмы, работают на разных фазах.
  - **Задать `spec.priority` напрямую** — нельзя, только через `priorityClassName`.
  - **Дать всем подам `system-node-critical`** — тогда preemption не работает (все равны), и системные компоненты могут пострадать.
  - **Ожидать, что PriorityClass защитит от OOM killer** — нет, для этого нужен QoS `Guaranteed` и `limits` на память.
  - **`globalDefault: true` на нескольких классах** — ошибка валидации, только один.
  - **Preemption «убивает» stateful-поды** — если вытеснят БД с низким PriorityClass, она перезапустится. Для БД — высокий PriorityClass + Guaranteed QoS.
  - **Удаление PriorityClass** — существующие поды сохраняют приоритет, но новые с этим именем создать нельзя.

- Частые вопросы на собеседовании
  - **«Что такое PriorityClass?»** — Cluster-scoped объект, задающий целочисленный приоритет подам. Scheduler использует его для порядка планирования и preemption (вытеснения низкоприоритетных подов при нехватке места).
  - **«Как работает preemption?»** — Если под не может быть запланирован, scheduler ищет ноду, с которой можно вытеснить поды с более низким приоритетом (QoS не учитывается при выборе жертв), ждёт graceful termination, затем планирует под.
  - **«PriorityClass vs QoS?»** — PriorityClass — ручной приоритет для scheduler (preemption). QoS — автоматическая классификация для kubelet (eviction при давлении, OOM score). Работают на разных фазах, обычно вместе.
  - **«Какие встроенные PriorityClass?»** — `system-cluster-critical` (2 млрд) и `system-node-critical` (2,000,001,000 — самый высокий). Для системных add-on'ов.
  - **«Что такое `globalDefault`?»** — Класс по умолчанию для подов без `priorityClassName`. Только один такой класс в кластере.
  - **«Можно ли задать приоритет напрямую?»** — Нет, только через `spec.priorityClassName`, ссылающийся на PriorityClass.
  - **«Preemption и PodDisruptionBudget?»** — Preemption **не соблюдает** PDB, только graceful termination.
  - **«Как защититься от злоупотребления высокими приоритетами?»** — RBAC + ResourceQuota, ограничить, кто может создавать поды с высокими PriorityClass.
  - **«Что такое `preemptionPolicy: Never`?»** — Под с этим классом **не вытесняет** другие поды, даже если у него высокий приоритет (non-preempting).

- Короткий ответ на собеседовании
  - PriorityClass — это cluster-scoped объект, который задаёт целочисленный приоритет подам. Scheduler использует его для **порядка планирования** (высокоприоритетные поды впереди очереди) и **preemption**: если под не может быть запланирован, scheduler вытесняет поды с более низким приоритетом, чтобы освободить место. Preemption **не учитывает QoS** при выборе жертв — только PriorityClass. Два встроенных класса: `system-cluster-critical` и `system-node-critical` (самый высокий) — для системных компонентов. Поля: `value` (−2^31 … 1 млрд), `globalDefault` (только один в кластере), `description`, `preemptionPolicy` (`PreemptLowerPriority` или `Never`). **Не путать с QoS**: PriorityClass — ручной приоритет для scheduler (preemption), QoS — автоматическая классификация для kubelet (eviction при давлении на ноду, OOM score). Обычно используют вместе: БД → PriorityClass `high` + QoS `Guaranteed`. Preemption не гарантирует PDB, а злоупотребление высокими приоритетами ограничивается RBAC и ResourceQuota.

- Что запомнить железно
  - **PriorityClass — cluster-scoped**, задаёт **целое число** (выше = важнее).
  - **Scheduler использует для preemption**, QoS — **не учитывается** при выборе жертв.
  - **Preemption** = вытеснение низкоприоритетных подов, когда место не хватает.
  - **Два встроенных**: `system-cluster-critical`, `system-node-critical` (высший).
  - **`globalDefault`** — только один класс в кластере.
  - **`preemptionPolicy: Never`** — под не вытесняет других.
  - **PriorityClass ≠ QoS**: PriorityClass — scheduler/preemption, QoS — kubelet/eviction.
  - **Не задавать `spec.priority` напрямую** — только через `priorityClassName`.
  - **Preemption не соблюдает PDB**, только graceful termination.
  - **RBAC + ResourceQuota** — защита от злоупотребления приоритетами.
  - **Для БД**: `PriorityClass: high` + `QoS: Guaranteed`.
