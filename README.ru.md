# Grafana Stack Autodeployment

[English](README.md) | **Русский**

Готовый к промышленной эксплуатации стек мониторинга, сбора журналов и оповещений для **Ubuntu 24.04 LTS**. Разворачивается одним идемпотентным Bash-скриптом на Docker Compose.

**Traefik** — единственная служба, доступная из сети: он принимает HTTPS на порту 443 с самоподписанным сертификатом (на 5 лет) и проксирует запросы к **Grafana** (интерфейс) и **Loki** (защищённая точка приёма журналов `/loki/api/v1/push`). Prometheus, Alertmanager, Loki и экспортеры напрямую извне хоста недоступны. Любой дополнительный экспортер подключается без изменения скрипта.

Откройте [`grafana-stack-diagram.html`](grafana-stack-diagram.html) в браузере — там интерактивная схема компонентов, портов и потоков данных.

## Компоненты

| Компонент | Версия | Назначение |
|---|---|---|
| Traefik | 3.7.18 | Единая точка входа: HTTPS :443 → Grafana и приём журналов Loki, HTTP :80 → перенаправление на HTTPS |
| Grafana | 11.1.13 | Дашборды; источники метрик и журналов подключаются автоматически |
| Prometheus | 2.53.5 | Хранение метрик и вычисление правил оповещений |
| Loki | 3.1.1 | Централизованное хранение журналов и поиск по ним (схема TSDB) |
| Grafana Alloy | 1.21.2 | Сборщик журналов на клиентских хостах (journald, /var/log) |
| Alertmanager | 0.27.0 | Группировка, дедупликация и доставка оповещений в Telegram |
| Node Exporter | 1.8.2 | Метрики хостов (этот сервер и удалённые хосты) |
| Blackbox Exporter | 0.25.0 | Проверки доступности HTTP(S) и ICMP |
| Дополнительные экспортеры | любые | PostgreSQL, Redis, MySQL, Windows… — см. [Добавление экспортеров](#добавление-экспортеров) |

## Возможности

- **Одна команда** для установки, перенастройки и обновления; можно запускать повторно в любой момент.
- **Единая наблюдаемость** — метрики (Prometheus) и централизованные журналы (Loki) в Grafana сразу после установки.
- **Единая точка входа по HTTPS** — всё остальное доступно только на loopback или внутри сети Docker; каждое развёртывание заканчивается автоматической проверкой открытых портов.
- **Автоматический TLS** — самоподписанный сертификат на 5 лет, перевыпускается автоматически перед истечением или при смене имён хоста.
- **Проверка до применения** — конфигурации проверяются зафиксированными версиями `promtool`, `amtool`, `blackbox --config.check` и `docker compose config`; ошибочная конфигурация не попадает в работающие службы.
- **Перезагрузка без простоя** — перезагружаются (`SIGHUP`) или перезапускаются только службы, у которых изменилась конфигурация.
- **Защищённые контейнеры** — непривилегированные пользователи, корневые ФС только для чтения, сброшенные capabilities, `no-new-privileges`, лимиты ресурсов, ротация журналов.
- **Самомониторинг** — оповещения о неудачных перезагрузках конфигурации, недоставленных уведомлениях, доле ответов 5xx в Traefik и истечении сертификата.
- **Расширяемость** — экспортеры добавляются через compose override и файлы целей Prometheus.
- **Скрипт резервного копирования и восстановления** в комплекте.

## Архитектура

```
 Users ──HTTPS :443──► Traefik ──TLS──► Grafana ──► Prometheus ──► Alertmanager ──► Telegram
        (:80 → 301)       │                 │             │
                          │                 │             ├──► Node Exporter (this host, docker0)
                          │                 │             ├──► Node Exporter on remote hosts
                          │                 │             ├──► Blackbox Exporter ──► HTTP(S) / ICMP
                          │                 │             └──► extra exporters (*.yml)
                          │                 │
                          │                 └──► Loki ◄── scrape ── Prometheus
                          │                       ▲
 Alloy (remote) ──────────┴──/loki/api/v1/push────┘

 Exposed to the network:  Traefik :443, :80
 Loopback only:           Prometheus :9090, Alertmanager :9093, Blackbox :9115
 Docker network only:     Grafana, Loki, extra exporters
```

## Требования

- Ubuntu 24.04 LTS с правами root (другие дистрибутивы могут работать, но не тестировались).
- 2 vCPU, 4 ГБ RAM; диск под срок хранения Prometheus (≈ 1–2 байта на сэмпл).
- Свободные порты 80 и 443 (настраиваются).
- Доступ к Docker Hub или заранее загруженные образы (см. [Установка без интернета](#установка-без-интернета)).
- Docker и плагин Compose ≥ 2.20 — устанавливаются автоматически, если их нет.

## Быстрый старт

```bash
git clone https://github.com/V1p3rL0rd/grafana-stack-autodeployment.git
cd grafana-stack-autodeployment
sudo bash deploy-observability-stack.sh     # первый запуск создаёт /opt/observability/.env
sudo nano /opt/observability/.env           # задайте PUBLIC_HOST, цели, Telegram
sudo bash deploy-observability-stack.sh     # применить
```

Откройте `https://<PUBLIC_HOST>/` и войдите как `admin`. Сгенерированный пароль:

```bash
sudo grep '^GF_SECURITY_ADMIN_PASSWORD=' /opt/observability/.env
```

Браузер покажет предупреждение о сертификате, потому что он самоподписанный. Чтобы убрать его, добавьте `/opt/observability/traefik/certs/tls.crt` в доверенные сертификаты клиентов (например, через групповые политики или `update-ca-certificates`).

## Как проходит развёртывание

1. Проверяет предварительные условия, берёт блокировку от параллельных запусков, при необходимости устанавливает Docker.
2. При первом запуске создаёт `.env`; при следующих только добавляет недостающие ключи и никогда не меняет существующие значения.
3. Проверяет `.env` (адреса, имена хостов, порты).
4. Генерирует все конфигурационные файлы и TLS-сертификат (если его нет, он истекает в течение 30 дней или изменились имена хоста). Файлы пользователя никогда не перезаписываются.
5. Проверяет каждую сгенерированную конфигурацию зафиксированными версиями утилит и останавливается на первой ошибке.
6. Запускает стек через `docker compose up --wait` — запуск завершается ошибкой, если какая-либо служба нездорова.
7. Применяет изменения только там, где нужно: `SIGHUP` для Prometheus, Alertmanager и Blackbox; перезапуск для Grafana и Traefik; ничего, если ничего не изменилось.
8. Проверяет Grafana через Traefik с проверкой сертификата, перенаправление HTTP→HTTPS и связь Prometheus→Node Exporter, затем проверяет, что за пределы `127.0.0.1` открыт только Traefik.

## Настройка

Все параметры хранятся в `/opt/observability/.env` (права `0600`). Каждый ключ описан в [`env.example`](env.example).

| Переменная | По умолчанию | Описание |
|---|---|---|
| `PUBLIC_HOST` | IP хоста | Имя или IP, которое пользователи открывают в браузере; CN сертификата и URL Grafana |
| `TLS_EXTRA_SANS` | пусто | Дополнительные имена или IP для сертификата через запятую |
| `TRAEFIK_BIND_ADDR` | `0.0.0.0` | Адрес, на котором публикуется Traefik |
| `TRAEFIK_HTTPS_PORT` / `TRAEFIK_HTTP_PORT` | `443` / `80` | Публикуемые порты (HTTP только перенаправляет) |
| `HOST_IP` | определяется автоматически | Адрес сервера; включается в сертификат |
| `BIND_ADDR` | `127.0.0.1` | Адрес для Prometheus, Alertmanager и Blackbox |
| `NODE_EXPORTER_TARGETS` | этот хост | Опрашиваемые Node Exporter, `host:port` через запятую |
| `NODE_EXPORTER_LISTEN_ADDR` | шлюз docker0 | Адрес, на котором слушает локальный Node Exporter |
| `BLACKBOX_TARGETS` | примеры | URL HTTP(S) для проверки (самоподписанный TLS допускается) |
| `BLACKBOX_ICMP_TARGETS` | пусто | Хосты для ping; пусто — проверки ICMP отключены |
| `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_ID` | заглушки | Доставка оповещений; пока не заданы, оповещения отбрасываются |
| `ALERTMANAGER_EXTERNAL_URL` | `http://HOST_IP:9093` | Базовый URL для ссылок в оповещениях |
| `PROMETHEUS_RETENTION` | `30d` | Срок хранения метрик |
| `PROMETHEUS_RETENTION_SIZE` | `0` (выкл.) | Ограничение по размеру, например `40GB` |
| `LOKI_RETENTION` | `30d` | Срок хранения журналов в Loki |
| `GF_SECURITY_ADMIN_USER` / `_PASSWORD` | `admin` / случайный | Применяется при первом запуске Grafana |
| `TRAEFIK_MEM_LIMIT` / `TRAEFIK_CPUS` | `256m` / `1.0` | Лимиты ресурсов Traefik |

Значения, содержащие `$`, заключайте в одинарные кавычки — этот же файл читает Docker Compose.

## Безопасность

- **Доступность из сети.** В сеть публикуется только Traefik. Grafana и дополнительные экспортеры доступны только внутри сети Docker; Prometheus, Alertmanager и Blackbox — только на `127.0.0.1` (используйте `ssh -L 9090:127.0.0.1:9090 user@server`). Локальный Node Exporter слушает на шлюзе моста Docker, который не маршрутизируется из локальной сети. Порты, опубликованные Docker, обходят UFW, поэтому доступность определяется адресами привязки и контролируется проверкой после развёртывания.
- **Traefik.** Работает от непривилегированного пользователя с ФС только для чтения и без capabilities; использует только файловую конфигурацию и не обращается к сокету Docker; дашборд и API отключены; эндпоинты здоровья и метрик внутренние. TLS 1.2+; заголовки запросов не журналируются. HSTS намеренно отключён: с ним предупреждение о самоподписанном сертификате нельзя было бы обойти.
- **Сертификат.** RSA 4096, 1825 дней, только server-auth, SAN из `PUBLIC_HOST`, `HOST_IP`, `localhost` и `TLS_EXTRA_SANS`. Закрытый ключ `0400`. Предыдущие сертификаты архивируются в `traefik/certs/archive/`.
- **Трафик Traefik → Grafana** шифруется TLS с проверкой сертификата.
- **Секреты.** `.env` разбирается как данные и никогда не исполняется. Токен Telegram хранится в отдельном файле `0400` и не записывается в `alertmanager.yml`. Пароль администратора Grafana никогда не выводится.
- **Контейнеры.** Непривилегированные пользователи, `no-new-privileges`, ФС только для чтения и `cap_drop: ALL` для служб без состояния; Prometheus работает без lifecycle API; в Grafana отключены регистрация, телеметрия и проверка обновлений.

## Добавление экспортеров

Экспортеры добавляются в два места, принадлежащих пользователю, — скрипт развёртывания их никогда не перезаписывает. Готовые примеры — в [`examples/extra-exporters/`](examples/extra-exporters/).

**1. Запустите экспортер** — `/opt/observability/docker-compose.override.yml`

Скрипт автоматически подключает этот файл, проверяет его, ждёт прохождения проверок здоровья и включает его в проверку открытых портов. Подключайте службы к сети `monitoring` и не публикуйте порты.

```yaml
services:
  postgres-exporter:
    image: prometheuscommunity/postgres-exporter:v0.15.0
    user: "65534:65534"
    read_only: true
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    environment:
      DATA_SOURCE_NAME: "${POSTGRES_EXPORTER_DSN:?set it in .env}"
    networks: [monitoring]
    healthcheck:
      test: ["CMD", "wget", "-q", "-O", "/dev/null", "http://localhost:9187/"]
```

**2. Укажите Prometheus, что его нужно опрашивать** — `/opt/observability/prometheus/targets/<имя>.yml`

```yaml
- targets: ["postgres-exporter:9187"]   # service name, or host:port for a remote exporter
  labels:
    job: postgres-exporter
```

Файлы целей подхватываются в течение минуты без перезагрузки. Для экспортеров на других хостах нужен только шаг 2. После шага 1 запустите скрипт развёртывания один раз, чтобы запустить контейнер. `InstanceDown` автоматически охватывает каждую новую цель; оповещения для конкретных экспортеров добавляются в `prometheus/alert.rules.yml`.

## Оповещения

| Файл | Владелец | Правила |
|---|---|---|
| `prometheus/alert.rules.yml` | вы (создаётся один раз) | `InstanceDown`, `HighNodeCPU`, `HighNodeMemory`, `BlackboxProbeFailed` |
| `prometheus/rules/stack.rules.yml` | генерируется | `PrometheusConfigReloadFailed`, `PrometheusNotificationsFailing`, `AlertmanagerConfigReloadFailed`, `AlertmanagerNotificationsFailing`, `TraefikTLSCertificateExpiringSoon`, `TraefikHighServerErrorRate` |

Маршрутизация: `group_wait 30s`, `group_interval 5m`, `repeat_interval 4h`; критические оповещения подавляют соответствующие предупреждения. Применить изменённые правила без простоя:

```bash
cd /opt/observability
docker run --rm -v "$PWD/prometheus:/etc/prometheus:ro" --entrypoint promtool \
  prom/prometheus:v2.53.5 check config /etc/prometheus/prometheus.yml
docker compose kill -s SIGHUP prometheus
```

## Мониторинг удалённых хостов

Установите Node Exporter на каждый хост прилагаемым скриптом:

```bash
sudo ./install-node-exporter.sh --listen 10.0.0.15:9100 --allow-from 10.0.0.5/32
```

Скрипт проверяет контрольную сумму релиза и запускает экспортер от отдельного пользователя в защищённом юните systemd. Добавьте `10.0.0.15:9100` в `NODE_EXPORTER_TARGETS` и перезапустите скрипт развёртывания.

## Сбор журналов с Alloy

Установите Grafana Alloy на каждый клиентский хост, чтобы собирать `/var/log/*.log`, `auth.log` и `systemd-journal` и безопасно отправлять их в Loki по HTTPS:

```bash
sudo ./install-alloy.sh --loki-url https://<PUBLIC_HOST>/loki/api/v1/push
```

Скрипт:
- Проверяет контрольную сумму SHA256 релиза.
- Создаёт отдельного непривилегированного пользователя (`alloy`, группы `adm` и `systemd-journal`).
- Настраивает защищённый юнит systemd (`ProtectSystem=strict`, `NoNewPrivileges=yes`, `ProtectHome=yes`).
- При миграции автоматически отключает устаревший `promtail`.

Просмотр журналов в Grafana: откройте **Explore**, выберите источник данных **Loki** и выполните запрос `{host="<hostname>"}` или `{job="systemd-journal"}`.

## Резервное копирование и восстановление

```bash
sudo ./backup-observability.sh --dest /var/backups/observability --keep 14
sudo ./backup-observability.sh --restore /var/backups/observability/obs-<timestamp>
```

В резервную копию входят `/opt/observability` (конфигурация, секреты, сертификаты, правила, override и файлы целей, дашборды), база данных Grafana и активные silence в Alertmanager. Временные ряды Prometheus и Loki не включаются — если они нужны, используйте снимки на уровне хранилища (Veeam / Proxmox PBS). Для каждой копии считается контрольная сумма, она проверяется перед восстановлением.

```cron
30 2 * * * root /path/to/backup-observability.sh --keep 14 >> /var/log/observability-backup.log 2>&1
```

## Чек-лист перед вводом в эксплуатацию

- [ ] `PUBLIC_HOST` и `TLS_EXTRA_SANS` охватывают все имена, которые будут открывать пользователи
- [ ] Заданы реальные `NODE_EXPORTER_TARGETS`, `BLACKBOX_TARGETS`, токен и ID чата Telegram
- [ ] Тестовое оповещение: `docker exec alertmanager amtool alert add TestAlert severity=warning --alertmanager.url=http://localhost:9093`
- [ ] С другого хоста отвечают только порты 80/443: `nc -zv <host> 3000 9090 9093 9100 9115` должна завершиться ошибкой
- [ ] `PROMETHEUS_RETENTION_SIZE` меньше свободного места на диске
- [ ] Настроено ежедневное резервное копирование и проверено одно восстановление
- [ ] `.env`, `alert.rules.yml`, override и файлы целей хранятся в системе контроля версий или хранилище секретов

## Дашборды

Импортируйте в **Dashboards → New → Import** по ID:

| ID | Дашборд |
|---|---|
| 1860 | Node Exporter Full |
| 7587 | Prometheus Blackbox Exporter |
| 17346 | Traefik Official Standalone |

JSON-файлы, помещённые в `/opt/observability/grafana/dashboards/`, подключаются автоматически.

## Установка без интернета

```bash
# on a machine with internet access
docker save prom/prometheus:v2.53.5 prom/alertmanager:v0.27.0 prom/blackbox-exporter:v0.25.0 \
  prom/node-exporter:v1.8.2 grafana/loki:3.1.1 grafana/grafana:11.1.13 traefik:v3.7.18 | gzip > images.tar.gz
# on the target host
gunzip -c images.tar.gz | sudo docker load
```

Добавьте в тот же архив образы ваших дополнительных экспортеров.

## Эксплуатация

```bash
cd /opt/observability
docker compose ps                          # status and health
docker compose logs -f traefik             # access log (JSON)
docker compose logs -f loki                # log ingester logs
docker compose kill -s SIGHUP prometheus   # reload without downtime
docker compose down                        # stop; data volumes are kept
openssl x509 -in traefik/certs/tls.crt -noout -enddate -ext subjectAltName
```

## Устранение неполадок

| Симптом | Причина и решение |
|---|---|
| `502 Bad Gateway` в браузере | Traefik не может достучаться до Grafana или проверить её сертификат: `docker compose logs traefik grafana`. Заменённый `grafana/tls/grafana.crt` должен содержать `DNS:grafana` в SAN |
| Несовпадение имени в сертификате | Открытого имени нет в сертификате. Добавьте его в `PUBLIC_HOST` или `TLS_EXTRA_SANS` и перезапустите скрипт |
| Цель Node Exporter недоступна | При включённом UFW разрешите сети compose доступ к порту 9100: `docker network inspect observability_monitoring -f '{{(index .IPAM.Config 0).Subnet}}'`, затем `ufw allow from <подсеть> to <шлюз-docker0> port 9100 proto tcp` |
| Дополнительный экспортер недоступен | Служба должна быть в сети `monitoring`, а её имя должно совпадать с файлом целей; смотрите `docker compose logs prometheus` |
| Проверка открытых портов не прошла | Служба публикует порт за пределы `127.0.0.1` — уберите `ports:` или привяжите к `127.0.0.1` |
| `... is invalid:` при развёртывании | Валидатор показывает файл, строку и причину; работающие службы не затрагиваются |

## Ограничения

- Одноузловая схема без высокой доступности.
- Сертификат самоподписанный. Для доверенного сертификата замените `traefik/certs/tls.crt` и `tls.key` на выпущенные вашим УЦ (скрипт сохраняет его, пока совпадают имена хоста и срок не подходит к концу).
- Платформы Apple не доверяют импортированным серверным сертификатам со сроком больше 825 дней; для управляемых устройств Apple используйте сертификат от УЦ.

## Структура репозитория

```
deploy-observability-stack.sh   развёртывание, перенастройка, обновление
backup-observability.sh         резервное копирование и восстановление
install-node-exporter.sh        установщик Node Exporter для удалённых хостов
install-alloy.sh                установщик Grafana Alloy (отправка журналов) для удалённых хостов
env.example                     описание параметров
examples/extra-exporters/       примеры compose override и файлов целей
grafana-stack-diagram.html      интерактивная схема архитектуры
```

Структура на сервере после развёртывания:

```
/opt/observability/
├── .env                              параметры и секреты (0600)
├── docker-compose.yml                генерируется
├── docker-compose.override.yml       ваш: дополнительные экспортеры (необязательно)
├── prometheus/
│   ├── prometheus.yml                генерируется
│   ├── alert.rules.yml               ваш
│   ├── rules/stack.rules.yml         генерируется
│   └── targets/*.yml                 ваши: дополнительные цели опроса
├── alertmanager/                     генерируемая конфигурация, токен Telegram (0400)
├── blackbox/blackbox.yml             генерируется
├── loki/loki-config.yml              генерируется
├── grafana/                          provisioning, дашборды, внутренний TLS
└── traefik/                          статическая и динамическая конфигурация, сертификат
```

## Лицензия

MIT — см. [LICENSE](LICENSE).
