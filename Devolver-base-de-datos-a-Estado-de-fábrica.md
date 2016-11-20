## Eliminar las tablas
### Postgres, MariaDB, SQL Server o MySQL
Eliminar las tablas de la base de datos

### SQLite
La forma más facil es destruir la base de datos eliminamndo el archivo `db.sqlite3`. En caso que el archivo **no se deje eliminar**, elimine solo las tablas ejecutando el siguiente script en una CLI:
 ```SQL
PRAGMA writable_schema = 1;
DELETE FROM sqlite_master where type in ('table', 'index', 'trigger');
PRAGMA writable_schema = 0;
```

## Ejecución de Migraciones
1. Correr las migraciones especificando el archivo de configuración
 ```
 $ python manage.py migrate --settings=SonidosLibres.settings.dev
 ```

1. Poblar la base de datos con los *fixtures* creados
 ```
$ python manage.py loaddata SonidosLibres/fixtures/init.json --settings=SonidosLibres.settings.dev
```