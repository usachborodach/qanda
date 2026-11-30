# Что делает kubectl port-forward?
- Уровень 8: доступ к отдельному поду для отладки
  - **`kubectl port-forward`** — туннель с локальной машины на под/сервис через API-сервер, **минуя Service и CNI**.
  - `kubectl port-forward service/myservice 10000:80` — локальный порт 10000 → Service → под.
  - `kubectl port-forward pod/mypod 8080:80` — напрямую на под.
  - Только для отладки, **не для прода** (нет HA, нет балансировки, туннель через apiserver).
