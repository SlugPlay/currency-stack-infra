# Домашнее задание №5 - Ansible

## Структура проекта

```text
├── ansible.cfg          # Глобальные настройки Ansible для проекта
├── inventory
│   └── inventory.ini    # Файл инвентаризации с описанием серверов
├── plays
│   └── playbook.yml     # Главный плейбук, вызывающий роли
├── requirements.yml     # Зависимости проекта
└── roles
    ├── crio             # Установка CRI-O
    ├── k8s_prepare      # Подготовка ОС (swap, br_netfilter, ip_forwarding)
    ├── kubeadm          # Установка kubeadm
    └── kubelet          # Установка kubelet
```

## Структура ролей

Каждая роль имеет собственный `README.md` в своей директории с описанием переменных.

* **`k8s_prepare`**: Подготавливает операционную систему под требования Kubernetes (отключение swap, загрузка модуля`br_netfilter`, настройка параметра `ip_forwarding`).
  * [Просмотр переменных роли - k8s_prepare](roles/k8s_prepare/README.md)
* **`crio`**: Добавляет нужный репозиторий, устанавливает `CRI-O` и загружает в `systemd`.
  * [Просмотр переменных роли - crio](roles/crio/README.md)
* **`kubelet`**: Добавляет нужный репозиторий, устанавливает `kubelet` , фиксирует `hold` пакета и загружает в `systemd`.
  * [Просмотр переменных роли - kubelet](roles/kubelet/README.md)
* **`kubeadm`**: Добавляет нужный репозиторий, устанавливает `kubeadm` , фиксирует `hold` пакета.
  * [Просмотр переменных роли - kubeadm](roles/kubeadm/README.md)

## Запуск проекта

1. **Установите зависимости:**

   Если в проекте используются внешние коллекции или роли, скачайте их:
   ```bash
   ansible-galaxy install -r requirements.yml
   ```
   Содержание `requirements.yml`:
   ```yaml
   ---
   collections:
   - name: community.docker
      version: "==4.8.5"
   - name: ansible.posix
      version: "==1.6.2"
   - name: community.general
      version: "==10.7.6"
   ```

2. **Настройте список хостов:**

   Отредактируйте файл `inventory/inventory.ini`, добавив IP-адреса ваших серверов.

3. **Задайте ключ доступа до серверов:**

   Выполните в терминале `export ANSIBLE_PRIVATE_KEY_FILE=~/.ssh/my_custom_key.pem`, или переопредилите переменную в другом месте.

4. **При необходимости переопределите переменные ролей:**

   Настройте глобальные переменные в файле `vars/main.yml`.

5. **Запустите развертывание:**
   ```bash
   ansible-playbook -i inventory/inventory.ini plays/playbook.yml
   ```

## Тестирование - Molecule

```text
├── molecule
│   └── default
│       ├── converge.yml     # Выполнение роли
│       ├── molecule.yml     # Настройки molecule с использованием non-root пользователя
│       ├── prepare.yml      # Подготовка контейнеров к тестированию
│       └── verify.yml       # Тесты проверки результатов выполнения роли
```

Тестирование выполнялось с помощью `verifier: ansible`.
Все роли в проекте покрыты тестами. Для тестирования роли:

1. Перейдите в директорию нужной роли:
   ```bash
   cd roles/crio
   ```
2. Запустите полный цикл тестирования:
   ```bash
   molecule test
   ```


## Версии инструментов участвовавших в разработке
```text
ansible                   11.13.0
ansible-compat            26.3.0
ansible-core              2.18.15
ansible-creator           26.4.2
ansible-lint              26.4.0
docker                    7.1.0
Jinja2                    3.1.6
molecule                  5.1.0
molecule-docker           2.1.0
```




короче proxy через env закидывается в groupvars
где указаны proxy (group_vars и molecule)
2 вида тестирования:
- общее (корень)
- роли (папка роли)