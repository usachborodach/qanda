# Kustomize

- Что это
  - Инструмент для «кастомизации» Kubernetes-манифестов без шаблонизации.
  - Работает через **overlay-подход**: base + overlays.
  - Встроен в `kubectl` (`kubectl apply -k <dir>`), отдельный бинарь `kustomize` тоже есть.
  - Часть SIG CLI, развивается как отдельный проект, но всегда доступен в kubectl.
  - **Не шаблонизатор** — оперирует уже готовыми YAML-объектами.
  - **Нет state** — не хранит состояние, как Terraform/Helm-релизы.
  - **Идемпотентен** — повторный рендер даёт тот же результат.

- Зачем нужен
  - Один base — много окружений (dev/stage/prod) с минимальными отличиями.
  - Не дублировать YAML между окружениями.
  - Избежать сложности Go-шаблонов (как в Helm) — YAML остаётся YAML.
  - GitOps-friendly: ArgoCD/Flux нативно поддерживают Kustomize.
  - Простая генерация ConfigMap/Secret с хешем в имени → триггерит rolling update.
  - Патчи точечно: «в prod добавить ресурсы, в dev убрать, в stage изменить replicas».

- Kustomize vs Helm — на практике
  - **Kustomize** — для **своих** манифестов, где нужны overlay'и (dev/stage/prod).
  - **Helm** — для **распространения** (bitnami/nginx, prometheus-operator) и сложной параметризации.
  - **Гибрид**: Helm для установки чарта, Kustomize для патчинга `values`/ресурсов (через `helm template | kustomize build` или `--post-renderer` в Helm).
  - **ArgoCD** поддерживает оба: `source.type: Helm` и `source.type: Kustomize`, плюс `kustomize` как post-renderer для Helm.
  - **Flux** — `Kustomization` CRD + `HelmRelease` CRD, оба нативно.

- Плюсы
  - **Простота**: чистый YAML, без шаблонов.
  - **Встроен в kubectl** — не нужен отдельный инструмент.
  - **GitOps-friendly**: ArgoCD/Flux нативно.
  - **Нет state** — нечего рассинхронизировать.
  - **Overlay'и** — один base, много окружений.
  - **Хеш в имени ConfigMap** — автоматический rolling update.
  - **Предсказуемость**: `kustomize build` всегда даёт один и тот же результат.
  - **Компоненты** — переиспользование фрагментов.
  - **Патчи** — точечные изменения без копирования YAML.

- Минусы и подводные камни
  - **Нет шаблонов** — сложная логика (`if`, `range`, вычисления) невозможна; для этого Helm или Jsonnet.
  - **Нет пакетирования** — нельзя «опубликовать» Kustomize как артефакт в registry (как Helm-чарт).
  - **Нет зависимостей** — нельзя подключить внешний чарт как зависимость (только через `helmCharts` в kustomization, но это ограниченно).
  - **Нет rollback** — откат через Git + ArgoCD/Flux, не `kustomize rollback`.
  - **Патчи стратегические** — могут не работать с CRD без openapi schema; тогда JSON6902.
  - **`commonLabels` меняет selector'ы** — может сломать существующие Deployment (иммутабельный selector). Использовать `labels` (новый) или `commonLabels` только на новых объектах.
  - **`namePrefix`/`nameSuffix`** — ломают ссылки, если не везде; `replacements` помогают, но усложняют.
  - **Хеш в имени ConfigMap** — ссылки в Deployment нужно правильно резолвить (Kustomize обычно справляется, но не всегда для кастомных CRD).
  - **Нет валидации значений** — опечатка в YAML → apply пройдёт, но приложение сломается (нужен kubeconform, conftest, OPA).
  - **Секреты в Git** — `secretGenerator` не шифрует; использовать SOPS/Sealed Secrets/External Secrets.
  - **`patchesStrategicMerge` deprecated** — использовать `patches` (с `path`/`patch`/`target`).
