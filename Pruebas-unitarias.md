# Pruebas unitarias

1. Ejecutar la prueba con el siguiente comando teniendo en cuenta el módulo **_contenido_**, la carpeta **_tests_**, el nombre del archivo que prueba la historia **_HU028_test_**, la clase **_ContenidoTests_** y el nombre de la prueba **_unlike_test_view_**.

 ```
$ python manage.py test contenido.tests.HU028_test.ContenidoTests.unlike_test_view --settings=SonidosLibres.settings.sebastian
```

2. Si la prueba es exitosa el resultado sera el siguiente

 ```
Creating test database for alias 'default'...
.
----------------------------------------------------------------------
Ran 1 test in 0.397s

OK
Destroying test database for alias 'default'...
```

