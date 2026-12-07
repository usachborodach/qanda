# cert-manager + Vault PKI: сертификаты сервисов через внутренний PKI

См. также: `cert-manager.md` (базовые концепции), `secret.md`, `serviceaccounts.md`, `rbac.md`.

Задача: приложения в кластере получают TLS-сертификаты не от Let's Encrypt и не self-signed, а от **внутреннего HashiCorp Vault PKI** — той же инфраструктуры секретов и аудита, что и остальные секреты компании. Cert-manager выступает «руками»: он ходит в Vault за подписью, складывает результат в `kubernetes.io/tls` Secret и автоматически продлевает.

Общая схема:

```
Certificate (CR) ──> cert-manager controller ──> CertificateRequest ──> Vault /v1/pki/sign/<role>
                                                                              │
App Pod <── tls Secret (tls.crt/tls.key/ca.crt) <────────────────── подписанный сертификат
```

## 0. Предпосылки

- Vault сервер доступен из кластера (сервис, ingress, или внешний адрес). Нужен CA-бандл Vault'а, чтобы cert-manager доверял его HTTPS-сертификату (если Vault сам себе не подписан публичным CA).
- Vault включён и разблокирован (unsealed).
- helm установлен (или манифесты).

## 1. Настройка Vault PKI backend (одноразово, руками или Terraform/Vault as Code)

### 1.1 Включить secrets engine PKI

```bash
vault secrets enable pki
# макс. TTL поднимем до 5 лет (по умолчанию 72h —根/self-signed не живут долго)
vault secrets tune -max-lease-ttl=87600h pki
```

### 1.2 Сгенерировать внутренний корень (root CA)

Root CA **не должен** лежать в том же mount и подписывать сервисы напрямую. Правильная практика — отдельный mount только для корня, который хранится «в включённом, но не используемом» состоянии (или вообще offline):

```bash
# промежуточный CA (intermediate) — основной mount, которым пользуется cert-manager
vault secrets enable -path=pki_int pki
vault secrets tune -max-lease-ttl=8760h pki_int   # макс. TTL issued-сертификатов — 1 год
```

Для учебного/лабораторного варианта допустим упрощённый сценарий: один mount `pki`, self-signed root прямо в нём. Для продакшена — root отдельно:

```bash
# root (например в mount pki_root или генерим CSR и храним offline)
vault read -format=json pki_int/intermediate/generate/internal \
     -common_name="Internal Intermediate CA" | jq -r '.data.csr' > int.csr
# подписать int.csr корнем, записать обратно:
vault write pki_int/intermediate/set-signed certificate=@int-chain.pem
```

### 1.3 Публикация CRL и issuer (для цепочек)

```bash
vault write pki_int/urls \
  issuing_certificates="https://vault.example.com/v1/pki_int/ca" \
  crl_distribution_points="https://vault.example.com/v1/pki_int/crl"
```

### 1.4 Настроить роли подписи

**Role** — это политика: какие домены можно просить подписать, какой TTL, какие SAN-ы разрешены. Cert-manager при запросе указывает роль; Vault отказывает, если CN/SAN не в `allowed_domains`.

```bash
vault write pki_int/roles/k8s-services \
  allowed_domains="example.internal,cluster.local" \
  allow_subdomains=true \
  allow_bare_domains=true \
  allow_ip_sans=false \
  allowed_uri_sans="" \
  max_ttl="720h" \
  key_type="ec" key_bits="256" \
  key_usage="DigitalSignature,KeyEncipherment" \
  ext_key_usage="ServerAuth,ClientAuth"
```

Практика: одна роль на команду/среда, с максимально узким `allowed_domains` — иначе любой, кто получил токен, подписывает что угодно.

## 2. Аутентификация cert-manager в Vault

Два основных варианта:

### Вариант A: Kubernetes auth (рекомендуемый)

cert-manager аутентифицируется **serviceAccount'ом из кластера** — токенов нет, всё по JWT сабджекта. Плюс: нет секретов, которые утекают; ротация бесплатная.

На стороне Vault:

```bash
vault auth enable kubernetes
vault write auth/kubernetes/config \
  kubernetes_host="https://<api-server>:6443" \
  kubernetes_ca_cert=@ca.crt \
  issuer="https://kubernetes.default.svc.cluster.local"   # опционально, проверка JWT iss

# роль: какой SA из какого namespace имеет право на какую PKI-роль
vault write auth/kubernetes/role/cert-manager \
  bound_service_account_names=cert-manager \
  bound_service_account_namespaces=cert-manager \
  policies=pki-signer \
  ttl=24h
```

Политика Vault `pki-signer` — минимальные права, только подпись:

```hcl
path "pki_int/sign/k8s-services" {
  capabilities = ["create", "update"]
}
# опционально, если нужен revoke при перевыпуске:
path "pki_int/revoke" {
  capabilities = ["create", "update"]
}
path "pki_int/ca_chain" {
  capabilities = ["read"]
}
```

На стороне cert-manager: ServiceAccount `cert-manager` в namespace `cert-manager` (создаётся helm-чартом, `serviceAccount.create=true`).

### Вариант B: AppRole

```bash
vault auth enable approle
vault write auth/approle/role/cert-manager \
  token_policies="pki-signer" token_ttl=1h token_max_ttl=4h \
  secret_id_ttl=24h
```

AppRole ID + Secret ID записываются в Secret в кластере, `cert-manager` читает его. Минус: секрет надо ротировать (обычно внешним инструментом вроде vault-secrets-operator / external-secrets / CI-джобой). Используй, если Kubernetes auth недоступен (внешний Vault не видит API-сервер кластера).

## 3. Установка cert-manager

```bash
helm repo add jetstack https://charts.jetstack.io
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager --create-namespace \
  --set installCRDs=true \
  --set extraArgs="{--v=2}"
# если Vault самоподписанный — CA-бандл можно примонтировать через volumes +
# --trusted-ca-file=/path/ca.crt в extraArgs
```

## 4. Issuer / ClusterIssuer для Vault

`ClusterIssuer` — на весь кластер (самый частый вариант); `Issuer` — если подписывать только в одном namespace (например, свою PKI-роль на команду).

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: vault-issuer
spec:
  vault:
    server: https://vault.example.com
    path: pki_int/sign/k8s-services     # mount/role
    auth:
      kubernetes:
        mountPath: /v1/auth/kubernetes
        role: cert-manager               # роль Vault auth, НЕ PKI-роль
        secretRef:
          name: cert-manager-token-xyz   # volumeRole/secretRef или авто-токен SA
```

В современных версиях можно не создавать Secret вручную: cert-manager сам использует токены своего ServiceAccount (`serviceAccountRef` вместо `secretRef`), Vault Kubernetes auth валидирует JWT напрямую:

```yaml
    auth:
      kubernetes:
        mountPath: /v1/auth/kubernetes
        role: cert-manager
        serviceAccountRef:
          name: cert-manager
```

Для AppRole вместо `kubernetes:` блок `appRole:` с `secretRef` на Secret, содержащий keys `id` и `secret`.

Проверка: `kubectl get clusterissuer vault-issuer` → `READY=True`. Если False — смотреть `kubectl describe` и логи controller'а (`vault write auth/kubernetes/... role` не совпадает, неверный CA, mount path не `/v1/auth/...`).

## 5. Выпуск сертификатов сервисам

### 5.1 Явный Certificate

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: payments-tls
  namespace: payments
spec:
  secretName: payments-tls          # итоговый kubernetes.io/tls Secret
  duration: 720h                    # TTL = TTL PKI-роли (Vault может урезать)
  renewBefore: 168h                 # перевыпуск за неделю до конца
  privateKey:
    rotationPolicy: Always          # новый ключ при каждом перевыпуске
  commonName: payments.payments.svc.cluster.local
  dnsNames:
    - payments.payments.svc.cluster.local
    - payments.example.internal
  issuerRef:
    name: vault-issuer
    kind: ClusterIssuer
```

Итоговый Secret содержит `tls.crt`, `tls.key`, `ca.crt` (цепочка Vault) — приложение монтирует его как volume.

### 5.2 Через Ingress-аннотацию

```yaml
metadata:
  annotations:
    cert-manager.io/cluster-issuer: vault-issuer
spec:
  tls:
    - hosts: [app.example.internal]
      secretName: app-tls
```

### 5.3 Внутрисервисный mTLS (service mesh)

Istio/Linkerd/Cilium можно перевести на Vault-бэкенд для issue-сертификатов workload'ов (у Istio — `vault` как CA в values; cert-manager при этом обслуживает ingress/gateway-сертификаты). См. `istio.md`.

## 6. Как проходит выпуск (что видно в логах)

1. Cert-manager создаёт приватный ключ, шлёт CSR в Vault `POST /v1/pki_int/sign/k8s-services` (PKI-роль из `spec.vault.path`).
2. Vault проверяет: домен ∈ `allowed_domains`, роль разрешена, права токены есть по политике → подписывает, возвращает сертификат + цепочку.
3. Cert-manager пишет `kubernetes.io/tls` Secret.
4. Перед `renewBefore` — цикл согласования перевыпускает: новый CSR → sign → обновлённый Secret. **Vault при этом выдаёт новую lease** — старые сертификаты при необходимости отзываются (revoke), поведение зависит от версии cert-manager и настроек.
5. Аутентификация: cert-manager логинится в Vault под своим SA-JWT (`/v1/auth/kubernetes/login`), получает короткоживущий токен, ходит с ним до истечения TTL.

## 7. Типичные грабли

- **`duration` больше `max_ttl` роли** — Vault тихо урезает TTL до своего максимума; cert-manager может перевыпускать чаще, чем ожидается. Согласовывай `duration ≤ role max_ttl ≤ mount max-lease-ttl`.
- **Домен не в `allowed_domains`** — Certificate stuck, в events CertificateRequest: `Vault responded with 400: subject not allowed`.
- **bound_service_account_names/namespaces не совпадают** — Vault auth denied; частая причина — cert-manager поставлен в другой namespace или SA переименован.
- **TLS-сертификат самого Vault самоподписанный** — cert-manager не доверяет ему; добавить CA в `--trusted-ca-file` или указать `caBundle` в Issuer (base64 PEM).
- **Vault unsealed-проблема / токен протух** — Certificate зависает в `Pending`, лечится рестартом pod'а controller'а (перелогин).
- **Промежуточный CA переподписан, а старые цепочки в Secrets не обновились** — потребители с закешированной цепочкой отвалятся; перевыпусти все сертификаты (удаление Secrets форсирует перевыпуск).
- **Корень не доверен потребителям** — клиенты (поды, curl, JVM-трасты) должны иметь root CA в доверенных; раздавай `ca.crt` из Secret'а или через ConfigMap-траст-бандл.

## 8. Итого — кто за что отвечает

| Слой | Ответственность |
|---|---|
| Vault PKI | корень/промежуточный CA, политики подписи (роли), аудит, CRL |
| Vault auth (Kubernetes/AppRole) | «кому разрешено просить подпись» |
| cert-manager Issuer | как ходит в Vault (server, path, auth) |
| cert-manager Certificate/Ingress | что просить (SAN'ы, TTL, окно продления), куда складывать Secret |
| Приложения | только монтируют tls Secret, ничего не знают про Vault |

Главная идея: **прикладная команда не видит Vault вообще**. Платформа один раз настраивает Issuer и PKI-роли, дальше сертификаты — это просто CRD с автопродлением, а Vault остаётся единой точкой подписи и аудита.
