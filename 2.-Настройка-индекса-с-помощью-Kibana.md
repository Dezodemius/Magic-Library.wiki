# С чего начать?
Откройте Kibana в окне браузера перейдя по [ссылке](http://localhost:5601/app/kibana). Перейдите в пункт консоль разработчика *DevTools* в разделе **Managment**. Либо по [ссылке](http://localhost:5601/app/kibana#/dev_tools/console).

***

# Как создать индекс?
Чтобы создать индекс в ES нужно в консоли разработчика в Kibana ввести следующую команду:  

     PUT my_index

В случае успешного выполнения в окне справа будет выведено сообщение, содержащее `"acknowledged" : true`.
После чего данные об созданном индексе можно получить следующим способом:  

    GET my_index

[Подробнее](https://www.elastic.co/guide/en/elasticsearch/reference/current/indices-create-index.html)

***