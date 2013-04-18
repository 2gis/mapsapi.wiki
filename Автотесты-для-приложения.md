## Структура файлов с тестами

Тесты находятся в папке _/test_:
* _/jasmine_ – Папка с фреймворком
* _karma.conf.js_ – Конфигурационный файл Karma
* _run.html_ – Файл, запускающий тесты
* _test.js_ – Файл с тестами

## Запуск тестов

Собирается свежий билд API (dist/dg-map-custom.js) и запускается веб-сервер для тестирования JSONP модуля на 3005 порту.

Запуск тестов происходит с помощью Karma.

##### Запуск unit тестов в PhantomJS (по-умолчанию)

```bash
grunt test
```

##### Запуск unit тестов в нативных браузерах текущей операционной системы

```bash
grunt test --ff --chrome
```

Доступны следующие браузеры:

    (default)   PhantomJS
    --chrome    Chrome
    --ff        Firefox
    --opera     Opera
    --safari    Safari
    --ie        IE (only Windows)