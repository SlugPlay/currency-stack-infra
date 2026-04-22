# CRI-O

## Переменные

### Установка

| Переменная | Тип | По умолчанию | Описание |
|---|---|---|---|
| `crio_version` | string | `"v1.32"` | Версия CRI-O |
| `crio_repo_release_type` | string | `"stable"` | Тип релиза репозитория. Возможные значения: `stable`, `prerelease`. |
| `crio_add_repo` | bool | `true` | Добавить/Убрать официальный репозиторий CRI-O. |
| `crio_systemd_enabled` | bool | `true` | Включить/Отключить автозапуск сервиса `cri-o` через systemd. |
| `crio_systemd_state` | string | `"started"` | Текущее желаемое состояние сервиса. Возможные значения: `started`, `stopped`. |

### Служебные

| Переменная | Тип | Описание |
|---|---|---|
| `crio_repo_url` | string | URL репозитория, собирается автоматически из `crio_repo_release_type` и `crio_version`. |
| `crio_key_url` | string | URL GPG-ключа репозитория, собирается автоматически из `crio_repo_release_type` и `crio_version`. |
| `crio_packages` | list | Список пакетов-зависимостей для добавления репозитория. |

## Пример использования

```yaml
- name: Install CRI-O
  hosts: all
  roles:
    - role: crio
      vars:
        crio_version: "v1.32"
        crio_repo_release_type: "stable"
        сrio_add_repo: true
        crio_systemd_enabled: true
        crio_systemd_state: "started"
```