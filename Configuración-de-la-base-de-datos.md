## Volver base de datos a Estado de fábrica

### Postgres, MariaDB, SQL Server o MySQL
Eliminar las tablas de la base de datos

### SQLite
La forma más facil es eliminando el archivo `db.sqlite3`. En caso que el archivo **no se deje eliminar**, elimine las tablas ejecutando el siguiente script en una CLI:
 ```SQL
PRAGMA writable_schema = 1;
DELETE FROM sqlite_master where type in ('table', 'index', 'trigger');
PRAGMA writable_schema = 0;
```

1. Correr las migraciones especificando el archivo de configuración
 ```
 $ python manage.py migrate --settings=SonidosLibres.settings.dev
 ```

1. Poblar la base de datos con los *fixtures* creados
 ```
$ python manage.py loaddata SonidosLibres/fixtures/init.json --settings=SonidosLibres.settings.dev
```

## Nueva base de datos
1. Crear las tablas de Django especificando el archivo de configuración que se seleccione. Dependiendo del archivo, puede que sea necesario agregar variables de entorno en el sistema operativo
 ```
 $ python manage.py migrate --settings=SonidosLibres.settings.dev
 ```

1. Crear Super usuario (Si está en Windows, no usar la terminal Git Bash)
 * Especificando manualmente el usuario, correo y contraseña
 ```
$ python manage.py createsuperuser
```

 * Especificando manualmente solo la contraseña
 ```
$ python manage.py createsuperuser --username admin --email admin@sonidoslibres.com --settings=SonidosLibres.settings.jorge
```

## Actualizar el modelo de la base de datos
1. Crear el archivo de migración
 ```
 $ python manage.py makemigrations AppName --settings=SonidosLibres.settings.jorge
 ```

1. Migrar la base de datos
 ```
 $ python manage.py migrate --settings=SonidosLibres.settings.jorge
 ```

## Crear un _fixture_ de una base de datos poblada
```
$ python manage.py dumpdata -e contenttypes -e admin -e auth.Permission --natural-foreign --indent=2 --settings=SonidosLibres.settings.jorge > SonidosLibres/fixtures/init.json
```

## Proveer información inicial para los modelos
1. Crear carpeta `fixtures` dentro de la aplicación, y crear un arhivo Json del modelo con la siguiente estructura:

 ```Json
 [
  {
    "model": "myapp.person",
    "pk": 1,
    "fields": {
      "first_name": "John",
      "last_name": "Lennon"
    }
  },
  {
    "model": "myapp.person",
    "pk": 2,
    "fields": {
      "first_name": "Paul",
      "last_name": "McCartney"
    }
  }
]
 ```

2. Ejecutar el archivo con el comando (No es necesario ubicarse en la carpeta donde se encuentra el archivo json):
```
$ python manage.py loaddata archivojson.json
```

## Referencias
- [Providing initial data for models](https://docs.djangoproject.com/en/1.10/howto/initial-data/) - Django
- [django-admin and manage.py | loaddata](https://docs.djangoproject.com/en/1.10/ref/django-admin/#django-admin-loaddata) - Django
- [How to create a fixture file](http://stackoverflow.com/questions/6153113/how-to-create-a-fixture-file) - Stack Overflow