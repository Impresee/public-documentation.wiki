# Integración de Impresee

Para utilizar el servicio de búsqueda de Impresee, primero se debe definir el catálogo de productos disponibles en la tienda:

 1. [Definir el catálogo de productos disponibles para buscar](How-to-create-a-catalog-(spanish)). Consiste en crear un XML con el listado de productos disponibles.
 2. [Enviar catálogo de productos al servidor Impresee](How-to-update-a-catalog-(spanish)). Consiste en enviar el catálogo de productos al servidor Impresee.

Una vez definido el catálogo se debe integrar el buscador visual con el sitio web o aplicación móvil. Para esto, primero se debe obtener una foto o dibujo desde el usuario mediante alguna de las siguientes técnicas:

 * `<input type="file">` o `<canvas>` en HTML. Mediante JavaScript se puede recuperar los bytes de la imagen seleccionada o del dibujo del usuario.
 * `UIImagePickerController` en iOS, para obtener fotos de la cámara o de la biblioteca.
 * `Intent.ACTION_PICK` en Android, para obtener fotos de la cámara o de la biblioteca.

Notar que las imágenes o dibujos deben ser convertidos a imagen formato `.jpg` o `.png` sin transparencia.

Una vez obtenida la imagen de consulta se debe utilizar la API de búsqueda para realizar una búsqueda visual:

 * [Cómo usar la API de búsqueda](How-to-search-with-Impresee-(spanish)).

## Aplicación web de ejemplo

Una aplicación web de ejemplo que integra Impresee en un sitio web se puede revisar acá: 

* [Aplicación Web de Ejemplo](https://api.impresee.com/ImpreseeWebSearch/f5fed9fb-8415-4e8d-bcab-898bd53ddfce)

## API de Búsqueda

Se puede navegar la documentación detallada de la API de búsqueda en:

 * https://api.impresee.com/ImpreseeSearch/swagger/
