## Requerimientos Funcionales (RF)

Estos requerimientos definen lo que el sistema debe hacer y se organizaron por funcionalidad clave.

| ID | Descripción | Módulo Relacionado |
| :--- | :--- | :--- |
| **RF01** | [cite_start]Alta e ingreso de usuarios (estudiante/profesor)[cite: 2]. | [cite_start]Módulo de Identidades[cite: 2]. |
| **RF02** | [cite_start]Consulta de capacidad horaria por laboratorio/recurso y fecha[cite: 3]. | [cite_start]Catálogo de Recursos[cite: 3]. |
| **RF03** | [cite_start]Agendamiento de franja: el estudiante elige recurso y horario libre[cite: 4]. | [cite_start]Motor de Agenda[cite: 4]. |
| **RF04** | [cite_start]Anulación de una reserva futura por parte del estudiante[cite: 5]. | [cite_start]Motor de Agenda[cite: 5]. |
| **RF05** | [cite_start]Registro de ingreso/salida (check-in / check-out) dentro de la franja asignada[cite: 6]. | [cite_start]Agenda / Recurso[cite: 6]. |
| **RF06** | [cite_start]Control de aforo por laboratorio y por franja (no superar cupos)[cite: 7]. | [cite_start]Catálogo de Recursos / Agenda[cite: 7]. |
| **RF07** | [cite_start]Bloqueo y desbloqueo de recursos/laboratorios por mantenimiento (profesor)[cite: 8]. | [cite_start]Catálogo de Recursos[cite: 8]. |
| **RF08** | [cite_start]Alertas: confirmaciones, recordatorios, cancelaciones y avisos por mantenimiento[cite: 9]. | [cite_start]Pasarela de Mensajería[cite: 9]. |
| **RF09** | [cite_start]Historial personal de reservas del usuario y estados (Programada, En curso, Completada, Cancelada, Expirada)[cite: 10]. | [cite_start]Agenda[cite: 10]. |
| **RF10** | [cite_start]Lista de espera por franja: si se libera, se notifica al siguiente[cite: 11]. | [cite_start]Motor de Agenda[cite: 11]. |

---
## Requerimientos No Funcionales (RNF)

Estos requerimientos definen los criterios de calidad y las restricciones del sistema.

| ID | Atributo | Descripción |
| :--- | :--- | :--- |
| **RNF01** | [cite_start]Seguridad[cite: 13]. | [cite_start]Contraseñas con hash robusto [cite: 13][cite_start]; endpoints protegidos por token y rol[cite: 13]. |
| **RNF02** | [cite_start]Desempeño[cite: 14]. | [cite_start]Promedio de respuesta **≤ 3 segundos** con 20 usuarios concurrentes consultando disponibilidad[cite: 14]. |
| **RNF03** | [cite_start]Confiabilidad[cite: 15]. | [cite_start]Manejo consistente de errores en JSON [cite: 15][cite_start]; sin fugas de stacktrace[cite: 15]. |
| **RNF04** | [cite_start]Mantenibilidad[cite: 16]. | [cite_start]Separación por módulos (Identidades, Recursos, Agenda, Notificaciones) y puertos/repositorios[cite: 16]. |
| **RNF05** | [cite_start]Trazabilidad[cite: 16]. | [cite_start]Auditoría de operaciones críticas (agendar, anular, bloquear, ingreso/salida)[cite: 16]. |
| **RNF06** | [cite_start]Sesión[cite: 17]. | [cite_start]Expiración por inactividad (p. ej., 30 minutos) y renovación transparente[cite: 17]. |
| **RNF07** | [cite_start]Disponibilidad[cite: 17]. | [cite_start]Servicio de mensajería desacoplado (reintentos y registro en caso de fallo)[cite: 18]. |

---

[[Home | Volver al Índice Principal]]