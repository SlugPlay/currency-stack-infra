# infra

Репозиторий инфраструктурного кода проекта **currency-stack**.

## Содержание

| Проект | Описание | Путь |
|---|---|---|
| K8S Cluster Setup | Ansible-плейбук для развёртывания Kubernetes кластера (Homework №5 & №6) | [`ansible/`](ansible/) |

## Проекты

### K8S Cluster Setup

Автоматизированное развёртывание Kubernetes кластера с помощью Ansible.
Включает установку CRI-O, kubeadm, kubelet, kubectl, инициализацию control plane и подключение worker нод с установкой CNI плагина Calico.

→ [Подробная документация](ansible/README.md)