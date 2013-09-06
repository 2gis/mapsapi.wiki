## Возможности
Утилита для сборки располагается в папке _build_ и позволяет получить готовое приложение с необходимым набором плагинов. Помимо сборки с помощью CLI/grunt осуществляется минификация и проверка кода на соответствие соглашениям.

## Конфигурация
* _config.js_ – описание путей/настроек для утилиты
* _deps.js_ – список зависимостей модулей
* _hintrc.js_ – настройки JSHint

## Проверка исходного кода с помощью JSHint
```bash
grunt lint
```

В случае ошибки отображается путь к файлу, номер строки, колонки и сообщение, например:

```bash
./src/ProjectDetector/src/ProjectDetector.js  line 13 col 23	 Missing space after ':'.
./src/ProjectDetector/src/ProjectDetector.js  line 17 col 13	 Missing space after ':'.
./src/ProjectDetector/src/ProjectDetector.js  line 18 col 13	 Missing space after ':'.
```

[JSHint]: http://jshint.com/docs/

## Сборка

#### Базовая команда, результатом которой будет полная сборка API:

```bash
grunt build
```

Результат (файлы игнорируются git):

* _public/js/dg-map-custom-src.js_ (исходный js код)
* _public/js/dg-map-custom.js_ (минимизированный js код)
* _public/css/dg-map-custom-src.css_ (исходный css код без хаков для IE8)
* _public/css/dg-map-custom-src-full.css_ (исходный css код c хаками для IE8)
* _public/css/dg-map-custom-src-ie.css_ (исходный css код хаков для IE8)
* _public/css/dg-map-custom.css_ (минимизированный css код без хаков для IE8)
* _public/css/dg-map-custom-full.css_ (минимизированный css код c хаками для IE8)
* _public/css/dg-map-custom-ie.css_ (минимизированный css код хаков для IE8)


#### Cборка API с указанием необходимых модулей:

```bash
grunt build -m Module1,Module2,Module3
```
где _Module1,Module2,Module3_ - названия модулей API. 

Например:

```bash
grunt build -m DGFullscreen,DGJSONP
```

#### Cборка API по заранее описанным пакетами:

```bash
grunt build -p package_name
```

где _package_name_ - имя пакета. Список и описание доступных пакетов находится в файле _[build/packs.js](https://github.com/2gis/maps-api-2.0/blob/master/build/packs.js)_.

Пример:

```bash
grunt build -p standard
```

#### Полная публичная сборка:

```bash
grunt build -p public
```

Результат (файлы хранятся в git):

* _public/js/dg-map-src.js_ (исходный js код)
* _public/js/dg-map.js_ (минимизированный js код)
* _public/css/dg-map-src.css_ (исходный css код без хаков для IE8)
* _public/css/dg-map-src-full.css_ (исходный css код c хаками для IE8)
* _public/css/dg-map-src-ie.css_ (исходный css код хаков для IE8)
* _public/css/dg-map.css_ (минимизированный css код без хаков для IE8)
* _public/css/dg-map-full.css_ (минимизированный css код c хаками для IE8)
* _public/css/dg-map-ie.css_ (минимизированный css код хаков для IE8)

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

## Запуск веб-сервиса раздачи API
### Запуск

```bash
node app
```

Результат:

```bash
Load source files successfully completed
Maps API 2.0 server listening on port 3000
```

После запуска приложение доступно по адресу:
    
[http://127.0.0.1:3000/](http://127.0.0.1:3000/)

Конфигурация веб-сервиса описывается в файле [config.main.json](https://github.com/yarikos/DG.MapsAPI/blob/master/config.main.json), в котором заданы настройки по умолчанию, для переопределения параметров по умолчанию необходимо создать аналогичный файл config.local.json и переопределить нужные параметры, например:

    {
        "BASE_URL": "http://maps.api.2gis.local/2.0"
    }