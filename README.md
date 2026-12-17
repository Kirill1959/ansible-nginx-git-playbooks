# Ansible: Nginx и Git

Практическая работа по автоматизации установки и удаления программ на сервере Ubuntu с помощью Ansible.

## Цель работы

- Установить Nginx с помощью Ansible.
- Настроить автоматический запуск службы Nginx.
- Проверить повторный запуск плейбука и идемпотентность.
- Установить Git отдельным плейбуком.
- Удалить Git отдельным плейбуком.
- Проверить, что после удаления Git служба Nginx продолжает работать.

## Структура проекта

```text
ansible-nginx-git-playbooks/
├── .gitignore
├── README.md
├── inventory.ini
├── playbook.yml
├── install-git.yml
├── remove-git.yml
└── docker/
    └── ubuntu/
        └── Dockerfile
```

## Используемые технологии

- Ubuntu 24.04
- Ansible Core 2.16.3
- Docker
- Nginx
- Git
- SSH

## Настройка окружения

Для выполнения практической работы используется Ubuntu 24.04 в Docker.

Создание SSH-ключа:

```bash
mkdir -p ~/.ssh
ssh-keygen -t ed25519 -N "" -f ~/.ssh/ansible_nginx_git
```

Копирование публичного ключа в Docker-контекст:

```bash
cp ~/.ssh/ansible_nginx_git.pub docker/ubuntu/authorized_keys
```

Сборка Docker-образа:

```bash
docker build -t ansible-ubuntu:24.04 ./docker/ubuntu
```

Запуск Ubuntu-контейнера:

```bash
docker run -d \
  --name ubuntu-server \
  --privileged \
  --cgroupns=host \
  --tmpfs /run \
  --tmpfs /run/lock \
  -v /sys/fs/cgroup:/sys/fs/cgroup:rw \
  -p 127.0.0.1:2224:22 \
  ansible-ubuntu:24.04
```

Установка пароля пользователю ansible для sudo:

```bash
docker exec -it ubuntu-server passwd ansible
```

## Инвентаризация

Файл `inventory.ini` содержит параметры подключения к серверу:

```ini
[ubuntu_servers]
ubuntu1 ansible_host=127.0.0.1 ansible_port=2224 ansible_user=ansible ansible_ssh_private_key_file=~/.ssh/ansible_nginx_git
```

Проверка SSH-подключения Ansible:

```bash
ansible all -i inventory.ini -m ping
```

## Установка и настройка Nginx

В файле `playbook.yml` находятся две задачи:

1. Установка Nginx с помощью `ansible.builtin.apt`.
2. Запуск службы Nginx и включение её автоматического запуска при загрузке системы с помощью `ansible.builtin.service`.

Для установки используется:

- `state: present`
- `update_cache: true`
- `cache_valid_time: 3600`
- `become: true` на уровне сценария.

Запуск плейбука:

```bash
ansible-playbook -i inventory.ini playbook.yml -K
```

Проверка версии Nginx и состояния службы:

```bash
ansible ubuntu_servers -i inventory.ini -b -K -m shell -a 'nginx -v && systemctl is-active nginx'
```

Ожидаемый результат:

```text
nginx version: nginx/1.24.0 (Ubuntu)
active
```

Повторный запуск:

```bash
ansible-playbook -i inventory.ini playbook.yml -K
```

При неизменном состоянии сервера повторный запуск завершается с `changed=0`.

## Установка Git

Для установки Git используется отдельный плейбук `install-git.yml`.

Запуск:

```bash
ansible-playbook -i inventory.ini install-git.yml -K
```

Проверка версии Git:

```bash
ansible ubuntu_servers -i inventory.ini -m command -a 'git --version'
```

Git успешно устанавливается на сервер.

## Удаление Git

Для удаления Git используется отдельный плейбук `remove-git.yml` с параметром `state: absent`.

Запуск:

```bash
ansible-playbook -i inventory.ini remove-git.yml -K
```

Проверка удаления Git:

```bash
ansible ubuntu_servers -i inventory.ini -m shell -a 'git --version || echo "git command not found (expected)"'
```

Ожидаемый результат:

```text
git command not found (expected)
```

Повторный запуск плейбука удаления:

```bash
ansible-playbook -i inventory.ini remove-git.yml -K
```

Повторный запуск завершается с `changed=0`.

Проверка, что Nginx продолжает работать:

```bash
ansible ubuntu_servers -i inventory.ini -m command -a 'systemctl is-active nginx'
```

Ожидаемый результат:

```text
active
```

## Результаты работы

В ходе практической работы выполнено:

- Создан Ubuntu-сервер в Docker.
- Настроено SSH-подключение Ansible.
- Установлен Nginx.
- Настроен запуск Nginx при загрузке системы.
- Проверена работа службы Nginx.
- Проверена идемпотентность плейбука установки Nginx.
- Git установлен отдельным плейбуком.
- Git удалён отдельным плейбуком.
- Проверено, что повторное удаление Git не вызывает изменений.
- Подтверждено, что Nginx продолжает работать после удаления Git.

## Безопасность

Пароли и приватные SSH-ключи не хранятся в репозитории.

Файл `docker/ubuntu/authorized_keys` исключён из Git с помощью `.gitignore`.

Для передачи пароля sudo используется параметр `-K`.

---
