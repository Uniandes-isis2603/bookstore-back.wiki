## Enunciado

[Enunciado del ejemplo](Enunciado)

## Historias de usuario Bookly:

| ID | Nombre | Resumen |
| ------------- | ------------- | ------------- |
| [HU01](#hu01)| Consultar catálogo de libros e información detallada de un libro | Como usuario quiero navegar el catálogo de libros y ver el detalle de un libro para observar los que más me interesan y ampliar la información de ellos |
| [HU02](#hu02)| Consultar la lista de autores e información detallada de un autor| Como usuario quiero navegar la lista de autores y ver el detalle de un autor para observar los autores de mi interés y ampliar información acerca de ellos |
| [HU03](#hu03)| Consultar la tabla de editoriales e información detallada de una editorial| Como usuario quiero navegar la tabla de editoriales y ver el detalle de una editorial para observar las de mi interés y ampliar información acerca de ellas |
| [HU04](#hu04)| Filtrar libros por nombre del libro o por el nombre del autor | Como usuario quiero filtrar el catálogo de libros por el nombre del libro o el nombre del autor para poder encontrar los libros de mi interés eficientemente |
| [HU05](#hu05)| Filtrar libros por fecha de publicación | Como usuario quiero filtrar el catálogo de libros por fecha de publicación para poder encontrar los libros más o menos recientes |
| [HU06](#hu06)| Filtrar los autores más premiados | Como usuario quiero filtrar la lista de autores por cantidad de premios para poder encontrar los autores más premiados |


### <a id="hu01"></a>Detalle HU01 Consultar catálogo de libros e información detallada de un libro

| Elemento | Descripción |
| ------------- | ------------- |
| Consultar catálogo de libros e información detallada de un libro  | Como usuario quiero navegar el catálogo de libros y ver el detalle de un libro para observar los que más me interesan y ampliar la información de ellos |
| Criterios de aceptación | |
| | Al ingresar a la aplicación web el usuario debe encontrar la sección de libros abierta donde se muestra un listado de todos los libros. Cada ítem (tarjeta) deberá mostrar la portada del libro, su nombre, el nombre del autor y su fecha de publicación. |
| | En la parte inferior debe existir un contador con la cantidad de libros que se están mostrando en el momento. |
| | Al momento de que el usuario haga clic en un libro se le llevará a otra página donde podrá ver el detalle del libro. Ahí podrá observar su nombre, imagen (portada), su isbn, descripción, fecha de publicación, el nombre de la editorial, el nombre del (los) autor(es) y adicionalmente existirá una sección donde se podrán observar las reseñas que se le han hecho al libro. Estas reseñas deberán contar con el nombre de quien hizo la reseña, el texto (opinión) y la fuente. |
| | El detalle del libro deberá tener la funcionalidad de poder devolverse a la página donde se encuentra el catálogo completo de libros. |
| | La interfaz gráfica de la página debe adaptarse al tamaño de la pantalla del dispositivo. |
| Mockup catálogo de libros | ![Consultar catálogo de libros (1)](https://user-images.githubusercontent.com/51431125/150852826-36eb6421-27c9-48e6-9314-c33da36e0b7d.png) |
| Mockup detalle de un libro | ![Consultar catálogo de libros (2)](https://user-images.githubusercontent.com/51431125/151027169-827c7944-5ce0-4107-b8cc-dbf7e6725570.png) |

|Criterio| Revisión|
|---|---|
| `Independiente`| La HU es independiente se centra en el catálogo de libros y sus detalles, no se necesita tener implementada otra HU. | 
|`Negociable`| En la HU se puede negociar el detalle de un libro. Qué tanto detalle es importante tener para cada libro, ¿se puede pensar en reducir algunos atributos como el ISBN?  |
| `Valiosa`| La HU es la más importante de la aplicación dado que el objetivo es enseñar a los usuarios los libros de la librería *B O O K L Y*. |
| `Estimable`| La HU puede que sea la que tome más tiempo ya que es la más importante, sin embargo, puede ser desarrollada en el marco de una semana. |
| `Pequeña`| La HU está acotada para que sea desarrollada a su totalidad sin afectar a las demás HUs que pueden tomar menos tiempo en desarrollarse. |
| `Testeable`| La HU se puede probar fácilmente a partir de datos de libros y comprobar su respectivo despliegue. |

### <a id="hu02"></a>Detalle HU02 Consultar la lista de autores e información detallada de un autor

| Elemento | Descripción |
| ------------- | ------------- |
| Consultar catálogo de autores e información detallada de un autor | Como usuario quiero navegar la lista de autores y ver el detalle de un autor para observar los que más me interesan y ampliar la información acerca de ellos |
| Criterios de aceptación | |
| | Cuando el usuario haga clic en la sección de *autores* deberá mostrarse la lista de autores a modo de "tarjetas" en donde se podrá visualizar el nombre del autor y fecha de nacimiento. Adicionalmente, deberá tener una imagen alusiva a una persona (puede ser genérica). |
| | En la parte inferior debe existir un contador con la cantidad de autores que se están mostrando en el momento. |
| | Al momento de que el usuario haga clic en un autor se le llevará a otra página donde podrá ver el detalle del autor. Ahí podrá observar su nombre, su imagen (genérica), su fecha de nacimiento, los premios que el autor ha recibido y las organizaciones que le han otorgado los premios. En la lista de premios cada uno deberá mostrar el nombre alusivo al premio, su descripción, la fecha  en la cual se le entregó al autor, el nombre de la organización que le entregó el premio y el tipo de organización (pública, privada o fundación). |
| | El detalle del autor deberá tener la funcionalidad de poder devolverse a la página donde se encuentra la lista completa de autores. |
| | La interfaz gráfica de la página debe adaptarse al tamaño de la pantalla del dispositivo. |
| Mockup lista de autores | ![Consultar catálogo de libros (3)](https://user-images.githubusercontent.com/51431125/151075213-518f149c-6295-48f4-9ce5-1ac82e2c00ca.png) |
| Mockup detalle de un autor | ![Consultar catálogo de libros (4)](https://user-images.githubusercontent.com/51431125/151207725-508b3280-006d-4acd-aa02-f497d3bdd442.png) |

|Criterio| Revisión|
|---|---|
| `Independiente`| La HU es independiente se centra en la lista de autores y sus detalles, no se necesita tener implementada otra HU. | 
|`Negociable`| En la HU se puede negociar la distribución de la interfaz gráfica, algunos elementos pueden ser ordenados de otra manera. Por otro lado, se pueden reducir la cantidad de información que se entrega en el detalle del autor. |
| `Valiosa`| La HU es muy importante ya que le aporta información relevante de los autores favoritos de los usuarios y así podrán descubrir más libros de su interés. |
| `Estimable`| Tomando como base la anterior HU (HU01) se puede desarrollar en un marco de tiempo de la mitad de la anterior ya que sus lógicas e interfaces son similares. |
| `Pequeña`| La HU está acotada para que sea desarrollada a su totalidad sin afectar a las demás HUs. |
| `Testeable`| La HU se puede probar fácilmente a partir de datos de autores y comprobar su respectivo despliegue. |


### <a id="hu03"></a>Detalle HU03 Consultar la tabla de editoriales e información detallada de una editorial

| Elemento | Descripción |
| ------------- | ------------- |
| Consultar tabla de editoriales e información detallada de una editorial | Como usuario quiero navegar la tabla de editoriales y ver el detalle de una editorial para observar las de mi interés y ampliar información acerca de ellas |
| Criterios de aceptación | |
| | Cuando el usuario haga clic en la sección de *editoriales* deberá mostrarse la tabla de editoriales en donde se podrá visualizar el nombre de la editorial. |
| | Al momento de que el usuario haga clic en una de las editoriales se le llevará a la página del detalle de esta. Allí se podrá observar el nombre de la editorial y una lista de los libros asociados a cada una. En la lista de libros, cada ítem deberá mostrar su nombre, nombre del autor, fecha de publicación y la portada del libro. |
| | El detalle de una editorial deberá tener la funcionalidad de poder devolverse a la página donde se encuentra la tabla completa de editoriales. |
| | La interfaz gráfica de la página debe adaptarse al tamaño de la pantalla del dispositivo. |
| Mockup tabla de editoriales | ![Consultar catálogo de libros (5)](https://user-images.githubusercontent.com/51431125/151216268-cefdf972-c727-4de5-9e90-89a792485b5c.png) |
| Mockup detalle de una editorial | ![Consultar catálogo de libros (6)](https://user-images.githubusercontent.com/51431125/151233258-ebaeb4e4-8966-4a36-86e4-8861ab7334a0.png) |

|Criterio| Revisión|
|---|---|
| `Independiente`| La HU es independiente se centra en la lista de editoriales y sus detalles, no se necesita tener implementada otra HU. | 
|`Negociable`| En la HU se puede negociar la cantidad de elementos e información que aparecen tanto en la tabla de editoriales como en su detalle. Siendo así posible agregar algo más de información y modificar la interfaz gráfica. |
| `Valiosa`| La HU es muy importante ya que le aporta información relevante de las editoriales favoritas de los usuarios y así podrán descubrir los libros asociados a ellas. |
| `Estimable`| Tomando como base las anteriores HUs (HU01 y HU02) se puede desarrollar en un marco de tiempo menor o igual que la HU02 ya que sus lógicas e interfaces son similares. |
| `Pequeña`| La HU está acotada para que sea desarrollada a su totalidad sin afectar a las demás HUs. |
| `Testeable`| La HU se puede probar fácilmente a partir de datos de editoriales y comprobar su respectivo despliegue. |

### <a id="hu04"></a>Detalle HU04 Filtrar libros por nombre del libro y/o del autor

| Elemento | Descripción |
| ------------- | ------------- |
| Filtrar libros por nombre del libro y/o del autor | Como usuario quiero filtrar el catálogo de libros por nombre de libro y/o de autor para poder encontrar los libros de mi interés eficientemente |
| Criterios de aceptación | |
| | Dentro de la sección de *libros* el usuario deberá encontrar en el lado izquierdo un panel que disponga de los distintos filtros (por nombre de libro y de autor) que serán aplicados al catálogo de los libros. |
| | El filtro debe ser consistente cuando se emplee uno de los dos filtros o los dos al tiempo. |
| | Las cajas de texto donde se ingresa el nombre del autor o del libro deben validar caracteres sin sentido para las búsquedas. |
| | El catálogo debe actualizarse casi de inmediato después de aplicar los filtros. |
| | La interfaz gráfica de la página debe adaptarse al tamaño de la pantalla del dispositivo. |
| Mockup filtro de libros por nombre de libro y/o autor | ![filtros1](https://user-images.githubusercontent.com/51431125/151236180-a22b39be-da29-481e-bdc1-ba56b3eba789.png) |

|Criterio| Revisión|
|---|---|
| `Independiente`| La HU requiere del catálogo de libros (HU01) para su correcto funcionamiento, sin embargo, no presenta un alto nivel de acoplamiento. Por tanto, no es un problema. | 
|`Negociable`| En la HU se puede negociar la cantidad de filtros que se incluyen o si se remueven otros que no sean de utilidad para los usuarios finales. |
| `Valiosa`| La HU es importante ya que permite encontrar los libros de una manera mucho más efectiva para los usuarios, mejorando significativamente su experiencia. |
| `Estimable`| La HU no dispone de mucha complejidad respecto a la parte gráfica, se enfoca más en la lógica para realizar los filtros. Por tanto, se podría estimar para un marco de tiempo de un día. |
| `Pequeña`| La HU está acotada para que sea desarrollada a su totalidad sin afectar a las demás HUs. |
| `Testeable`| La HU puede ser fácilmente probada al momento de validar y verificar los filtros con sus resultados. |

### <a id="hu05"></a>Detalle HU05 Filtrar libros por fecha de publicación

| Elemento | Descripción |
| ------------- | ------------- |
| Filtrar libros por fecha de publicación | Como usuario quiero filtrar el catálogo de libros por fecha de publicación para poder encontrar los libros más o menos recientes |
| Criterios de aceptación | |
| | Dentro de la sección de *libros* el usuario deberá encontrar en el lado izquierdo un panel que disponga del filtro por fecha de publicación que será aplicado al catálogo de los libros. |
| | El filtro debe ser consistente cuando se emplee únicamente él o cuando se empleen los otros anteriormente nombrados. |
| | El usuario puede marcar más de una checkbox al tiempo por tanto, aparecerán libros con distintos rangos de fechas de publicación. |
| | El catálogo debe actualizarse casi de inmediato después de aplicar el filtro. |
| | La interfaz gráfica de la página debe adaptarse al tamaño de la pantalla del dispositivo. |
| Mockup filtro de libros por fecha de publicación | ![filtros2](https://user-images.githubusercontent.com/51431125/151241265-63d5afb4-603c-49be-94cb-2598414bb8c9.png) |

|Criterio| Revisión|
|---|---|
| `Independiente`| La HU requiere del catálogo de libros (HU01) para su correcto funcionamiento, sin embargo, no presenta un alto nivel de acoplamiento. Por tanto, no es un problema. | 
|`Negociable`| En la HU se puede negociar la cantidad de filtros que se incluyen o si se remueven otros que no sean de utilidad para los usuarios finales. |
| `Valiosa`| La HU es importante ya que permite encontrar los libros según una fecha de publicación que le interese al usuario, por tanto, se mejora su experiencia dentro de la aplicación. |
| `Estimable`| La HU no dispone de mucha complejidad respecto a la parte gráfica, se enfoca más en la lógica para realizar el filtro. Por tanto, se podría estimar para un marco de tiempo de un día. |
| `Pequeña`| La HU está acotada para que sea desarrollada a su totalidad sin afectar a las demás HUs. |
| `Testeable`| La HU puede ser fácilmente probada al momento de validar y verificar el filtro con sus resultados. |

### <a id="hu06"></a>Detalle HU06 Filtrar los autores más premiados

| Elemento | Descripción |
| ------------- | ------------- |
| Filtrar los autores más premiados | Como usuario quiero filtrar la lista de autores por cantidad de premios para poder encontrar los autores más premiados |
| Criterios de aceptación | |
| | Dentro de la sección de *autores* el usuario deberá encontrar en el lado izquierdo un panel que disponga del filtro por cantidad recibida de premios que será aplicado a la lista de autores. |
| | El usuario puede marcar más de una checkbox al tiempo por tanto, aparecerán autores con distinta cantidad de premios. |
| | La lista de autores debe actualizarse casi de inmediato después de aplicar el filtro. |
| | La interfaz gráfica de la página debe adaptarse al tamaño de la pantalla del dispositivo. |
| Mockup filtro de autores por cantidad de premios recibidos | ![filtros3](https://user-images.githubusercontent.com/51431125/151242769-f7ad9e9b-ae19-4ab3-91d6-1064f3713c9d.png) |

|Criterio| Revisión|
|---|---|
| `Independiente`| La HU requiere de la lista de autores (HU02) para su correcto funcionamiento, sin embargo, no presenta un alto nivel de acoplamiento. Por tanto, no es un problema. | 
|`Negociable`| En la HU se puede negociar la cantidad de filtros que se incluyen o si se remueven otros que no sean de utilidad para los usuarios finales. |
| `Valiosa`| La HU es importante ya que permite encontrar los autores más premiados, así luego podrá buscar los libros de este autor y poder encontrar una mejor literatura. |
| `Estimable`| La HU no dispone de mucha complejidad respecto a la parte gráfica, se enfoca más en la lógica para realizar el filtro. Por tanto, se podría estimar para un marco de tiempo de un día. |
| `Pequeña`| La HU está acotada para que sea desarrollada a su totalidad sin afectar a las demás HUs. |
| `Testeable`| La HU puede ser fácilmente probada al momento de validar y verificar el filtro con sus resultados. |
