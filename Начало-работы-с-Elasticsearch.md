# Как установить?

Требуемая версия Elasticsearch: [скачать версию 7.8.0 для Windows](https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.8.0-windows-x86_64.zip)  
Требуемая версия Kibana: [скачать версию 7.8.0 для Windows](https://artifacts.elastic.co/downloads/kibana/kibana-7.8.0-windows-x86_64.zip)  
Для каждого из инструментов скачать и распаковать архив.  

> **Важно:** архив с ES нужно распаковать на тот диск, на котором планируется проводить работы. Сам ES не устанавливается в системе, и работает из той папки, в которую был распакован архив. Kibana можно установить куда угодно.  

[Подробнее](https://www.elastic.co/guide/en/elasticsearch/reference/7.x/setup.html) 

***

# Как запустить?
### Elasticsearch  
1. Запуск в консоли: нужно запустить `./<путь к ES>/elasticsearch-7.8.0/bin/elasticsearch.bat`. Откроется окно консоли, в котором будут отображаться логи работы поисковой системы.  
1. Запуск сервиса: с  помощью командной строки открыть папку `<путь к ES>/elasticsearch-7.8.0/bin/` и написать команду `./elasticsearch-service.bat install` - это установит сервис ES в систему. Чтобы запустить/остановить сервис: `./elasticsearch-service.bat start|stop`.  

После запуска по умолчанию  сервис будет доступен по адресу [http://localhost:9200](http://localhost:9200). Корректно работающий ES при переходе по указанному адресу должен вывести в браузере что-то подобное:  

    {
      "name" : "DEZODEMIUS-COMP",
      "cluster_name" : "elasticsearch",
      "cluster_uuid" : "H5-K0OurTAySFcj4bTOvcw",
      "version" : {
        "number" : "7.8.0",
        "build_flavor" : "default",
        "build_type" : "zip",
        "build_hash" : "757314695644ea9a1dc2fecd26d1a43856725e65",
        "build_date" : "2020-06-14T19:35:50.234439Z",
        "build_snapshot" : false,
        "lucene_version" : "8.5.1",
        "minimum_wire_compatibility_version" : "6.8.0",
        "minimum_index_compatibility_version" : "6.0.0-beta1"
      },
      "tagline" : "You Know, for Search"
    }

> **Важно:** работающий ES как сервис может съесть много оперативной памяти и грузить процессор. Не забывайте выключать его, когда он не нужен.  
> **Важно:** после старта сервиса или запуска `elasticsearch.bat` может пройти какое-то время прежде чем ES поднимет все свои внутренние сервисы и начнёт работу.

### Kibana
Kibana работает только из консоли. Запуск аналогичен запуску ES в консольном режиме. Нужно запустить bat-файл `./<путь к Kibana>/kibana-7.8.0/bin/kibana.bat`. Откроется окно консоли, в котором будет писаться лог работы инструмента.

> **Важно:** Kibana не может работать без запущенного Elasticsearch. 

После запуска по умолчанию инструмент будет доступен по адресу [http://localhost:5601/app/kibana](http://localhost:5601/app/kibana)

***

# Как установить плагины?

Установка плагинов производится через запуск `.\bin/elasticsearch-plugin.bat install <имя плагина>`. Таким образом будет выполняться загрузка плагина из интернета. Для установки плагина из архива на жёстком диске нужно выполнить `./bin/elasticsearch-plugin.bat install file:<путь к файлу>`. Все установленные плагины можно найти в папке `/plugins` в папке с Elasticsearch. Так же есть возможность распаковать архив с плагином непосредственно в папку `/plugins`, после чего перезапустить ES.  
[Подробнее](https://www.elastic.co/guide/en/elasticsearch/plugins/7.10/installation.html).

Получить архивы используемых плагинов можно по [ссылке](https://drive.google.com/drive/folders/1cRshqW3HuHD_5j4SH6IrbZxunt-WlKC8?usp=sharing).

В данный момент используются плагин русской морфологии *analysis-morphology-7.8.0* и плагин для извлечения вложений файлов *ingest-attachment*. Плагин ingest-attachment можно установить без дополнительного скачивания архива, а выполнив в командной строке `./bin/elasticsearch-plugin.bat install ingest-attachment`.  
[Подробнее](https://www.elastic.co/guide/en/elasticsearch/plugins/master/ingest-attachment.html)

***
