# Pruebas

## Plan

| Nivel | Qué comprueba | Cantidad |
|---|---|---|
| Dominio | Reglas del lote, de las órdenes y de la cuadratura | 103 |
| Casos de uso y adaptadores | Orden de los pasos y lo que se guarda | 34 |
| Integración | Cada servicio completo, con permisos y base de datos | 65 |
| Pantalla | Componentes, permisos y mensajes | 131 |
| **Total** | | **333, sin fallas** |

## Cobertura de la API

| Parte | Cobertura de líneas |
|---|---|
| Lógica de negocio | 99,1 % |
| Total | 96,2 % |

Medida con JaCoCo el 24 de diciembre de 2026.

## Requerimientos no funcionales

Medidos en un equipo local, con una base de datos temporal.

| Requerimiento | Meta | Resultado |
|---|---|---|
| Rendimiento, con 20 usuarios a la vez | 95 % de las lecturas en menos de 1 s y escrituras en menos de 2 s | 341 ms para el 95 % de las lecturas y 746 ms la escritura más lenta |
| Seguridad | Rechazar accesos no autorizados en menos de 1 s | 200 intentos rechazados, el más lento en 255 ms |
| Fiabilidad | Ninguna operación guardada a medias | Ante una falla provocada no quedó ningún dato parcial |
| Usabilidad | Completar una orden en menos de 3 minutos después de una capacitación | 1 min 37 s y 2 min 52 s, con una persona del equipo de QA |

El resultado de usabilidad es preliminar, porque participó una sola persona y no se midió la tasa de errores.
