# Cómo crear un catálogo de productos

El conjunto de productos para realizar la búsqueda se puede definir mediante un archivo CSV. Este archivo contiene la información de todos los productos, categorías, imágenes y textos sobre los que se desea buscar. El archivo CSV posee la siguiente estructura:


| Id  | Título | Url| UrlImagen | [Descripción] | [Precio] | [Categoría] | [Precio normal] |
| ----|--------|-----|----------|---------------|----------|-------------| ----------------|


Cada fila del documento contendrá la información de un producto determinado como se puede ver en el siguiente ejemplo : 

```csv
"sku_1", "PRODUCT 1", "https://my-online-store.com/products/sku_1", "https://my-online-store.com/images/sku_1/image1.jpg", "Product 1 description", "9990", "Category 1"
"sku_2", "PRODUCT 2", "https://my-online-store.com/products/sku_2", "https://my-online-store.com/images/sku_2/image1.jpg", "Product 2 description", "200", "Category 2"
```


Los distintos valores deben estar especificados entre comillas dobles ***('' ")*** separados entre si por una coma ("**,**") siendo los campos encerrados entre **[ ]** opcionales al momento de especificar la información de los productos. En caso de existir un valor opcional no especificado este debe ser dejado en blanco (ejemplo: "valor ,, valor") siempre respetando el orden de las columnas mencionado anteriormente.

* El atributo `Id` define el código de producto y debe ser único dentro del catálogo. Puede ser un SKU o cualquier otro ID. 

* El atributo `Título` corresponde al título o nombre del producto.

* El atributo `Url` corresponde al enlace donde se redireccionara cuando se le haga click al producto.

* El atributo `UrlImagen` debe ser la URL pública que el servidor de Impresee utilizará para descargar la imagen (si es que no se ha descargado previamente).

* El atributo `Descripción` corresponde al texto que entrega mayor información acerca del producto. Este texto es utilizado por la búsqueda textual.

* EL atributo `Precio` corresponde al precio del producto.

* El atributo `Categoría` define la categoría a la que pertenece el producto. Se debe incluir al menos una categoría para que se puedan agrupar resultados de búsqueda por categoría.

## Observaciones

* No se debe introducir una primera fila como encabezado con la categoría de los datos.
* Si el texto de algún atributo contiene una coma (,) este debe estar entre comillas dobles por obligación.
* Si el texto contiene algún carácter especial (saltos de linea, comillas dobles dentro de los textos, entre otros), estos deben encontrarse escapados de la manera correspondiente.


## Ejemplo

Un catálogo de ejemplo se [puede descargar aquí](https://github.com/Impresee/public-documentation/blob/master/ImpreseeCatalog10.Example.csv)
