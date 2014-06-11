## Возможности
Полная сборка приложения осуществляется с помощью ```gulp build```. Команда принимает параметры, которые позволяют получить готовое приложение с необходимым набором плагинов.

## Конфигурация
* _build/deps.js_ – список зависимостей модулей
* _.jshintrc_ – настройки JSHint

## Проверка исходного кода с помощью JSHint
```bash
gulp lint
```

В случае ошибки отображается путь к файлу, номер строки, колонки и сообщение, например:

```bash
/home/dlutsik/projects/mapsapi-folder/src/DGGeoclicker/src/Controller.js
  line 12  col 21  Expected ':' and instead saw '/'.

✖ 1 problem
```

[JSHint]: http://jshint.com/docs/

## Сборка

#### Базовая команда, результатом которой будет полная сборка API:

```bash
gulp build
```

Результат (файлы игнорируются git):

* _public/js/script.js_ (исходный js код)
* _public/js/script.min.js_ (минимизированный js код)
* _public/css/styles.css_ (исходный css код без хаков для IE8)
* _public/css/styles.full.css_ (исходный css код c хаками для IE8)
* _public/css/styles.ie.css_ (исходный css код хаков для IE8)
* _public/css/styles.min.css_ (минимизированный css код без хаков для IE8)
* _public/css/styles.full.min.css_ (минимизированный css код c хаками для IE8)
* _public/css/styles.ie.min.css_ (минимизированный css код хаков для IE8)


#### Cборка API с указанием необходимых модулей:

```bash
gulp build --pkg=Module1,Module2,Module3
```
где _Module1,Module2,Module3_ - названия модулей API. 

Например:

```bash
gulp build --pkg=DGGeoclicker,DGLocation
```

#### Cборка API по заранее описанным пакетами:

```bash
gulp build --pkg=package_name
```

где _package_name_ - имя пакета. Список и описание доступных пакетов находится в файле _[build/packs.js](https://github.com/2gis/maps-api-2.0/blob/master/build/packs.js)_.

Пример:

```bash
gulp build --pkg=basic
```

#### Cборка API с кастомной темой:

```bash
gulp build --skin=skin_name
```

при разработке плагина можно создать любую новую тему для него, если запрашиваемая тема не будет найдена, для плагина применится дефолтная 'light'. В базовой поставке доступны 2 темы 'light' и 'dark'. Чтобы сделать сборку исходников с темной темой, нужно передать параметр skin:

```bash
gulp build --skin=dark
```

#### Виды представления графики в сборке API:

```bash
gulp build --sprite=false/true
```

По умолчанию мы собираем style.css с svg иконками закодированными в base64, а style.full.css с иконками объединенными в спрайт. Можно принудительно задать способ представления графики параметром sprite.


## Запуск веб-сервиса раздачи API
### Запуск

```bash
node app
```

Пример вывода в консоль:

```bash
Maps API 2.0 server will run in 4 threads. Spawning the new processes...
PID #15372 started!
PID #15374 started!
PID #15375 started!
PID #15377 started!
Maps API 2.0 server listening on 3000
```

После запуска приложение доступно по адресу:
    
[http://127.0.0.1:3000/2.0](http://127.0.0.1:3000/2.0)

Конфигурация веб-сервиса описывается в файле [config.main.json](https://github.com/yarikos/DG.MapsAPI/blob/master/config.main.json), в котором заданы настройки по умолчанию, для переопределения параметров по умолчанию необходимо создать аналогичный файл config.local.json и переопределить нужные параметры, например:

    {
        "DEFAULT_LANG": "en"
    }