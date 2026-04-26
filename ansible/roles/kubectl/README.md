# kubectl

## Переменные

### Установка

| Переменная | Тип | По умолчанию | Описание |
|---|---|---|---|
| `kubectl_version` | string | `"v1.32"` | Версия kubectl. |
| `kubectl_repo_release_type` | string | `"stable"` | Тип релиза репозитория. Возможные значения: `stable`, `prerelease`. |
| `kubectl_add_repo` | bool | `true` | Добавить/Убрать официальный репозиторий Kubernetes. |
| `kubectl_package_hold` | bool | `true` | Зафиксировать/Расфиксировать версию пакета через `apt-mark hold`. |

### Служебные

| Переменная | Тип | Описание |
|---|---|---|
| `kubectl_repo_url` | string | URL репозитория, собирается автоматически из `kubectl_repo_release_type` и `kubectl_version`. |
| `kubectl_key_url` | string | URL GPG-ключа репозитория, собирается автоматически из `kubectl_repo_release_type` и `kubectl_version`. |
| `kubectl_packages` | list | Список пакетов-зависимостей для добавления репозитория. |

## Пример использования

```yaml
- name: Install kubectl
  hosts: all
  roles:
    - role: kubectl
      vars:
        kubectl_version: "v1.32"
        kubectl_repo_release_type: "stable"
        kubectl_add_repo: true
        kubectl_package_hold: true
```
