## Instalación de Dependencias
### Git
1. Abra la [página oficial de descargas](https://git-scm.com/download), descargue la versión más reciente que coincida con su sistema operativo, ejecute el archivo descargado y siga las instrucciones de instalación.
1. Una vez instalado, verifique que quedó correctamente instalado mostrando la versión instalada en una **Interfaz de línea de comandos (CLI)**. Inicie una y ejecute el siguiente comando:

 ```
 $ git --version
 ```
Si el comando no es reconocido, pruebe iniciando una nueva instancia de una CLI, o revise ayuda en línea.

### Heroku Command Line
1. Abra la [página oficial de descargas](https://devcenter.heroku.com/articles/heroku-command-line#download-and-install) y siga las instrucciones de descarga e instalación dependiendo de su sistema operativo. 
1. Una vez instalado, verifique que quedó correctamente instalado mostrando la versión instalada de sus complementos en una **Interfaz de línea de comandos (CLI)**. Inicie una y ejecute el siguiente comando:

 ```
 $ heroku --version
 ```
Si el comando no es reconocido, pruebe iniciando una nueva instancia de una CLI, o revise ayuda en línea

## Start

1. En la CLI navegue a un directorio donde desee clonar el repositorio y ejecute el siguiente comando
 ```
 $ git clone https://github.com/UAMISO4101/borderlandsoft201620.git && cd borderlandsoft201620
 ```
 De esta forma clonará el repositorio y accederá al directorio principal del repositorio con la rama activa `development` (No es necesario cambiar la rama en la que se encuentra ubicado)


1. Ingrese sus credenciales de Heroku con en el siguiente comando (Si usa Windows, este paso solo funcionará con la CLI *Command Prompt*)
 ```
 $ heroku login
 ```
 La respuesta debe ser 
 ```
 Logged in as correo@dominio.com
 ```

1. Cree la aplicación en su cuenta de Heroku:
 ```
 $ heroku create sonidoslibresg6-porg2
 ```

1. Asegúrese que la aplicación seleccionada es la que acabó de crear
```
$ heroku git:remote -a sonidoslibresg6-porg2
```



## Repositorio

1. Cambie la rama activa a la rama 


git rev-parse --abbrev-ref HEAD