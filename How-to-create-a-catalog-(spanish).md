# Cómo crear un catálogo de productos

El conjunto de productos para realizar la búsqueda se define por medio de un archivo XML. Este archivo archivo XML contiene la información de todos los productos, categorías, imágenes y textos sobre los que se desea buscar. El archivo XML contiene esta estructura:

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

## Ficha de producto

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

El atributo `code=""` define el código de producto. Es obligatorio y debe ser único dentro del catálogo. Puede ser un SKU o cualquier otro ID. El atributo `url=""` es la URL a la página del e-commerce con el detalle del producto.

El elemento `<image>` define las imágenes del producto. Se debe incluir al menos una imagen para que el producto pueda ser encontrado por una búsqueda visual (foto o sketch). El atributo `url_image=""` debe ser la URL pública que el servidor de Impresee utilizará para descargar la imagen (si es que no se ha descargado previamente).

El elemento `<text>` define los textos del producto. Estos textos son utilizados por la búsqueda textual.

El elemento `<category>` define las categorías a la que pertenece el producto. Se debe incluir al menos una categoría para que se puedan agrupar resultados de búsqueda por categoría.

Los atributos `ref_code=""` hacen referencia a un código de categoría, texto o imagen que debe ser declarado en la seccion `<types>`.

## XML Schema

La estructura del archivo XML está definido en el XML Schema [ImpreseeCatalog10.xsd](https://github.com/Impresee/public-documentation/blob/master/ImpreseeCatalog10.xsd)

## Ejemplo

Un catalogo de ejemplo que cumple con el XML Schema [puede descargar aquí](https://github.com/Impresee/public-documentation/blob/master/ImpreseeCatalog10.Example.xml)
