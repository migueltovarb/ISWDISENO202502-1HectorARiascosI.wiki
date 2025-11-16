# Historias de Usuario (HU) y Criterios de Aceptación

Las historias de usuario describen la funcionalidad desde la perspectiva del usuario final, detallando las condiciones para considerarlas implementadas con éxito.

## HU01 – Ingreso
[cite_start]**Como** usuario, **quiero** registrarme e ingresar **para** usar la plataforma[cite: 20].

* **Criterios clave:**
    * [cite_start]Email único; contraseña de al menos 8 caracteres; rol requerido[cite: 21].
    * [cite_start]Login válido devuelve **token + rol**[cite: 22].
    * [cite_start]Datos sensibles no son devueltos[cite: 23].

## HU03 – Agendar franja
[cite_start]**Como** estudiante, **quiero** reservar un recurso en una franja específica[cite: 28].

* **Criterios clave:**
    * [cite_start]Requiere sesión y valida que el slot siga libre al agendar[cite: 29].
    * [cite_start]Crea reserva en estado **"Programada"** y envía confirmación[cite: 30].
    * [cite_start]En conflicto de disponibilidad, retorna código **409** [cite: 31][cite_start]; en éxito, retorna **201** con datos de la reserva[cite: 31].

## HU06 – Bloquear recursos (profesor)
[cite_start]**Como** profesor, **quiero** bloquear recursos/labs por mantenimiento[cite: 38].

* **Criterios clave:**
    * [cite_start]Permite seleccionar alcance, rango de fechas y motivo[cite: 39].
    * [cite_start]Afecta la disponibilidad[cite: 40].
    * [cite_start]Reservas futuras afectadas pasan a **“Cancelada por mantenimiento”** y se notifica al estudiante[cite: 40].

## Otras Historias de Usuario

| ID | Nombre | Resumen de Requerimiento | Criterios de Aceptación Clave |
| :--- | :--- | :--- | :--- |
| **HU02** | [cite_start]Ver capacidad horaria[cite: 24]. | [cite_start]Ver franjas disponibles por laboratorio/recurso[cite: 24]. | [cite_start]Filtros por laboratorio, fecha, tipo de recurso[cite: 25]. [cite_start]Solo muestra *slots* libres[cite: 26]. |
| **HU04** | [cite_start]Anular reserva[cite: 32]. | [cite_start]Anular mi reserva antes del inicio[cite: 32]. | [cite_start]Solo el dueño puede anular; si inició, no se permite[cite: 33]. [cite_start]Cambia a **“Cancelada”** y envía alerta[cite: 34]. |
| **HU05** | [cite_start]Ingreso/Salida[cite: 35]. | [cite_start]Registrar ingreso/salida en la franja[cite: 35]. | [cite_start]Ingreso permitido de T-10 a T+10 min; fuera de eso, **“Expirada”**[cite: 36]. [cite_start]Al salir, pasa a **“Completada”**[cite: 37]. |
| **HU07** | [cite_start]Lista de espera[cite: 41]. | [cite_start]Unirme a la lista de espera de un *slot* lleno[cite: 41]. | [cite_start]Orden por llegada[cite: 42]. [cite_start]Al liberarse, notifica al primero con ventana de confirmación[cite: 42]. [cite_start]Si confirma, se crea reserva; si no, pasa al siguiente[cite: 43]. |
| **HU08** | [cite_start]Mis reservas[cite: 44]. | [cite_start]Ver mis reservas y su estado[cite: 44]. | [cite_start]Próximas y pasadas ordenadas por fecha[cite: 45]. [cite_start]Acciones disponibles según estado[cite: 46]. |

---
[[Home | Volver al Índice Principal]]