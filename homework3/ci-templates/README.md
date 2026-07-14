# ci-templates

## CI-Templates для backend и frontend приложений counter
Также включает логику обновления переменных окружения для деплой-репозитория и настройки reverse-proxy.

Через эти шаблоны можно:
- автоматически собирать и публиковать Docker-образы в Harbor;
- обновлять .env-файлы в деплой-репозитории counter-deploy для ВМ №2;
- управлять пайплайном по стадиям (build -> publish -> deploy);
- использовать общие правила и переменные для унификации проектов.

## Структура проекта

```
ci-templates/
├── jobs/
│   ├── dotenv_push.yml        # job для обновления .env-файлов в репозитории counter-deploy
│   ├── git_strategy.yml       # стратегии клонирования (shallow, full, none)
│   ├── kaniko.yml             # публикация Docker-образа в Harbor через Kaniko
│   ├── npm.yml                # сборка JavaScript с npm (frontend)
│   └── python.yml             # сборка Python проекта с Poetry (backend)
│
├── pipelines/
│   ├── nextjs.yml             # шаблон пайплайна для frontend
│   └── python.yml             # шаблон пайплайна для backend
│
├── rules/
│   └── main.yml               # условия запуска стадий и job'ов
│
├── variables/
│   ├── default.yml            # общий скрипт
│   ├── dotenv_vars.yml        # переменные для взаимодействия с counter-deploy
│   ├── harbor.yml             # переменные для Harbor
│   ├── main.yml               # основной файл, который подключает все остальные
│   ├── stages.yml             # стадии пайплайнов
│   └── vars.yml               # различные переменные,
│
└── README.md
```

## Описание задач

| Задача                                                  | Назначение                                                                     |
| ------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **`.job__dotenv_push`**                                 | Коммит обновлённых `.env` в репозиторий `deploy`, триггерящий деплой на ВМ-2.  |
| **`.job__shallow_clone`, `.job__no_clone`**             | Управление стратегией git-клонирования (для ускорение сборки).                 |
| **`.job__kaniko_publish_image`**                        | Публикация Docker-образа в Harbor с помощью Kaniko.                            |
| **`.job__npm_build`**                                   | Сборка frontend и экспорт артефактов в `dist/`.                                |
| **`.job__python_build`**                                | Сборка backend через `poetry` и подготовка дистрибутива (`dist/`).             |


## Как подключать
В корне проекта добавить файл `.gitlab-ci.yml`:

#### Backend (Python)
```yml
include:
  - project: itmo-1/group-2/shalanov/homework2/ci-templates
    file: pipelines/python.yml
```

#### Frontend (Next.js)
```yml
include:
  - project: itmo-1/group-2/shalanov/homework2/ci-templates
    file: pipelines/nextjs.yml
```

## Reverse-proxy

Развернут здесь: https://group-2-st-20-1.itmo.devops-teta.ru:10239

Подробнее в README соответствующего репозитория: https://git.devops-teta.ru/itmo-1/group-2/shalanov/homework2/counter-proxy

## Деплой

Каждое приложение после успешной сборки делает коммит в репозиторий counter-deploy, в котором уже запускается пайплайн для деплоя новой версии. Также в этом пайплайне есть ручная задача, которая позволяет откатить версию нужного приложения.

Подробнее в README: https://git.devops-teta.ru/itmo-1/group-2/shalanov/homework2/counter-deploy 

## Еще ссылки:

nginx-proxy: https://group-2-st-20-1.itmo.devops-teta.ru:10239/

Harbor: https://harbor.devops-teta.ru/harbor/projects/235/repositories

counter-backend-pipe: https://git.devops-teta.ru/itmo-1/group-2/shalanov/homework2/counter-backend/-/pipelines/29273

counter-frontend-pipe: https://git.devops-teta.ru/itmo-1/group-2/shalanov/homework2/counter-frontend/-/pipelines/29276

counter-deploy-pipe: https://git.devops-teta.ru/itmo-1/group-2/shalanov/homework2/counter-deploy/-/pipelines/29278
