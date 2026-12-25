# Arquitectura

## Vista general

El sistema tiene tres partes. La aplicación web es lo que ven los usuarios, la API concentra las reglas del negocio y la base
de datos guarda la información. Solo la API accede a la base.

```mermaid
flowchart LR
    U["Responsables y Taller<br/>navegador"] -->|HTTPS| W["Aplicación web<br/>Angular 22"]
    W -->|"REST con JSON"| A["API<br/>Java 25, Spring Boot 4.1"]
    A -->|"escribe y lee"| D[("PostgreSQL 17")]
    A -->|"al cerrar un lote"| F["Excel y PDF"]
```

## Un monolito modular

La API es una sola aplicación, dividida en módulos con responsabilidades claras. Es simple de desplegar y, al mismo tiempo,
cada parte puede crecer sin mezclarse con las demás.

| Módulo | Responsabilidad |
|---|---|
| Acceso | Inicio de sesión, roles y permisos |
| Catálogos | Categorías, familias, orígenes, procesos y tareas |
| Lotes | Registro, detalle, aprobación, cierre, historial y descarga |
| Órdenes | Preparación, asignación, recepción, tareas, entrega y revisión |
| Compartido | Seguridad, manejo de errores y validaciones comunes |

## Arquitectura hexagonal

Dentro de cada módulo, las reglas están al centro y todo lo técnico se conecta desde afuera.

```mermaid
flowchart LR
    W["Adaptador de entrada<br/>controlador web"] --> PE(["Puerto de entrada<br/>lo que ofrece"])
    PE --> C["Caso de uso<br/>coordina la acción"]
    C --> M["Dominio<br/>reglas del negocio"]
    C --> PS(["Puerto de salida<br/>lo que necesita"])
    AS["Adaptador de salida<br/>base de datos, archivo u otro módulo"] -.->|implementa| PS
```

- **Dominio:** las reglas, por ejemplo cuándo se puede cerrar un lote. No conoce la web ni la base de datos.
- **Casos de uso:** coordinan una acción completa, como confirmar una orden.
- **Puertos:** son acuerdos. Los de entrada dicen qué ofrece el módulo y los de salida, qué necesita.
- **Adaptadores:** conectan un puerto con algo concreto.

## Cómo se comunican dos módulos

Para asignar una orden se necesita la lista de operadores activos, que pertenece al módulo de acceso.

```mermaid
sequenceDiagram
    participant O as Caso de uso de órdenes
    participant S as Puerto de salida de órdenes
    participant E as Puerto de entrada de acceso
    participant A as Caso de uso de acceso
    O->>S: necesito al operador
    S->>E: el adaptador une los dos módulos
    E->>A: usuarios activos con rol Taller
    A-->>O: identificador, RUT y nombre
    O->>O: aplica sus reglas y continúa
```

Órdenes nunca lee las tablas de acceso. Si los usuarios vinieran de otro sistema, bastaría con cambiar el adaptador.

## Decisiones principales

| Decisión | Motivo |
|---|---|
| Permisos por acción y no por rol fijo | Un rol nuevo se crea con datos, sin cambiar código |
| Lo disponible se calcula y no se guarda | Un dato derivado guardado puede quedar desactualizado |
| Historial de solo inserción | Nadie puede modificar lo que ocurrió, ni desde la base de datos |
| Control de versión en cada registro | Si dos personas cambian lo mismo, vale lo primero que se guardó y al otro se le avisa |
| Un generador por formato de archivo | Se puede sumar un formato sin tocar el caso de uso |

## Aplicación web

Cada flujo de trabajo tiene su propia carpeta y se carga cuando el usuario entra a él. Los elementos comunes, como ventanas,
alertas y etiquetas de estado, se comparten. Los menús, las rutas y los botones aparecen según los permisos, y la API vuelve
a comprobarlos en cada solicitud.
