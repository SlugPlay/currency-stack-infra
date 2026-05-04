# Домашнее задание №7 - Развёртывание приложения

---

## Как проверить работоспособность

Проверить работоспосность можно отправив запросы на домен: **`slugplay.space`**

Через curl:
```bash
curl -X GET https://slugplay.space/info
curl -X GET https://slugplay.space/info/currnecy
```

---

## Шаги развёртывания приложения с нуля
**1.** Применить все манифесты `manifests/00-metallb/` для MetalLB:
```bash
kubectl apply -f manifests/00-metallb/
```

**2.** Применить все манифесты `manifests/01-gatewayapi/` для настройки Envoy GatewayAPI:
```bash
kubectl apply -f manifests/01-gatewayapi/
```

**3.** Применить все манифесты `manifests/02-app/` для развёртывания приложения:
```bash
kubectl apply -f manifests/02-app/
```


---

## Структура проекта

```text
manifests
├── 00-metallb
│   └── 00-ipadresspool.yml         # Создание пула IP-адресов для выделения MetalLB
├── 01-gatewayapi
│   ├── 00-namespace.yml            # Создание отдельного неймспейса networking
│   ├── 01-gatewayClass.yml         # Объявление провайдера GatewayAPI
│   └── 02-gateway.yml              # Создание точки входа в кластер
├── 02-app
│   ├── 00-namespace.yml            # Создание отдельного неймспейса для приложения
│   ├── 01-deployment.yml           # Развёртывание самого приложения
│   ├── 02-service.yml              # Публикация приложения внутри кластера
│   ├── 03-hpa.yml                  # Создание механизма масштабирования приложения
│   ├── 04-pdb.yml                  # Создание механизма минимальной доступности
│   └── 05-httproute.yml            # Связка нашего Service с Gateway для запуска трафика
└── report.md
```

---

## Почему GatewayAPI?




---

## Настройка HTTPS и Jumphost

Точкой входа в приложение была выбрана схема Edge Jumphost:
HTTPS --> Jumphost --> Wireguard --> 10.184.0.0/24 подсеть ВМ --> MetalLB chosen IP --> Cluster K8S


wireguard

kubectl patch svc envoy-networking-currency-app-gateway-46b24f0e \
  -n envoy-gateway-system \
  -p '{"spec": {"externalTrafficPolicy": "Cluster"}}'


kubectl edit installation default
    nodeAddressAutodetectionV4:
      interface: ens.*