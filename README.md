# infra

Репозиторий инфраструктурного кода проекта **currency-stack**.

## Содержание

| Проект | Описание | Путь |
|---|---|---|
| K8S Cluster Setup | Ansible-плейбук для развёртывания Kubernetes кластера (Homework №5 & №6) | [`ansible/`](ansible/) |
| Currency App Manifests | Полный набор манифестов для развёртывания приложения (Homework №7) | [`manifests/`](manifests/) |


## Проекты

### K8S Cluster Setup

Автоматизированное развёртывание Kubernetes кластера с помощью Ansible.
Включает установку CRI-O, kubeadm, kubelet, kubectl, инициализацию control plane и подключение worker нод с установкой CNI плагина Calico.
Также была добавлена установка Envoy GatewayAPI и MetalLB плагинов.

→ [Подробная документация](ansible/README.md)


### Currency App Manifests

Проект содержит все манифесты самого приложения, а также настройку MetalLB и Envoy GatewayAPI.
Подробности выполнения задания в документации.

→ [Подробная документация](manifests/README.md)