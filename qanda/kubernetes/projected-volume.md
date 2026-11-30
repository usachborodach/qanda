# Kubernetes. Projected volume
- Том, который «проецирует» несколько источников в одну директорию.
- Задаётся через `volumes[].projected.sources[]`.
- Каждый source — один из типов: `secret`, `configMap`, `downwardAPI`, `serviceAccountToken`, `clusterTrustBundle`.
- Все файлы из всех источников оказываются в **одном** `mountPath`.
- Namespaced-объект (как и обычный под), но сам том — часть Pod'а.
