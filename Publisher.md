## Publisher
Disponemos de una Facade para facilitar la extracción de información del CMS, a través del \Quasar\Cms\Support\Publisher.

La Facade dispone de los siguientes métodos.

### Método article (\Quasar\Cms\Support\Publisher::article($section, $data = []))
Nos devuelve el primer artículo del ancla de la sección indicada, siempre y cuando se cumplan las siguientes condiciones:
* El artículo pertenezca a la sección indicada.
* La fecha de publicación sea anterior a la fecha actual.
* El estado del artículo sea publicado.
```
$article = \Quasar\Cms\Support\Publisher::article('section-01');
```

### Método articles (\Quasar\Cms\Support\Publisher::articles($section, $data = []))


