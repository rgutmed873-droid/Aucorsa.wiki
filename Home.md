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
