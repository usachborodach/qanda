# Kyverno

- Что это
  - Kubernetes-native policy engine: политики — это CRD (ClusterPolicy или Policy), описанные на YAML.
  - Работает как динамический admission controller: получает AdmissionReview от API-сервера и применяет к запросу matching-политики.
  - Не требует изучения Rego — политики выглядят как обычные Kubernetes-манифесты.
  - Поддерживает CEL (Common Expression Language) для сложных выражений, но базовые политики пишутся паттернами.

- Зачем нужен (задачи)
  - **Guardrails для разработчиков**: запретить privileged-контейнеры, `:latest`, hostPath, отсутствие resource limits, запуск от root.
  - **Автоматическая мутация**: добавить дефолтные labels, sidecar, tolerations, `imagePullPolicy: Always`, resource limits.
  - **Генерация ресурсов**: автоматически создавать NetworkPolicy, PodDisruptionBudget, ResourceQuota, LimitRange для новых namespace.
  - **Supply chain security**: проверять подписи образов (cosign, notation) и attestations перед допуском в кластер.
  - **Очистка**: удалять старые ресурсы по TTL или расписанию (Cleanup Policy).
  - **Аудит и отчётность**: PolicyReport с нарушениями для observability и compliance.

- Режимы работы (Audit vs Enforce)
  - **Audit** (по умолчанию): нарушения **не блокируются**, записываются в `PolicyReport` / `ClusterPolicyReport`. Используется для «мягкого» включения политики, чтобы увидеть, кого она затронет.
  - **Enforce**: нарушения **блокируются** на admission. API-сервер возвращает ошибку, ресурс не создаётся.
  - Рекомендуется: сначала выкатить политику в **Audit**, посмотреть отчёты, добавить исключения (PolicyException), потом переключить в **Enforce**.
  - `validationFailureAction` задаётся на уровне правила или политики.

- Типы правил (что умеет политика)
  - **Validate**: проверить ресурс на соответствие паттерну или CEL-выражению. Пример: запретить `privileged: true`, `:latest`, отсутствие `resources.limits`.
  - **Mutate**: изменить ресурс при admission или ретроактивно (mutate-existing). Пример: добавить labels, sidecar, дефолтные limits.
  - **Generate**: создать новый ресурс на основе политики. Пример: NetworkPolicy, PDB, ResourceQuota для каждого нового namespace.
  - **VerifyImages**: проверить подпись образа и attestations (cosign, notation, Notary).
  - **Cleanup**: удалить ресурсы по TTL-лейблу (`cleanup.kyverno.io/ttl`) или по расписанию (DeletingPolicy).
  - Каждое правило содержит `match` (какие ресурсы), опционально `exclude` (кого исключить) и одно из действий: `validate`, `mutate`, `generate`, `verifyImages`, `cleanup`.

- Архитектура (контроллеры)
  - **Admission Controller**: сердце Kyverno, обрабатывает AdmissionReview, вызывает движок политик.
  - **Background Controller**: выполняет generate и mutate-existing для уже существующих ресурсов, реконсилит `UpdateRequests`.
  - **Cleanup Controller**: удаляет ресурсы по TTL или расписанию.
  - **Report Controller**: создаёт и обновляет `PolicyReport` / `ClusterPolicyReport` на основе admission и background scan.
  - **Webhook Controller**: динамически настраивает admission- и mutating-webhook'и под установленные политики, чтобы не дёргать Kyverno для ресурсов, которые ни одна политика не матчит.
  - **Cert Renewer**: обновляет TLS-сертификаты webhook'ов, хранящиеся в Secret.
  - Поддерживает HA: несколько реплик контроллеров.

- Политики: ClusterPolicy vs Policy
  - **ClusterPolicy** — cluster-scoped, действует на весь кластер.
  - **Policy** — namespaced, действует только в своём namespace.
  - В новых версиях (1.14+) появились отдельные типы политик: `ValidatingPolicy`, `MutatingPolicy`, `GeneratingPolicy`, `ImageValidatingPolicy`, `DeletingPolicy`, построенные на CEL. `ClusterPolicy` с `validate`/`mutate`/`generate`/`verifyImages` постепенно уходит в deprecated (v1.19), но пока поддерживается для обратной совместимости.
