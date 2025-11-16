# Historias de Usuario (HU)

Aquí se detallan las historias de usuario del sistema, incluyendo su descripción y criterios de aceptación, extraídas del documento de requerimientos.

---

## HU01 – Ingreso

| Identificador | HU01 |
| :------------ | :---- |
| **Nombre** | Ingreso |
| **Descripción** | Como usuario, quiero registrarme e ingresar para usar la plataforma. |
| **Criterios de Aceptación** | * Email único; contraseña ≥ 8; rol requerido. <br> * Login válido → token + rol. <br> * Datos sensibles no se devuelven. |
| **Wireframe** | |

---

## HU02 – Ver capacidad horaria

| Identificador | HU02 |
| :------------ | :---- |
| **Nombre** | Ver capacidad horaria |
| **Descripción** | Como estudiante/profesor, quiero ver franjas disponibles por laboratorio/recurso. |
| **Criterios de Aceptación** | * Filtros: laboratorio, fecha, tipo de recurso. <br> * Solo muestra slots libres (considera reservas y bloqueos). <br> * Si no hay disponibilidad, mensaje claro. |
| **Wireframe** | |

---

## HU03 – Agendar franja

| Identificador | HU03 |
| :------------ | :---- |
| **Nombre** | Agendar franja |
| **Descripción** | Como estudiante, quiero reservar un recurso en una franja específica. |
| **Criterios de Aceptación** | * Requiere sesión; valida que el slot siga libre. <br> * Crea reserva “Programada”; envía confirmación. <br> * En conflicto → 409; éxito → 201 con datos de la reserva. |
| **Wireframe** | |

---

## HU04 – Anular reserva

| Identificador | HU04 |
| :------------ | :---- |
| **Nombre** | Anular reserva |
| **Descripción** | Como estudiante, quiero anular mi reserva antes del inicio. |
| **Criterios de Aceptación** | * Solo dueño; si inició, no permite. <br> * Cambia a “Cancelada”; envía alerta. |
| **Wireframe** | |

---

## HU05 – Ingreso/Salida

| Identificador | HU05 |
| :------------ | :---- |
| **Nombre** | Ingreso/Salida |
| **Descripción** | Como estudiante, quiero registrar ingreso/salida en la franja. |
| **Criterios de Aceptación** | * Ingreso permitido de T-10 a T+10 min; si no, “Expirada”. <br> * Al salir, pasa a “Completada”. |
| **Wireframe** | |

---

## HU06 – Bloquear recursos (profesor)

| Identificador | HU06 |
| :------------ | :---- |
| **Nombre** | Bloquear recursos (profesor) |
| **Descripción** | Como profesor, quiero bloquear recursos/labs por mantenimiento. |
| **Criterios de Aceptación** | * Selecciona alcance, rango y motivo. <br> * Afecta disponibilidad; reservas futuras afectadas pasan a “Cancelada por mantenimiento” y se notifica. |
| **Wireframe** | |

---

## HU07 – Lista de espera

| Identificador | HU07 |
| :------------ | :---- |
| **Nombre** | Lista de espera |
| **Descripción** | Como estudiante, quiero unirme a la lista de espera de un slot lleno. |
| **Criterios de Aceptación** | * Orden por llegada; al liberarse, se notifica al primero con ventana de confirmación. <br> * Si confirma a tiempo → se crea la reserva; si no → pasa al siguiente. |
| **Wireframe** | |

---

## HU08 – Mis reservas

| Identificador | HU08 |
| :------------ | :---- |
| **Nombre** | Mis reservas |
| **Descripción** | Como usuario, quiero ver mis reservas y su estado. |
| **Criterios de Aceptación** | * Próximas y pasadas ordenadas por fecha. <br> * Acciones disponibles según estado (anular, registrar ingreso). |
| **Wireframe** | |