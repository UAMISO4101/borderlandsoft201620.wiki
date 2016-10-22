1. [Instalar dependencias de Node.js](Instalación de Dependencias Node.js)
1. Ejecutar el *watcher* de Grunt
 * **En una nueva instancia de consola**
  ```
$ grunt watch
```

 * **En PyCharm**

  1. Click derecho en el archivo **`Gruntfile.js`** y en el menu contextual, click en **Show Grunt Tasks**
  1. En el nuevo panel, doble click en la tarea ***watch***
 Deberá aparecer una terminal como la imagen de abajo

  ![](https://firebasestorage.googleapis.com/v0/b/github-739cb.appspot.com/o/SonidosLibres%2FPyCharm_04.jpg?alt=media&token=20e50eec-f3cb-4a3f-8090-e7bccbb8b49f)


Cada vez que modifique un archivo de extensión .sass en la consola aparecerá que se generó un archivo `output.css` en la carpeta selecccionada. En caso de error, la terminal le indica el número de linea y el nombre del archivo que contiene el error

Recuerde que también puede abrir una nueva instancia de Terminal en PyCharm