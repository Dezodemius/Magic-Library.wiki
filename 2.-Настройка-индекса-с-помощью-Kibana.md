# С чего начать?
Откройте Kibana в окне браузера перейдя по [ссылке](http://localhost:5601/app/kibana). Перейдите в пункт консоль разработчика *DevTools* в разделе **Managment**. Либо по [ссылке](http://localhost:5601/app/kibana#/dev_tools/console).

***

# Как создать индекс?
Чтобы создать индекс в ES нужно в консоли разработчика в Kibana ввести следующую команду:  

```
PUT my_index
```

В случае успешного выполнения в окне справа будет выведено сообщение, содержащее `"acknowledged" : true`.
После чего данные об созданном индексе можно получить следующим способом:  

```
GET my_index
```

В ответ вернётся информация о запрашиваемом индексе: маппинги, алиасы, настройки, и прочее.  
Создать индекс можно как с помощью PUT-запроса указав имя нового индекса, но оставив тело запроса пустым, так и сделав любой другой PUT запрос. Например, поместив в тело запроса маппинг будущего индекса, либо документ.
[Подробнее](https://www.elastic.co/guide/en/elasticsearch/reference/current/indices-create-index.html)

***

# Настройка маппинга

Маппинг индекса определяет структуру хранимых документов, поля, которые они могут содержать, их тип, и тд.  
На данный момент приложением поддерживает индексация сущности со следующими полями:

```
Book:
  int Id
  string Name
  Attachment Attachment
```
Здесь *Id* - идентификатор книги, *Name* - её имя, *Attachment* - вложение, оно имеет тип Attachment, который используется в плагине извлечения текстового слоя *ingest-attachment*. В отличие от Id и Name Attachment - сложный тип. Он тоже содержит свои свойства. Их можно как задать самому, так и оставить свойства по умолчанию. Но стоит заметить, что нельзя в типе Attachment объявлять свои поля. Оперировать можно только ограниченным количеством полей. Для нас важны следующие поля Attachment:

* *content*;
* *content_type*;
* *language*.  

Чтобы в индексе можно было обращаться с сущность с такими же полями нужно поместить в индекс следующий маппинг:  
```
PUT my_index
{
  "mappings": {
    "properties": {
      "attachment": {
        "properties": {
          "content": {
            "type": "text",
            "fields": {
              "keyword": {
                "type": "keyword",
                "ignore_above": 256
              }
            }
          },
          "content_length": {
            "type": "long"
          },
          "content_type": {
            "type": "text",
            "fields": {
              "keyword": {
                "type": "keyword",
                "ignore_above": 256
              }
            }
          },
          "date": {
            "type": "date"
          },
          "language": {
            "type": "text",
            "fields": {
              "keyword": {
                "type": "keyword",
                "ignore_above": 256
              }
            }
          },
          "title": {
            "type": "text",
            "fields": {
              "keyword": {
                "type": "keyword",
                "ignore_above": 256
              }
            }
          }
        }
      },
      "id": {
        "type": "long"
      },
      "name": {
        "type": "text",
        "fields": {
          "keyword": {
            "type": "keyword",
            "ignore_above": 256
          }
        }
      }
    }
  }
}
```

Если рассматривать подробно, то здесь есть несколько ключевых полей. 

```
"mappings": {
  "properties": {
    "attachment": {
      "properties": {
        "content": { ... },
        "content_length": { ... },
        "content_type": { ... },
        "date": { ... },
        "lanuage": { ... },
        "title": { ... }
      } 
    },
    "id": { ... },
    "name": { ... }
  }
} 
```

Легко видеть, что здесь указываются нужные поля документа. Так же для каждого их полей указывается его тип и дополнительные параметры с характерными особенностями указанного типа.  
[Подробнее](https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping.html)  

***

# Плагин Ingest Attachment

Для работы плагина *ingest* требуется настройка pipeline, которые укажет плагину из какого поля документа требуется извлечь текстовый слой. Происходит это за счёт создания обработчика вложений, за счёт которого и происходит извлечение текстового слоя.  

```
PUT _ingest/pipeline/attachment
{
  "description": "Field for processing file attachments",
  "processors": [
    {
      "attachment": {
        "target_field": "attachment",
        "field": "content"
      }
    }
  ]
}
```
Данный pipeline будет работать на всех индексах, существующих в данный момент в ES. Поле *description* содержит описание создаваемого обработчика. Далее указываются какие процессоры будут созданы, в данном случае это *attachment*, и указываются поле *field*, из которого будет извлекаться текстовый слой *target_field* куда будет записываться текст. Чтобы attachment работал корректно, при индексации документа нужно указывать строку в формате base64. Тогда поле *content* будет содержать в себе строку в формате base64, а **attachment.content** будет содержать читаемый текст.

> **Важно:** В данный момент механизм индексации в приложении *Library* отличается от такого механизма в Kibana, так как через объектную модель, используемую в приложении, при индексации документа (структура которого описана выше) текст в формате base64 передаётся непосредственно в поле **attachment.content**, который в дальнейшем обрабатывает полученный текст и записывает в это же поле. В таком случае у объекта *Book* остаётся всё тот же набор поле и поле content отсутствует. При индексации с помощью ingest-attachment через Kibana необходимо передать base64-строку в поле **content**. В этом случае всё отработает корректно.

После того, как плагин настроен, можно индексировать документы. Для этого нужно в параметрах запроса на индексацию указать тип используемого pipeline:

```
PUT my_idnex/_doc/1?pipeline=attachment
{
  "id": 1,
  "name": "book1",
  "content": "0JTQvtCx0YDRi9C5INC00LXQvdGM"
}
```

Если всё сделано верное, то отправив запрос на получение документа с Id равным 1 получим следующий ответ:

```
GET my_idnex/_doc/1
```
```
{
  "_index" : "my_idnex",
  "_type" : "_doc",
  "_id" : "1",
  "_version" : 1,
  "_seq_no" : 0,
  "_primary_term" : 1,
  "found" : true,
  "_source" : {
    "attachment" : {
      "content_type" : "text/plain; charset=UTF-8",
      "language" : "ru",
      "content" : "Добрый день",
      "content_length" : 12
    },
    "name" : "book1",
    "id" : 1,
    "content" : "0JTQvtCx0YDRi9C5INC00LXQvdGM"
  }
}
```

[Подробнее](https://www.elastic.co/guide/en/elasticsearch/plugins/master/using-ingest-attachment.html)
***