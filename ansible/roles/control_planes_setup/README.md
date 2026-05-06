# control_plane_setup

## Переменные

### Установка

| Переменная | Тип | По умолчанию | Описание |
|---|---|---|---|
| `cps_untaunt_control_plane` | bool | `true` | Снять/Оставить taint `node-role.kubernetes.io/control-plane` с control plane ноды. |
| `cps_users` | list | `["{{ true_username.stdout }}", "master"]` | Список пользователей, для которых будет настроен kubeconfig. |

### Сетевые настройки

| Переменная | Тип | По умолчанию | Описание |
|---|---|---|---|
| `cps_init_pod_cidr` | string | `"192.168.0.0/16"` | CIDR подсети для Pod-ов, передаётся в `--pod-network-cidr` при `kubeadm init`. |
| `cps_init_service_cidr` | string | `"10.96.0.0/12"` | CIDR подсети для Service-ов, передаётся в `--service-cidr` при `kubeadm init`. |
| `cps_cri_socket` | string | `"unix:///var/run/crio/crio.sock"` | Путь к сокету CRI, передаётся в `--cri-socket` при `kubeadm init`. |

## Пример использования

```yaml
- name: Setup control plane
  hosts: masters
  roles:
    - role: control_plane_setup
      vars:
        cps_untaunt_control_plane: true
        cps_users:
          - "root"
          - "master"
          - "kubeuser"
```