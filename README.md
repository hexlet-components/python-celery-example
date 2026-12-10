<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=python-celery-example">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# Отчёты на Celery

[![CI](https://github.com/hexlet-components/python-celery-example/actions/workflows/main.yml/badge.svg)](https://github.com/hexlet-components/python-celery-example/actions/workflows/main.yml)
[![Check](https://github.com/hexlet-components/python-celery-example/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/python-celery-example/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=python-celery-example), образовательного проекта.

Здесь собраны примеры к курсу Хекслета о фоновых задачах на Celery. В первом примере скрипт отправляет номер заявки через Redis, а исполнитель получает сообщение и сохраняет отчёт. В каталоге _web_ ту же работу заказывает пользователь через форму Django. Остальные каталоги содержат версии сервиса к отдельным урокам курса.

## Подготовка

Для запуска понадобятся терминал macOS или Linux, [uv](https://docs.astral.sh/uv/getting-started/installation/) и Redis на стандартном порту 6379. Python 3.14 uv сам поставит по файлу _.python-version_.

Склонируйте репозиторий и установите зависимости.

```bash
git clone https://github.com/hexlet-components/python-celery-example.git
cd python-celery-example
uv sync
source .venv/bin/activate
```

Redis можно запустить на компьютере или в Docker, примеры работают с любым из двух способов.

### Redis на компьютере

Установите и запустите Redis по [инструкции](https://github.com/Hexlet/ru-instructions/blob/main/redis.md).

### Redis в Docker

Файл _compose.yaml_ описывает контейнер с Redis, который публикует порт 6379 только для вашего компьютера. Запустите его из каталога репозитория.

```bash
docker compose up -d --wait
```

Ключ `--wait` дожидается, пока Redis начнёт отвечать. Команда `docker compose stop` останавливает контейнер, а `docker compose down` удаляет его вместе с данными очередей.

### Проверка

При любом способе брокер отвечает `True` на проверку из окружения проекта.

```bash
python -c 'from redis import Redis; print(Redis().ping())'
```

Команда `uv sync` создаёт окружение в каталоге _.venv_ и ставит в него Celery, Django и pytest. После активации окружения команды `celery` и `python` из уроков работают без префикса `uv run`. В каждом новом терминале окружение активируется заново командой `source .venv/bin/activate` из каталога репозитория.

## Отчёт из скрипта

Запустите исполнитель в первом терминале.

```bash
celery -A tasks worker --loglevel=INFO --pool=solo
```

Во втором терминале откройте каталог репозитория, активируйте окружение и отправьте заявку.

```bash
source .venv/bin/activate
python send.py
```

Скрипт напечатает идентификатор задачи. Найдите его в первом терминале рядом с записью об успешном выполнении и откройте _reports/42.txt_. Перед переходом к веб-приложению остановите исполнитель сочетанием Ctrl+C.

## Заявка через Django

В первом терминале перейдите в каталог _web_, создайте таблицу заявок и запустите исполнитель Django.

```bash
cd web
python manage.py migrate
celery -A config worker --loglevel=INFO --pool=solo
```

Во втором терминале запустите веб-сервер.

```bash
cd web
python manage.py runserver
```

Откройте [форму заявки](http://127.0.0.1:8000/) и нажмите «Подготовить отчёт». Браузер покажет номер заявки в поле `request_id`. После выполнения задачи откройте файл с этим номером в _web/output/reports/_.

Остановите сервер и исполнитель сочетанием Ctrl+C в каждом терминале. Redis в Docker останавливается командой `docker compose stop`.

## Примеры к урокам

Каждый каталог содержит отдельную версию сервиса. Для опыта остановите исполнитель предыдущего урока, перейдите в нужный каталог в обоих терминалах и выполните команды из урока. Окружение из _.venv_ подходит всем каталогам, а Redis между темами останавливать не нужно.

| Каталог | Что проверить |
| --- | --- |
| [result-backend](lessons/result-backend/) | Прочитать состояние и путь к файлу по идентификатору задачи |
| [delivery-guarantees](lessons/delivery-guarantees/) | Сопоставить повторную доставку с уже созданным файлом |
| [retries](lessons/retries/) | Сравнить журналы двух заявок после временной ошибки источника |
| [routing](lessons/routing/) | Разделить подготовку отчёта и короткую проверку по разным очередям |
| [beat](lessons/beat/) | Добавить расписание к задаче обновления отчёта |
| [observability](lessons/observability/) | Найти расхождение между маршрутом и подпиской исполнителя |
| [testing](lessons/testing/) | Проверить функцию и прохождение задачи через очередь |
| [production](lessons/production/) | Проверить, какая версия исполнителя обработала каждую заявку |

## Проверка доставки

Для проверки нужен Docker. Скрипт _scripts/test.sh_ запускает в нём отдельный Redis на свободном порту и исполнитель Celery, поэтому учебный Redis ему не мешает. Запустите его из каталога репозитория в активированном окружении.

```bash
scripts/test.sh
```

Один тест сверяет текст отчёта, второй отправляет задачу через очередь и читает созданный файл. После прогона скрипт останавливает исполнитель и удаляет контейнер.

## Проверки и разработка

Инструменты разработки закреплены в _mise.toml_. После `mise install` команда `make setup` ставит зависимости и git-хуки. `make check` гоняет тот же набор проверок, что CI. В него входят ruff, ty, разметка, опечатки, ссылки, workflows и уязвимости зависимостей. `make test` запускает проверку доставки, `make fix` применяет автоисправления.

## Лицензия

MIT.
