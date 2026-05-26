# infra

Репозиторий инфраструктурного кода проекта **currency-stack**.

> *Просмотреть архитектуру проекта в виде схемы можно в файле [`architecture.png`](architecture.png)*

## Содержание

| Проект | Описание | Путь |
|---|---|---|
| K8S Cluster Setup | Ansible-плейбук для развёртывания Kubernetes кластера (Homework №5 & №6) | [`ansible/`](ansible/) |
| Currency App Manifests | Полный набор манифестов для развёртывания приложения (Homework №7) | [`manifests/`](manifests/) |
| ArgoCD Cluster Setup | Первичная настройка кластера, управление плагинами и приложениями (Homework №8) | [`argocd/`](argocd/) |


## Проекты

### K8S Cluster Setup

Автоматизированное развёртывание Kubernetes кластера с помощью Ansible.
Включает установку CRI-O, kubeadm, kubelet, kubectl, инициализацию control plane и подключение worker нод с установкой CNI плагина Calico.
Также была добавлена установка Envoy GatewayAPI и MetalLB плагинов.

→ [Подробная документация](ansible/README.md)

---

### Currency App Manifests
**Изменено: теперь здесь содержатся ТОЛЬКО манифесты настройки GatewayAPI. Все остальные манифесты либо удалены, либо перенесены.**

Проект содержит все манифесты самого приложения, а также настройку MetalLB и Envoy GatewayAPI.
Подробности выполнения задания в документации.

→ [Подробная документация](manifests/README.md)

---

### ArgoCD Cluster Setup

Проект содержит все манифесты типа Application для полной настройки GatewayAPI, а также запуска production и staging окружений приложения.

→ [Подробная документация](argocd/README.md)

---