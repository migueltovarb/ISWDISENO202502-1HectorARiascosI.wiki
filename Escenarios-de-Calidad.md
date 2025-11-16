# Escenarios de Calidad (EC)

Estos escenarios están diseñados para validar el cumplimiento de los Requerimientos No Funcionales (RNF).

| ID | Atributo | Estímulo | Respuesta Esperada | Medida de Exito |
| :--- | :--- | :--- | :--- | :--- |
| EC01 | Seguridad | 5 llamadas a /agenda sin token | 401/403 y sin datos | 100% bloqueadas |
| EC02 | Desempeño | 20 consultas concurrentes a capacidad horaria | Respuestas válidas | "≤ 3 s promedio, 0×5xx" |
| EC03 | Confiabilidad | Bloqueo con fechas invertidas | "Error JSON claro, sin cambios" | "400, BD intacta" |
| EC04 | Mantenibilidad | Agregar límite “máx. 2 reservas activas por día” | Servicios previos siguen operando | 100% endpoints OK |
| EC05 | Trazabilidad | Agendar→Anular→Bloquear→Ingreso/Salida | Eventos en bitácora | 5/5 registrados |
| EC06 | Disponibilidad | Falla de mensajería | Reintento y log | 100% eventos registrados; 0 pérdida |
| EC07 | Sesión | 35 min inactivo | Token inválido | 401 por expiración |

