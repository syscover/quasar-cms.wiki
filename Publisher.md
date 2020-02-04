## Publisher
Disponemos de una Facade para facilitar la extracción de información del CMS, a través del \Quasar\Cms\Support\Publisher.

La Facade dispone de los siguientes métodos.

### Método articles (\Quasar\Cms\Support\Publisher::articles($section, $data = []))
Nos devuelve una colección de artículos del ancla de la sección indicada, siempre y cuando se cumplan las siguientes condiciones:
* El artículo pertenezca a la sección indicada.
* La fecha de publicación sea anterior a la fecha actual.
* El estado del artículo sea publicado.

Podemos mandar como segundo argumento un array con los posibles indices y valores:
* **sort:** asc o desc, fijar el tipo de orden de los artículos del campo sort.
* **publish:** asc o desc, fijar el tipo de orden de los artículos del campo publish.
* **langUuid:** uuid del idioma que se desea obtener los artículos.
* **categories:** array con los slug de las categorías por las que queremos filtrar los artículos obtenidos.

```
$articles = \Quasar\Cms\Support\Publisher::articles('section-01', [
    'sort' => 'desc',
    'publish' => 'desc',
    'langUuid' => '4470b5ab-9d57-4c9d-a68f-5bf8e32f543a'
]);
```

### Método article (\Quasar\Cms\Support\Publisher::article($slug, $data = []))
Nos devuelve el primer artículo según el slug indicado, siempre y cuando se cumplan las siguientes condiciones:
* El artículo pertenezca a la sección indicada.
* La fecha de publicación sea anterior a la fecha actual.
* El estado del artículo sea publicado.

Podemos mandar como segundo argumento un array con los posibles indices y valores:
* **langUuid:** uuid del idioma que se desea obtener los artículos.

```
$article = \Quasar\Cms\Support\Publisher::article('slug-01', [
    'langUuid' => '4470b5ab-9d57-4c9d-a68f-5bf8e32f543a'
]);
```

