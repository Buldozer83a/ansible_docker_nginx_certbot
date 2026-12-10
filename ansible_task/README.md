# nginx + Let's Encrypt в docker compose — самостоятельный playbook

Один playbook со всеми задачами внутри, без ролей. Все настройки — в `vars/main.yml`.

## Быстрый старт

```bash
cd ansible_task
python3 -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt
vi inventory.ini          # целевой хост
vi vars/main.yml          # certbot_email и nginx_domains
ansible-playbook playbook.yml
```

Первый запуск идёт со `certbot_staging: true`. После проверки поставьте `false` и запустите ещё раз.

## Что делает

1. Кладёт на хост проект docker compose (`/opt/nginx-compose`) с сервисами nginx и certbot.
2. Базовый `nginx.conf` и конфиг default server берёт из файлов (`files/`). Если пути пустые, использует встроенные шаблоны.
3. Для каждого домена из списка:
   1. создаёт HTTP-конфигурацию;
   2. выпускает сертификат Let's Encrypt через certbot;
   3. переводит конфигурацию на HTTPS;
   4. включает редирект HTTP → HTTPS;
   5. отдаёт `robots.txt`.
4. Для каждого домена задаётся список location.
5. Сервер можно закрыть basic auth (и при необходимости ограничить по IP).

Сертификаты продлеваются автоматически: certbot проверяет их каждые 12 часов, nginx перечитывает конфигурацию каждые 6 часов.

## Состав

| Файл | Назначение |
|---|---|
| `playbook.yml` | Playbook: все задачи и handlers |
| `vars/main.yml` | Все настройки и список доменов |
| `templates/` | Шаблоны: `docker-compose.yml`, `nginx.conf`, конфиг домена, default server, htpasswd, robots |
| `files/custom-nginx.conf` | Базовый `nginx.conf` |
| `files/default-server.conf` | Конфиг default server (запросы по IP и к неизвестным именам) |
| `inventory.ini` | Целевые хосты, группа `web_servers` |
| `ansible.cfg` | Настройки Ansible, inventory по умолчанию |
| `requirements.txt` | Python-зависимости control node |
| `requirements.yml` | Коллекции Ansible (внешние не нужны) |

## Требования

**Control node:**

- Python 3 и `pip install -r requirements.txt` (ansible-core ≥ 2.14, passlib).

**Целевой хост:**

- Docker Engine и compose plugin (`docker compose version`);
- Python 3;
- при включённом SELinux — `python3-libselinux` (на RHEL/Rocky/Alma стоит по умолчанию);
- DNS-записи A/AAAA всех доменов и aliases указывают на хост;
- порт 80 доступен из интернета, порт 443 открыт для клиентов;
- SSH-доступ под root или пользователем с sudo.

## Запуск

Все команды выполняются из каталога `ansible_task/`: из него берутся `ansible.cfg` и `inventory.ini`.

### 1. Установить Ansible на control node

```bash
cd ansible_task
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
```

Внешние коллекции Ansible не нужны: `requirements.yml` пустой, ставить по нему ничего не надо.

### 2. Указать целевой хост в `inventory.ini`

```ini
[web_servers]
web01 ansible_host=203.0.113.10 ansible_user=root
```

Если подключение идёт не под root, укажите своего пользователя (`ansible_user=deploy`). Если sudo у него требует пароль, добавляйте к командам ключ `-K`.

Проверка доступа:

```bash
ansible web_servers -m ping
```

### 3. Заполнить настройки в `vars/main.yml`

- `certbot_email` — email для Let's Encrypt;
- `nginx_domains` — список доменов (формат — в разделе «Описание домена»);
- при необходимости поправить `files/custom-nginx.conf` и `files/default-server.conf`.

Если basic auth не нужен, удалите из `playbook.yml` блок `vars_prompt`, а у доменов — блок `basic_auth`.

### 4. Запустить

```bash
ansible-playbook playbook.yml --syntax-check
ansible-playbook playbook.yml
```

Playbook спросит пароль basic auth для пользователя `devops` (дважды, для подтверждения). Передать пароль без интерактива:

```bash
ansible-playbook playbook.yml -e devops_password='...'
```

Или через ansible-vault:

```bash
ansible-vault create vault.yml        # внутри: devops_password: "..."
ansible-playbook playbook.yml -e @vault.yml --ask-vault-pass
```

### Первый запуск

В `vars/main.yml` стоит `certbot_staging: true`: сертификаты выпускаются тестовым центром Let's Encrypt и не расходуют лимиты.

1. Запустить со `certbot_staging: true` и проверить результат.
2. Поставить `certbot_staging: false` и запустить ещё раз. Сертификаты перевыпустятся боевым центром автоматически.

## Порядок работы playbook

1. Проверка списка доменов и наличия `docker compose` на хосте.
2. Создание каталогов, `nginx.conf`, `docker-compose.yml`, default server, htpasswd, robots.
3. Рендер конфигов доменов: если сертификат уже есть — HTTPS, если нет — HTTP.
4. Удаление файлов доменов, убранных из списка.
5. `docker compose up -d`, reload nginx при изменениях.
6. `certbot certonly` для каждого SSL-домена. Действующий сертификат с тем же набором имён не перевыпускается. Новые aliases добавляются в сертификат. При смене staging → prod сертификат перевыпускается.
7. Домены с новым сертификатом переводятся на HTTPS, nginx перечитывает конфигурацию.
8. Если сертификат какого-то домена не выпущен, этот домен остаётся на HTTP, остальные применяются, а play завершается ошибкой со списком доменов и выводом certbot.

Повторный запуск без изменений ничего не меняет.

## Настройки (`vars/main.yml`)

### Общие

| Переменная | Значение в примере | Описание |
|---|---|---|
| `nginx_project_dir` | `/opt/nginx-compose` | Каталог проекта на хосте |
| `nginx_compose_command` | `docker compose` | Команда compose |
| `nginx_check_compose` | `true` | Проверять наличие compose перед запуском |
| `nginx_image` / `certbot_image` | `nginx:1.27.3-alpine` / `certbot/certbot:v3.0.1` | Образы |
| `nginx_container_name` / `certbot_container_name` | `nginx-proxy` / `nginx-certbot` | Имена контейнеров |
| `nginx_docker_network` | `webnet` | Сеть compose |
| `nginx_http_port` / `nginx_https_port` | `80` / `443` | Порты на хосте |
| `nginx_public_https_port` | `= nginx_https_port` | Порт в URL редиректа |
| `nginx_listen_ipv6` | `false` | Слушать также `[::]` |
| `nginx_reload_interval` / `certbot_renew_interval` | `6h` / `12h` | Периоды reload и проверки продления |
| `nginx_remove_stale_domains` | `true` | Удалять файлы доменов, убранных из списка |

### Конфигурация nginx из файлов

| Переменная | Значение в примере | Описание |
|---|---|---|
| `nginx_custom_base_conf` | `files/custom-nginx.conf` | Свой `nginx.conf`. Пусто — шаблон с параметрами `nginx_base_settings` |
| `nginx_custom_base_conf_remote` | `false` | `true` — файл уже лежит на целевом хосте |
| `nginx_default_server_enabled` | `true` | Создавать default server |
| `nginx_custom_default_conf` | `files/default-server.conf` | Свой default server. Пусто — встроенный (444 / отказ TLS) |
| `nginx_custom_default_conf_remote` | `false` | `true` — файл уже лежит на целевом хосте |

Свой `nginx.conf` обязательно должен содержать внутри `http {}` строку `include /etc/nginx/conf.d/*.conf;`.

### Certbot

| Переменная | Значение в примере | Описание |
|---|---|---|
| `certbot_email` | `admin@example.com` | Email для Let's Encrypt |
| `certbot_staging` | `true` | Тестовый центр Let's Encrypt |
| `certbot_server` | `""` | Свой ACME-сервер (пусто — Let's Encrypt) |
| `certbot_extra_args` | `[]` | Дополнительные аргументы certbot |
| `certbot_fail_on_error` | `true` | Завершать play ошибкой, если сертификат не выпущен |

### Basic auth и SELinux

| Переменная | Значение в примере | Описание |
|---|---|---|
| `nginx_auth_file_group` / `nginx_auth_file_mode` | `101` / `0640` | Группа и права htpasswd (101 — пользователь nginx в образе) |
| `nginx_volume_selinux_label` | `z` при включённом SELinux | Метка bind-mount |
| `nginx_selinux_setype` | `container_file_t` при включённом SELinux | SELinux-тип файлов проекта |

## Описание домена

```yaml
nginx_domains:
  - domain: app.example.com              # обязательно
    aliases: [www.app.example.com]       # дополнительные имена: server_name и сертификат
    ssl: true                            # выпуск сертификата и HTTPS (по умолчанию true)
    force_https: true                    # редирект HTTP -> HTTPS (по умолчанию true)
    hsts: false                          # Strict-Transport-Security
    hsts_max_age: 31536000
    hsts_include_subdomains: false

    robots_disallow_all: false           # true -> "Disallow: /"
    robots_txt: |                        # или свой robots.txt целиком
      User-agent: *
      Disallow: /admin/

    ip_allow: ["10.0.0.0/8"]             # доступ только с этих адресов
    ip_deny: ["10.1.2.3"]                # исключения, проверяются раньше ip_allow
    ip_deny_others: true                 # deny all в конце (по умолчанию true, если задан ip_allow)

    basic_auth:
      enabled: true
      realm: "Restricted"
      users:
        - username: devops
          password: "{{ devops_password }}"

    extra_directives:                    # директивы уровня server
      - "client_max_body_size 100m"

    locations:
      - path: "/"                        # можно с модификатором: "= /x", "~ \\.php$", "^~ /img/"
        proxy_pass: "http://10.0.0.20:8080"
        proxy_headers: true              # Host, X-Real-IP, X-Forwarded-For, X-Forwarded-Proto
        websocket: false
      - path: "/static/"
        root: /var/www/html              # также alias, index, try_files
      - path: "/health"
        auth_basic: false                # снять basic auth для location
        ip_deny_others: false            # снять IP-ограничение сервера
        return: "200 'OK'"
      - path: "/admin"
        ip_allow: ["10.0.0.0/8"]         # свои правила доступа для location
        extra_directives:
          - "add_header X-Frame-Options DENY"
```

## Важные особенности nginx

- **`return` выполняется раньше basic auth и allow/deny.** Location с `return` не защищён, даже если на сервере включены auth или IP-ограничения. Playbook выводит предупреждение, если находит такой случай.
- **`add_header` в location отменяет `add_header` уровня server**, включая HSTS.
- **ACME-проверка и `robots.txt` всегда открыты**, на них не действуют basic auth и IP-ограничения.
- **Сертификаты доменов, убранных из списка, не удаляются.** Удалить вручную:
  `docker compose run --rm --entrypoint certbot certbot delete --cert-name <domain>`.

## Проверка

```bash
curl -I http://app.example.com/                      # 301 на https
curl -I https://app.example.com/                     # 401
curl -u devops:PASSWORD https://app.example.com/     # 200
curl https://app.example.com/health                  # 200
curl https://app.example.com/robots.txt
```

На хосте:

```bash
cd /opt/nginx-compose
docker compose ps
docker compose exec nginx nginx -t
docker compose run --rm --entrypoint certbot certbot certificates
```

## Типичные ошибки

| Симптом | Причина |
|---|---|
| `'docker compose' is not available` | На хосте нет Docker или compose plugin |
| `Certificate was not issued for: ...` | DNS не указывает на хост, порт 80 закрыт снаружи или исчерпан лимит Let's Encrypt. Причина указана в выводе задачи `Show certbot errors` |
| `403` на `/` | Пустой каталог `www/` или запрос пришёл с адреса не из `ip_allow` |
| Предупреждение `uses 'return'` | Location отвечает через `return`, поэтому basic auth и IP-ограничения к нему не применяются |
