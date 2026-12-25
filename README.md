# Módulo de Refacción del CDP

Sistema web que acompaña el trabajo de refacción de un Centro de Distribución y Producción (CDP) de joyería. Registra el
material que llega, reparte el trabajo entre los operadores del taller, compara lo que entra con lo que sale y deja un
respaldo al cerrar cada lote.

Proyecto final de **Taller de Integración Profesional**, Ingeniería en Informática, Instituto Profesional San Sebastián, 2026.
Desarrollado por **Eliú Martínez**.

![Pantalla de inicio](imagenes/01-inicio.png)

## Documentos

| Documento | Para quién | Contenido |
|---|---|---|
| [Manual de usuario](Manual_de_usuario_CDP.pdf) | Quienes usan el sistema | El flujo completo por rol, con capturas y casos especiales |
| [Informe ejecutivo](Informe_ejecutivo_CDP.pdf) | Cualquier persona | El problema, la solución y su impacto, en dos páginas |
| [Arquitectura](docs/arquitectura.md) | Equipo técnico | Cómo está construido el sistema y por qué |
| [Modelo de datos](docs/modelo-de-datos.md) | Equipo técnico | Qué información se guarda y cómo se relaciona |
| [Servicios de la API](docs/api.md) | Equipo técnico | Qué ofrece la API y cómo responde |
| [Pruebas](docs/pruebas.md) | Equipo técnico | Plan, cobertura y mediciones |
| [Evolución del proyecto](docs/evolucion.md) | Evaluación | Sprints, historias y avance del desarrollo |

## Video

Presentación del proyecto y demostración del flujo completo, 18 minutos: **[ver el video](https://drive.google.com/file/d/1rg4bjc_5oxYuAHySNQa3F0FxZSDP1YHQ/view?usp=sharing)**.

| Minuto | Presentación | Minuto | Demostración |
|---|---|---|---|
| 0:00 | Presentación y contexto | 10:00 | Registrar y aprobar un lote |
| 1:09 | El problema | 11:26 | Asignar una orden |
| 2:15 | La solución | 12:49 | Trabajo del operador |
| 3:27 | Cómo se organizó el trabajo | 16:01 | Revisar una diferencia |
| 4:05 | Arquitectura y ejemplo en el código | 16:38 | Cerrar el lote |
| 7:21 | La aplicación web | 17:02 | Descargar el respaldo en PDF |
| 8:13 | Propuesta en la nube | 17:43 | Conclusiones |
| 8:59 | Pruebas y resultados | | |

## Por qué no está el código

El código pertenece a la empresa donde se realizó la práctica y es parte de un producto que seguirá en desarrollo, por lo que
no puede publicarse. Este repositorio reúne la documentación, y el sistema en funcionamiento se muestra en el video.

## Qué hace

1. **Registrar:** el Responsable ingresa el lote con su guía y sus familias de joyas, y lo aprueba.
2. **Asignar:** prepara órdenes de trabajo y las confirma con un operador.
3. **Trabajar:** el operador recibe el material, registra cada tarea y entrega la orden.
4. **Revisar:** el Responsable acepta, devuelve, ajusta o anula.
5. **Cerrar:** el lote queda con su resultado final y se descarga su respaldo en Excel o PDF.

| Registrar una tarea | Revisar una orden |
|---|---|
| ![Registrar una tarea](imagenes/04-registrar-tarea.png) | ![Revisar una orden](imagenes/05-revisar-orden.png) |

## Tecnologías

| Parte | Tecnología |
|---|---|
| Aplicación web | Angular 22, TypeScript |
| API | Java 25, Spring Boot 4.1 |
| Base de datos | PostgreSQL 17, migraciones con Flyway |
| Pruebas | JUnit 5, Mockito, Spring Boot Test, JaCoCo, Vitest |
| Ejecución | Docker y Docker Compose |

## Instalación y ejecución

Estos pasos corresponden a un equipo que ya tiene acceso al código.

**Requisitos:** Docker, Java 25, Node.js 22.22.3 o superior, y pnpm 11.

1. En el proyecto de la API, copiar `.env.example` como `.env` y completar la clave de la base de datos y el secreto de las sesiones.
2. Levantar la base de datos:

   ```bash
   docker compose up -d db
   ```

3. Iniciar la API. Al arrancar crea las tablas y, en desarrollo, los usuarios de prueba:

   ```bash
   ./mvnw spring-boot:run
   ```

4. En el proyecto de la aplicación web, instalar las dependencias e iniciarla:

   ```bash
   pnpm install
   pnpm start
   ```

5. Abrir `http://localhost:4200` en el navegador.

Para ejecutar las pruebas: `./mvnw verify` en la API y `pnpm test` en la aplicación web.

## Estado

El flujo principal está completo, con los diez requerimientos funcionales implementados. El siguiente paso es la
certificación del equipo de QA. Las cuentas, los nombres y los datos de las imágenes son de prueba.
