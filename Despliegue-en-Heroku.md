1. En la página principal de Heroku, seleccionar la aplicación creada, click en la pestaña ***Settings***, y en la parte inferior ***Reveal Config Vars*** 

 ![](https://firebasestorage.googleapis.com/v0/b/github-739cb.appspot.com/o/SonidosLibres%2FHeroku_01.jpg?alt=media&token=a5b80d9e-610b-4b8a-b917-5eff1bb56027)

1. Agregar la variables y *buildpacks* como se encuentra en la imagen inferior (No es necesario agregar las variables `POSTEGRES_PASSWORD` y `POSTGRES_USER`)
 * El valor de la variable `DJANGO_SETTINGS_MODULE` es **SonidosLibres.settings.prod**

 ![](https://firebasestorage.googleapis.com/v0/b/github-739cb.appspot.com/o/SonidosLibres%2FHeroku_02.jpg?alt=media&token=c19f49dc-fcf9-487a-b112-aaa2a2c5473b)

1. Realizar un commit local
1. Subir los cambios
 * De la rama `master`
 ```
 $ git push heroku master
 ```

 * De otro *branch*
 ```
 $ git push heroku nombreBranch:master
 ```

1. Si volvió a restaurar la base de datos, revise la sección **Nueva base de datos** del archivo [[Configurando la base de datos en Heroku]]

## Escalar un dyno
 ```
 $ heroku ps:scale web=1
 ```

## Abrir la aplicación en el navegador
 ```
 $ heroku open
 ```

##Apagar el Dyno
Si la cuenta de Heroku es gratuita y la aplicación no se está utilizando, se recomienda bajar el dyno
 ```
 $ heroku ps:scale web=0
 ```

##Mostrar el log
```
$ heroku logs --tail
```