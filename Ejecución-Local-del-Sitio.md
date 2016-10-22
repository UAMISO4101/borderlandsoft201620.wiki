## Requisitos
* [Ejecutar las migraciones hacia la base de datos](Configuración de la base de datos)

## Despliegue

### A través de PyCharm
Ver artículo [[Ejecución Local del Sitio - PyCharm]]

### A través del terminal
 Configuración por defecto
 ```
$ python manage.py runserver
```

 Con un archivo de configuración especificado
 ```
$ python manage.py runserver --settings=SonidosLibres.settings.jorge
```

 En un puerto específico
 ```
$ python manage.py runserver 8080
```

 A través de la red
 ```
$ python manage.py runserver 0.0.0.0:8000
```