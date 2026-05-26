# argocd

## Переменные

### Установка

| Переменная | Тип | По умолчанию | Описание |
|---|---|---|---|
| `argocd_resources_apply` | bool | `true` | Установить/Удалить ArgoCD. |
| `argocd_repo_release_type` | bool | `stable` | Тип релиза, с которого будет установлен ArgoCD |

### Служебные

| Переменная | Тип | Описание |
|---|---|---|
| `argocd_resources_url` | string | URL манифеста ArgoCD, собирается автоматически из `argocd_repo_release_type`. |

## Пример использования

```yaml
- name: Install ArgoCD
  hosts: masters
  roles:
    - role: argocd
      vars:
        argocd_resources_apply: true
        argocd_repo_release_type: "stable"
```