# Modelo de datos

Vista conceptual del modelo. Está normalizado hasta la tercera forma normal.

```mermaid
erDiagram
    ROL ||--o{ USUARIO : tiene
    ROL }o--o{ PERMISO : agrupa
    CATEGORIA ||--o{ FAMILIA : contiene
    PROCESO ||--o{ TAREA : contiene
    ORIGEN ||--o{ LOTE : "llega desde"
    CATEGORIA ||--o{ LOTE : clasifica
    LOTE ||--o{ DETALLE : "se compone de"
    FAMILIA ||--o{ DETALLE : describe
    DETALLE ||--o{ ORDEN : "se reparte en"
    PROCESO ||--o{ ORDEN : define
    USUARIO ||--o{ ORDEN : trabaja
    ORDEN ||--|{ TAREA_DE_ORDEN : incluye
    TAREA ||--o{ TAREA_DE_ORDEN : "se realiza en"
    ORDEN ||--o{ RESULTADO : "registra por intento"
    LOTE ||--o{ HISTORIAL : registra
```

| Grupo | Qué guarda |
|---|---|
| Seguridad | Usuarios, roles y permisos |
| Catálogos | Las listas que se eligen en pantalla: categorías, familias, orígenes, procesos y tareas |
| Refacción | El lote y su detalle, las órdenes con sus tareas, los resultados de cada entrega y el historial |

## Reglas que asegura la base de datos

- El número de lote no se repite entre los lotes vigentes.
- Una familia aparece una sola vez en cada lote.
- Las cantidades no pueden ser negativas.
- Una orden asignada siempre tiene operador, y una anulada siempre tiene motivo.
- El historial solo admite registros nuevos. No se puede modificar ni borrar.

## Cuadratura

Para cada familia de un lote siempre se cumple:

**Declarado + Agregado ± Diferencia = Disponible + En órdenes + Descarte + Limalla + Merma**

Al cerrar el lote, lo disponible pasa a ser su resultado final.

## Estados

**Lote**

```mermaid
stateDiagram-v2
    direction LR
    [*] --> EnPreparacion
    EnPreparacion --> Aprobado: aprobar
    Aprobado --> EnTaller: primera orden confirmada
    EnTaller --> ProcesadoConforme: cerrar
    ProcesadoConforme --> [*]
```

**Orden**

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Borrador
    Borrador --> Asignada: confirmar
    Asignada --> EnProceso: recibir
    EnProceso --> Entregada: entregar
    Entregada --> Cerrada: aceptar o ajustar
    Entregada --> Devuelta: devolver
    Devuelta --> Entregada: volver a entregar
    Devuelta --> Cerrada: ajustar
    Asignada --> Anulada: anular
    EnProceso --> Anulada: anular
    Entregada --> Anulada: anular
    Devuelta --> Anulada: anular
    Cerrada --> [*]
    Anulada --> [*]
```
