# Actualizar un catálogo de búsqueda en el servidor Impresee

Una vez creado el archivo XML con los productos disponibles, se debe subir al servidor Impresee mediante un servicio REST para actualizar la base de datos. La URL del servicio depende del catálogo y es informado cuando se registra la cuenta de usuario. 

Un archivo XML se puede enviar al servidor por la línea de comandos con la siguiente instrucción:

```sh
curl -X PUT --data-binary @catalog.xml [URL_ACTUALIZACION]
```

Opcionalmente, se puede enviar el archivo XML en formato comprimido con alguna de las siguientes instrucciones:

```sh
curl -X PUT -H "Content-Encoding: gzip" --data-binary @catalog.xml.gz [URL_ACTUALIZACION]
curl -X PUT -H "Content-Encoding: bzip2" --data-binary @catalog.xml.bz2 [URL_ACTUALIZACION]
```

Cuando el servidor Impresee recibe un archivo de catálogo, se realizan las siguientes acciones:

 * Validar que cumpla el XML Schema.
 * Leer los atributos `url_image=""` y descarga las imágenes que no han sido descargadas previamente.
 * Comparar la información de productos en el XML contra la información en la base de datos y determina los productos a agregar, borrar y actualizar.
 * Actualizar la base de datos de productos.
 * Enviar un correo informando el fin del proceso del archivo.

Dependiendo del tamaño del catálogo, la actualización del catálogo puede demorar entre unos minutos a algunas horas. Se espera que este tipo de actualización se realize una vez al día.

Si se necesita una actualización con mayor frecuencia que una vez al día, contáctenos para obtener más información sobre la API de integración.
