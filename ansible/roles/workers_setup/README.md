# workers_setup

## Переменные

### Установка

| Переменная | Тип | По умолчанию | Описание |
|---|---|---|---|
| `kubeadm_join_crio_socket` | string | `"unix:///var/run/crio/crio.sock"` | Путь к сокету CRI, передаётся в `--cri-socket` при `kubeadm join`. |

## Пример использования

```yaml
- name: Join workers to cluster
  hosts: workers
  roles:
    - role: workers_setup
      vars:
        kubeadm_join_crio_socket: "unix:///var/run/crio/crio.sock"
```