## Возможности
Сборщик располагается в папке _build_ и позволяет получить готовое приложение с необходимым набором плагинов и модулей, предоставляя интерфейс для кастомизации сборки через CLI/grunt, минификации, проверки кода на соответствие требованиям.

## Конфигурация
* _config.js_ – Описание путей/настроек для скрипта
* _deps.js_ – Список зависимостей для модулей (Leaflet и DG)
* _hintrc.js_ – Настройки проверки JSHint

## Проверка исходного кода с помощью JSHint
```bash
grunt lint
```

В случае ошибки показывает путь к файлу, номер строки, колонки и сообщение, например:

```bash
./src/ProjectDetector/src/ProjectDetector.js  line 13 col 23	 Missing space after ':'.
./src/ProjectDetector/src/ProjectDetector.js  line 17 col 13	 Missing space after ':'.
./src/ProjectDetector/src/ProjectDetector.js  line 18 col 13	 Missing space after ':'.
```

[JSHint]: http://jshint.com/docs/

## Сборка

#### Базовая команда, результатом которой будет максимально полная сборка API:

```bash
grunt build
```

Результат (файлы игнорируются git):

* _dist/dg-map-custom-src.js_ (исходный код)
* _dist/dg-map-custom.js_ (минимизированный код)


#### Cборка кастомного варианта API с указанием имён необходимых модулей:

```bash
grunt build -m Module1,Module2,Module3
```
где _Module1,Module2,Module3_ - имена модулей API. 

Пример:

```bash
grunt build -m Core,TileLayer,JSONP
```


#### Cборка кастомного варианта API по заранее описаным пакетами:

```bash
grunt build -p build_name
```

где _build_name_ - имя сборки. Доступные пакеты: _base, standard, full, online_.
Описание пакетов находится в файле _build/packs.js_.

Пример:

```bash
grunt build -p base
```

Результат (файлы игнорируются git):

* _dist/dg-map-custom-src.js_ (исходный код)
* _dist/dg-map-custom.js_ (минимизированный код)

#### Для обновления полных публичных сборок (которые доступны в папке dist) выполните следующие команды:

```bash
grunt build -p public
```

Результат (файлы находятся в индексе git):

* _dist/dg-map-src.js_ (исходный код)
* _dist/dg-map.js_ (минимизированный код)

##### Описание вывода в консоль

При выполнении сборки весь процесс сопровождается выводом сообщений к консоль.

Пример:

```bash
Build modules:
  * Core
  * EPSG3395
  * TileLayer
  * TileLayerWMS
  * TileLayerCanvas
  * ImageOverlay
  * Marker
  * DivIcon
  * Popup
  * LayerGroup
  * FeatureGroup
  * Path
  * PathVML
  + Polyline (deps of PathCanvas)
  + Polygon (deps of PathCanvas)
  + Circle (deps of PathCanvas)
  * PathCanvas
  * MultiPoly
  * Rectangle
  * CircleMarker
  * VectorsCanvas
  * GeoJSON
  * MapDrag
  * MouseZoom
  + AnimationPan (deps of AnimationZoom)
  + AnimationZoom (deps of TouchZoom)
  * TouchZoom
  * BoxZoom
  * Keyboard
  * MarkerDrag
  * ControlZoom
  * ControlAttrib
  * ControlScale
  * ControlLayers
  * AnimationTimer
  * Geolocation
  + DGDivIcon (deps of DGCore)
  * DGCore
  * DGLayer
  * JSONP
  * ProjectDetector
  * Localization


Concatenating JS in 42 modules...

Concatenating CSS in 2 modules...

Compressing JS...

   Uncompressed size: 208.0 KB
   Compressed size:   116.6 KB

Compressing CSS...

   Uncompressed size: 15.4 KB
   Compressed size:   12.2 KB

Build successfully completed!
```

## Запуск веб-сервиса для раздачи собранного АПИ
### Запуск

```bash
node app
```

Результат:

```bash
Load source files successfully completed
Maps API 2.0 server listening on port 3000
```

После запуска приложение доступно по локальному адресу:
    
[http://127.0.0.1:3000/](http://127.0.0.1:3000/)

Конфигурация веб-сервиса описывается в файле [config.main.json](https://github.com/yarikos/DG.MapsAPI/blob/master/config.main.json), в котором заданы настройки по умолчанию, для переопределения параметров по умолчанию необходимо создать аналогичный файл config.local.json и переопределить нужные параметры, например:

    {
        "BASE_URL": "http://maps.api.2gis.local/2.0"
    }