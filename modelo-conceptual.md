![modelo conceptual book](https://github.com/Uniandes-isis2603/backstepbystep-doc/blob/master/images/class-diagrambook.jpeg)


# Descripción del Modelo

## Clases

|Clase | Descripción |Atributos|
|----|-----|------|
| Book| Representa un libro que vende la tienda de libros.| id Identificador único |
| | | name: nombre completo del libro|
| | | publishingDate: Fecha de publicación del libro|
| | | isbn: isbn del libro. es un valor único que identifica el libro y debe existir ene le sistema de ISBN |
| | | image| url de la imagen del libro| 

## Asociaciones

| Asociación | Descripción | Cardinalidades|
|----|----|-----|
| Book- Review| Las revisiones de un libro. El libro es el dueño de la asociación. |Una revisión le pertenece a un único libro y un libro puede tener muchas revisiones. |