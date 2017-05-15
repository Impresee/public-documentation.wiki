# Integración de Impresee

Para utilizar el servicio de búsqueda de Impresee se necesitan tres tareas:

 1. Crear un catálogo de búsqueda de productos
 2. Enviar catálogo de productos al servidor Impresee
 3. Integrar la búsqueda visual en el sitio web o aplicación móvil

## 1. Crear un catálogo de búsqueda de productos

El conjunto de productos para realizar la búsqueda se define por medio de un archivo XML con la siguiente estructura [XML Schema ImpreseeCatalog10.xsd] (https://github.com/Impresee/public-documentation/blob/master/ImpreseeCatalog10.xsd)

Este archivo archivo XML contiene la información de todos los productos, categorías, imágenes y textos sobre los que se desea buscar. En palabras sencillas, el archivo XML contiene esta estructura:

```xml
<catalog>
  <products>
      ...fichas de productos (código, url, categorías, textos e imágenes)...
  </products>
  <types>
    <categories>
        ...jerarquía de categorías válidas...
    </categories>
    <texts>
        ...códigos de textos válidos...
    </texts>
    <images>
        ...códigos de imagenes válidos...
    </images>
  </types>
</catalog>
```


Un catalogo de ejemplo que cumple con el schema se [puede descargar aquí] (https://github.com/Impresee/public-documentation/blob/master/ImpreseeCatalog10.Example.xml)

### Ficha de producto

El elemento ``<products>`` contiene uno o más elementos `<product>` para definir los productos disponible en el catálogo. Una posible ficha de producto es la siguiente:

```xml
  <product code="sku_1" url="http://url-del-producto">
    <categories>
      <category ref_code="categoriaA"/>
      <category ref_code="categoriaB"/>
    </categories>
    <texts>
      <text ref_code="textoA">nombre del producto</text>
      <text ref_code="textoB">la descripción detallada</text>
    </texts>
    <images>
      <image ref_code="imagenA" url_image="https://.../imagen1.jpg"/>
      <image ref_code="imagenB" url_image="https://.../imagen2.jpg"/>
    </images>
  </product>
```

El atributo `code=""` define el código de producto. Es obligatorio y debe ser único dentro del catálogo. Puede ser un SKU o cualquier otro ID. 

El elemento `<image>` define las imágenes del producto. Se debe incluir al menos una imagen para que el producto pueda ser encontrado por una búsqueda visual (foto o sketch). El atributo `url_image=""` debe ser la URL pública que el servidor de Impresee utilizará para descargar la imagen (si es que no se ha descargado previamente).

El elemento `<text>` define los textos del producto. Estos textos son utilizados por la búsqueda textual.

El elemento `<category>` define las categorías a la que pertenece el producto. Se debe incluir al menos una categoría para que se puedan agrupar resultados de búsqueda por categoría.

Los atributos `ref_code=""` hacen referencia a un código de categoría, texto o imagen que debe ser declarado en la seccion `<types>`.

## 2. Enviar catálogo de productos al servidor Impresee

Una vez creado el archivo XML se debe subir al servidor Impresee mediante un servicio REST para actualizar la base de datos. La URL del servicio depende del catálogo y es informado cuando es creado por primera vez. Por ejemplo, el archivo XML del catálogo se se puede actualizar por línea de comandos con la siguiente instrucción:

```sh
curl -X PUT --data-binary @catalog.xml [URL_CATALOGO]
```

Opcionalmente, puede enviarlo el archivo XML en formato comprimido con alguna de las siguientes instrucciones:

```sh
curl -X PUT -H "Content-Encoding: gzip" --data-binary @catalog.xml.gz [URL_CATALOGO]
curl -X PUT -H "Content-Encoding: bzip2" --data-binary @catalog.xml.bz2 [URL_CATALOGO]
```

Cuando el servidor Impresee recibe un archivo de catálogo, se realizan las siguientes acciones:

 * Validar que cumpla el XML Schema.
 * Leer los atributos `url_image=""` y descarga las imágenes que no han sido descargadas previamente.
 * Comparar la información de productos en el XML contra la información en la base de datos y determina los productos a agregar, borrar y actualizar.
 * Actualizar la base de datos de productos.
 * Enviar un correo informando el fin del proceso del archivo.

Dependiendo del tamaño del catálogo, la actualización del catálogo puede demorar entre unos minutos a algunas horas. Se espera que este tipo de actualización se realize *una vez al día*. Si necesita una actualización con mayor frecuencia, contáctenos para obtener más información sobre la API de integración.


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
  "search_uid": "j2megze5api6i2gm",
  "search_time_ms": 1492,
  "products": [{
      "rank": 1,
      "code": "840617",
      "images": [{ "code": "image1", "name": "Imagen 1", "value": "https://api.impresee.com/----/840617.jpg", "is_match": true }]
    },{
      "rank": 2,
      "code": "840618",
      "images": [{ "code": "image1", "name": "Imagen 1", "value": "https://api.impresee.com/----/840617.jpg", "is_match": true }]
    },{
      "rank": 3,
      "code": "1061938",
      "images": [{ "code": "image1", "name": "Imagen 1", "value": "https://api.impresee.com/----/840617.jpg", "is_match": true }]
    }]
}
```

Este JSON contiene los 3 productos más parecidos visualmente a la consulta (se puede configurar si quieren los 20, 100, o más productos más parecidos). La información de cada producto es la misma del XML: id de producto, textos, imágenes, etc. Con ese JSON se puede dibujar la pantalla con los resultados de la búsqueda.

Nosotros podemos guiarlos en cómo obtener la foto o dibujo ya sea en una página web, aplicación móvil Android o iPhone, o como dibujar alguna grilla a partir de ese JSON de resutlados.