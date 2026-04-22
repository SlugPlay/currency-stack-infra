# k8s_prepare

## Переменные

| Переменная | Тип | По умолчанию | Описание |
|---|---|---|---|
| `set_swap_off` | bool | `true` | Отключить/Включить swap в `/etc/fstab` и применить `swapoff -a`/`swapon -a` |
| `set_ip_forwarding` | bool | `true` | Включить/Отключить `net.ipv4.ip_forward` |

## Пример использования

```yaml
- name: Setup k8s prepare
  hosts: all
  roles:
    - role: k8s_prepare
      vars:
        set_swap_off: true
        set_ip_forwarding: true
```