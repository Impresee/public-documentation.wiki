# Integración de Impresee

Para utilizar el servicio de búsqueda de Impresee se necesitan tres tareas:

 1. Crear un catálogo de búsqueda de productos
 2. Enviar catálogo de productos al servidor Impresee
 3. Integrar la búsqueda visual en el sitio web o aplicación móvil


Para realizar una búsqueda visual, primero se debe obtener una foto o dibujo desde el usuario. Esto se puede realizar En un sitio web esto puede ser mediante:

 * `<input type="file">` o `<canvas>` en HTML. Mediante JavaScript se puede recuperar los bytes de la imagen seleccionada o del dibujo del usuario.
 * `UIImagePickerController` en iOS, para obtener fotos de la cámara o de la biblioteca.
 * `Intent.ACTION_PICK` en Android, para obtener fotos de la cámara o de la biblioteca.

Notar que las imágenes o dibujos deben ser convertidos a imagen formato `.jpg` o `.png` (sin transparencia).

