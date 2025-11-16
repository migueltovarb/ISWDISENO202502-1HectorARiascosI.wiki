# Historias de Usuario (HU) y Criterios de Aceptación

Las historias de usuario describen la funcionalidad desde la perspectiva del usuario final, detallando las condiciones para considerarlas implementadas con éxito.

## HU01 – Ingreso
Como usuario, quiero registrarme e ingresar para usar la plataforma.

* **Criterios clave:**
    * Email único; contraseña de al menos 8 caracteres; rol requerido.
    * Login válido devuelve **token + rol**.
    * Datos sensibles no son devueltos.

## HU03 – Agendar franja
Como estudiante, quiero reservar un recurso en una franja específica.

* **Criterios clave:**
    * Requiere sesión y valida que el slot siga libre al agendar.
    * Crea reserva en estado **"Programada"** y envía confirmación.
    * En conflicto de disponibilidad, retorna código **409**; en éxito, retorna **201** con datos de la reserva.

## HU06 – Bloquear recursos (profesor)
Como profesor, quiero bloquear recursos/labs por mantenimiento.

* **Criterios clave:**
    * Permite seleccionar alcance, rango de fechas y motivo.
    * Afecta la disponibilidad.
    * Reservas futuras afectadas pasan a “Cancelada por mantenimiento” y se notifica al estudiante.

## Otras Historias de Usuario

| ID | Nombre | Resumen de Requerimiento | Criterios de Aceptación Clave |
| :--- | :--- | :--- | :--- |
| **HU02** | Ver capacidad horaria. | Ver franjas disponibles por laboratorio/recurso. | Filtros por laboratorio, fecha, tipo de recurso. Solo muestra slots libres. |
| **HU04** | Anular reserva. | Anular mi reserva antes del inicio. | Solo el dueño puede anular; si inició, no se permite. Cambia a **“Cancelada”** y envía alerta. |
| **HU05** | Ingreso/Salida. | Registrar ingreso/salida en la franja. | Ingreso permitido de T-10 a T+10 min; fuera de eso, “Expirada”. Al salir, pasa a “Completada”. |
| **HU07** | Lista de espera. | Unirme a la lista de espera de un slot lleno. | Orden por llegada. Al liberarse, notifica al primero con ventana de confirmación. Si confirma, se crea reserva; si no, pasa al siguiente. |
| **HU08** | Mis reservas. | Ver mis reservas y su estado. | Próximas y pasadas ordenadas por fecha. Acciones disponibles según estado. |

---
[[Home | Volver al Índice Principal]]