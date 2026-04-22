# kubelet

## Переменные

### Установка

| Переменная | Тип | По умолчанию | Описание |
|---|---|---|---|
| `kubelet_version` | string | `"v1.32"` | Версия kubelet. |
| `kubelet_repo_release_type` | string | `"stable"` | Тип релиза репозитория. Возможные значения: `stable`, `prerelease`. |
| `kubelet_add_repo` | bool | `true` | Добавить/Убрать официальный репозиторий Kubernetes. |
| `kubelet_package_hold` | bool | `true` | Зафиксировать/Расфиксировать версию пакета через `apt-mark hold`. |
| `kubelet_systemd_enabled` | bool | `true` | Включить/Отключить автозапуск сервиса `kubelet` через systemd. |
| `kubelet_systemd_state` | string | `"started"` | Текущее желаемое состояние сервиса. Возможные значения: `started`, `stopped`. |

### Служебные

| Переменная | Тип | Описание |
|---|---|---|
| `kubelet_repo_url` | string | URL репозитория, собирается автоматически из `kubelet_repo_release_type` и `kubelet_version`. |
| `kubelet_key_url` | string | URL GPG-ключа репозитория, собирается автоматически из `kubelet_repo_release_type` и `kubelet_version`. |
| `kubelet_packages` | list | Список пакетов-зависимостей для добавления репозитория. |

## Пример использования

```yaml
- name: Install kubelet
  hosts: all
  roles:
    - role: kubelet
      vars:
        kubelet_version: "v1.32"
        kubelet_repo_release_type: "stable"
        kubelet_add_repo: true
        kubelet_package_hold: true
        kubelet_systemd_enabled: true
        kubelet_systemd_state: "started"
```
