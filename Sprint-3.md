## Diseño arquitectónico

[Documento de Arquitectura](https://uniandes-my.sharepoint.com/:b:/g/personal/a_reyna_uniandes_edu_co/EUeP8axfUfROj2ZtDxHyQBYBWmLpWuA3HIvHu72FK5RSHw?e=Fsputu)

## Estrategia de Pruebas

[Documento Estrategia de Pruebas](https://uniandes-my.sharepoint.com/:b:/g/personal/w_aponte_uniandes_edu_co/EZGD23B0KR5HpNQXLhKpp2wBPbFymGw_LU-HzvCr05lmyA?e=hgbRHY)

## Apk Vinilos
[Archivo APK](https://uniandes-my.sharepoint.com/:u:/g/personal/w_aponte_uniandes_edu_co/EbPmr0LPK3lLiEDUUeyMJOQB1gZN1aU9fRtmlTV5ckk8gg?e=rDDJSk)

## Bourn Down Chart Proyecto:

![borwnDownChartSprint3Fin](https://github.com/areyna04/ClaseAppMovil/assets/111325464/acb7106e-8a70-421d-b237-389d758483e3)


## Microoptimizaciones

[Link commit]()

 Actualizar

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