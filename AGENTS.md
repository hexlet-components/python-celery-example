# AGENTS.md

Репозиторий создан по шаблону `hexlet-components/component-template`. Шаблон ставит общий слой проверок из [dev-quality-gates](https://github.com/mokevnin/dev-quality-gates): mise, hk, commitlint, rumdl, typos, lychee, jactionlint и betterleaks. Стек здесь Python с uv, ruff и ty.

## Код повторяет уроки курса

Репозиторий служит примером к курсу о Celery (`courses/ru/python_celery_course` в hexlet-exercise-kit). Урок о первом приложении клонирует его и ставит зависимости через `uv sync`, урок о веб-интеграции запускает каталог `web/`, а `spec.yml` тематических уроков ссылаются на каталоги `lessons/<тема>/`. Код в этих каталогах уроки цитируют почти дословно, поэтому правка кода, переименование каталога или смена команды запуска идут в паре с курсом.

## Каждый каталог запускается из своей папки

Корень, `web/` и каждый `lessons/<тема>/` держат свой `tasks.py` и запускаются командой `celery -A tasks:app` из своего каталога. Общий прогон ty резолвил бы `import tasks` в файл из корня, поэтому шаг `ty` в `hk.pkl` проверяет каталоги по отдельности. В `web/` у ty отключено правило `missing-attribute`, потому что менеджер `objects` Django добавляет модели при создании класса и без плагина ty его не видит.

## Тест идёт через настоящую очередь

`mise run test` вызывает `scripts/test.sh`. Скрипт поднимает Redis в Docker на свободном порту, запускает исполнитель из `lessons/testing/` и гоняет pytest. Без Docker тест не запускается, на раннере GitHub он есть.
