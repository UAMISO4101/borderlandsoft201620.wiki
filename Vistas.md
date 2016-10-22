## Index `/`
* **Usuario**: Muestra cuadro de búsqueda y temas subidos recientemente
* **Visitante**: Igual que *Usuario*, y banner de publicidad

## Inicio de sesión `/login`
* **Visitante**: Muestra Formulario

## Registro `/register` 
* **Visitante**: Muestra Formulario

## Usuario `/user/{id}`
* **Visitante**: Muestra solo la información
* **Él mismo**: Ocultar botones
* **Usuario:** Muestra acción de *Agregar artista a canción*
  * **Usuario (Si no lo está siguiendo)**: Muestra acciones de *Seguir*
  * **Usuario (Si lo está siguiendo)**: Muestra acciones de *Dejar de Seguir*

### Notas
* Si el usuario seleccionado tiene canciones, se muestra nombre artístico, y el botón *Donar*

## Canción `/song/{id}`
* **Visitante**: Muestra la información con las acciones de 'Descargar', 'Like', 'Estrellitas' y Comentar
* **Usuario**: Igual que visitante, más las acciones de *Donar*, *Agregar a Lista de Reproducción*.
* **Él mismo**: Muestra acción de `Editar canción`, `Eliminar Canción`, *Agregar a Lista de Reproducción*, *Agregar a album*
Muestra acción de *Editar Información*, y los botones de Agregar en *Producción*, *Album* y *Lista de Reproducción*

## Donación `/donation/{idUser}`

## Album `/album/{id}`

## Lista de Reproducción `/list/{id}`

## Convocatoria `/announcement/{id}`

## Nueva canción `/new/song`

## Nuevo album `/new/album`

## Nueva lista de reproducción `/new/list`

## Nueva convocatoria `/new/list`

## Editar canción `/edit/song/{id}`

## Editar album `/edit/album/{id}`

## Editar lista de reproducción `/edit/list/{id}`

## Editar convocatoria `/edit/list/{id}`