Si se necesita publicar en otra aplicación, desde la misma máquina con el mismo repositorio Git:

1. Remover el viejo remote
 ```
 $ git remote rm heroku
 ```

2. Especificar la nueva aplicación
 ```
 $ heroku git:remote -a appname
 ```

Para saber a cual aplicación se está apuntando:
```
$ heroku apps:info
```