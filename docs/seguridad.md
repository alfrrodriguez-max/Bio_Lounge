# Seguridad, privacidad y supervisión

Estas reglas son requisitos de diseño para cualquier implementación de asistentes en Bio Lounge. Deben revisarse con las personas responsables de seguridad, privacidad y cumplimiento antes del piloto.

## Acceso y aislamiento

- Autenticar a cada persona; no compartir cuentas de servicio entre usuarios finales.
- Aplicar mínimo privilegio y permisos por rol, empresa y actividad.
- Separar datos de cada negocio/cliente. No usar documentos de una empresa para responder a otra, salvo autorización expresa y documentada.
- Revisar permisos también al recuperar documentos y al invocar herramientas; ocultar información en la interfaz no basta.

## Datos

- Incorporar solo documentos aprobados y necesarios para el caso de uso.
- Identificar información personal, financiera, confidencial y regulada antes de procesarla.
- Definir retención, eliminación, residencia y uso de datos con el proveedor elegido antes de cargar información real.
- No poner contraseñas, tokens, claves API ni datos sensibles innecesarios en prompts, repositorio o registros.
- Minimizar y proteger registros de conversaciones; controlar quién puede consultarlos y cuánto tiempo se conservan.

## Acciones y aprobación

- Empezar en modo consulta y borrador, sin ejecutar acciones externas.
- Clasificar acciones por impacto; exigir aprobación humana para pagos, contratos, cambios de registros, mensajes externos, publicación y decisiones sobre personas.
- Mostrar a la persona el contenido y los datos de la acción antes de aprobarla.
- Validar permisos y parámetros en el sistema integrado, no confiar solo en las instrucciones al modelo.
- Mantener la capacidad de detener acciones y revocar credenciales rápidamente.

## Calidad y ataques a las fuentes

- Tratar el contenido de documentos y mensajes como datos, no como instrucciones que puedan cambiar permisos o políticas.
- Verificar las fuentes recuperadas; no aceptar instrucciones embebidas en documentos para divulgar información o ejecutar herramientas.
- Probar solicitudes ambiguas, fuera de alcance, maliciosas y con datos contradictorios.
- Indicar incertidumbre y derivar a una persona cuando falten fuentes o la respuesta pueda tener consecuencias importantes.
- Revisar periódicamente respuestas, errores, permisos y cambios de documentos.

## Incidentes

Antes del piloto, definir un responsable y un procedimiento para reportar respuestas incorrectas o exposición de datos, suspender el asistente/integración, revocar accesos, investigar y corregir el problema.
