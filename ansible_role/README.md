# nginx + Let's Encrypt в docker compose — решение на основе роли

Решение состоит из переиспользуемой роли `nginx_certbot_compose` и playbook `site.yml`, который её применяет.

Полное описание роли, всех переменных и полей домена: [`roles/nginx_certbot_compose/README.md`](roles/nginx_certbot_compose/README.md).

## Быстрый старт

```bash
cd ansible_role
python3 -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt
vi inventory.ini          # целевой хост
vi site.yml               # certbot_email и nginx_domains
ansible-playbook site.yml
```

Первый запуск идёт со `certbot_staging: true`. После проверки поставьте `false` и запустите ещё раз.

## Что делает

1. Кладёт на хост проект docker compose (`/opt/nginx-compose`) с сервисами nginx и certbot.
2. Базовый `nginx.conf` и конфиг default server берёт из файлов (`files/`). Если файлы не заданы, использует встроенные шаблоны.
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
| `site.yml` | Playbook, применяющий роль. Здесь задаются email, список доменов и пути к файлам конфигурации |
| `roles/nginx_certbot_compose/` | Роль |
| `files/custom-nginx.conf` | Базовый `nginx.conf` |
| `files/default-server.conf` | Конфиг default server (запросы по IP и к неизвестным именам) |
| `inventory.ini` | Целевые хосты, группа `web_servers` |
| `ansible.cfg` | `roles_path = roles`, inventory по умолчанию |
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

Все команды выполняются из каталога `ansible_role/`: из него берутся `ansible.cfg` и `inventory.ini`.

### 1. Установить Ansible на control node

```bash
cd ansible_role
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

### 3. Заполнить настройки в `site.yml`

- `certbot_email` — email для Let's Encrypt;
- `nginx_domains` — список доменов (формат — в разделе «Описание домена» в README роли);
- при необходимости поправить `files/custom-nginx.conf` и `files/default-server.conf`.

Если basic auth не нужен, удалите из `site.yml` блок `vars_prompt`, а у доменов — блок `basic_auth`.

### 4. Запустить

```bash
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml
```

Playbook спросит пароль basic auth для пользователя `devops` (дважды, для подтверждения). Передать пароль без интерактива:

```bash
ansible-playbook site.yml -e devops_password='...'
```

Или через ansible-vault:

```bash
ansible-vault create vault.yml        # внутри: devops_password: "..."
ansible-playbook site.yml -e @vault.yml --ask-vault-pass
```

### Первый запуск

В `site.yml` стоит `certbot_staging: true`: сертификаты выпускаются тестовым центром Let's Encrypt и не расходуют лимиты.

1. Запустить со `certbot_staging: true` и проверить результат.
2. Поставить `certbot_staging: false` и запустить ещё раз. Сертификаты перевыпустятся боевым центром автоматически.

## Пример домена из `site.yml`

`app.example.com` с alias `www.app.example.com`:

- HTTPS и редирект с HTTP;
- доступ только из `10.0.0.0/8` и `192.168.0.0/16`;
- basic auth;
- location:
  - `/` — статика из `/opt/nginx-compose/www` (положите туда `index.html`);
  - `/health` — без пароля и без IP-ограничения;
  - `/internal-only` — только с `127.0.0.1`.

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

## Использование роли в другом проекте

Скопировать `roles/nginx_certbot_compose` в каталог ролей проекта и подключить:

```yaml
- hosts: web_servers
  become: true
  roles:
    - role: nginx_certbot_compose
      vars:
        certbot_email: ops@example.com
        nginx_domains:
          - domain: example.com
            locations:
              - path: "/"
                proxy_pass: "http://10.0.0.20:8080"
```

## Типичные ошибки

| Симптом | Причина |
|---|---|
| `'docker compose' is not available` | На хосте нет Docker или compose plugin |
| `Certificate was not issued for: ...` | DNS не указывает на хост, порт 80 закрыт снаружи или исчерпан лимит Let's Encrypt. Причина указана в выводе задачи `Show certbot errors` |
| `403` на `/` | Пустой каталог `www/` или запрос пришёл с адреса не из `ip_allow` |
| Предупреждение `uses 'return'` | Location отвечает через `return`, поэтому basic auth и IP-ограничения к нему не применяются |
