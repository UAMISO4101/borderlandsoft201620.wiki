Si ya tiene clonado el repositorio desde la URL anterior, no es necesario volver a clonar este proyecto.


1. Diríjase a la carpeta principal del repositorio y ejecute este comando para revisar la url de `origin` (Le debe aparecer la misma con *fetch* y *push*:
 ```
$ git remote -v
```

1. Copie este comando para cambiar la url de `origin`:
 ```
$ git remote set-url origin https://github.com/UAMISO4101/borderlandsoft201620.git
```

1. Verifique que `origin` tiene la nueva url
 ```
$ git remote -v
```

Las únicas que deben aparecer son `heroku` y `origin`, si ve algun otro, puede eliminar esa referencia con el siguiente comando:
```
$ git remote rm nombreRepositorioViejo
```

## Referencias
- [Duplicating a repository](https://help.github.com/articles/duplicating-a-repository/) - GitHub Help
- [Changing a remote's URL](https://help.github.com/articles/changing-a-remote-s-url/) - GitHub Help