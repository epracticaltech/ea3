# Evolución del proyecto

## Sprints

| Sprint | Fechas | Qué se completó |
|---|---|---|
| 1. Base, acceso y lotes | 29 nov al 13 dic | Base del sistema, inicio de sesión, registro, detalle y aprobación de lotes |
| 2. Órdenes y taller | 4 al 18 dic | Preparar y confirmar órdenes, recibir, registrar tareas y entregar |
| 3. Revisión y cierre | 21 al 24 dic | Revisar, ajustar, anular, cerrar, consultar el historial y descargar |

![Sprints 1 y 2](../imagenes/08-sprints-1-y-2.png)

![Sprint 3 y siguiente entrega](../imagenes/09-sprint-3.png)

## Siguiente entrega

- Gestión de usuarios desde el sistema.
- Corregir o anular un lote antes de que entre al taller.
- Pruebas automatizadas del flujo completo en el navegador.

## Historial de cambios

El código se versiona en dos repositorios privados de la empresa. Esta es la lista de cambios desde que el sistema es
independiente. Se quitaron las claves internas de las tarjetas.

### API, 35 commits

| Fecha | Cambio |
|---|---|
| 27-11-2026 | Mover la API de backend a la raiz del repositorio |
| 29-11-2026 | Agrega Flyway con esquema inicial, datos base y usuarios de prueba |
| 29-11-2026 | Pasa usuario a rol_id y autorizacion por permisos |
| 29-11-2026 | Responde igual al usuario inactivo y documenta el login |
| 29-11-2026 | Ficha de la API de registro de lotes y catalogos |
| 29-11-2026 | Registro de lotes con bitacora y catalogos de categoria y origen |
| 29-11-2026 | Listar lotes con filtros por estado y texto y paginacion |
| 29-11-2026 | Nombres de rol neutros en la base (V3) |
| 29-11-2026 | Codigo vacio con un solo mensaje de validacion |
| 29-11-2026 | Un mensaje de validacion por campo segun prioridad |
| 29-11-2026 | Catalogo de familias por categoria |
| 29-11-2026 | Detalle del lote por familia con totales y edicion |
| 29-11-2026 | Fin de linea LF en todo el repositorio |
| 29-11-2026 | Quita pruebas que solo verifican delegacion o mapeos |
| 29-11-2026 | Aprobar lote, bitacora con foto del detalle e historial |
| 29-11-2026 | Agrega JaCoCo con reporte y meta de 60 por ciento en dominio y casos de uso |
| 02-12-2026 | Docker Compose propio del CDP en el puerto 5455 |
| 04-12-2026 | Base de Flyway rehecha con prefijos y permisos por proceso |
| 04-12-2026 | Backend con los nombres nuevos y login con clave nula invalida |
| 04-12-2026 | Datos del lote en el evento de aprobacion y ruta de specs |
| 09-12-2026 | Borradores de orden: API, topes de cantidad y lotes en preparacion solo para quien los prepara |
| 09-12-2026 | Usuarios activos por rol y semilla con operadores de Taller |
| 09-12-2026 | Usuarios activos por rol y semilla con operadores de Taller (semilla)) |
| 09-12-2026 | Confirmar orden con operador activo, bloqueo del lote y evento en el historial |
| 09-12-2026 | Documentacion de confirmar orden y operadores |
| 11-12-2026 | Bandeja del operador y recepción del material (commit combinado) |
| 16-12-2026 | Registrar tareas y entregar la orden con reglas en el dominio, recibir sin motivo y ficha ampliada |
| 16-12-2026 | Salud de la API, pool y flyway configurables, imagen con version fija y esquema por ambiente |
| 21-12-2026 | Revisar la orden entregada: aceptar, devolver, V3 de intentos y docs |
| 22-12-2026 | Exige explicar y aceptar el descarte total y un minimo en los motivos |
| 22-12-2026 | Documenta las reglas de negocio del modulo de Refaccion |
| 23-12-2026 | Anula una orden, guarda operador e intento en el evento y exige formato L- y G- en el lote |
| 23-12-2026 | Cerrar el lote como procesado conforme |
| 24-12-2026 | Ajustar y cerrar una orden e historial unificado |
| 24-12-2026 | Descargar el cierre del lote en Excel y PDF |

### Aplicación web, 36 commits

| Fecha | Cambio |
|---|---|
| 29-11-2026 | Controla el acceso por permisos en el frontend y agrega pruebas |
| 29-11-2026 | Formatea RUT al escribir y ajusta textos del login |
| 29-11-2026 | Pantalla para registrar lotes con permisos y errores por campo |
| 29-11-2026 | Diseno base: tokens propios, modo claro y oscuro, barra lateral y menu de cuenta |
| 29-11-2026 | Centra formularios y permite cambiar el tema desde el login |
| 29-11-2026 | Listado de lotes con filtros, paginacion y etiqueta de estado |
| 29-11-2026 | Nombres de rol neutros y sin rol en el saludo del inicio |
| 29-11-2026 | Marca del login unida y migas sin repetir el modulo |
| 29-11-2026 | Menu de acciones por fila y errores de formulario compartidos |
| 29-11-2026 | Detalle del lote con familias, totales y modales |
| 29-11-2026 | Fin de linea LF en todo el repositorio |
| 29-11-2026 | Columna de acciones fija y visible en el listado |
| 29-11-2026 | Menu de acciones visible sobre las filas de abajo en la tabla de lotes |
| 29-11-2026 | Aprobar lote y pantalla Historial |
| 04-12-2026 | Comentarios con los nombres nuevos de tablas |
| 04-12-2026 | Pulido de lotes, historial e inicio por rol y ajustes de sesion |
| 09-12-2026 | Pagina Ordenes del lote, modal de orden y acciones por estado |
| 09-12-2026 | Etiqueta con un color por estado, alerta de aviso e iconos nuevos |
| 09-12-2026 | Confirmar orden, columnas operador y en ordenes e historial con ver detalle |
| 09-12-2026 | Diseno de confirmar orden y colores de estado |
| 11-12-2026 | Ajusta componentes compartidos y tokens |
| 11-12-2026 | Agrega Mis ordenes, recepcion y ficha de la orden |
| 11-12-2026 | Reordena columnas por familia y simplifica preparar orden |
| 11-12-2026 | Actualiza guia de diseno con la bandeja del operador |
| 16-12-2026 | Agrega registro de tareas, entrega de la orden y recepcion sin motivo |
| 16-12-2026 | Actualiza guia de diseno con registrar y entregar la orden |
| 16-12-2026 | Ajusta historial, topes de cantidad y textos segun la revision |
| 16-12-2026 | Actualiza guia de diseno con la revision de la historia |
| 16-12-2026 | Imagen del front con nginx que reenvia /api a la API |
| 21-12-2026 | Revisar la orden entregada: ficha, modales, por revisar y ajustes menores |
| 22-12-2026 | Ajustes de la revision: ver mas, trayectoria en vertical y descarte total |
| 22-12-2026 | Trayectoria en grilla y numero de orden en las ordenes del lote |
| 23-12-2026 | Anula una orden, icono en los modales de accion, Ver mas en el Historial y formato del lote |
| 23-12-2026 | Cerrar lote, resultado del lote y motivo flotante |
| 24-12-2026 | Ventana de ajuste, grilla comun e historial unificado |
| 24-12-2026 | Botones para descargar el cierre del lote |
