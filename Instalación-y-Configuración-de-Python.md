## Instalación y Actualización
1. Descargar Python desde la [página oficial](https://www.python.org/download/) o el administrador de paquetes del sistema operativo

2. Una vez instalado, actualizar el manejador de paquetes de Python **pip** y los paquetes que vienen por defecto
 ```
 $ python -m pip install -U pip
 $ pip uninstall setuptools
 $ pip install setuptools
 $ pip install virtualenv
 ```

### (Windows) Habilitar PowerShell para ejecución de otros ambientes
1. Abrir PowerShell como Administrator

1. Ejecutar el comando y digitar `Y`
 ```
 > Set-ExecutionPolicy RemoteSigned
 ```
1. Reiniciar PowerShell (No es necesario volver a ingresar como administrador)

## Manejo de entornos virtuales
A partir de la versión 3.5, aparte de `virtualenv` está [`pyvenv`](https://docs.python.org/3.5/using/scripts.html#scripts-pyvenv)