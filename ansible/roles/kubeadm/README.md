# kubeadm

## Переменные

### Установка

| Переменная | Тип | По умолчанию | Описание |
|---|---|---|---|
| `kubeadm_version` | string | `"v1.32"` | Версия kubeadm. |
| `kubeadm_repo_release_type` | string | `"stable"` | Тип релиза репозитория. Возможные значения: `stable`, `prerelease`. |
| `kubeadm_add_repo` | bool | `true` | Добавить/Убрать официальный репозиторий Kubernetes. |
| `kubeadm_package_hold` | bool | `true` | Зафиксировать/Расфиксировать версию пакета через `apt-mark hold`. |

### Служебные

| Переменная | Тип | Описание |
|---|---|---|
| `kubeadm_repo_url` | string | URL репозитория, собирается автоматически из `kubeadm_repo_release_type` и `kubeadm_version`. |
| `kubeadm_key_url` | string | URL GPG-ключа репозитория, собирается автоматически из `kubeadm_repo_release_type` и `kubeadm_version`. |
| `kubeadm_packages` | list | Список пакетов-зависимостей для добавления репозитория. |

## Пример использования

```yaml
- name: Install kubeadm
  hosts: all
  roles:
    - role: kubeadm
      vars:
        kubeadm_version: "v1.32"
        kubeadm_repo_release_type: "stable"
        kubeadm_add_repo: true
        kubeadm_package_hold: true
```
