## Nueva base de datos
1. Agregar el complemento de Postgres a Heroku 
 ```
$ heroku addons:add heroku-postgresql
```

1. Ejecutar las migraciones
 ```
$ heroku run python manage.py migrate
```

1. Ingresar la información
**A través de un *fixture***
```
$ heroku run python manage.py loaddata SonidosLibres/fixtures/init.json
```

**Desde cero**
Crear Super usuario
 * Especificando manualmente el usuario, correo y contraseña
 ```
$ heroku run python manage.py createsuperuser
```

 * Especificando manualmente solo la contraseña
 ```
$ heroku run python manage.py createsuperuser --username admin --email admin@borderlandsoft.com
```

## Base de datos existente
Como el archivo de migración se subió del repositorio, solo es necesario el comando `migrate`
```
$ heroku run python manage.py migrate
```

### Problemas con las migraciones
En caso de presentarse problemas, se puede eliminar y volver a crear la base de datos

#### Método 1
```
$ heroku pg:reset DATABASE --confirm
$ heroku run python manage.py migrate --fake SonidosLibres zero
$ heroku run python manage.py migrate
```

#### Método 2
Si el Método 1 no funcionó, intente lo siguiente:

1. Ingrese a [Heroku](www.heroku.com), inicie sesión y seleccione su aplicación
1. En la pestaña ***Overview***, sección *Installed add-ons*, haga clic en el *add-on* **Heroku Postgres**
 ![](https://firebasestorage.googleapis.com/v0/b/github-739cb.appspot.com/o/SonidosLibres%2FHeroku_03.jpg?alt=media&token=9d1cd809-0023-4cc7-b7b0-72c286da91b6)

1. Haga clic en el engrane ubicado en la parte superior derecha, y luego en ***Reset Database...***
 ![](https://firebasestorage.googleapis.com/v0/b/github-739cb.appspot.com/o/SonidosLibres%2FHeroku_04.jpg?alt=media&token=81edb98f-6b02-4b09-b3be-d4175aab220b)
1. Digite la palabra *RESET* y luego click en el botón ***Reset***
1. Vuelva a la terminal y ejecute el comando de las migraciones
```
$ heroku run python manage.py migrate
```

## Referencia
* [[Configuración de la base de datos]]
* [Squashing migrations](https://docs.djangoproject.com/en/1.10/topics/migrations/#squashing-migrations)