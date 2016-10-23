### Recursos REST API y JSON

| RECURSO        | API           | JSON  |
| ------------- |:-------------:| -----:|
| Audios     | http://ip_servidor:puerto/api/audios/    | http://ip_servidor:puerto/api/audios/?format=json |
| Artistas   | http://ip_servidor:puerto/api/artistas/  | http://ip_servidor:puerto/api/artistas/?format=json |
| Donaciones | http://ip_servidor:puerto/api/donaciones/| http://ip_servidor:puerto/api/artistas/?format=json |
| Donaciones | http://ip_servidor:puerto/api/donaciones/| http://ip_servidor:puerto/api/artistas/?format=json |
| Users      | http://ip_servidor:puerto/api/users/     | http://ip_servidor:puerto/api/users/?format=json |
| Albums     | http://ip_servidor:puerto/albums/        |http://ip_servidor:puerto/api/albums/?format=json |
| Albums     | http://ip_servidor:puerto/albums/        |http://ip_servidor:puerto/api/albums/?format=json |
| Permissions| http://ip_servidor:puerto/permissions/   |http://ip_servidor:puerto/api/permissions/?format=json |
| Audios Por Artista|http://ip_servidor:puerto/api/audiosbyartista/id_artista/|http://ip_servidor:puerto/api/audiosbyartista/id_artista/?format=json |

### Archivos Importantes
1. serializers.py: Contiene las clases de models serializadas
2. resources.py: Contiene los views que usan clases serializadas
3. router.py: Contiene las Urls que acceden a los recursos rest