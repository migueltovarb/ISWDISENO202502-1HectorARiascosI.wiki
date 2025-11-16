# Historias de Usuario (HU)

Aquí se detallan las historias de usuario del sistema, incluyendo su descripción y criterios de aceptación y el respectivo Wireframe.

---

## HU01 – Ingreso

| Identificador | HU01 |
| :------------ | :---- |
| **Nombre** | Ingreso |
| **Descripción** | Como usuario, quiero registrarme e ingresar para usar la plataforma. |
| **Criterios de Aceptación** | * Email único; contraseña ≥ 8; rol requerido. <br> * Login válido → token + rol. <br> * Datos sensibles no se devuelven. |
| **Wireframe** | <img width="921" height="471" alt="image" src="https://github.com/user-attachments/assets/bd9ac3a4-54a9-4bdc-8dbd-144430de44e3" /> |

---

## HU02 – Ver capacidad horaria

| Identificador | HU02 |
| :------------ | :---- |
| **Nombre** | Ver capacidad horaria |
| **Descripción** | Como estudiante/profesor, quiero ver franjas disponibles por laboratorio/recurso. |
| **Criterios de Aceptación** | * Filtros: laboratorio, fecha, tipo de recurso. <br> * Solo muestra slots libres (considera reservas y bloqueos). <br> * Si no hay disponibilidad, mensaje claro. |
| **Wireframe** | <img width="921" height="335" alt="image" src="https://github.com/user-attachments/assets/2d98fc66-7282-4e0a-8da4-0635b90da956" /> |

---

## HU03 – Agendar franja

| Identificador | HU03 |
| :------------ | :---- |
| **Nombre** | Agendar franja |
| **Descripción** | Como estudiante, quiero reservar un recurso en una franja específica. |
| **Criterios de Aceptación** | * Requiere sesión; valida que el slot siga libre. <br> * Crea reserva “Programada”; envía confirmación. <br> * En conflicto → 409; éxito → 201 con datos de la reserva. |
| **Wireframe** | 
<img width="921" height="641" alt="image" src="https://github.com/user-attachments/assets/ed878d7c-5fbe-4154-a588-15b792d940ab" />
 |

---

## HU04 – Anular reserva

| Identificador | HU04 |
| :------------ | :---- |
| **Nombre** | Anular reserva |
| **Descripción** | Como estudiante, quiero anular mi reserva antes del inicio. |
| **Criterios de Aceptación** | * Solo dueño; si inició, no permite. <br> * Cambia a “Cancelada”; envía alerta. |
| **Wireframe** | 
<img width="921" height="255" alt="image" src="https://github.com/user-attachments/assets/89c78f92-3079-494e-8bb8-b3852f595599" />
|

---

## HU05 – Ingreso/Salida

| Identificador | HU05 |
| :------------ | :---- |
| **Nombre** | Ingreso/Salida |
| **Descripción** | Como estudiante, quiero registrar ingreso/salida en la franja. |
| **Criterios de Aceptación** | * Ingreso permitido de T-10 a T+10 min; si no, “Expirada”. <br> * Al salir, pasa a “Completada”. |
| **Wireframe** |
<img width="921" height="524" alt="image" src="https://github.com/user-attachments/assets/59f42c7f-b5e4-4aa0-9098-1f1c3c68c8f1" />
 |

---

## HU06 – Bloquear recursos (profesor)

| Identificador | HU06 |
| :------------ | :---- |
| **Nombre** | Bloquear recursos (profesor) |
| **Descripción** | Como profesor, quiero bloquear recursos/labs por mantenimiento. |
| **Criterios de Aceptación** | * Selecciona alcance, rango y motivo. <br> * Afecta disponibilidad; reservas futuras afectadas pasan a “Cancelada por mantenimiento” y se notifica. |
| **Wireframe** |
<img width="921" height="595" alt="image" src="https://github.com/user-attachments/assets/bc623fd1-af40-4ae8-890e-5b7013244fe8" />
 |

---

## HU07 – Lista de espera

| Identificador | HU07 |
| :------------ | :---- |
| **Nombre** | Lista de espera |
| **Descripción** | Como estudiante, quiero unirme a la lista de espera de un slot lleno. |
| **Criterios de Aceptación** | * Orden por llegada; al liberarse, se notifica al primero con ventana de confirmación. <br> * Si confirma a tiempo → se crea la reserva; si no → pasa al siguiente. |
| **Wireframe** |
<img width="921" height="312" alt="image" src="https://github.com/user-attachments/assets/2f332ff4-82c0-49ed-bfe0-60d5501cdf76" />
 |

---

## HU08 – Mis reservas

| Identificador | HU08 |
| :------------ | :---- |
| **Nombre** | Mis reservas |
| **Descripción** | Como usuario, quiero ver mis reservas y su estado. |
| **Criterios de Aceptación** | * Próximas y pasadas ordenadas por fecha. <br> * Acciones disponibles según estado (anular, registrar ingreso). |
| **Wireframe** |
<img width="921" height="255" alt="image" src="https://github.com/user-attachments/assets/a641fefe-df42-4999-879a-a32d66febfa5" />
 |