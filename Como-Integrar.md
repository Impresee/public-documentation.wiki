# Integración de Impresee

Para utilizar el servicio de búsqueda de Impresee se necesitan dos tareas:

 1. Definir el catálogo de productos
 2. Integrar la búsqueda visual en el sitio web o aplicación móvil

## 1. Definir el catálogo de productos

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

### Actualización del Catálogo

Una vez creado el archivo XML se debe subir al servidor Impresee mediante un servicio REST para actualizar la base de datos. 

El servidor Impresee recibe el XML:

 * Valida que cumpla el XML Schema.
 * Revisa los atributos `url_image=""` y descarga las imágenes que no han sido descargadas previamente.
 * Compara la información de productos en el XML contra la información en la base de datos para determinar los productos a agregar, borrar y actualizar.
 * Actualiza la base de datos de productos.
 * Envía un correo confirmando el proceso del archivo.

La URL del servicio primera vez se debe realizar en forma manual para crear una cuenta en el servidor y generar un ID del catálogo que se usa para hacer las búsquedas por foto o sketch. 

Este XML se puede enviar cada vez que se desee actualizar el catálogo (por ej. 1 vez al día con los productos activos).

# 2) Integración con sitio web o aplicación móvil

En el sitio web o aplicación móvil deben obtener una foto o dibujo desde el usuario (ya sea mediante un upload o usando la cámara del celular) y deben generar el siguiente mensaje JSON:

{
  "impresee_application_uuid": "abc-abc-123",  //EL ID DEL CATALOGO
  "search_text": "lámparas",                   //TEXTO DE BUSQUEDA (sólo si quieren usar nuestro buscador por texto)
  "search_file_filename": "foto.jpg",          //NOMBRE DE IMAGEN (cualquier nombre de archivo que quieran)
  "search_file_base64": "0lGODlQABAIAAAOw==",  //LOS BYTES DE LA IMAGEN EN BASE64
}

Ese mensaje JSON se debe enviar al servicio REST que está en la URL: https://api.impresee.com/ImpreseeSearch/api/v1/rest/search/products
Ese servicio recibe la consulta, realiza la búsqueda y responde un JSON como este:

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

Este JSON contiene los 3 productos más parecidos visualmente a la consulta (se puede configurar si quieren los 20, 100, o más productos más parecidos). La información de cada producto es la misma del XML: id de producto, textos, imágenes, etc. Con ese JSON se puede dibujar la pantalla con los resultados de la búsqueda.

Nosotros podemos guiarlos en cómo obtener la foto o dibujo ya sea en una página web, aplicación móvil Android o iPhone, o como dibujar alguna grilla a partir de ese JSON de resutlados.