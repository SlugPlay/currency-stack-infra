# cni_calico

## Переменные

### Установка

| Переменная | Тип | По умолчанию | Описание |
|---|---|---|---|
| `cni_calico_version` | string | `"v3.31.5"` | Версия Calico. |
| `cni_tiger_operator_apply` | bool | `true` | Установить/Удалить Tigera Operator. |
| `cni_calico_resources_apply` | bool | `true` | Установить/Удалить Calico custom resources. |

### Служебные

| Переменная | Тип | Описание |
|---|---|---|
| `cni_tiger_operator_url` | string | URL манифеста Tigera Operator, собирается автоматически из `cni_calico_version`. |
| `cni_calico_resources_url` | string | URL манифеста Calico custom resources, собирается автоматически из `cni_calico_version`. |

## Пример использования

```yaml
- name: Install Calico CNI
  hosts: masters
  roles:
    - role: cni_calico
      vars:
        cni_calico_version: "v3.31.5"
        cni_tiger_operator_apply: true
        cni_calico_resources_apply: true
```