# Servicios de la API

Resumen de lo que ofrece la API. Usa REST con JSON, y todos los servicios piden una sesión iniciada, excepto el inicio de sesión.

| Grupo | Servicios | Quién los usa |
|---|---|---|
| Acceso | Iniciar sesión, consultar la sesión vigente | Todos |
| Catálogos | Consultar categorías, familias, orígenes y procesos con sus tareas | Según su rol |
| Lotes | Registrar, buscar, ver, editar datos y detalle, aprobar, cerrar | Responsable del CDP |
| Historial | Ver los eventos de un lote | Responsables |
| Descarga | Obtener el cierre en Excel o PDF | Responsable del CDP |
| Órdenes | Preparar, editar, eliminar un borrador, confirmar con un operador | Responsables |
| Taller | Ver la bandeja, recibir, registrar una tarea, entregar | Operador asignado |
| Revisión | Ver las órdenes por revisar, aceptar, devolver, ajustar, anular | Responsables |

La Responsable de Clasificación y Terminación usa los servicios de órdenes y revisión solo para su proceso.

## Cómo responde

| Código | Cuándo |
|---|---|
| 200 o 201 | La acción se realizó |
| 400 | Falta un dato o no cumple una regla. Indica el campo que se debe corregir |
| 401 | No hay una sesión válida |
| 403 | La persona no tiene permiso |
| 404 | No existe, o la persona no debe saber que existe |
| 409 | El estado actual no permite la acción, o alguien cambió el registro antes |

Cada error de negocio tiene un código propio y un mensaje que la pantalla muestra junto al campo que corresponde.

## Seguridad

- Las contraseñas se guardan cifradas con BCrypt, en una sola dirección.
- La sesión usa un token con vencimiento.
- Cada acción comprueba su permiso en la API, aunque la pantalla ya haya ocultado el botón.
