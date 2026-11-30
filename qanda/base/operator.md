# kubernetes. Что такое оператор в kubernetes? Как их делать?
- работают как клиенты API и расширяют его возможности
- задача - автоматизация и кодификация операционных знаний о приложении: как его развертывать, обновлять, масштабировать, бекапить и восстанавливать после сбоев
- это программное расширение, которое использует Custom Resources (CR) для управления приложениями и их компонентами, следуя принципу цикла управления (control loop)
- состоит из:
  - Custom Resource Definition (CRD) расширение API Kubernetes, которое определяет новый тип ресурса (например, `SampleDB` или `PostgreSQL`). CRD описывает, какие поля и настройки могут быть у пользовательского ресурса
  - Controller: непрерывно отслеживает изменения пользовательских ресурсов и приводит реальное состояние системы к желаемому (reconciliation)
- При создании экземпляра CR (например, `SampleDB`), контроллер видит это и автоматически создает необходимые ресурсы Kubernetes (StatefulSet, PersistentVolumeClaims, Job и т.д.), а также управляет их жизненным циклом
- как создать оператор:
  - Operator SDK. на базе Kubebuilder. Go, Ansible, Helm. Самый распространенный путь для «классических» операторов на Go
  - Kubebuilder. Go. Часто используется напрямую или как основа Operator SDK; предоставляет каркас проекта и генерацию кода
  - Java Operator SDK. Готовый фреймворк для написания операторов на Java
  - KubeOps. SDK для создания операторов на платформе .NET
  - cdk8s-operator. TypeScript, Python и др. работает на конструкциях CDK8s
- пример создания на Kubebuilder
  - установить: `Go (1.24+), kubectl, Docker, Minikube, Kubebuilder`
  - инит проекта: `kubebuilder init --domain example.com --repo github.com/yourname/namespace-labeler`
  - создать API (CRD): `kubebuilder create api --group apps --version v1 --kind NamespaceLabeler`
  - kubebuilder сгенерирует структуры для CRD и заготовку контроллера
  - в сгенерированном файле `controllers/namespacelabeler_controller.go` нужно реализовать функцию `Reconcile`. Она будет вызываться при создании или изменении ресурса `NamespaceLabeler`. Внутри функции вы описываем, какие действия должен выполнить оператор (например, добавить метки `team` и `env` к целевому namespace)
  - Сборка и развертывание:
```bash
make docker-build docker-push IMG=yourrepo/namespace-labeler:tag
make deploy IMG=yourrepo/namespace-labeler:tag
```
  - после этого оператор запустится в кластере и начнет отслеживать пользовательские ресурсы
  - создать экземпляр CR:
```yaml
apiVersion: apps.example.com/v1
kind: NamespaceLabeler
metadata:
  name: my-labeler
spec:
  labels:
    team: backend
    env: production
```
  - оператор автоматически применит эти метки ко всем новым namespace (или к указанному, в зависимости от логики).
- Для простых задач (например, автоматическое добавление меток) достаточно минимального контроллера; для сложных stateful-приложений (базы данных, очереди) оператор может управлять десятками связанных ресурсов.
