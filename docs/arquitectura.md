# Arquitectura propuesta

## Componentes

### 1. Canales de entrada

Una interfaz web, chat interno o canal de atención presenta la solicitud y autentica al usuario. Los canales se incorporan según las herramientas que ya use la empresa.

### 2. Coordinador

- Determina la intención y el área responsable.
- Comprueba que el usuario puede acceder a la actividad y los datos solicitados.
- Deriva a un asistente especializado o pide aclaraciones.
- Devuelve la respuesta con fuentes y, cuando corresponda, solicita aprobación humana.
- No debe recibir permisos para ejecutar todas las acciones de todos los asistentes.

### 3. Asistentes especializados

Cada asistente debe tener una ficha explícita: propósito, usuarios autorizados, fuentes de conocimiento, herramientas permitidas, límites y responsable humano. La primera lista está en `asistentes.md`.

### 4. Conocimiento empresarial

Los documentos se incorporan solo con aprobación de su propietario. Se recomienda registrar para cada fuente: empresa/tenant, área, clasificación, versión, fecha de vigencia y permisos. Las respuestas deben poder rastrearse a las fuentes consultadas. Los datos de distintos negocios no se mezclan por defecto.

### 5. Integraciones y acciones

Las integraciones se habilitan una por una, con permisos mínimos. Separar las operaciones de lectura de las de escritura. Para escrituras, usar una etapa de aprobación humana, validar los datos y guardar un registro del resultado. Nunca guardar secretos o credenciales en instrucciones, documentos o código fuente.

### 6. Evaluación y auditoría

Mantener un conjunto de preguntas de prueba por actividad, registrar métricas de calidad y derivación, revisar errores y permitir desactivar una integración o asistente sin afectar los demás.

## Flujo de una solicitud

1. Autenticar usuario y determinar su empresa, rol y permisos.
2. Clasificar la solicitud; solicitar contexto si falta información.
3. Seleccionar asistente y limitar el acceso a las fuentes autorizadas.
4. Generar respuesta o propuesta de acción; citar fuentes internas cuando se usen.
5. Si hay una acción de riesgo, presentarla para aprobación humana antes de ejecutarla.
6. Guardar el evento necesario para auditoría y mejora, minimizando datos sensibles.

## Decisiones pendientes antes de implementar

- Actividades y procesos concretos de cada negocio.
- Usuarios, roles y separación entre empresas/clientes.
- Canales y sistemas existentes que se quieran integrar.
- Requisitos de privacidad, retención y jurisdicción.
- Proveedor/modelo, presupuesto y entorno de despliegue.
- Responsable de cada asistente y proceso de aprobación.

No se prescribe un framework todavía: hacerlo antes de conocer estos requisitos podría crear una implementación difícil de adaptar o insegura.
