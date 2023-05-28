## Diseño arquitectónico

[Documento de Arquitectura](https://uniandes-my.sharepoint.com/:b:/g/personal/a_reyna_uniandes_edu_co/EfAVJyGirnhKi8Wld2La2ykBrkoqmsZ-6MfPSg8QBDRtfQ?e=CuUUZ2)

## Estrategia de Pruebas

[Documento Estrategia de Pruebas](https://uniandes-my.sharepoint.com/:b:/g/personal/a_reyna_uniandes_edu_co/EXIdEF-O-KhLrmLWZWVCWggBt5C7OK0CvLkNl0TRt8nwcw?e=c4FYba)

## Apk Vinilos
[Archivo APK](https://uniandes-my.sharepoint.com/:u:/g/personal/a_reyna_uniandes_edu_co/EaZBzQVUYflOst7gVc54y5YBmDEIHn8xa03zOz9WqGV6ZA?e=y6pepL)

## Bourn Down Chart Proyecto:

![borwnDownChartSprint3Fin](https://github.com/areyna04/ClaseAppMovil/assets/111325464/acb7106e-8a70-421d-b237-389d758483e3)


## Microoptimizaciones

Proceso:
Se uso el linter incluido en Android estudio 

Inspect Code

![image](https://github.com/areyna04/ClaseAppMovil/assets/111167445/1f03d54d-a7ac-41d8-9a62-898cf1158a46)
 
Este análisis genero los siguientes resultados :
 
![image](https://github.com/areyna04/ClaseAppMovil/assets/111167445/a9150413-2338-4971-8f49-c4b471fd1d00)

Estos resultados se pueden clasificar en diferentes grados severidad que son +

![image](https://github.com/areyna04/ClaseAppMovil/assets/111167445/8a999fca-f6de-4d28-9cef-5df5f0996fad)

De estos se tomaron para este proceso de micro optimizaciones los issues de tipo error y alguna advertencia.
 
Error: onClick method does not exist

![image](https://github.com/areyna04/ClaseAppMovil/assets/111167445/b6ec2513-2139-42b2-a051-6643bfdf9b20)

Se reviso y este botón no requería método click, se procedió a eliminar dicho método.
Warning: Obsolete Gradle Dependency
 
![image](https://github.com/areyna04/ClaseAppMovil/assets/111167445/1a632905-fb78-4e3a-ae34-efcb990184ca)

Se procedió a actualizar las respectivas versiones de las dependencias.

## Buenas Prácticas para uso de memoria y evitar ANR

### Patrones MVVM y Repository
En el proyecto se implemento con éxito el patrón MVVM (Modelo-Vista-Vista Modelo) y adicionalmente se utilizaron componentes Repository para mejorar la calidad y la estructura de nuestro código.
La adopción del patrón MVVM nos ha permitido separar claramente las responsabilidades y mejorar la modularidad de en la aplicación. El modelo, que maneja los datos y la lógica subyacente, la vista, que muestra los datos y recibe las interacciones del usuario, y los componentes ViewModel, actúan como intermediarios entre el modelo y la vista. Esta separación ha facilitado el mantenimiento y la escalabilidad del código a largo plazo.
Durante la implementación del patrón MVVM, seguimos estrictamente las buenas prácticas recomendadas. Nuestro modelo no tiene conocimiento de la vista o el ViewModel, y la vista no contiene lógica de negocio ni accede directamente a los datos. 
Gestionar la comunicación entre los componentes del MVVM ha sido crucial para el éxito de nuestro proyecto. Utilizamos enlaces de datos (data binding) para mantener la vista actualizada cuando cambian los datos en el ViewModel. Esto ha mejorado la fluidez de la aplicación y ha proporcionado una experiencia de usuario más intuitiva.
Con el uso del patron Repository se facilita el acceso a los datos. Los componentes Repository actúan como una capa de abstracción que proporciona una interfaz común para acceder a los datos, independientemente de su origen. Hemos definido interfaces claras para el Repository y sus métodos, lo que ha facilitado la sustitución de implementaciones y la realización de pruebas unitarias. Al mantener el Repository enfocado en la obtención y almacenamiento de datos, hemos mejorado la estructura de nuestro código y facilitado la gestión de las fuentes de datos.

### Caching
Se incorporaron las bibliotecas Volley y Picasso, y hemos aprovechado sus capacidades de caching para mejorar la eficiencia y el rendimiento de nuestra aplicación.
Al utilizar la biblioteca Volley, hemos podido aprovechar su sistema de caching integrado. Esta característica nos ha permitido almacenar en caché las respuestas de las solicitudes de red, lo que resulta en una mejora significativa en el tiempo de respuesta de la aplicación. Cuando se realizan solicitudes de red posteriores a la misma URL, Volley verifica automáticamente si la respuesta está almacenada en caché y la devuelve en lugar de realizar una nueva solicitud al servidor. Esto reduce la carga en el servidor y acelera la carga de datos en la aplicación, lo que se traduce en una mejor experiencia del usuario.
Además, Volley ofrece flexibilidad en el manejo del caching. Podemos especificar la duración del tiempo de vida de la caché para cada solicitud, lo que nos permite controlar cuánto tiempo se mantiene en caché una respuesta. También podemos invalidar la caché manualmente si detectamos que los datos han cambiado o si deseamos forzar una actualización. Esto brinda un mayor control de los datos y permite garantizar que los usuarios siempre tengan acceso a la información más actualizada.
Por otro lado, al utilizar la biblioteca Picasso para la carga y la manipulación de imágenes, también podemos aprovechar su sistema de caching. Picasso almacena automáticamente las imágenes descargadas en caché, lo que permite un acceso rápido y eficiente a las mismas en futuras visualizaciones. Si una imagen se solicita nuevamente en diferentes partes de la aplicación, Picasso la recupera de la caché en lugar de volver a descargarla, lo que ahorra ancho de banda y mejora el rendimiento de la aplicación. Además, Picasso también permite personalizar las políticas de caching, como establecer un tiempo de vida máximo para las imágenes en caché o invalidar la caché manualmente cuando sea necesario.


## Disponibilidad

Después de terminar la implementación de las historias de usuario se realizó un análisis de accesibilidad usando Firebase encontrando los siguientes resultados.

![image](https://github.com/areyna04/ClaseAppMovil/assets/111167445/aaa2dddc-8f33-4bef-8e4d-4ffaebaf69f1)

El análisis mostró que había 10 problemas de tamaño en objetos tocables dentro de la app, 10 items con bajo contraste, un error de label y 4 implementaciones incorrectas.

![image](https://github.com/areyna04/ClaseAppMovil/assets/111167445/a85a296b-a235-4ee3-8434-f076e7275688)

Los errores de tamaño mostrados fueron los siguientes:

![image](https://github.com/areyna04/ClaseAppMovil/assets/111167445/10409fa5-4e1a-498f-ad05-38083cd88e2c)

Los errores mostrados corresponden a los campos de texto usados para crear álbum, comentario y agregar tracks.

Se implementó un tamaño nuevo de mínimo 50dp de altura para cada uno de los elementos y un máximo dependiente del contenido.

Esto eliminó los errores de accesibilidad de este tipo

Los errores de contraste mostrados fueron los siguientes:

![image](https://github.com/areyna04/ClaseAppMovil/assets/111167445/1376ab25-c84e-47ee-b5bd-76c687006ca5)

Los errores mostrados corresponden a las hints de los campos de texto usados en la app, para esto se cambió el color de estos en el tema para la app.

El error de etiqueta de contenido corresponde a la imagen del álbum, que tiene el mismo nombre que la imagen de artista, para solucionar esto se cambiaron los nombres de ambas imágenes para que sean identificadores únicos.

Los errores de implementación corresponden a objetos con tamaños definidos, se cambió los tamaños para adaptarse al contenido y se solucionaron los errores.

Posterior a estos cambios se corrió otro test y se obtuvieron los siguientes resultados.

![image](https://github.com/areyna04/ClaseAppMovil/assets/111167445/70725050-a2c9-4e2f-b6cc-955033b387ce)
![image](https://github.com/areyna04/ClaseAppMovil/assets/111167445/8d248ce8-b4fa-4d9c-ab35-659b716be078)
![image](https://github.com/areyna04/ClaseAppMovil/assets/111167445/9f7cfe6c-1411-4329-ad7e-92431e79c05a)

Estos errores corresponden a objetos que están definidos con respecto a su propio tamaño para mantener su relación de contenido y a errores de contraste en imágenes que son variables y que no pueden ser definidas con anterioridad por lo que se decidió que estos errores pueden ser ignorados.


## Perfilamiento

Se realizó un perfilamiento de la App en 3 diferentes dispositivos para tener un mejor conocimiento del consumo de recursos del funcionamiento general de la App.

El primer dispositivo usado fue un Pixel 5

![image](https://github.com/areyna04/ClaseAppMovil/assets/111167445/e3611df8-1759-4658-9c32-6bdcc900020f)

Podemos observar que el máximo porcentaje de uso de CPU es de 16.51% y el máximo consumo de memoria es de 162KiB.

El segundo dispositivo usado fue un Pixel 7

![image](https://github.com/areyna04/ClaseAppMovil/assets/111167445/a87a1c0b-c39f-442d-bd4c-14ea96a3189b)

Podemos observar que el máximo porcentaje de uso de CPU es de 14.35% y el máximo consumo de memoria es de 170KiB.

El tercer dispositivo usado fue un Samsung S90

![image](https://github.com/areyna04/ClaseAppMovil/assets/111167445/88b7ccca-2422-4155-9025-ebc6855c46d0)

Podemos observar que el máximo porcentaje de uso de CPU es de 12.8% y el máximo consumo de memoria es de 133KiB.

El máximo consumo de CPU entre los tres dispositivos fue de 16.51% y el máximo consumo de memoria fue de 170KiB. Los valores mínimos fueron de 12.8% y 133KiB respectivamente.


## Evidencia

[Evidencia Reunión Semana 1 Sprint 3](https://uniandes-my.sharepoint.com/:v:/g/personal/mr_gomezc1_uniandes_edu_co/EVaYuBltx5lLk_0j_2A0LewB1vWZQwdOlJRz9sg5-nCBRQ?e=yHFp3X)

[Evidencia Reunión Semana 2 Sprint 3](https://uniandes-my.sharepoint.com/:v:/g/personal/mr_gomezc1_uniandes_edu_co/EeyA1w8EE81BteHY57KgOtwBd1ZCMJ1HFuQEposOr4A9Pw?e=g62eKu)