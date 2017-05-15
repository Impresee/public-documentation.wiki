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

El elemento ``<products>`` contiene una ficha para cada producto disponible. Una posible ficha de producto es la siguiente:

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
      <image ref_code="imagenA" url_image="https://...imagen.jpg"/>
      <image ref_code="imagenB" url_image="https://...imagen.jpg"/>
    </images>
  </product>
```

El codigo de producto es obligatorio y debe ser único dentro del catálogo (puede ser un sku o cualquier otro ID). Los atributos `ref_code=""` hacen referencia a un código de categoría, texto o imagen que debe ser declarado en la seccion `<types>`.

Para que el producto pueda ser encontrado por una búsqueda visual (foto o sketch), se debe incluir al menos un elemento `<image>`.

Para que el producto pueda ser encontrado por una búsqueda de texto, se debe incluir al menos un elemento `<text>`.

Un catalogo de ejemplo que cumple con el schema se [puede descargar aquí] (https://github.com/Impresee/public-documentation/blob/master/ImpreseeCatalog10.Example.xml)

### Actualización del Catálogo

Este archivo XML se envía a un servicio REST para crear o actualizar la base de datos. La primera vez se debe realizar en forma manual para crear una cuenta en el servidor y generar un ID del catálogo que se usa para hacer las búsquedas por foto o sketch.

Este XML se puede enviar cada vez que se desee actualizar el catálogo (por ej. 1 vez al día con los productos activos). El servidor recibe el XML, calcula el diferencial de productos nuevos, descarga sólo esas imágenes usando el atributo "url_image" y actualiza la base de datos de productos.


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