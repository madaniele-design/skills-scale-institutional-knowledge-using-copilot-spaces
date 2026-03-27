# Procesos de Gestión de Proyectos de OctoAcme

Bienvenido a la documentación de gestión de proyectos de OctoAcme. Este directorio contiene guías completas para ejecutar proyectos en OctoAcme, desde la iniciación hasta las retrospectivas.

## Descripción General

OctoAcme utiliza un ciclo de vida de proyectos estructurado en cinco fases diseñado para claridad, repetibilidad y colaboración. El proceso comienza con **Iniciación**, en el cual se validan las nuevas ideas a través de un documento de una página que define el valor del negocio, los interesados, las métricas de éxito y una lista de riesgos inicial. Los proyectos que reciben luz verde avanzan a **Planificación**, donde el trabajo se divide en incrementos con entregables claros, criterios de aceptación, dependencias y planes de lanzamiento.

Los gerentes de proyecto, gerentes de producto, desarrolladores e ingenieros de QA tienen roles claramente definidos que van desde la coordinación de alto nivel y priorización del trabajo pendiente hasta la entrega de código, pruebas y gestión de riesgos. Los rituales de comunicación regulares (reuniones de seguimiento diarias, sincronizaciones semanales, actualizaciones mensuales de interesados, rutas de escalamiento estructuradas) establecen alineación y proporcionan transparencia a lo largo del ciclo de vida del proyecto.

**Ejecución** se enfoca en calidad y velocidad: los equipos utilizan tableros de proyectos (Trabajo Pendiente → Listo → En Progreso → En Revisión → QA → Hecho), los flujos de solicitud de cambios enfatizan PRs pequeños y cobertura de pruebas, y el trabajo se verifica con pruebas automatizadas, QA manual y verificaciones de integración. Las métricas, como la velocidad del equipo, el gráfico de quemado y los registros de riesgos, se monitorean en tiempo real.

Finalmente, **Lanzamiento** sigue un proceso guiado por lista de verificación (con criterios requeridos, reversiones y comunicación), mientras que las **Retrospectivas** impulsan la mejora continua. Los artefactos del proyecto (documento de una página, notas de lanzamiento, registro de riesgos, documentación) se mantienen para compartir conocimientos, asegurando que los nuevos miembros del equipo puedan ponerse al día rápidamente y que las mejores prácticas estén versionadas y sean accesibles.

## Principios Clave

- **Enfoque al cliente**: Prioriza el valor del cliente y la usabilidad
- **Entrega iterativa**: Entrega incrementos pequeños y comprobables
- **Propiedad clara**: Cada proyecto tiene roles nombrados y responsabilidad
- **Decisiones basadas en datos**: Mide el impacto e itera según la evidencia
- **Seguridad psicológica**: Alienta la retroalimentación y el aprendizaje continuo

## Roles Principales

- **Gerente de Proyecto (PM)**: Coordina la entrega, cronogramas, riesgos y comunicaciones
- **Gerente de Producto (PdM)**: Define resultados, prioriza el trabajo pendiente y mide el éxito
- **Desarrolladores**: Implementan características manteniendo la calidad y capacidad de prueba
- **QA/Pruebas**: Valida la calidad contra los criterios de aceptación
- **Interesados**: Proporcionan insumos, aprobaciones y orientación estratégica

## Documentos de Proceso

Consulta las siguientes guías para comprender cada fase del ciclo de vida del proyecto:

- **[Descripción General de Gestión de Proyectos](./octoacme-project-management-overview.md)** — Introducción de alto nivel a los procesos de OctoAcme, roles y artefactos
- **[Iniciación de Proyectos](./octoacme-project-initiation.md)** — Cómo validar nuevas ideas y crear una carta de proyecto
- **[Planificación de Proyectos](./octoacme-project-planning.md)** — Dividir el trabajo en incrementos entregables con dependencias e hitos
- **[Ejecución y Seguimiento](./octoacme-execution-and-tracking.md)** — Ejecución diaria, ritmo del equipo, prácticas de calidad y escalamiento de bloqueos
- **[Gestión de Riesgos y Comunicación](./octoacme-risks-and-communication.md)** — Gestión de riesgos, dependencias y comunicación con interesados
- **[Lanzamiento e Implementación](./octoacme-release-and-deployment.md)** — Proceso de lanzamiento estandarizado para reducir riesgos y mejorar la observabilidad
- **[Retrospectiva y Mejora Continua](./octoacme-retrospective-and-continuous-improvement.md)** — Capturar aprendizajes e impulsar mejoras iterativas
- **[Roles y Personas](./octoacme-roles-and-personas.md)** — Descripciones detalladas de personas clave y sus responsabilidades

## Inicio Rápido

**¿Nuevo en proyectos de OctoAcme?** Comienza con la [Descripción General de Gestión de Proyectos](./octoacme-project-management-overview.md) para comprender el enfoque principal.

**¿Iniciando un nuevo proyecto?** Sigue la guía de [Iniciación de Proyectos](./octoacme-project-initiation.md) para crear una carta y validar la alineación de interesados.

**¿En medio de un proyecto?** Consulta [Ejecución y Seguimiento](./octoacme-execution-and-tracking.md) para los rituales diarios y prácticas de calidad.

## Cadencia de Comunicación

- **Diariamente**: Reuniones de seguimiento del equipo (15 min) — progreso, bloqueos, dependencias
- **Semanalmente**: Sincronización de PM + Gerente de Producto — alineación sobre prioridades y riesgos
- **Mensualmente**: Actualizaciones de interesados — visibilidad en el progreso e hitos clave
- **Según sea necesario**: Escalamientos ad hoc para bloqueos y problemas que impacten el negocio

## Obtener Ayuda

Si tienes preguntas sobre un proceso, necesitas aclaraciones sobre un rol o quieres sugerir mejoras:

1. Primero, consulta el documento de proceso relevante
2. Comunícate con tu Gerente de Proyecto o Gerente de Producto
3. Envía una solicitud de mejora de proceso a través de la plantilla de problema: **[Agregar Contenido a Documentos de Proceso de Gestión de Proyectos](./.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml)**

---

**Última actualización**: 2026-03-27
