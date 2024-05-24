# Buenas Practicas

Para el manejo de las buenas practicas se realizaron las recomendaciones mencionadas en lo largo del curso, a continuacion mencionamos los cambios mas relevantes que realizamos.

## Mejora consumo de memoria
* **ImageLoader:** Para la optimización de memoria se realizó la implementación de ImageLoader que es un servicio de la librería Coil para controlar el cache de las imágenes cargadas a través de una url, con esta implementación las imágenes de los álbumes, artistas y coleccionistas son cargadas solamente una vez desde internet y posteriormente son almacenadas en la cache para ser recuperadas cada vez que se solicite la misma imagen, esto disminuye los request que se envían para cargar las imagenes.

* **Cache Manager:** Se implementa la clase CacheManager la cual usa SparseArray para que se encargue de almacenar en caché los datos de Álbumes, Artistas y Coleccionistas que son recibidos en los request realizados al servicio web.  

* [Buenas practicas consumo de memoria](https://uniandes.sharepoint.com/:w:/r/sites/Ingenieradesoftwareparaaplicacionesmviles51/Documentos%20compartidos/General/SEMANA_7/Reporte%20consumo%20de%20memoria.docx?d=w864489246a934013b171a821c15fbe13&csf=1&web=1&e=sd4H81)

## Evitar ANRs
* **Dispatchers:** Se implementa el uso de los dispatcher *IO* y *Main* en todos los ViewModel con Coroutines que solicitan datos al repositorio y que posteriormente requieran actualizar la interfaz de usuario.

* [ANRs](https://uniandes.sharepoint.com/:w:/s/Ingenieradesoftwareparaaplicacionesmviles51/ERtaw47-4MFCryssvP4ucHABjdN1nnX90RY-28fbKA2rZA?e=sT4CqH)

## Accesibilidad
Para mejorar la accesibilidad de nuestra aplicación, utilizamos la herramienta de prueba de accesibilidad. En cada pantalla de nuestra aplicación, generamos un reporte de accesibilidad. Una vez recopiladas todas las recomendaciones, procedimos a realizar los ajustes necesarios. En el siguiente enlace, se puede encontrar las evidencias de las recomendaciones reportadas por la herramienta de prueba de accesibilidad y una breve descripción de los cambios realizados.

* [Reporte Accesibilidad](https://uniandes.sharepoint.com/:w:/s/Ingenieradesoftwareparaaplicacionesmviles51/EWXYP6faVMBGvJ2Ec4L2za8Bz64C01ZI_0wf33OFEhgw2A?e=uWvSR6)
