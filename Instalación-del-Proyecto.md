## Descarga del proyecto
1. [Instalar Python con los paquetes indispensables](Instalación y Configuración de Python)
1. Instalar Node.js de la [página oficial](https://nodejs.org/en/)
1. Instalar Git de la [página oficial](https://git-scm.com/)
1. Instalar Postgres (Opcional)
1. Clonar e ingresar a la carpeta
 ```
$ git clone https://github.com/BorderlandSoft/SonidosLibres.git && cd SonidosLibres
```

1. Crear entorno virtual (Importante para no agregar más dependencias de las que realmente se necesitan)
 ```
$ virtualenv env
```

1. Activar el ambiente

 ### PowerShell o CMD

 ```
 > env\Scripts\activate
 ```

 ### Bash
 Si estás en Windows, reemplazar `bin` por `Scripts`

 ```
 $ . env/bin/activate
 ```

 En la terminal les debe aparecer `(env)` al lado izquierdo o superior de cada instrucción. Para salir del ambiente:
 ```
(env) $ deactivate
```

1. Instalar los paquetes en el ambiente
 ```
 $ pip install -r requirements.txt
 ```

1. [Instalar dependencias de Node.js](Instalación de Dependencias Node.js)