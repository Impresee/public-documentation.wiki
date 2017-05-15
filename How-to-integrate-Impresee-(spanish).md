# Integración de Impresee

Para utilizar el servicio de búsqueda de Impresee se necesitan tres tareas:

 1. Crear un catálogo de búsqueda de productos
 2. Enviar catálogo de productos al servidor Impresee
 3. Integrar la búsqueda visual en el sitio web o aplicación móvil


# 2) Integración con sitio web o aplicación móvil

Para realizar una búsqueda visual, primero se debe obtener una foto o dibujo desde el usuario. Esto se puede realizar En un sitio web esto puede ser mediante:

 * `<input type="file">` o `<canvas>` en HTML. Mediante JavaScript se puede recuperar los bytes de la imagen seleccionada o del dibujo del usuario.
 * `UIImagePickerController` en iOS, para obtener fotos de la cámara o de la biblioteca.
 * `Intent.ACTION_PICK` en Android, para obtener fotos de la cámara o de la biblioteca.

Notar que las imágenes o dibujos deben ser convertidos a imagen formato `.jpg` o `.png` (sin transparencia).

Una vez obtenida la imagen se deben generar el siguiente mensaje JSON:

```json
{
  "impresee_application_uuid": "PUBLIC-UUID",
  "search_file_filename": "imagen.jpg",
  "search_file_base64": "0lGODlQYXNkYXABAIAAAUiJRCQoSI0FAVkAACEiJBQJZAMDHBa1dAAkJCQSIPsKIXOw=="
}
```

Donde `impresee_application_uuid` es el código de la aplicación de búsqueda que es creado al momento de configurar la apliciación. Una aplicación de búsqueda tiene configurado el catálgo de búsqueda, el tipo de búsqueda (foto o sketch), información de retorno, etc.

Para el caso de búsqueda por texto, el mensaje sería el siguiente:

```json
{
  "impresee_application_uuid": "PUBLIC-UUID",
  "search_text": "lámparas"
}
```

Ese mensaje JSON se debe enviar al servicio REST mediante el método `POST` a la URL: `https://api.impresee.com/ImpreseeSearch/api/v1/rest/search/products`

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

Este JSON contiene los productos más parecidos visualmente a la consulta. La información de cada producto es la ficha del producto que fue registrada en el catálogo XML: id de producto, textos, imágenes, etc. Se configura en el servidor Impresee la cantidad de productos a retornar, el tipo de búsqueda a realizar (foto, sketch), si se desea agrupar por categorías, etc.

El mensaje JSON con el resultado de la búsqueda se debe leer para construir la grilla con los resultados de búsqueda para mostrar al usuario.

