## Requerimientos Funcionales (RF)

Estos requerimientos definen lo que el sistema debe hacer y se organizaron por funcionalidad clave.

| ID | Descripción | Módulo Relacionado |
| :--- | :--- | :--- |
| **RF01** | Alta e ingreso de usuarios (estudiante/profesor). | Módulo de Identidades. |
| **RF02** | Consulta de capacidad horaria por laboratorio/recurso y fecha. | Catálogo de Recursos. |
| **RF03** | Agendamiento de franja: el estudiante elige recurso y horario libre. | Motor de Agenda. |
| **RF04** | Anulación de una reserva futura por parte del estudiante. | Motor de Agenda. |
| **RF05** | Registro de ingreso/salida (check-in / check-out) dentro de la franja asignada. | Agenda / Recurso. |
| **RF06** | Control de aforo por laboratorio y por franja (no superar cupos). | Catálogo de Recursos / Agenda. |
| **RF07** | Bloqueo y desbloqueo de recursos/laboratorios por mantenimiento (profesor). | Catálogo de Recursos. |
| **RF08** | Alertas: confirmaciones, recordatorios, cancelaciones y avisos por mantenimiento. | Pasarela de Mensajería. |
| **RF09** | Historial personal de reservas del usuario y estados (Programada, En curso, Completada, Cancelada, Expirada). | Agenda. |
| **RF10** | Lista de espera por franja: si se libera, se notifica al siguiente[cite: 11]. | [cite_start]Motor de Agenda. |

---
## Requerimientos No Funcionales (RNF)

Estos requerimientos definen los criterios de calidad y las restricciones del sistema.

| ID | Atributo | Descripción |
| :--- | :--- | :--- |
| **RNF01** | Seguridad. | Contraseñas con hash robusto [cite: 13][cite_start]; endpoints protegidos por token y rol. |
| **RNF02** | Desempeño. | Promedio de respuesta **≤ 3 segundos** con 20 usuarios concurrentes consultando disponibilidad. |
| **RNF03** | Confiabilidad. | Manejo consistente de errores en JSON [cite: 15][cite_start]; sin fugas de stacktrace. |
| **RNF04** | Mantenibilidad. | Separación por módulos (Identidades, Recursos, Agenda, Notificaciones) y puertos/repositorios. |
| **RNF05** | Trazabilidad. | Auditoría de operaciones críticas (agendar, anular, bloquear, ingreso/salida). |
| **RNF06** | Sesión. | Expiración por inactividad (p. ej., 30 minutos) y renovación transparente. |
| **RNF07** | Disponibilidad. | Servicio de mensajería desacoplado (reintentos y registro en caso de fallo). |
