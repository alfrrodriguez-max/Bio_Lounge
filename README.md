# Bio Lounge — Red de asistentes de IA

> **Estado:** diseño inicial. Este repositorio contiene la base funcional y de seguridad para definir una red de asistentes; todavía no integra modelos, datos ni sistemas de la empresa.

Bio Lounge busca conectar negocios internacionales con asistencia de IA. La propuesta organiza asistentes especializados por actividad y un coordinador que deriva cada solicitud al área adecuada, con permisos y revisión humana para las acciones sensibles.

## Objetivos

- Dar apoyo consistente a las actividades de cada negocio.
- Reutilizar conocimiento autorizado sin mezclar información entre empresas o usuarios.
- Ayudar a redactar, buscar, resumir y preparar tareas; no ejecutar operaciones sensibles sin autorización.
- Poder agregar asistentes e integraciones de forma gradual y medible.

## Diseño propuesto

```text
Persona / canal
      │
      ▼
Coordinador ── verifica identidad, permisos e intención
      │
      ├── Ventas y atención al cliente
      ├── Operaciones y logística
      ├── Marketing y contenidos
      ├── Finanzas y administración
      ├── Recursos humanos
      └── Comercio internacional y documentación
      │
      ├── Conocimiento autorizado de la empresa
      └── Herramientas permitidas + aprobación humana
```

El catálogo es provisional: los asistentes finales deben corresponder a las actividades reales de la empresa. Consulta [el catálogo](docs/asistentes.md), [la arquitectura](docs/arquitectura.md), [la guía de seguridad](docs/seguridad.md) y la [plantilla de levantamiento](docs/levantamiento.md).

## Principios de operación

1. El asistente informa qué sabe y señala cuando le faltan datos; no inventa políticas, precios, disponibilidad ni requisitos legales.
2. Cada negocio y usuario ve únicamente los datos para los que tiene autorización.
3. Por defecto, la IA prepara borradores y recomendaciones. Una persona revisa y aprueba antes de enviar, publicar, comprometer dinero o modificar registros.
4. Las respuestas importantes deben indicar su fuente cuando se basan en documentos internos.
5. Se registran las acciones relevantes para poder auditar y corregir el sistema.

## Etapas sugeridas

1. **Descubrimiento:** completar `docs/levantamiento.md`, priorizar una actividad y designar responsables.
2. **Piloto de consulta:** responder preguntas usando un conjunto pequeño de documentos aprobados; sin acciones externas.
3. **Prueba controlada:** evaluar calidad, permisos, respuestas incorrectas y derivación a una persona.
4. **Integración gradual:** habilitar herramientas de bajo riesgo con permisos mínimos y aprobación explícita.
5. **Ampliación:** sumar actividades según resultados y métricas del piloto.

## Criterios para el primer piloto

- Una actividad frecuente y bien delimitada.
- Documentos actuales, aprobados y con propietario identificado.
- Una persona responsable de verificar respuestas.
- Casos de prueba reales, incluyendo solicitudes ambiguas y fuera de alcance.
- Medición de utilidad, exactitud, derivaciones y errores antes de ampliar el acceso.

## Próximo paso

Completar la plantilla de levantamiento con las actividades reales de Bio Lounge y elegir una para el piloto. No se ha elegido proveedor de IA, tecnología, canales ni sistemas de integración porque esa decisión depende de los procesos, presupuesto y requisitos de privacidad de la empresa.
