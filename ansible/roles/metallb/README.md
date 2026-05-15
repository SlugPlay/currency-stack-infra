# metallb

## Переменные

### Установка

| Переменная | Тип | По умолчанию | Описание |
|---|---|---|---|
| `metallb_version` | string | `"v0.15.3"` | Версия MetalLB. |
| `metallb_resources_apply` | bool | `true` | Установить/Удалить MetalLB. |
| `metallb_strict_arp_enable` | bool | `true` | Включение/Выключение режима "strict ARP" в kube-proxy |

### Служебные

| Переменная | Тип | Описание |
|---|---|---|
| `metallb_resources_url` | string | URL манифеста MetalLB, собирается автоматически из `metallb_version`. |

## Пример использования

```yaml
- name: Install MetalLB
  hosts: masters
  roles:
    - role: metallb
      vars:
        metallb_version: "v0.15.3"
        metallb_resources_apply: true
        metallb_strict_arp_enable: true
```