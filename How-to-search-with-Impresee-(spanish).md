# Cómo buscar con Impresee

Requisitos:

 * Debes tener definido el servidor Impresee un código de aplicación. Por ejemplo, `PUBLIC-UUID`. 
 * Debes obtener una imagen o dibujo del producto a buscar en formato `.jpg` o `.png`. Por ejemplo, `imagen.jpg`.

Para iniciar una búsqueda, debes crear el siguiente mensaje JSON:

```json
{
  "impresee_application_uuid": "PUBLIC-UUID",
  "search_file_filename": "imagen.jpg",
  "search_file_base64": "0lGODlQYXNkYXABAIAAAUiJRCQoSI0FAVkAACEiJBQJZAMDHBa1dAAkJCQSIPsKIXOw=="
}
```

Donde `impresee_application_uuid` es el código de aplicación donde está configurada la búsqueda a realizar. Una aplicación de búsqueda tiene configurado el tipo de búsqueda (foto o sketch), el o los catálojos donde se desea buscar, la cantidad de productos a retornar, si se desea agrupar por categorías, tipo de mensaje de retorno, etc.

Ese mensaje JSON se debe enviar al servicio REST mediante el método `POST` a la URL: `https://api.impresee.com/ImpreseeSearch/api/v1/rest/search/products`

Por ejemplo, por línea de comandor sería:

```bash
curl -H "Content-Type: application/json" -X POST -d "{...json...}" "https://api.impresee.com/ImpreseeSearch/api/v1/rest/search/products" 
```

Ese servicio recibe la consulta, realiza la búsqueda y responde un JSON como este:

```json
{
  "status": 0,
  "search_uid": "e1degze5ad36i4gm",
  "search_time_ms": 1276,
  "products": [{
      "rank": 1,
      "code": "sku_7",
      "images": [{ "code": "image1", "name": "Main Image", "value": "/images/sku_7/image1.jpg", "is_match": true }]
    },{
      "rank": 2,
      "code": "sku_3",
      "images": [{ "code": "image2", "name": "Secondary Image", "value": "/images/sku_3/image2.jpg", "is_match": true }]
    },{
      "rank": 3,
      "code": "sku_5",
      "images": [{ "code": "image1", "name": "Main Image", "value": "/images/sku_5/image1.jpg", "is_match": true }]
    }]
}
```

Este JSON contiene los productos más parecidos visualmente a la consulta. La información mostrada parae cada producto es la ficha del producto que fue registrada en el catálogo XML: id de producto, textos, imágenes, etc. Este mensaje JSON se usar para construir la grilla con los resultados a mostrar al usuario.

## Búsqueda por Texto

Para realizar una búsqueda por texto en el catálogo de productos, por ejemplo `lámparas de pie`, el mensaje JSON a construir sería el siguiente:

```json
{
  "impresee_application_uuid": "PUBLIC-UUID",
  "search_text": "lámparas de pie"
}
```

Este mensaje debe ser enviado al mismo servicio REST de búsqueda de proeuctos descrito anteriormente y el retorno es un JSON con el mismo formato.

## Compresión del envío

La codificación BASE64 aumenta el tamaño de un archivo en hasta un 33%.

Para reducir el tiempo de envío, se debe comprimir en el cliente el mensaje JSON usando el algoritmo `gzip`. Luego, el mensaje comprimido se debe enviar al servidor Impresee adjuntando el header `Content-Encoding: gzip`, para que el servidor primero descomprima el mensaje y luego lo procese.

**Comprimir el mensaje de búsqueda es crítico para lograr buenos tiempos de respuesta**.

## Compresión de la respuesta

El mensaje JSON con el resultado de una búsqueda puede ocupar varios kilobytes.

Para reducir el tiempo de descarga, al iniciar una búsqueda se debe adjuntar el header `Accept-Encoding: gzip` para solicitar al servidor Impresee comprimir la respuesta. Notar que esto es una solicitud y que el servidor puede decidir no usar compresión cuando la respuesta sea muy corta.

Cuando el mensaje de respuesta efectivamente haya sido comprimido, la respuesta contendrá el header `Content-Encoding: gzip` señalando que el retorno es un JSON comprimido con `gzip`. El cliente debe verificar la presencia de ese header, si está presente debe descomprimir la respuesta, en caso contrario la respuesta será el contenido del JSON sin comprimir.

**Comprimir el mensaje de respuesta es crítico para lograr buenos tiempos de respuesta**.
