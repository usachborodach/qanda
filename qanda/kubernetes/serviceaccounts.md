# ServiceAccounts
- Что это:
  - **Каждый под** получает токен SA (по умолчанию — `default` в своём namespace), если не отключено.
  - **`default` SA** по умолчанию **не имеет прав** (кроме discovery). «Хватит default» — потому что он **ничего не может**, а не потому что «достаточно прав».
  - **`automountServiceAccountToken: false`** — на Pod или SA, если под не обращается к API. Меньше поверхности атаки.
  - Для пода, который **ходит в API** — создать отдельный SA, выдать Role/ClusterRole через Binding.
  - **Projected token** (K8s 1.24+) — TTL, audience, bound to pod, ротация. Legacy Secret с токеном — устарел.
  - ServiceAccount **не аутентифицируется сертификатом** — только JWT-токеном (projected или legacy Secret).
  - Связывание с правами — **RoleBinding** (в namespace) или **ClusterRoleBinding** (на кластер). Не «только ClusterRoleBinding» — RoleBinding тоже работает, и это чаще правильнее.

Сам объект ServiceAccount не содержит токен — он лишь выступает «учетной записью» (идентификатором), а токен генерируется и хранится отдельно.
Механизм работы в актуальных версиях Kubernetes (начиная с 1.24):

1. Динамические токены (основной способ)

• При запуске пода, к которому привязан ServiceAccount, kubelet запрашивает короткоживущий токен через TokenRequest API.
• Этот токен монтируется напрямую в файловую систему контейнера (по умолчанию в /var/run/secrets/kubernetes.io/serviceaccount/token) через проекцию тома (Projected Volume).
• Никаких отдельных объектов с токеном в базе etcd при этом не создается — токен существует только в памяти/файловой системе пода и автоматически ротируется перед истечением срока действия.

2. Статические токены через объект Secret (устаревший способ)

• До версии 1.24 Kubernetes автоматически создавал связанный объект Secret типа kubernetes.io/service-account-token для каждого ServiceAccount и записывал ссылку на него в поле secrets.
• Сейчас этот механизм отключен по умолчанию из соображений безопасности (бессрочные токены в Secret считаются уязвимостью).
• Вы всё ещё можете вручную создать такой Secret и привязать его к ServiceAccount через аннотацию kubernetes.io/service-account.name, если вам нужен постоянный токен (например, для внешних CI/CD систем), но для работы подов это не рекомендуется.

Как связаны права и токен

1. ServiceAccount — определяет «кто» делает запрос (идентификация).
2. Токен — подтверждает, что запрос идет именно от этого ServiceAccount (аутентификация).
3. RoleBinding / ClusterRoleBinding — связывают ServiceAccount с Role / ClusterRole, определяя, «что» ему разрешено делать (авторизация).
Хотите, разберем на практике в minikube, как:
Посмотреть токен внутри запущенного пода и расшифровать его (JWT)Сгенерировать временный токен через kubectl create tokenНастроить связку ServiceAccount + Role + RoleBinding для проверки прав доступа?

- Пользователи vs ServiceAccounts
  - **Пользователь** — внешний субъект, не объект API. Аутентификация: cert (CN=user, O=group), OIDC, static token, webhook. Создать пользователя через `kubectl` **нельзя** — только выдать сертификат/настроить OIDC.
  - **ServiceAccount** — объект API в namespace. Аутентификация: JWT token. Создаётся через `kubectl create sa`.
  - **kubeconfig** для пользователя: cluster + user (cert/token) + context (namespace). Пользователь получает kubeconfig, а права — через Binding.
  - **kubeconfig для SA** — можно сгенерировать (cluster + token + context), но лучше использовать projected token или `kubectl create token`.
