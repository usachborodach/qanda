# Как тестировать изменения? Пирамида тестирования
- Локально / pre-commit — линтеры (tflint, hadolint, yamllint), форматтеры (terraform fmt, prettier), pre-commit hooks.
- Unit / статические проверки в CI — terraform validate, terraform plan (показать diff), helm template, kustomize build, kubeconform (валидация схем), conftest/OPA (политики).
- Секьюрити-сканы — trivy, grype (образы), checkov, tfsec, kics (IaC), gitleaks (секреты), semgrep (код).
- Интеграционные тесты — развернуть в ephemeral-окружении (namespace, kind, отдельный аккаунт), прогнать smoke-тесты, API-тесты.
- Test / Dev environment — первое реальное окружение, максимально похожее на прод.
- Stage / Pre-prod — копия прода (или максимально близко), с прод-данными (анонимизированными) или синтетикой.
- Prod — canary, blue/green, feature flags.
