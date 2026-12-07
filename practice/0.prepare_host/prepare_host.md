
1.  **Установка Minikube**:
    ```bash
    curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64
    sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64
    ```
    Эта команда загружает последнюю стабильную версию для архитектуры x86-64 и устанавливает ее в `/usr/local/bin`.

2.  **Установка `kubectl`** (клиент командной строки Kubernetes):
    ```bash
    curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
    sudo install kubectl /usr/local/bin/kubectl && rm kubectl
    ```

3.  **Проверка установки**:
    ```bash
    minikube version
    kubectl version --client
    ```