**Pasos previos**
* Obtener un UUID de aplicación Impresee, el cual corresponde a una cadena de carácteres de largo 36. Un ejemplo de esta cadena sería: `de7926d6-b560-4db1-b3d1-dbd9e2e8a0d3`. Este código se puede generar entrando a [Impresee Console](https://console.impresee.com/Console/), o puedes pedirnos a nostros que generemos uno para ti.
* Obten una imagen `jpg` del producto que buscas (para más detalles ver [recomendaciones de imagen](#image-recommendations) section).

## Request
La búsqueda por imagen de Impresee es un servicio `REST` que toma una UUID de aplicación de Impresee y una imagen de consulta, para buscar en uno o más catálogos. Este servicio se llama al realizar una consulta `POST` a:

`https://api.impresee.com/ImpreseeSearch/api/v1/rest/search/photo/<tu UUID de aplicación impresee>`
<br>

El cuerpo de la consulta es un `JSON` con dos parámetros:

1. `search_file_filename`: Nombre de la imágen de consulta. Este nombre de archivo se utiliza al guardar la imagen en los servidores de Impresee.
2. `search_file_base64`: Imagen de consulta codificada en base64.

Un ejemplo de este `JSON` se puede er abajo

```
{
    "search_file_filename": "query.jpg",
    "search_file_base64":
"/9j/4AAQSkZJRgABAQAAAwADAAD/4QCMRXhpZgAATU0AKgAAAAgABQESAAMAAAABAAEAAAEaAAUAAAABAAAASgEbAAUAAAABAAAAUgEoAAMAAAABAAIAAIdpAAQAAAABAAAAWgAAAAAAAAB/AAAAMgAAAH8AAAAyAAOgAQADAAAAAQABAACgAgAEAAAAAQAAAAGgAwAEAAAAAQAAAAEAAAAA/+0AOFBob3Rvc2hvcCAzLjAAOEJJTQQEAAAAAAAAOEJJTQQlAAAAAAAQ1B2M2Y8AsgTpgAmY7PhCfv/AABEIAAEAAQMBIgACEQEDEQH/xAAfAAABBQEBAQEBAQAAAAAAAAAAAQIDBAUGBwgJCgv/xAC1EAACAQMDAgQDBQUEBAAAAX0BAgMABBEFEiExQQYTUWEHInEUMoGRoQgjQrHBFVLR8CQzYnKCCQoWFxgZGiUmJygpKjQ1Njc4OTpDREVGR0hJSlNUVVZXWFlaY2RlZmdoaWpzdHV2d3h5eoOEhYaHiImKkpOUlZaXmJmaoqOkpaanqKmqsrO0tba3uLm6wsPExcbHyMnK0tPU1dbX2Nna4eLj5OXm5+jp6vHy8/T19vf4+fr/xAAfAQADAQEBAQEBAQEBAAAAAAAAAQIDBAUGBwgJCgv/xAC1EQACAQIEBAMEBwUEBAABAncAAQIDEQQFITEGEkFRB2FxEyIygQgUQpGhscEJIzNS8BVictEKFiQ04SXxFxgZGiYnKCkqNTY3ODk6Q0RFRkdISUpTVFVWV1hZWmNkZWZnaGlqc3R1dnd4eXqCg4SFhoeIiYqSk5SVlpeYmZqio6Slpqeoqaqys7S1tre4ubrCw8TFxsfIycrS09TV1tfY2dri4+Tl5ufo6ery8/T19vf4+fr/2wBDABQODxIPDRQSEBIXFRQYHjIhHhwcHj0sLiQySUBMS0dARkVQWnNiUFVtVkVGZIhlbXd7gYKBTmCNl4x9lnN+gXz/2wBDARUXFx4aHjshITt8U0ZTfHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHx8fHz/3QAEAAH/2gAMAwEAAhEDEQA/AOMooooA/9k=" 
}
```

La codificación BASE64 aumenta el tamaño de un archivo en hasta un 33%.

Para reducir el tiempo de envío, se debe comprimir en el cliente el mensaje JSON usando el algoritmo `gzip`. Luego, el mensaje comprimido se debe enviar al servidor Impresee adjuntando el header `Content-Encoding: gzip`, para que el servidor primero descomprima el mensaje y luego lo procese.

**Comprimir el mensaje de búsqueda es crítico para lograr buenos tiempos de respuesta**.


## Recomendaciones de image
Para obtener buenos resultados tanto en la búsqueda como en los tiempos de subida hay dos configuraciones que deben tomarse:
1. Tamaño y calidad de la imagen: Imágenes grandes y de alta resolución tienden a tener tamaños altos (en términos de megabytes). Subir imágenes de estas características puedo tomar mucho tiempo sin entregar ventajas en la calidad de los resultados.\
Recomendamos redimensionar y cambiar la calidad de la imagen antes de codificarla en base64. Los valores recomendados son:
* Lado más largo de 480 pixeles.
* Calidad de 75%.

Esto debería resultar en un tamaño de archivo cercano a `50KB`.

2. El objeto en la imagen de búsqueda debe estar centrado: Para obtener buenos resultados de búsqueda el objeto de interés debe esta en el centro de la imagen. Por ejemplo ver la Figura 1.
![Entradas correctas e incorrectas](https://raw.githubusercontent.com/Impresee/public-documentation/master/img/cropped_image.jpg)

_Figure 1: Representación de como se ven una entrada incorrecta y una incorrecta, respectivamente_

Notar que esto significa que las imágenes deben **cortarse** antes de realizar la búsqueda, para que la mayoría del objeto de interés quede dentro del corte.

## Respuesta
Una vez realizada la búsqueda, el servidor retornará un `JSON` con los siguientes campos:
* `status`: Estatus de término del proceso de búsqueda. 0 significa que no hubo erros, mientras que 1 significa que la búsqueda terminó en error.
* `error_message`: Vacio si el valor de `status` es 0.
* `search_type`: En este caso siempre será `Image`.
* `server_url`: URL Base del servidor.
* `query_url`: URL (con respecto a `server_url`) donde se puede encontrar la consulta.
* `search_uid`: Id único de la búsqueda.
* `search_time_ms`: Tiempo (en milisegundos) que tomó la búsqueda.
* `products`: Lista de productos resultantes de la búsqeuda. El arreglo está ordenado por el parecido de sus imagénes a la consulta, lo que significa que el primer producto es el más similar. Cada producto tiene 5 campos:
  * `rank`: Rango de similitud a la consulta. Un valor de 1 indica que el producto es el más similar a la consulta.
  * `catalog`: Catálogo al que pertenece el producto.
  * `code`: SKU (o código de producto) entregado en e product feed.
  * `url`: URL del producto.
  * `images`: Lista con las imágenes del producto. Cada uno tiene 4 campos:
    * `code`: código de la imagen. 
    * `name`: nombre asignado al código de la imagen.
    * `value`: URL del thumbnail de la imagen (con respecto a `server_url`)
    * `is_match`: true si está imagen es la que es más parecida a la consulta, de otra forma es false.


La Figura 3 muestra un ejemplo de un resultado de búsqueda:
```
{
    "status":0,"error_message":"",
    "search_uid":"jlqqxhelapnvi3d0",
    "application_uuid":"30ed69f4-d55c-43cb-bd9e-eeee621b09d3",
    "search_time_ms":1370,
    "search_type":"Image",
    "server_url":"https:\/\/api.impresee.com",
    "query_url":"\/MediaServer\/q\/jlqqxhelapnvi3d0\/q.jpg",
    "products":[
        {
            "rank":1,
            "catalog":"ASOS",
            "code":"1110104",
            "url":"http:\/\/us.asos.com\/vesper\/vesper-two-in-one-printed-pencil-dress\/prd\/8365378",
            "images":[
                {
                    "code":"image1",
                    "name":"Imagen 1",
                    "value":"\/MediaServer\/t\/CRANBERRY_CHIC\/ASOS\/_jpg_\/images.asos-media.com\/products\/vesper-two-in-one-printed-pencil-dress\/8365378-1-black__XXL_.jpg.jpg",
                    "is_match":true
                }
            ]
        },
        {
            "rank":2,
            "catalog":"ASOS",
            "code":"1260018",
            "url":"http:\/\/us.asos.com\/glamorous\/glamorous-black-studded-skinny-western-belt\/prd\/9590812",
            "images":[
                {
                    "code":"image1",
                    "name":"Imagen 1",
                    "value":"\/MediaServer\/t\/CRANBERRY_CHIC\/ASOS\/_jpg_\/images.asos-media.com\/products\/glamorous-black-studded-skinny-western-belt\/9590812-1-black__XXL_.jpg.jpg",
                    "is_match":true
                }
            ]
        }
}
```

## Compresión de la respuesta

El mensaje JSON con el resultado de una búsqueda puede ocupar varios kilobytes.

Para reducir el tiempo de descarga, al iniciar una búsqueda se debe adjuntar el header `Accept-Encoding: gzip` para solicitar al servidor Impresee comprimir la respuesta. Notar que esto es una solicitud y que el servidor puede decidir no usar compresión cuando la respuesta sea muy corta.

Cuando el mensaje de respuesta efectivamente haya sido comprimido, la respuesta contendrá el header `Content-Encoding: gzip` señalando que el retorno es un JSON comprimido con `gzip`. El cliente debe verificar la presencia de ese header, si está presente debe descomprimir la respuesta, en caso contrario la respuesta será el contenido del JSON sin comprimir.

**Comprimir el mensaje de respuesta es crítico para lograr buenos tiempos de respuesta**.