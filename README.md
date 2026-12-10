# nginx + Let's Encrypt в docker compose

Развёртывание nginx и certbot в docker compose с автоматическим выпуском и продлением сертификатов Let's Encrypt для списка доменов.

В репозитории два независимых решения с одинаковой функциональностью:

| Каталог | Решение | Когда выбирать |
|---|---|---|
| [`ansible_task/`](ansible_task/) | Самостоятельный playbook: все задачи в одном `playbook.yml`, настройки в `vars/main.yml` | Нужен один готовый сценарий, всё на виду |
| [`ansible_role/`](ansible_role/) | Роль `nginx_certbot_compose` и `site.yml`, который её применяет | Роль переиспользуется в других проектах и playbook |

Подробное руководство — в `README.md` каждого каталога.

## Возможности

- Проект docker compose на хосте (`/opt/nginx-compose`) с сервисами nginx и certbot.
- Базовый `nginx.conf` и конфигурация default server из файлов, которые лежат на машине запуска или на целевом хосте.
- Для каждого домена из списка:
  1. HTTP-конфигурация;
  2. выпуск сертификата через certbot (HTTP-01, webroot);
  3. перевод конфигурации на HTTPS;
  4. редирект HTTP → HTTPS;
  5. `robots.txt`.
- Список location для каждого домена: статика, `proxy_pass`, websocket, `return`, произвольные директивы.
- Basic auth на весь сервер с возможностью снять его для отдельных location.
- Ограничение доступа по IP на уровне сервера и location, HSTS.
- Автоматическое продление сертификатов без запуска Ansible.
- Повторный запуск без изменений ничего не меняет. Домены, убранные из списка, удаляются из конфигурации.

## Требования

| Где | Что |
|---|---|
| Машина запуска | Python 3, `pip install -r requirements.txt` (ansible-core ≥ 2.14, passlib) |
| Целевой хост | Docker Engine и compose plugin, Python 3; при включённом SELinux — python3-libselinux |
| Сеть | DNS-записи доменов указывают на хост, порт 80 доступен из интернета, порт 443 — для клиентов |

## Быстрый старт

Playbook:

```bash
cd ansible_task
python3 -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt
vi inventory.ini          # целевой хост
vi vars/main.yml          # certbot_email и nginx_domains
ansible-playbook playbook.yml
```

Роль:

```bash
cd ansible_role
python3 -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt
vi inventory.ini          # целевой хост
vi site.yml               # certbot_email и nginx_domains
ansible-playbook site.yml
```

Первый запуск идёт с `certbot_staging: true`: сертификаты выпускает тестовый центр Let's Encrypt, лимиты не расходуются. После проверки поставьте `certbot_staging: false` и запустите ещё раз: сертификаты перевыпустятся боевым центром автоматически.

## Структура

```
.
├── ansible_task/
│   ├── playbook.yml              все задачи и handlers
│   ├── vars/main.yml             настройки и список доменов
│   ├── templates/                docker-compose, nginx.conf, vhost, default server, htpasswd, robots
│   ├── files/                    custom-nginx.conf, default-server.conf
│   ├── inventory.ini
│   ├── ansible.cfg
│   ├── requirements.txt / requirements.yml
│   └── README.md
└── ansible_role/
    ├── site.yml                  применение роли, настройки и список доменов
    ├── roles/nginx_certbot_compose/
    │   ├── defaults/ vars/ tasks/ handlers/ templates/ meta/
    │   ├── requirements.txt / requirements.yml
    │   └── README.md             описание всех переменных роли
    ├── files/                    custom-nginx.conf, default-server.conf
    ├── inventory.ini
    ├── ansible.cfg
    ├── requirements.txt / requirements.yml
    └── README.md
```
