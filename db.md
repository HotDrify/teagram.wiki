работа с базой данных teagram

# database.db
метод для работы с базой данных.
```python
from .. import database
_db = database.Database # выводит JSON
```
## get
функция для получения данных с базы данных
> _db.get(name: str, key: KT, default: VT = None)

```python
from .. import database
_db = database.Database
_db.get("NAME", "KEY", None)
```
## save_data
функция для сохранения базы данных в чат.
> _db.save_data()
```python
from .. import database
_db = database.Database
_db.save_data()
```

## get_data
функция для получения данных по id сообщения.
> _db.get_data(message_id: int)
```python
from .. import database
_db = database.Database
_db.get_data(123)
```

## set
функция для редактирования данных
> _db.set(name: str, key: KT, value: VT)
```python
from .. import database
_db = database.Database
_db.set("name", "key", "value")
```