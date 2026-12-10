# Роль `nginx_certbot_compose`

Разворачивает nginx и certbot (Let's Encrypt) в docker compose и для каждого домена из списка:

1. создаёт HTTP-конфигурацию;
2. выпускает сертификат через certbot (webroot, HTTP-01);
3. переводит конфигурацию на HTTPS;
4. включает редирект HTTP → HTTPS;
5. отдаёт `robots.txt`.

Для каждого домена можно задать список location, закрыть сервер или отдельные location через basic auth и ограничить доступ по IP.

## Требования

**Control node** (машина, откуда запускается ansible), см. `requirements.txt`:

- ansible-core ≥ 2.14;
- Python с модулем `crypt` (до 3.12 включительно) или пакет `passlib`. Нужен фильтру `password_hash`, которым считаются htpasswd.

**Коллекции:** не нужны, используется только `ansible.builtin` (`requirements.yml`).

**Целевой хост:**

- Docker Engine и compose plugin. Команда `docker compose version` должна работать, роль проверяет это первым шагом;
- Python 3 (для модулей Ansible);
- при включённом SELinux — `python3-libselinux` (на RHEL/Rocky/Alma стоит по умолчанию);
- DNS-записи A/AAAA всех доменов и их aliases указывают на этот хост;
- порт 80 доступен из интернета (через него проходит проверка Let's Encrypt), порт 443 — для клиентов.

## Что создаётся на хосте

```
{{ nginx_project_dir }}/            по умолчанию /opt/nginx-compose
├── docker-compose.yml              сервисы nginx и certbot
├── nginx.conf                      базовый конфиг nginx (свой файл или шаблон)
├── conf.d/
│   ├── 00-default.conf             default server для неизвестных Host и запросов по IP
│   └── <domain>.conf               конфиг каждого домена
├── auth/<domain>.htpasswd          пользователи basic auth
├── robots/<domain>.txt             robots.txt каждого домена
├── www/                            статика, внутри контейнера /var/www/html
└── certbot/
    ├── conf/                       /etc/letsencrypt: сертификаты, ключи, renewal-конфиги
    └── www/                        webroot для HTTP-01 challenge
```

Контейнеры:

| Сервис | Контейнер | Что делает |
|---|---|---|
| `nginx` | `nginx-proxy` | Публикует 80/443. Каждые `nginx_reload_interval` выполняет `nginx -s reload`, чтобы подхватить продлённые сертификаты |
| `certbot` | `nginx-certbot` | Каждые `certbot_renew_interval` выполняет `certbot renew` |

## Порядок работы

1. Проверка входных данных и наличия `docker compose`.
2. Создание каталогов, `nginx.conf`, `docker-compose.yml`, default server, htpasswd, robots.
3. Рендер конфигов доменов: если сертификат уже есть — HTTPS, если нет — HTTP.
4. Удаление файлов доменов, которых больше нет в списке.
5. `docker compose up -d`, reload nginx при изменениях.
6. `certbot certonly` для каждого SSL-домена:
   - `--keep-until-expiring`: действующий сертификат с тем же набором имён не перевыпускается, запрос к Let's Encrypt не отправляется;
   - `--cert-name` и `--expand`: изменения в aliases попадают в сертификат;
   - `--force-renewal`: только если сертификат выпущен другим ACME-сервером (например, был staging, стал prod).
7. Повторный рендер: домены с новым сертификатом переводятся на HTTPS, nginx перечитывает конфиг.
8. Если сертификат какого-то домена не выпущен, этот домен остаётся на HTTP, остальные применяются, а play завершается ошибкой со списком доменов и выводом certbot.

Повторный запуск без изменений ничего не меняет.

## Переменные

### Общие

| Переменная | По умолчанию | Описание |
|---|---|---|
| `nginx_project_dir` | `/opt/nginx-compose` | Каталог проекта на хосте |
| `nginx_compose_command` | `docker compose` | Команда compose (`docker-compose`, `podman-compose`) |
| `nginx_check_compose` | `true` | Проверять наличие compose перед запуском |
| `nginx_image` | `nginx:1.27.3-alpine` | Образ nginx (нужна версия ≥ 1.25.1) |
| `certbot_image` | `certbot/certbot:v3.0.1` | Образ certbot |
| `nginx_container_name` / `certbot_container_name` | `nginx-proxy` / `nginx-certbot` | Имена контейнеров |
| `nginx_docker_network` | `webnet` | Сеть compose |
| `nginx_http_port` / `nginx_https_port` | `80` / `443` | Порты на хосте |
| `nginx_public_https_port` | `= nginx_https_port` | Порт в URL редиректа (443 в URL не пишется) |
| `nginx_listen_ipv6` | `false` | Слушать также `[::]` |
| `nginx_reload_interval` | `6h` | Период reload nginx |
| `certbot_renew_interval` | `12h` | Период `certbot renew` |
| `nginx_remove_stale_domains` | `true` | Удалять conf/htpasswd/robots доменов, убранных из списка |

### Базовая конфигурация nginx

| Переменная | По умолчанию | Описание |
|---|---|---|
| `nginx_custom_base_conf` | `""` | Путь к своему `nginx.conf`. Пусто — конфиг рендерится из шаблона |
| `nginx_custom_base_conf_remote` | `false` | `false` — файл лежит на control node, `true` — на целевом хосте |
| `nginx_base_settings` | см. ниже | Параметры шаблонного `nginx.conf` |

Свой `nginx.conf` обязательно должен содержать внутри `http {}` строку `include /etc/nginx/conf.d/*.conf;`.

```yaml
nginx_base_settings:
  worker_processes: auto
  worker_connections: 1024
  keepalive_timeout: 65
  client_max_body_size: 32m
  server_tokens: "off"
  gzip: "on"
```

### Default server

Default server обрабатывает запросы по IP и к именам, которых нет в `nginx_domains`.

| Переменная | По умолчанию | Описание |
|---|---|---|
| `nginx_default_server_enabled` | `true` | Создавать `conf.d/00-default.conf` |
| `nginx_custom_default_conf` | `""` | Путь к своему конфигу default server. Пусто — используется встроенный: 444 по HTTP, отказ TLS-рукопожатия по HTTPS |
| `nginx_custom_default_conf_remote` | `false` | `false` — файл лежит на control node, `true` — на целевом хосте |

### Certbot

| Переменная | По умолчанию | Описание |
|---|---|---|
| `certbot_email` | `admin@example.com` | Email для Let's Encrypt (обязателен) |
| `certbot_staging` | `false` | Использовать staging Let's Encrypt |
| `certbot_server` | `""` | Свой ACME-сервер. Пусто — Let's Encrypt prod или staging |
| `certbot_extra_args` | `[]` | Дополнительные аргументы `certbot certonly` |
| `certbot_fail_on_error` | `true` | Завершать play ошибкой, если сертификат не выпущен |

### Basic auth и SELinux

| Переменная | По умолчанию | Описание |
|---|---|---|
| `nginx_auth_file_group` | `"101"` | Группа htpasswd-файлов (101 — пользователь nginx в официальном образе). Пусто — не менять |
| `nginx_auth_file_mode` | `"0640"` | Права htpasswd-файлов |
| `nginx_volume_selinux_label` | `z`, если SELinux включён | Метка bind-mount в compose |
| `nginx_selinux_setype` | `container_file_t`, если SELinux включён | SELinux-тип файлов проекта |

## Описание домена (`nginx_domains`)

```yaml
nginx_domains:
  - domain: app.example.com              # обязательно
    aliases: [www.app.example.com]       # дополнительные имена: server_name и SAN сертификата
    ssl: true                            # выпуск сертификата и HTTPS (по умолчанию true)
    force_https: true                    # редирект HTTP -> HTTPS (по умолчанию true)
    hsts: false                          # заголовок Strict-Transport-Security
    hsts_max_age: 31536000
    hsts_include_subdomains: false

    robots_disallow_all: false           # true -> "Disallow: /"
    robots_txt: |                        # или свой robots.txt целиком
      User-agent: *
      Disallow: /admin/

    ip_allow: ["10.0.0.0/8"]             # доступ к серверу только с этих адресов
    ip_deny: ["10.1.2.3"]                # исключения, проверяются раньше ip_allow
    ip_deny_others: true                 # deny all в конце (по умолчанию true, если задан ip_allow)

    basic_auth:
      enabled: true
      realm: "Restricted"
      users:
        - username: devops
          password: "{{ vault_devops_password }}"

    extra_directives:                    # произвольные директивы уровня server
      - "client_max_body_size 100m"

    locations:
      - path: "/"                        # можно с модификатором: "= /x", "~ \\.php$", "^~ /img/"
        proxy_pass: "http://10.0.0.20:8080"
        proxy_headers: true              # Host, X-Real-IP, X-Forwarded-For, X-Forwarded-Proto
        websocket: false                 # заголовки Upgrade/Connection
      - path: "/static/"
        root: /var/www/html              # также alias, index, try_files
      - path: "/health"
        auth_basic: false                # снять basic auth для этого location
        ip_deny_others: false            # снять IP-ограничение сервера
        return: "200 'OK'"
      - path: "/admin"
        ip_allow: ["10.0.0.0/8"]         # свои правила доступа для location
        extra_directives:
          - "add_header X-Frame-Options DENY"
```

## Важные особенности nginx

- **`return` выполняется раньше basic auth и allow/deny.** Location, который отвечает через `return`, не защищён, даже если на сервере включены auth или IP-ограничения. Используйте `return` только для публичных location. Роль выводит предупреждение, если находит такой случай.
- **`add_header` в location отменяет `add_header` уровня server**, включая HSTS. Если в location нужны свои заголовки, HSTS тоже придётся указать в нём.
- **ACME-проверка и `robots.txt` всегда открыты**, на них не действуют basic auth и IP-ограничения.

## Безопасность

- Пароли basic auth хешируются на control node (sha512-crypt) и в лог не выводятся. В inventory пароли держите в ansible-vault или передавайте при запуске.
- htpasswd-файлы: `root:101`, права `0640`.

## Удаление домена

Если убрать домен из `nginx_domains`, роль удалит его конфиг, htpasswd и robots. Сертификат остаётся в `certbot/conf`. Удалить его можно так:

```bash
cd /opt/nginx-compose
docker compose run --rm --entrypoint certbot certbot delete --cert-name <domain>
```

## Пример использования

```yaml
- hosts: web_servers
  become: true
  roles:
    - role: nginx_certbot_compose
      vars:
        certbot_email: ops@example.com
        nginx_domains:
          - domain: example.com
            aliases: [www.example.com]
            locations:
              - path: "/"
                proxy_pass: "http://10.0.0.20:8080"
```
