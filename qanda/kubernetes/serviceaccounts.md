# ServiceAccounts
- Что это:
  - **Каждый под** получает токен SA (по умолчанию — `default` в своём namespace), если не отключено.
  - **`default` SA** по умолчанию **не имеет прав** (кроме discovery). «Хватит default» — потому что он **ничего не может**, а не потому что «достаточно прав».
  - **`automountServiceAccountToken: false`** — на Pod или SA, если под не обращается к API. Меньше поверхности атаки.
  - Для пода, который **ходит в API** — создать отдельный SA, выдать Role/ClusterRole через Binding.
  - **Projected token** (K8s 1.24+) — TTL, audience, bound to pod, ротация. Legacy Secret с токеном — устарел.
  - ServiceAccount **не аутентифицируется сертификатом** — только JWT-токеном (projected или legacy Secret).
  - Связывание с правами — **RoleBinding** (в namespace) или **ClusterRoleBinding** (на кластер). Не «только ClusterRoleBinding» — RoleBinding тоже работает, и это чаще правильнее.

- Пользователи vs ServiceAccounts
  - **Пользователь** — внешний субъект, не объект API. Аутентификация: cert (CN=user, O=group), OIDC, static token, webhook. Создать пользователя через `kubectl` **нельзя** — только выдать сертификат/настроить OIDC.
  - **ServiceAccount** — объект API в namespace. Аутентификация: JWT token. Создаётся через `kubectl create sa`.
  - **kubeconfig** для пользователя: cluster + user (cert/token) + context (namespace). Пользователь получает kubeconfig, а права — через Binding.
  - **kubeconfig для SA** — можно сгенерировать (cluster + token + context), но лучше использовать projected token или `kubectl create token`.
