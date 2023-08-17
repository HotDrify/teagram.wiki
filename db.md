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

## set
функция для редактирования данных
> _db.set(name: str, key: KT, value: VT)
```python
from .. import database
_db = database.Database
_db.set("name", "key", "value")
```