1. Descargar e instalar [Heroku Toolbelt](https://toolbelt.heroku.com/)

1. Iniciar sesión (Digitar dirección de e-mail y password)
 ```
 $ heroku login
 ```

1. Referenciar la aplicación de Heroku

 **Si no existe, se debe crear con un nombre único**
 ```
 $ heroku create nombreProyectoHerokuNuevo
 ```

 **Si ya existe, ejecutar**
 ```
$ heroku git:remote -a nombreProyectoHerokuExistente
```
 
 **Modificar proyecto**
 ```
 $ git remote add master git@heroku.com:nombreProyectoCreado.git
 ```