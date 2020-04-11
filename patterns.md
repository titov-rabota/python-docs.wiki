## Композиция vs Наследование  
ECS https://habr.com/ru/post/438510/
  
  
## Паттерны  
https://refactoring.guru/design-patterns  
https://github.com/tylerlaberge/PyPattyrn/tree/master/pypattyrn    https://github.com/vinta/awesome-python/blob/master/README.md#algorithms-and-design-patterns 

  
## Чистая архитектура
https://habr.com/ru/company/exness/blog/494370/  
https://habr.com/ru/company/mobileup/blog/335382/  
**Правило пересечения границ**: границы пересекают pydantic модели, являющиеся по сути DTO;   
**Правило зависимостей**: слой бизнес-логики не зависит от других слоев;  
**Правило приоритета внутреннего слоя**: именно слой бизнес-логики определяет интерфейс (RoomStorage), по которому осуществляется взаимодействие бизнес-логики с внешним миром.  
  
Entities реализует бизнес модели, содержат бизнес-правила, независимые от приложения. И они не просто объекты с данными. Entities могут содержать ссылки на объекты с данными, но основное их назначение в том, чтобы реализовать методы бизнес-логики, которые могут использоваться в различных приложениях.  
Filter содержит данные фильтра  
Storage это интерфейс (port) хранилища сущностей  
MemoryStorage это адаптер (adapter) реализующий интерфейс Storage. Так мы определяем зависимости, и соединяем приложения с источником данных.  
UseCase содержит бизнес логику. В него передается Storage и Filter  
Django View вызывает метод UseCase и отдает результат пользователю  
![](https://habrastorage.org/getpro/habr/post_images/c32/3a9/769/c323a9769c90f4e28a17e1d5c05ab160.png)  
![](https://habrastorage.org/web/531/04c/89d/53104c89d9cf44a59c95e351b7485574.png)  
Событие пользователя идет в Presenter, тот передает в Use Case. Use Case делает запрос в Repository. Repository получает данные где-то, создает Entity, передает его в UseCase. Так Use Case получает все нужные ему Entity. Затем, применив их и свою логику, получает результат, который передает обратно в Presenter. А тот, в свою очередь, отображает результат в UI.