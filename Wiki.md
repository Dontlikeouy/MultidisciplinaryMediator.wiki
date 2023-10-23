# **Кнопки**
## **Кнопки на главной странице**
Данные кнопки становятся доступны только при выборе одной из вкладок.

### Кнопка «обновить»
Обновляет выбранную вкладку.

![](https://github.com/Dontlikeouy/MultidisciplinaryMediator/blob/1f4cbccd90c4c3408056b9d93f3b6416db68f64a/Images/update.svg)

### Кнопка «настройки»
Открывает отдельное окно для настройки действий/модулей выбранной базы данных.

![](https://github.com/Dontlikeouy/MultidisciplinaryMediator/blob/1f4cbccd90c4c3408056b9d93f3b6416db68f64a/Images/settings.svg)

## **Кнопки на странице «настройки»**
Данные кнопки становятся доступны при переходе в отдельном окно «настройки».

### Кнопка «следующая страница»
Если пользователь достиг максимальной страницы, то добавляется новый модуль. После счётчик обновляет максимальное количество модулей и пользователя перемещает на новую страницу.
Если нет, то пользователя перемещает на следующую страницу. После счётчик обновляет номер текущей страницы, переместив его на одну позицию вперед. 
Типы модулей:
* Запрос — выполняется при загрузке страницы
* Событие — выполняется при нажатии на выпадающий список или кнопку

![](https://github.com/Dontlikeouy/MultidisciplinaryMediator/blob/1f4cbccd90c4c3408056b9d93f3b6416db68f64a/Images/forward.svg)

### Кнопка «предыдущая страница»
Перемещает пользователя на предыдущий модуль. После счётчик обновляет номер текущей страницы, переместив его на одну позицию назад. Если пользователь достиг минимальной страницы, то кнопка становится неактивной.

![](https://github.com/Dontlikeouy/MultidisciplinaryMediator/blob/1f4cbccd90c4c3408056b9d93f3b6416db68f64a/Images/back.svg)

### Кнопка «удалить модуль»
Удаляет без возможности восстановления текущий модуль. После счёт обновляет максимальное количество модулей, переместив его на одну позицию назад.

![](https://github.com/Dontlikeouy/MultidisciplinaryMediator/blob/1f4cbccd90c4c3408056b9d93f3b6416db68f64a/Images/delete_module.svg)

### Кнопка «вниз»
Меняет местами текущий и предыдущий модуль. После счётчик обновляет номер текущей страницы, переместив его на одну позицию назад.

![](https://github.com/Dontlikeouy/MultidisciplinaryMediator/blob/1f4cbccd90c4c3408056b9d93f3b6416db68f64a/Images/down.svg)

-- Пример --

До:
 1) Событие
 2) Запрос (текущая)

После:
 1) Запрос (текущая)
 2) Событие

### Кнопка «вверх»
Меняет местами текущий и следующий модуль. После счётчик обновляет номер текущей страницы, переместив его на одну позицию вперед.

![](https://github.com/Dontlikeouy/MultidisciplinaryMediator/blob/1f4cbccd90c4c3408056b9d93f3b6416db68f64a/Images/up.svg)

-- Пример --

До:
 1) Событие (текущая)
 2) Запрос

После:
 1) Запрос
 2) Событие (текущая)

### Кнопка «добавить набор действий»
Добавляет набор действий в модуль через вплывающие окно.
Типы:
– выбрать столбцы из таблицы;
– расшифровать значения столбцов из предыдущего запроса;
– вывести значения столбца(ов) из предыдущего запроса.

![](https://github.com/Dontlikeouy/MultidisciplinaryMediator/blob/1f4cbccd90c4c3408056b9d93f3b6416db68f64a/Images/add.svg)

### Кнопка «сохранить»
Сохраняет все изменения.

![](https://github.com/Dontlikeouy/MultidisciplinaryMediator/blob/1f4cbccd90c4c3408056b9d93f3b6416db68f64a/Images/save.svg)

### Кнопка «закрыть настройки»
Закрывает окно настройки.

![](https://github.com/Dontlikeouy/MultidisciplinaryMediator/blob/1f4cbccd90c4c3408056b9d93f3b6416db68f64a/Images/close.svg)

## **Кнопки располагающееся в «действие»**

![](https://github.com/Dontlikeouy/MultidisciplinaryMediator/blob/112abdb14da2ea057a2418c578b7340eb43e1f8d/Images/page/actions.jpg)

### Кнопка «добавить действие в модуль»
Добавляет действие в набор действий через всплывающие окно.

![](https://github.com/Dontlikeouy/MultidisciplinaryMediator/blob/1f4cbccd90c4c3408056b9d93f3b6416db68f64a/Images/add.svg)

### Кнопка «удалить действие»
Удаляет последний действие в набор действий. 

![](https://github.com/Dontlikeouy/MultidisciplinaryMediator/blob/112abdb14da2ea057a2418c578b7340eb43e1f8d/Images/delete_action.svg)

### Кнопка «закрыть»
Если соблюдается структура внутри модуля, то удаляет/закрывает набор действие.

![](https://github.com/Dontlikeouy/MultidisciplinaryMediator/blob/1f4cbccd90c4c3408056b9d93f3b6416db68f64a/Images/close.svg)

## **Кнопки на странице «настройка подключения к базе данных»**




