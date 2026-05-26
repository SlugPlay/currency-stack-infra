# gatewayapi_envoy

## Переменные

### Установка

| Переменная | Тип | По умолчанию | Описание |
|---|---|---|---|
| `gatewayapi_envoy_version` | string | `"v1.7.2"` | Версия Envoy GatewayAPI. |
| `gatewayapi_envoy_resources_apply` | bool | `true` | Установить/Удалить Envoy GatewayAPI. |

### Служебные

| Переменная | Тип | Описание |
|---|---|---|
| `gatewayapi_envoy_resources_url` | string | URL манифеста Envoy GatewayAPI, собирается автоматически из `gatewayapi_envoy_version`. |

## Пример использования

```yaml
- name: Install Envoy GatewayAPI
  hosts: masters
  roles:
    - role: gatewayapi_envoy
      vars:
        gatewayapi_envoy_version: "v1.7.2"
        gatewayapi_envoy_resources_apply: true
```