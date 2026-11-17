## Objetivo del Sprint 3

Completar la gestión de movimientos, categorías, metas de ahorro y deudas (modificar, eliminar y ver el avance), reunir toda la información en un panel principal visual y dejar el backend desplegado en la nube.

**Duración:** 27/10/2026 – 16/11/2026

## Historias de Usuario del Sprint

| Código | Historia de Usuario | PHU* | Prioridad | Responsable | Estado |
|:------:|---------------------|:----:|:---------:|-------------|:------:|
| [HU027](HU027) | Crear cuenta e iniciar sesión | M · 5 | Alta | Juan Pablo Garcia | Finalizada |
| [HU004](HU004) | Visualizar progreso de metas | S · 3 | Alta | Juan Pablo Garcia | Finalizada |
| [HU015](HU015) | Panel principal de estado financiero | L · 8 | Alta | Kevin Estupinan Sotelo | Finalizada |
| [HU016](HU016) | Modificar movimiento | S · 3 | Media | Juan Sebastian Martinez | Finalizada |
| [HU017](HU017) | Eliminar movimiento | S · 3 | Media | Juan Pablo Garcia | Finalizada |
| [HU021](HU021) | Eliminar meta de ahorro | S · 3 | Media | Kevin Estupinan Sotelo | Finalizada |
| [HU022](HU022) | Modificar deuda | M · 5 | Media | Juan Sebastian Martinez | Finalizada |
| [HU023](HU023) | Eliminar deuda | S · 3 | Media | Juan Pablo Garcia | Finalizada |
| [HU026](HU026) | Recordatorios de ahorro y notificaciones | M · 5 | Media | Juan Sebastian Martinez | Finalizada |
| [HU018](HU018) | Modificar categoría personalizada | S · 3 | Baja | Kevin Estupinan Sotelo | Finalizada |
| [HU019](HU019) | Eliminar categoría personalizada | S · 3 | Baja | Juan Sebastian Martinez | Finalizada |

**Total del sprint:** 11 historias, 44 puntos.

## Dónde se ve reflejado en la aplicación

En la aplicación, los módulos se abren desde el **menú lateral (☰)**, arriba a la izquierda.

| Historia | Dónde verla | Qué se ve |
|:---:|---|---|
| [HU027](HU027) | Pantalla de **acceso** (al abrir la app sin sesión); ☰ → **Cerrar sesión** | Crear cuenta o iniciar sesión con correo y contraseña. Cada persona ve solo su información. |
| [HU015](HU015) | ☰ → **Inicio** (primera pantalla al entrar) | Balance general con un anillo de "% gastado" de los ingresos, presupuesto del mes con su anillo, dona de gastos del mes por categoría, metas activas y deudas pendientes. Se actualiza solo. |
| [HU004](HU004) | ☰ → **Metas de ahorro** → tocar una meta | Anillo de progreso y estado de la meta (Activa, Completada o Vencida). El aporte pide fecha y monto; una meta vencida o cumplida ya no recibe aportes. |
| [HU021](HU021) | ☰ → **Metas de ahorro** → detalle → **Eliminar meta** | Confirmación que advierte que se eliminan los aportes. El presupuesto y el panel se actualizan. |
| [HU026](HU026) | Detalle de una meta → sección **Recordatorios**; ☰ → **Avisos** | Frecuencia y activación del recordatorio; lista de notificaciones para marcar como leídas. |
| [HU016](HU016) | ☰ → **Movimientos** → tocar un movimiento | Formulario con los datos actuales. Los gastos que vienen de un abono o de un aporte solo permiten cambiar la descripción. |
| [HU017](HU017) | ☰ → **Movimientos** → eliminar | Confirmación con el tipo, el monto y la fecha, y aviso de que la acción es permanente. |
| [HU018](HU018) | ☰ → **Movimientos** → **Categorías** → renombrar | Las categorías predefinidas aparecen con candado. |
| [HU019](HU019) | ☰ → **Movimientos** → **Categorías** → eliminar | Aviso de que los movimientos de la categoría pasarán a "Otros". |
| [HU022](HU022) | ☰ → **Deudas** → editar | Formulario con los datos actuales; el monto total no se puede cambiar. |
| [HU023](HU023) | ☰ → **Deudas** → eliminar | Confirmación que advierte que se eliminan los abonos y que la acción es permanente. |

## Cambios que atraviesan varias historias

- **Los aportes a metas cuentan como gasto.** Igual que un abono a una deuda, cada aporte se registra como un gasto en la nueva categoría predefinida "Metas de ahorro". Por eso se descuenta del presupuesto ([HU011](HU011)), aparece en el reporte ([HU025](HU025)), en el panel ([HU015](HU015)) y en el historial de movimientos.
- **Nuevo diseño visual:** menú lateral con los módulos agrupados, colores sobrios (azul marino y azul petróleo) y gráficos circulares en Inicio, Presupuesto, Metas y Deudas.
- **Varios usuarios ([HU027](HU027)):** cada persona tiene su cuenta y la API solo le entrega su propia información; los datos de otro usuario responden como si no existieran.
- **Aplicación desplegada:** se puede usar desde el navegador de cualquier dispositivo en https://app-edu-financiera.onrender.com/zenfi/ o instalar en Android con el APK de https://app-edu-financiera.onrender.com/zenfi/zenfi.apk. El backend y su documentación (Swagger) están en https://app-edu-financiera.onrender.com/zenfi/q/swagger-ui. Todo se vuelve a desplegar solo cada vez que se actualiza la rama `develop`.

---

**\*PHU:** Puntos de Historia de Usuario (Story Points). S = 3, M = 5, L = 8.
