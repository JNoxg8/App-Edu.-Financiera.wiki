# Daily's Sprint 3

**Daily 3. Fecha: 16/11/2026 - Hora: 20:00 p.m.**

**Asistentes - (Developers)** *Juan Pablo Garcia, Kevin Estupinan Sotelo, Juan Sebastian Martinez*

| HU | Development  | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:---:|:---|:---|:---|:---|
| [HU027](HU027) | Juan Pablo Garcia | Se finalizó la HU027: cuentas con correo y contraseña, inicio y cierre de sesión, y cada usuario ve solo su información. La aplicación quedó desplegada para usarse desde el navegador o instalarse con el APK. | Ninguno | Grabar el video de demostración. |
| [HU004](HU004) | Juan Pablo Garcia | Se finalizó la HU004. Además, cada aporte se registra ahora como un gasto en la categoría "Metas de ahorro", así que se descuenta del presupuesto y aparece en el reporte y en el panel. Se verificó de punta a punta contra PostgreSQL y en Render. | Ninguno | Grabar el video de demostración. |
| [HU015](HU015) | Kevin Estupinan Sotelo | Se finalizó la HU015: pestaña Inicio con el balance general, el presupuesto del mes, la dona de gastos por categoría, las metas activas y las deudas pendientes, con gráficos circulares. | Ninguno | Grabar el video de demostración. |
| [HU016](HU016) | Juan Sebastian Martinez | Se finalizó la HU016. El gasto de un abono o de un aporte solo permite cambiar la descripción, para no desincronizar la deuda o la meta. | Ninguno | Grabar el video de demostración. |
| [HU017](HU017) | Juan Pablo Garcia | Se finalizó la HU017. | Ninguno | Grabar el video de demostración. |
| [HU021](HU021) | Kevin Estupinan Sotelo | Se finalizó la HU021: al eliminar la meta también se eliminan los gastos de sus aportes, y el presupuesto y el panel se actualizan. | Ninguno | Grabar el video de demostración. |
| [HU022](HU022) | Juan Sebastian Martinez | Se finalizó la HU022. | Ninguno | Grabar el video de demostración. |
| [HU023](HU023) | Juan Pablo Garcia | Se finalizó la HU023. | Ninguno | Grabar el video de demostración. |
| [HU026](HU026) | Juan Sebastian Martinez | Se finalizó la HU026: frecuencia y activación del recordatorio, notificaciones y pruebas automatizadas. El backend quedó desplegado en Render con la zona horaria de Colombia. | Ninguno | Grabar el video de demostración. |
| [HU018](HU018) | Kevin Estupinan Sotelo | Se finalizó la HU018. | Ninguno | Grabar el video de demostración. |
| [HU019](HU019) | Juan Sebastian Martinez | Se finalizó la HU019: la confirmación advierte que los movimientos pasarán a "Otros". | Ninguno | Grabar el video de demostración. |


**Daily 2. Fecha: 13/11/2026 - Hora: 20:00 p.m.**

**Asistentes - (Developers)** *Juan Pablo Garcia, Kevin Estupinan Sotelo, Juan Sebastian Martinez*

| HU | Development  | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:---:|:---|:---|:---|:---|
| [HU004](HU004) | Juan Pablo Garcia | Se integraron los aportes a metas y se agregó el estado "vencida": una meta que pasa su fecha límite sin alcanzar el objetivo ya no recibe aportes. | Ninguno | Hacer obligatoria la fecha del aporte y agregar las pruebas automatizadas de los aportes. |
| [HU015](HU015) | Kevin Estupinan Sotelo | Se desarrolló el endpoint GET /panel con el balance general, los gastos del mes, las metas activas y las deudas pendientes. | Ninguno | Desarrollar la pestaña Inicio en Flutter. |
| [HU016](HU016) | Juan Sebastian Martinez | Se verificó la HU016: el formulario carga los datos actuales y aplica las mismas validaciones del registro. | Ninguno | Continuar con la HU019. |
| [HU017](HU017) | Juan Pablo Garcia | Se ajustó la confirmación de eliminación de movimientos: muestra el tipo, el monto y la fecha, y advierte que la acción es permanente. | Ninguno | Continuar con la HU023. |
| [HU021](HU021) | Kevin Estupinan Sotelo | Se integró la eliminación de metas: borra la meta con sus aportes y su recordatorio. | Ninguno | Hacer que el panel principal se actualice al eliminar una meta. |
| [HU022](HU022) | Juan Sebastian Martinez | Se verificó la HU022 contra sus criterios de aceptación. | Ninguno | Continuar con la HU026. |
| [HU023](HU023) | Juan Pablo Garcia | Se ajustó la confirmación de eliminación de deudas: advierte que se eliminan los abonos y que la acción es permanente. | Ninguno | Revisar que el panel se actualice al eliminar una deuda. |
| [HU026](HU026) | Juan Sebastian Martinez | Se integraron a develop los recordatorios de las metas y las notificaciones. | En el plan gratuito de Render el servidor se apaga cuando no se usa, y la tarea programada de las 8:00 a. m. casi nunca lo encuentra encendido. | Procesar los recordatorios pendientes también al arrancar el servidor y al abrir los avisos, y agregar las pruebas automatizadas. |
| [HU018](HU018) | Kevin Estupinan Sotelo | Se verificó la HU018 contra sus criterios de aceptación. | Ninguno | Continuar con la HU021. |
| [HU019](HU019) | Juan Sebastian Martinez | Se cambió la eliminación de categorías: los movimientos asociados pasan a la categoría "Otros" del mismo tipo. | Ninguno | Ajustar el mensaje de confirmación en Flutter. |


**Daily 1. Fecha: 06/11/2026 - Hora: 20:00 p.m.**

**Asistentes - (Developers)** *Juan Pablo Garcia, Kevin Estupinan Sotelo, Juan Sebastian Martinez*

| HU | Development  | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:---:|:---|:---|:---|:---|
| [HU004](HU004) | Juan Pablo Garcia | Se revisaron los criterios de aceptación de la HU004 frente a lo que ya existía en el módulo de metas. | El registro de aportes depende de los cambios que se están haciendo en el módulo de metas. | Implementar el estado "vencida" y la validación de la fecha del aporte. |
| [HU015](HU015) | Kevin Estupinan Sotelo | Se definió que el panel reúna en un solo endpoint el balance, los gastos del mes, las metas y las deudas, reutilizando los módulos existentes. | Ninguno | Desarrollar el endpoint GET /panel y la pestaña Inicio en Flutter. |
| [HU016](HU016) | Juan Sebastian Martinez | Se comprobó que la edición de movimientos ya existe en el backend (PUT /movimientos/{id}) y en Flutter. | Ninguno | Verificar la HU016 contra sus criterios de aceptación. |
| [HU017](HU017) | Juan Pablo Garcia | Se comprobó que la eliminación de movimientos ya existe en el backend y en Flutter. | Ninguno | Revisar que la confirmación muestre el tipo, el monto y la fecha, y advierta que la acción es permanente. |
| [HU021](HU021) | Kevin Estupinan Sotelo | Se identificó que eliminar una meta debe borrar también sus aportes. | Depende de los aportes que se están agregando al módulo de metas. | Implementar la eliminación de la meta con sus aportes. |
| [HU022](HU022) | Juan Sebastian Martinez | Se comprobó que la edición de deudas existe y no permite cambiar el monto total. | Ninguno | Verificar la HU022 contra sus criterios de aceptación. |
| [HU023](HU023) | Juan Pablo Garcia | Se comprobó que eliminar una deuda borra sus abonos. | Ninguno | Mejorar la confirmación para que advierta que se eliminan los abonos y que la acción es permanente. |
| [HU026](HU026) | Juan Sebastian Martinez | Se diseñaron los recordatorios de las metas (frecuencia y activación) y las notificaciones. | Ninguno | Desarrollar los recordatorios, las notificaciones y los aportes a las metas. |
| [HU018](HU018) | Kevin Estupinan Sotelo | Se comprobó que el renombrado de categorías personalizadas ya existe y bloquea las predefinidas. | Ninguno | Verificar la HU018 contra sus criterios de aceptación. |
| [HU019](HU019) | Juan Sebastian Martinez | Se revisó la eliminación de categorías: hoy se rechaza si la categoría tiene movimientos. | El criterio de aceptación pide reasignar esos movimientos a "Otros", así que hay que cambiar el backend. | Reasignar los movimientos a "Otros" al eliminar la categoría. |
