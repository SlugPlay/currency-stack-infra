# Домашнее задание №8 - Деплой в кластер

---

## Полный workflow приложения
1. Изменение кода приложения в `app` репозитории
2. Запуск Parent pipeline в Jenkins (*Jenkinsfile*) с полным процессом тестирования, проверки и сборки приложения
3. Запуск Child pipeline в Jenkins (*ci/Jenkinsfile.build*) с внесением нового тега образа в `app-helm-charts` репозиторий
4. ArgoCD отслеживает изменения в `app-helm-charts` репозитории и применяет их

> Для того, чтобы развернуть весь проект с нуля, нужно использовать `ansible` для создания кластера + установки `ArgoCD` в него, а затем просто применить все манифесты *Application* `ArgoCD`. `ArgoCD` управляет кластером.

> *Просмотреть архитектуру проекта в виде схемы можно в файле [`architecture.png`](architecture.png)*
---

## Репозитории

| Репозиторий | Назначение |
|---|---|
| `app` | Код приложения, Dockerfile, Jenkinsfile, Jenkinsfile.deploy |
| `app-helm-charts` | Helm chart приложения, values для окружений |
| `infra` | Ansible для настройки кластера, манифесты инфраструктуры, ArgoCD Applications |
| `jenkins-shared-library` | Весь основной код pipeline вынесенный в библиотеку |

---

## Окружения

Также было учтено, что у нашего приложения есть два окружения. Всё было разделено через отдельные `values.yaml` для каждого окружения, а также через отдельные `Applications` в *argocd/applications/*.
С помощью настройки *nginx*, был настроен доступ к обоим окружениям через `slugplay.space` и `staging.slugplay.space`.

| Окружение | Namespace | Домен | Значения для деплоя |
|---|---|---|---|
| Production | `currency-app-production` | `slugplay.space` | `values-production.yaml` |
| Staging | `currency-app-staging` | `staging.slugplay.space` | `values-staging.yaml` |

---

## ArgoCD

Все части кластера поднимаются с помощью ArgoCD. Это очень удобно!
```
 argocd
   ├── applications
   │   ├── currency-app-production.yaml     # Развёртывание production-окружения
   │   └── currency-app-staging.yaml        # Развёртывание staging-окружения
   ├── infra
   │   ├── app-gatewayapi.yaml              # Развёртывание конфигурационных манифестов для app
   │   └── envoy-gatewayapi.yaml            # Установка Envoy GatewayAPI
```


**Для доступа к ArgoCD UI нужно воспользоваться kubeconfig, который я оставил в [secrets-for-experts](https://education-git.yadro.com/education/devops/2026/m.nasonov/currency-stack/secrets-for-experts) репозитории, а затем выполнить команду и перейти на http://localhost:8080:**
```bash
kubectl port-forward service/argocd-server -n argocd 8080:443
```

---

## Helm
Для подробной документации по helm перейдите по в [app-helm-charts/README.md](https://education-git.yadro.com/education/devops/2026/m.nasonov/currency-stack/app-helm-charts/-/blob/main/README.md?ref_type=heads).


---

## Changelog
- infra/manifests
- infra/argocd
- infra/edge-jumphost
- infra/ansible
- app-helm-charts/
- app/Jenkinfile
- app/ci/Jenkinsfile.deploy
- jenkins-shared-library/

---

## Что можно улучшить?
- Развернуть `HashiCorp Vault` для доступа к секретам
- Выполнить пдход `App of Apps` для Infra Project в ArgoCD
- Автоматизировать доставку .env в приложение через `ConfigMap`
- Переработать стейдж `smoke tests` для Jenkins в связи с новым окружением
- Настроить `webhooks` из репозитория app-helm-charts в ArgoCD для sync
- Перенести `Jenkins в k8s`

