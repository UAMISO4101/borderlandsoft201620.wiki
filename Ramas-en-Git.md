# Contenido
- [Conocer ramas descargadas](#conocer-ramas-descargadas)
- [Crear nueva rama](#crear-nueva-rama)
- [Actualizar branch con últimos cambios de la rama *development*](#actualizar-branch-con-%C3%BAltimos-cambios-de-la-rama-development)
- [Cambiar nombre de la rama](#cambiar-nombre-de-la-rama)
- [Eliminar rama](#eliminar-rama)
- [Quitar referencias de ramas antiguas](#quitar-referencias-de-ramas-antiguas)
- [Referencias](#referencias)

## Conocer ramas descargadas
```
$ git branch -r
```

## Crear nueva rama
1. Ir a la rama `development`
 ```
$ git checkout development
```

1. Crear la rama de la Historia de usuario e ir a ella
 ```
$ git checkout -b HU000 development
```

1. Realizar push a la rama
 ```
$ git push --set-upstream origin HU000
```

Si presenta problemas con el manejo de ramas, se recomienda descargar el repositorio nuevamente

## Actualizar branch con últimos cambios de la rama *development*
1. Ir a la rama en la que se está trabajando
 ```
$ git checkout [nombreBranch]
```

1. Obtener los cambios de la rama **development** a la rama deseada
 ```
$ git merge origin/development
```

## Cambiar nombre de la rama
Ten en cuenta que el push se debe hacer con el nombre de la misma rama padre, de lo contrario se creará una nueva rama
 ```
$ git branch -m [new_branch_Name]
$ git push origin HEAD:[new_branch_Name]
```

## Eliminar rama
### Online
Ubicarse en otra rama primero, de lo contrario, remover la rama local también
You should be in another branch, otherwise, you should remove local too.
```
$ git push origin --delete [branch_Name]
```

### Local
Cambiar a otra rama y digitar:
```
$ git branch -d [branch_Name]
```

## Quitar referencias de ramas antiguas
1. Realice un pull con sus commits pendientes y luego Ubíquece en la rama `master` y ejecutar lo siguiente:
 ```
$ git remote prune origin
$ git branch --merged | egrep -v "(^\*|master|dev)" | xargs git branch -d
```

1. Verifique que se hayan quitado
 ```
$ git branch -a
```

## Referencias
[Merging vs. Rebasing](https://www.atlassian.com/git/tutorials/merging-vs-rebasing/conceptual-overview#the-golden-rule-of-rebasing) - Atlassian