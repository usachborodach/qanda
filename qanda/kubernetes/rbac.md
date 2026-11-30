# RBAC

- Что это
  - Механизм **авторизации** (не аутентификации) в Kubernetes.
  - Определяет, какие **verbs** (get, list, create, delete...) субъект может применять к каким **resources** (pods, deployments...) в каких **apiGroups** и **namespaces**.
  - Работает **после** аутентификации: сначала K8s узнаёт, кто ты (cert, token, OIDC), потом RBAC решает, что тебе можно.
  - Default deny: **после аутентификации прав нет**, пока их явно не выдадут.
  - Встроен в API-сервер, включается флагом `--authorization-mode=RBAC` (обычно вместе с Node, Webhook).
  - Пользователи (users) **не являются объектами API** — они внешние (cert CN, OIDC subject, токен). А вот ServiceAccount — объект API.

- Authentication vs Authorization — критично
  - **Authentication** (кто ты): TLS-сертификат (CN = user), OIDC (Google, Keycloak, Dex), ServiceAccount JWT token, static token file, webhook.
  - **Authorization** (что можно): RBAC, ABAC (legacy), Node (для kubelet), Webhook (внешний сервис, например OPA), AlwaysAllow/AlwaysDeny.
  - **RBAC не аутентифицирует.** Сертификат — это аутентификация. RBAC лишь проверяет права уже аутентифицированного субъекта.
  - Ошибки: **401 Unauthorized** — не аутентифицирован; **403 Forbidden** — аутентифицирован, но прав нет (RBAC запретил).

- Основные объекты
  - **Role** — namespaced, набор правил в **одном** namespace.
  - **ClusterRole** — cluster-scoped, набор правил на **весь кластер** (или на cluster-scoped ресурсы: nodes, PV, namespaces, CRD).
  - **RoleBinding** — namespaced, связывает Role (или ClusterRole) с субъектами **в своём namespace**.
  - **ClusterRoleBinding** — cluster-scoped, связывает ClusterRole с субъектами **на весь кластер**.
  - **Ключевой паттерн:** ClusterRole + RoleBinding = «права из ClusterRole, но только в одном namespace». Это часто используется, чтобы не дублировать Role в каждом namespace.

- Subjects (кому выдаём)
  - **User** — внешний пользователь, `name: "alice"` (из cert CN, OIDC `sub`).
  - **Group** — группа, `name: "developers"` (из cert O, OIDC `groups`).
  - **ServiceAccount** — `name: "ci-bot"`, `namespace: "ci"`.
  - В `subjects` указывается `kind`, `name`, `apiGroup` (для User/Group — `rbac.authorization.k8s.io`, для SA — пусто), `namespace` (только для SA).
  - Пользователи и группы **не создаются в K8s** — они приходят извне (cert, OIDC). K8s не хранит их как объекты.
  - Группы **системные**:
    - `system:authenticated` — все аутентифицированные.
    - `system:unauthenticated` — неаутентифицированные (обычно без прав).
    - `system:masters` — встроенная группа с полным доступом (cert с `O=system:masters` = cluster-admin).
    - `system:serviceaccounts` — все SA кластера.
    - `system:serviceaccounts:<ns>` — все SA в namespace.

- Rules — из чего состоит правило
  - **`apiGroups`** — группа API: `""` (core, **не** `v1`!), `apps`, `batch`, `networking.k8s.io`, `rbac.authorization.k8s.io` и т.д.
  - **`resources`** — `pods`, `deployments`, `services`, `secrets`, `configmaps`, `nodes`, `persistentvolumes`, `customresourcedefinitions`...
  - **`verbs`** — `get`, `list`, `watch`, `create`, `update`, `patch`, `delete`, `deletecollection`.
  - **`resourceNames`** — опционально, ограничить конкретными именами (например, только `configmap/global-config`). Не работает с `list`/`watch`/`create`.
  - **`nonResourceURLs`** — для не-ресурсных эндпоинтов (`/healthz`, `/metrics`, `/logs`). Только в ClusterRole.
