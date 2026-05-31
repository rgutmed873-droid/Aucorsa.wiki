
# Manual de Usuario de Aucorsa

## Pantalla principal
La aplicación se abre con una ventana que tiene pestañas: Bus, Drivers, Lugar, Route.

## Añadir un Bus
1. Ve a la pestaña **Bus**.
2. Haz clic en **Añadir**.
3. Introduce matrícula, tipo y licencia.
4. Confirma con **Añadir**.

## Añadir un Conductor
1. Pestaña **Drivers** → **Añadir**.
2. Rellena número, nombre y apellido.
3. Guardar.

## Ver detalle del conductor y añadir foto
- Haz doble clic en un conductor de la tabla.
- Usa los botones **<<** y **>>** para navegar.
- Pulsa **Editar** para cambiar nombre/apellido.
- Pulsa **Cargar imagen** y selecciona un JPG o PNG. La imagen se copiará a la carpeta `Imagenes/` y se guardará en la BD.

## Gestionar Lugares
- Pestaña **Lugar**: similar a buses.

## Gestionar Rutas
- **Route** → **Añadir**: selecciona bus, conductor, lugar y día.
- **Modificar**: solo permite cambiar el día (porque la clave compuesta no se puede modificar directamente).

## Eliminar registros
Selecciona la fila y pulsa **Borrar**.

## Solución de problemas
- **Error de conexión (1001)**: revisa que MySQL esté activo y las credenciales en `ConnectionBBDD.java`.
- **Imagen no visible**: asegúrate de que la carpeta `Imagenes/` existe y el archivo se copió correctamente.

## Imágenes del uso de la Aplicación
- En está imagen se puede ver que lo primero que nos muestra la aplicación es los datos de los diferentes Buses que es la primera pestaña que nos coge la aplicación
<img width="1599" height="899" alt="WhatsApp Image 2026-05-30 at 10 59 02" src="https://github.com/user-attachments/assets/62050ef0-bd30-4543-924f-0e349e596ef9" />

- En está imagen si en la pestaña de arriba le damos añadir en cualquiera de las otras pestañas que tiene el menú pero en este caso seguimos con bus y por lo tanto nos aparecerá un nueva ventana en el que poder introducir nuevos datos para un bus
<img width="1599" height="899" alt="WhatsApp Image 2026-05-30 at 10 59 17" src="https://github.com/user-attachments/assets/3e97d410-b993-4587-bf0d-5c151cd63b76" />
- En la siguiente imagen para comprobar la pestaña de Route que es la tabla que tiene las relaciones ternarias se ha comprobado también añadiendo una ruta en la que se pueda guardar en la base de datos con los diferentes datos de las otras tres tablas
<img width="1599" height="899" alt="WhatsApp Image 2026-05-30 at 10 59 37" src="https://github.com/user-attachments/assets/71416716-6a71-427c-8f7f-5d5853d6386d" />
- Aquí vamos a comprobar como la pestaña Lugar vamos a modificar los datos y a guardarlos en la propia base de datos pero ante todo que no hay ningún tipo de error que no se pueda subsanar
<img width="1599" height="899" alt="WhatsApp Image 2026-05-30 at 10 59 56" src="https://github.com/user-attachments/assets/1376d615-13c7-4cb5-95ed-e186402c2978" />
- Por último esta pestaña se abre cuando le das doble click en algún conductor de nuestra base de datos y se nos abre una nueva ficha de conductor para editarla en ella podemos cargar la foto del propio conductor al igual que los nuevos datos que se le asignen a ese conductor
<img width="1599" height="899" alt="WhatsApp Image 2026-05-30 at 11 00 14" src="https://github.com/user-attachments/assets/dd7e8307-ad54-48f9-a830-b4b13f773dca" />