# Развёртывание на VPS рядом с другим стеком

Пошаговая инструкция для одного сервера Ubuntu 24.04 (2 vCPU, 4 ГБ RAM,
40 ГБ NVMe), на котором уже работает другой Docker-стек — ELFCATSALE HUB
в `/opt/elfcatsale`. Universal Media Downloader (UMD) ставится в
`/opt/umd` и запускается с продакшн-override
[`docker-compose.prod.yml`](../docker-compose.prod.yml).

Общие темы (файрвол, бэкапы, перенос бота между серверами, откат
миграций) описаны в [deployment.md](deployment.md); здесь — только то,
что нужно для совместного хостинга.

## Как стеки уживаются друг с другом

| Ресурс | Как разделено |
|---|---|
| Имена контейнеров, томов, сети | override задаёт `name: umd`: всё с префиксом `umd-`, отдельная сеть `umd_default` |
| Порты | UMD не открывает публичных портов; PostgreSQL и Redis — только на `127.0.0.1:5433` и `127.0.0.1:6380`, стандартные `5432` / `6379` остаются свободными |
| Память | жёсткие лимиты на каждый контейнер UMD (таблица ниже); при превышении ядро убивает процесс внутри UMD, а не у соседа |
| CPU | `WORKER_MAX_JOBS=2`: не больше двух параллельных загрузок (yt-dlp + ffmpeg) на 2 vCPU |
| Диск | `DOWNLOAD_MIN_FREE_DISK_MB=4096`, ротация Docker-логов (3 × 10 МБ на контейнер), ежедневная очистка временных файлов Bot API (шаг 4) |

Лимиты памяти из `docker-compose.prod.yml`:

| Сервис | Лимит | Комментарий |
|---|---|---|
| `bot` | 384 МБ | long polling и извлечение превью |
| `worker` | 1536 МБ | 2 загрузки по ~250–400 МБ плюс сам arq |
| `postgres` | 384 МБ | |
| `redis` | 128 МБ | сам Redis ограничен 96 МБ (`maxmemory`, `noeviction`) |
| `telegram-bot-api` | 512 МБ | только в режиме `full` |
| **Итого** | **2432 МБ** (`minimal`) / **2944 МБ** (`full`) | это потолки, а не постоянное потребление |

Лимиты — верхняя граница: в простое UMD занимает заметно меньше. Но
если оба стека одновременно упрутся в свои пики, 4 ГБ не хватит, поэтому
на сервере должен быть swap (шаг 0).

## Шаг 0. Подготовка сервера

Docker Engine и плагин Compose уже стоят (ими пользуется ELFCATSALE HUB).
Проверьте ресурсы и то, что порты UMD свободны:

```bash
free -h
df -h /
swapon --show
sudo ss -ltnp | grep -E ':(5433|6380)\b' || echo "порты 5433 и 6380 свободны"
```

Если `ss` что-то показал, выберите другие порты в `.env`
(`HOST_POSTGRES_PORT`, `HOST_REDIS_PORT`).

Если `swapon --show` ничего не вывел, создайте swap на 2 ГБ:

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

## Шаг 1. Выбор режима: `minimal` или `full`

| Режим | Предел файла | Что нужно |
|---|---|---|
| `minimal` | 50 МБ (облачный Bot API) | только `BOT_TOKEN`. Доходят MP3 и короткие ролики; большинство видео с YouTube получат «слишком большой файл» |
| `full` | 2000 МБ (локальный Bot API сервер) | `TELEGRAM_API_ID` / `TELEGRAM_API_HASH` и однократный `logOut`. Доходят 720p / 1080p |

### Переменные `.env` для `minimal`

```dotenv
BOT_TOKEN=<токен от @BotFather>
USE_LOCAL_BOT_API=false
COMPOSE_PROFILES=
TELEGRAM_API_ID=
TELEGRAM_API_HASH=
MAX_DELIVERABLE_FILE_SIZE_MB=50
```

### Переменные `.env` для `full`

```dotenv
BOT_TOKEN=<токен от @BotFather>
USE_LOCAL_BOT_API=true
COMPOSE_PROFILES=local-bot-api
TELEGRAM_API_ID=<api_id>
TELEGRAM_API_HASH=<api_hash>
MAX_DELIVERABLE_FILE_SIZE_MB=2000
```

- `TELEGRAM_API_ID` и `TELEGRAM_API_HASH` — бесплатная регистрация приложения на <https://my.telegram.org/apps> (раздел *API development tools*). Это не токен бота.
- `USE_LOCAL_BOT_API=true` и `COMPOSE_PROFILES=local-bot-api` ставятся **только вместе**: первое переключает бота на локальный сервер, второе заставляет Compose этот сервер запустить. Без учётных данных бот откажется стартовать с понятной ошибкой.

### Обязательно для работы рядом с ELFCATSALE HUB (оба режима)

```dotenv
ENVIRONMENT=production
WORKER_MAX_JOBS=2
DOWNLOAD_MIN_FREE_DISK_MB=4096
POSTGRES_PASSWORD=<случайная строка, см. ниже>
ADMIN_TELEGRAM_IDS=[<ваш Telegram id>]
```

- `WORKER_MAX_JOBS=2` — не больше двух одновременных загрузок: два процесса `ffmpeg` и так займут оба vCPU, а при значении по умолчанию (4) соседний бот начнёт тормозить.
- `DOWNLOAD_MIN_FREE_DISK_MB=4096` — загрузка отклоняется, если на диске меньше 4 ГБ свободного места. Склейка видео держит на диске ~2× размер файла, а 40 ГБ делят два стека.
- Пароль PostgreSQL сгенерируйте командой `openssl rand -hex 24`. Он применяется только при первом создании тома с данными; поменять его позже можно лишь вместе с `ALTER USER`.
- Свой Telegram id можно узнать у @userinfobot. Без него `/health` и `/worker_ping` не ответят никому.

### Однократный `logOut` перед первым запуском в режиме `full`

Бот, который хоть раз работал через `api.telegram.org`, нужно один раз
разлогинить из облачного Bot API **до** первого запуска на локальном
сервере, иначе доставка апдейтов не гарантирована:

```bash
curl "https://api.telegram.org/bot<BOT_TOKEN>/logOut"
# ожидаемый ответ: {"ok":true,"result":true}
```

Тот же вызов без токена в истории shell (токен берётся из `.env`, когда
он уже заполнен на шаге 2):

```bash
curl -s "https://api.telegram.org/bot$(grep -E '^BOT_TOKEN=' /opt/umd/.env | cut -d= -f2-)/logOut"
```

> **Внимание: 10 минут.** После `logOut` бот сразу может войти на
> локальный сервер, но вернуться в облачный Bot API (режим `minimal`)
> сможет только через 10 минут. Выполняйте `logOut` один раз, прямо перед
> первым `up` в режиме `full`, и не вызывайте его повторно.

Также:

- один токен — один работающий экземпляр. Остановите бота на ноутбуке или старом сервере, иначе оба получат `409 Conflict`;
- пока бот работает на локальном сервере, не отправляйте запросы с его токеном на `api.telegram.org`: облачный вызов может снова залогинить бота в облаке;
- перенос бота, который уже работает на другом **локальном** сервере, описан в [deployment.md, раздел 6](deployment.md#6-moving-the-bot-between-bot-api-servers).

## Шаг 2. Развёртывание в `/opt/umd`

### 2.1. Клонирование и `.env`

```bash
sudo mkdir -p /opt/umd
sudo chown "$USER":"$USER" /opt/umd
git clone https://github.com/IvanSytnik/Universal-Media-Downloader.git /opt/umd
cd /opt/umd
cp .env.example .env
chmod 600 .env
nano .env        # заполните переменные из шага 1
```

`.env` и любые `.env.*` (кроме `.env.example`) исключены из Git, а
`chmod 600` закрывает файл от других пользователей сервера.

### 2.2. Запуск

Для режима `full` сначала выполните `logOut` из шага 1. Затем:

```bash
cd /opt/umd
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build
```

Первая сборка образа занимает несколько минут. Все команды Compose для
UMD запускайте из `/opt/umd` и **всегда с обоими `-f`**: без
`docker-compose.prod.yml` контейнеры пересоздадутся без лимитов памяти.

### 2.3. Проверка контейнеров

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml ps -a
```

Ожидаемое состояние:

- `umd-migrate-1` — `Exited (0)` (одноразовая миграция схемы; любой другой код выхода — смотрите `logs migrate`);
- `umd-worker-1` — `Up ... (healthy)` (healthcheck появляется примерно через минуту);
- `umd-bot-1`, `umd-postgres-1`, `umd-redis-1` — `Up`, `postgres` и `redis` `(healthy)`;
- в режиме `full` ещё `umd-telegram-bot-api-1` — `Up`, и счётчик рестартов не растёт:

  ```bash
  docker inspect -f '{{.RestartCount}}' umd-telegram-bot-api-1
  ```

Логи, если что-то не так:

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml logs --tail=100 migrate bot worker
```

Проверка, что лимиты памяти применились (колонка `LIMIT`), — заодно
видно потребление соседнего стека:

```bash
docker stats --no-stream
```

### 2.4. Проверка из Telegram

С аккаунта из `ADMIN_TELEGRAM_IDS`:

1. `/health` — ответ `Postgres: ✅ OK` и `Redis: ✅ OK`.
2. `/worker_ping` — «Задача поставлена в очередь» с Job ID.
3. Через несколько секунд `/worker_status` — время последней обработанной ping-задачи: воркер жив и читает очередь.

Затем отправьте боту обычную ссылку (например, короткий ролик) и
дождитесь файла — это и есть проверка YouTube из шага 3.

## Шаг 3. Проверка YouTube на IP дата-центра (AlexHost NL)

YouTube часто не доверяет IP-адресам дата-центров и вместо видео
отвечает «Sign in to confirm you're not a bot» или HTTP 403. Проверьте
это сразу после запуска.

### 3.1. Тест

```bash
cd /opt/umd
docker compose -f docker-compose.yml -f docker-compose.prod.yml run --rm --no-deps \
  --entrypoint yt-dlp worker -v --simulate "https://www.youtube.com/watch?v=aqz-KE-bpKQ" 2>&1 \
  | grep -iE "proxy map|jsc|n challenge|failed to load player|not a bot|http error 403|error"
```

- **Всё в порядке:** есть строка `Using challenge solver ...`, нет `ERROR` — IP не заблокирован. Отправьте ту же ссылку боту и дождитесь видео.
- **Блокировка:** `Sign in to confirm you're not a bot` или `HTTP Error 403` — переходите к 3.2.
- `Failed to load player ... Read timed out` — сетевой сбой, а не блокировка: повторите тест через минуту.

Если бот уже работает, признаки блокировки видны и в его логах:

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml logs --since=30m bot worker \
  | grep -iE "not a bot|http error 403"
```

### 3.2. Подключение SOCKS5-прокси (≈1 минута)

Понадобится SOCKS5-прокси (лучше резидентный) с адресом, портом и,
при наличии, логином и паролем.

1. Добавьте строку в `.env` (подставьте свои данные):

   ```bash
   cd /opt/umd
   echo 'ALL_PROXY=socks5://user:password@proxy.example.com:1080' >> .env
   ```

   Спецсимволы в логине и пароле (`@`, `:`, `/`, `#`) кодируются в URL: `@` → `%40`, `:` → `%3A`. Чтобы DNS-запросы тоже шли через прокси, используйте схему `socks5h://`. Для HTTP-прокси вместо `ALL_PROXY` задайте `HTTP_PROXY` и `HTTPS_PROXY` (`http://user:password@host:port`).

2. Пересоздайте только `bot` и `worker` (PostgreSQL, Redis и Bot API сервер не перезапускаются):

   ```bash
   docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d bot worker
   ```

3. Повторите тест из 3.1. В выводе должна появиться строка `[debug] Proxy map: {'all': 'socks5://...'}`, а ошибки блокировки — исчезнуть.

Как это устроено и почему прокси получает и `bot`:

- `docker-compose.prod.yml` передаёт `HTTP_PROXY`, `HTTPS_PROXY`, `ALL_PROXY` и `NO_PROXY` в `worker` (скачивание) **и** в `bot`: превью-карточка тоже строится через yt-dlp, и при прокси только в `worker` превью остались бы заблокированными;
- через прокси идут только запросы yt-dlp к сайтам-источникам. HTTP-клиент aiogram эти переменные игнорирует, поэтому связь с Telegram (long polling и загрузка файлов на локальный Bot API сервер) остаётся прямой и не тратит трафик прокси;
- `NO_PROXY` по умолчанию исключает внутренние сервисы: `localhost,127.0.0.1,postgres,redis,telegram-bot-api`.

Отключить прокси: удалите строку `ALL_PROXY=...` из `.env` и снова
выполните `up -d bot worker`.

## Шаг 4. Защита диска и обслуживание

### 4.1. Очистка временных файлов локального Bot API (`cron`)

Встроенный disk guard UMD следит только за папкой загрузок yt-dlp
(`/tmp/umd-downloads` в `worker`, её же чистит cron-задача воркера).
Локальный `telegram-bot-api` держит свою копию каждого отправляемого
файла в `/tmp/telegram-bot-api` внутри контейнера, и её никто не
удаляет. Для режима `full` добавьте ежедневную очистку файлов старше
24 часов:

```bash
crontab -e
```

и вставьте строку (запуск каждый день в 04:20):

```cron
20 4 * * * cd /opt/umd && docker compose -f docker-compose.yml -f docker-compose.prod.yml exec -T telegram-bot-api find /tmp/telegram-bot-api -type f -mmin +1440 -delete >/dev/null 2>&1
```

Пользователь, в чей `crontab` добавлена строка, должен состоять в группе
`docker` (или используйте `sudo crontab -e`).

> Не чистите `/var/lib/telegram-bot-api`: там сессия бота на локальном
> сервере. Её удаление разлогинит бота.

Проверка вручную — сколько занимают временные файлы:

```bash
cd /opt/umd
docker compose -f docker-compose.yml -f docker-compose.prod.yml exec telegram-bot-api du -sh /tmp/telegram-bot-api
```

### 4.2. Шпаргалка

Все команды выполняются из `/opt/umd`.

**Обновление бота:**

```bash
cd /opt/umd
git pull
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build
docker image prune -f    # удалить старые безымянные образы после сборки
```

`migrate` применяет новые миграции до старта `bot` и `worker`; оба
обновляются вместе, как и должно быть.

**Свежий yt-dlp.** Версия yt-dlp зафиксирована в `uv.lock`, и образ
ставит ровно её: пересборка без изменений в репозитории yt-dlp **не
обновит**. Свежая версия приходит коммитом, обновляющим `uv.lock`
([deployment.md, раздел 9](deployment.md#9-updating-yt-dlp)); на
сервере после этого достаточно той же команды
`git pull && docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build`.
Текущая версия в контейнере:

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml exec worker yt-dlp --version
```

После обновления yt-dlp повторите тест из шага 3.1.

**Логи:**

```bash
# поток stdout обоих сервисов
docker compose -f docker-compose.yml -f docker-compose.prod.yml logs -f --tail=100 bot worker
# постоянные JSON-логи (переживают пересоздание контейнеров)
docker compose -f docker-compose.yml -f docker-compose.prod.yml exec worker tail -f /var/log/umd/worker.log
docker compose -f docker-compose.yml -f docker-compose.prod.yml exec bot tail -f /var/log/umd/bot.log
```

**Память и OOM:**

```bash
# потребление всех контейнеров сервера, включая ELFCATSALE HUB
docker stats --no-stream --format "table {{.Name}}\t{{.MemUsage}}\t{{.MemPerc}}\t{{.CPUPerc}}"
# был ли worker убит за превышение лимита
docker inspect -f 'OOMKilled={{.State.OOMKilled}} Restarts={{.RestartCount}}' umd-worker-1
sudo journalctl -k --since today | grep -i "out of memory"
```

Если `worker` регулярно упирается в 1536 МБ, не поднимайте лимит, а
оставьте `WORKER_MAX_JOBS=2` или снизьте до `1`.

**Диск:**

```bash
df -h /
docker system df
```

**Остановка и перезапуск:**

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml restart bot worker
docker compose -f docker-compose.yml -f docker-compose.prod.yml down
```

> Никогда не добавляйте `-v` к `down`: это удалит тома, включая базу
> данных. Команды вида `docker system prune --volumes` затрагивают и
> ELFCATSALE HUB — не используйте их на общем сервере.

**Короче команды (по желанию).** Чтобы не писать оба `-f`, добавьте в
`/opt/umd/.env` строку:

```dotenv
COMPOSE_FILE=docker-compose.yml:docker-compose.prod.yml
```

Compose читает её из `.env` в каталоге проекта, и тогда в `/opt/umd`
достаточно `docker compose up -d --build`, `docker compose ps` и т. д.
Полные команды выше продолжают работать.
