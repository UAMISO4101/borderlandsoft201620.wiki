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
 $ git clone https://github.com/UAMISO4101/borderlandsoft201620.git && cd borderlandsoft201620 && git checkout master
 ```
 De esta forma clonará el repositorio y accederá al directorio principal del repositorio con la rama activa `master`.

1. Ingrese sus credenciales de Heroku con en el siguiente comando (Si usa Windows, este paso solo funcionará con la CLI *Command Prompt*)
 ```
 $ heroku login
 ```

1. Cree la aplicación en su cuenta de Heroku:
 ```
 $ heroku create sonidoslibresg6-porg2
 ```

1. Asegúrese que la aplicación seleccionada es la que acabó de crear
 ```
 $ heroku git:remote -a sonidoslibresg6-porg2
 ```

1. Agregue los buildpacks de Node.js y Phyton.
 ```
 heroku buildpacks:add --index 1 heroku/nodejs --remote heroku
 heroku buildpacks:add --index 2 heroku/python --remote heroku
 ```

1. Abra el [archivo con las variables de entorno](https://www.dropbox.com/s/6c5b1jebhih4zy9/Sonidos%20Libres%20Grupo%206%20-%20Variables%20de%20Entorno.txt?dl=0) y copie y ejecute cada comando.

1. Despliegue el repositorio en Heroku
 ```
 $ git push heroku master
 ```

1. Cree una nueva base de datos
 ```
 $ heroku addons:add heroku-postgresql
 $ heroku addons:create heroku-postgresql:hobby-dev
 ```

1. Descanse 5 minutos mientras se termina el proceso de creación de la base de datos y 

## FAQ

- **Los buildpacks quedaron en diferente orden ¿Cómo hago para cambiar el orden?**
 <br>Ejecute los siguientes comando, y vuelva a ingresarlos
  ```
  $ heroku buildpacks:remove heroku/nodejs
  $ heroku buildpacks:remove heroku/python
 ```

- **El archivo de variables de entorno me pide una contraseña, ¿Cuál es la contraseña?**
 <br>La contraseña fue enviada por correo electrónico solamente a las personas autorizadas

## Referencias
* [Heroku Postgres](https://devcenter.heroku.com/articles/heroku-postgresql#connecting-in-python) - Heroku 