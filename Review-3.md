# Sprint Review – Sprint 3

## Información General

| Campo | Detalle |
|---|---|
| **Fecha** | 16/11/2026 |
| **Hora** | 21:00 |
| **Participantes** | Developers: Juan Pablo Garcia, Kevin Estupinan Sotelo, Juan Sebastian Martinez<br>Invitados: N.A. |

## Objetivo del Sprint

Completar la gestión de movimientos, categorías, metas de ahorro y deudas (modificar, eliminar y ver el avance), reunir toda la información en un panel principal visual y dejar el backend desplegado en la nube.

## Historias de Usuario Entregadas

| Código | Nombre de la Historia | Estado | Responsable | Descripción del Entregable |
|---|---|---|---|---|
| [HU027](HU027) | Crear cuenta e iniciar sesión | Completada ✓ | Juan Pablo Garcia | Registro e inicio de sesión con correo y contraseña (cifrada con BCrypt), sesión de 30 días y cierre desde el menú. Cada usuario solo ve y modifica su información; los datos de otro responden 404. |
| [HU004](HU004) | Visualizar progreso de metas | Completada ✓ | Juan Pablo Garcia | Lista y detalle de metas con anillo de progreso y estado (Activa, Completada o Vencida). La meta queda vencida si pasa su fecha límite sin alcanzar el objetivo, y la fecha del aporte es obligatoria. Cada aporte se registra como gasto del mes. |
| [HU015](HU015) | Panel principal de estado financiero | Completada ✓ | Kevin Estupinan Sotelo | Endpoint GET /panel y pestaña Inicio con el balance general, el presupuesto del mes, los gastos del mes por categoría, las metas activas y las deudas pendientes, con gráficos circulares. |
| [HU016](HU016) | Modificar movimiento | Completada ✓ | Juan Sebastian Martinez | Formulario con los datos actuales y las mismas validaciones del registro. Los gastos de abonos y aportes solo permiten cambiar la descripción. |
| [HU017](HU017) | Eliminar movimiento | Completada ✓ | Juan Pablo Garcia | Confirmación con el tipo, el monto y la fecha, y aviso de que la acción es permanente. Eliminar el gasto de un abono o de un aporte también lo revierte en la deuda o en la meta. |
| [HU021](HU021) | Eliminar meta de ahorro | Completada ✓ | Kevin Estupinan Sotelo | Elimina la meta con sus aportes, su recordatorio y los gastos que generaron sus aportes; el presupuesto y el panel se actualizan. |
| [HU022](HU022) | Modificar deuda | Completada ✓ | Juan Sebastian Martinez | Edición del acreedor, la tasa, las cuotas y el vencimiento; el monto total no se puede cambiar y el saldo se recalcula. |
| [HU023](HU023) | Eliminar deuda | Completada ✓ | Juan Pablo Garcia | Confirmación que advierte que se eliminan los abonos y que la acción es permanente. |
| [HU026](HU026) | Recordatorios de ahorro y notificaciones | Completada ✓ | Juan Sebastian Martinez | Recordatorio por meta (diario, semanal, quincenal o mensual), activable, y notificaciones que se pueden marcar como leídas. |
| [HU018](HU018) | Modificar categoría personalizada | Completada ✓ | Kevin Estupinan Sotelo | Renombrado de categorías personalizadas, sin nombres repetidos; las predefinidas están bloqueadas. |
| [HU019](HU019) | Eliminar categoría personalizada | Completada ✓ | Juan Sebastian Martinez | Al eliminar una categoría, sus movimientos pasan a la categoría "Otros" del mismo tipo. |

## Dónde se ve reflejado

| Historia | En la aplicación (menú ☰) | En la API (Swagger) |
|:---:|---|---|
| [HU027](HU027) | Pantalla de acceso; ☰ → Cerrar sesión | POST /auth/registro, POST /auth/login, POST /auth/logout, GET /auth/yo |
| [HU015](HU015) | Inicio | GET /panel |
| [HU004](HU004) | Metas de ahorro → detalle de la meta | GET /metas-ahorro, POST /metas-ahorro/{id}/aportes |
| [HU021](HU021) | Metas de ahorro → detalle → Eliminar meta | DELETE /metas-ahorro/{id} |
| [HU026](HU026) | Metas de ahorro → detalle → Recordatorios; Avisos | GET y PUT /metas-ahorro/{id}/recordatorio, GET /notificaciones, PATCH /notificaciones/{id}/leida |
| [HU016](HU016) | Movimientos → tocar un movimiento | PUT /movimientos/{id} |
| [HU017](HU017) | Movimientos → eliminar | DELETE /movimientos/{id} |
| [HU018](HU018) | Movimientos → Categorías → renombrar | PUT /categorias/{id} |
| [HU019](HU019) | Movimientos → Categorías → eliminar | DELETE /categorias/{id} |
| [HU022](HU022) | Deudas → editar | PUT /deudas/{id} |
| [HU023](HU023) | Deudas → eliminar | DELETE /deudas/{id} |
| Aportes como gasto | Presupuesto, Inicio y Movimientos (categoría "Metas de ahorro") | GET /presupuestos, GET /reportes/mensual, GET /panel |

## Resumen de Avances Técnicos

### Backend (Quarkus 3.39.4 – Java 21 – PostgreSQL)

- **HU027:** nuevo módulo `autenticacion`. Las contraseñas se guardan con BCrypt y cada sesión es un token aleatorio, del que solo se guarda su huella (SHA-256). Un filtro identifica al usuario en cada petición; sin token la API responde 401.
- Se eliminó el usuario fijo: deudas, movimientos, categorías, metas, aportes, recordatorios, notificaciones, presupuestos, reportes y panel trabajan con el usuario de la sesión, y un recurso de otro usuario responde 404.
- **HU015:** nuevo módulo `panel` con arquitectura hexagonal. No repite cálculos: toma el resumen de movimientos (HU009), el presupuesto (HU011), las metas (HU004) y las deudas (HU007), con un único total de gastos del mes.
- **Aportes como gasto:** el módulo de metas publica los eventos `AporteRegistrado` y `AporteEliminado`, y movimientos los anota como gastos en la nueva categoría predefinida "Metas de ahorro", igual que ya se hacía con los abonos a deudas. El monto inicial de una meta no cuenta como gasto.
- **HU004:** la meta pasa a "vencida" si se cumple la fecha límite sin alcanzar el objetivo; el estado se recalcula en cada consulta.
- **HU019:** los movimientos de una categoría eliminada se reasignan a "Otros" del mismo tipo.
- **HU026:** los recordatorios pendientes se procesan a las 8:00 a. m., al arrancar el servidor y al consultar los avisos, para no depender de que el servidor esté encendido a esa hora.
- Los errores por recursos inexistentes responden 404 (REC-404) en todos los módulos.
- La suite completa del backend (202 pruebas unitarias, de servicio y de integración con H2, incluida una con dos usuarios que intentan ver los datos del otro) se ejecuta sin errores.

### Frontend (Flutter – Dart)

- **HU027:** pantalla de acceso (iniciar sesión o crear cuenta), sesión guardada en el dispositivo y opción Cerrar sesión en el menú. Si la sesión vence, la app vuelve sola a la pantalla de acceso.
- La aplicación usa el backend de Render; para desarrollo se puede compilar contra el backend local (`--dart-define=BACKEND=local`).
- **Menú lateral (☰)** con los módulos agrupados en Resumen, Mis finanzas y Mi cuenta, en lugar de la barra inferior.
- **Paleta de colores sobria:** azul marino y azul petróleo, fondo gris azulado, y verde o rojo solo para el significado del dinero.
- **Gráficos circulares:** anillos para una proporción frente a un límite (presupuesto, metas, deudas) y dona para los gastos por categoría, con máximo cinco categorías más "Otras".
- **HU015:** pestaña Inicio. **HU017, HU019 y HU023:** confirmaciones con la información que piden los criterios de aceptación.
- Las pantallas se actualizan solas al registrar, modificar o eliminar movimientos, aportes, abonos, metas o deudas.
- 46 pruebas del frontend sin errores.

### Despliegue

- **Aplicación web:** https://app-edu-financiera.onrender.com/zenfi/ — funciona en el navegador de cualquier celular, tablet o computador.
- **APK para Android:** https://app-edu-financiera.onrender.com/zenfi/zenfi.apk
- La versión web se publica dentro del mismo servicio del backend, así que hay una sola dirección.
- Backend desplegado en Render con Docker y una base de datos PostgreSQL de Render: https://app-edu-financiera.onrender.com/zenfi/q/swagger-ui
- Render vuelve a desplegar solo cada vez que se actualiza la rama `develop`.
- Se fijó la zona horaria de Colombia, porque los servidores de Render usan UTC.
- En el plan gratuito, el servidor se apaga tras unos minutos sin uso; la primera petición después de eso tarda cerca de un minuto.

## Demostración

| **Historia de Usuario** | **Desarrollador** | **Demostración** |
|---|---|---|
| [HU027](HU027) | Juan Pablo Garcia | Pendiente |
| [HU004](HU004) | Juan Pablo Garcia | Pendiente |
| [HU015](HU015) | Kevin Estupinan Sotelo | Pendiente |
| [HU016](HU016) | Juan Sebastian Martinez | Pendiente |
| [HU017](HU017) | Juan Pablo Garcia | Pendiente |
| [HU021](HU021) | Kevin Estupinan Sotelo | Pendiente |
| [HU022](HU022) | Juan Sebastian Martinez | Pendiente |
| [HU023](HU023) | Juan Pablo Garcia | Pendiente |
| [HU026](HU026) | Juan Sebastian Martinez | Pendiente |
| [HU018](HU018) | Kevin Estupinan Sotelo | Pendiente |
| [HU019](HU019) | Juan Sebastian Martinez | Pendiente |

## Cumplimiento del Sprint

| Métrica | Resultado |
|---|---|
| Historias planificadas | 11 |
| Historias completadas | 11 |
| Puntos completados | 44 |
| Porcentaje de cumplimiento | 100% |

## Acciones para el Próximo Sprint

- Desarrollar el catálogo de contenido educativo ([HU005](HU005)), base de las historias educativas [HU006](HU006), [HU014](HU014) y [HU002](HU002).
- Modificar meta de ahorro ([HU020](HU020)) y modificar presupuesto mensual ([HU024](HU024)).
- Subir el proyecto de Flutter al repositorio del equipo.
- Grabar los videos de demostración del Sprint 3.
