# Daily's Sprint 2

**Daily 5. Fecha: 26/10/2026 - Hora: 20:00 p.m.**

**Asistentes - (Developers)** *Juan Pablo Garcia, Kevin Estupinan Sotelo, Juan Sebastian Martinez*

| HU | Development  | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:---:|:---|:---|:---|:---|
| [HU011](HU011) | Juan Pablo Garcia | Se finalizó la HU011: pestaña Presupuesto en Flutter con selector de mes, formulario y advertencia cuando el gasto supera el límite, conectada con el backend. La suite del backend (142 pruebas) y las 23 pruebas de Flutter se ejecutan sin errores. | Ninguno. Se ajustó la configuración local (archivo .env y base de datos PostgreSQL) para ejecutar el backend. | Ejecutar las pruebas manuales en la aplicación, subir la rama feature/HU011-PresupuestoMensual, abrir el pull request hacia develop y grabar el video de demostración. |
| [HU025](HU025) | Kevin Estupinan Sotelo | Se finalizó la HU025: endpoint GET /reportes/mensual, que compara los gastos del mes con el presupuesto y los desglosa por categoría, y la sección "Gastos por categoría" en la pestaña Presupuesto de Flutter. Se verificó su funcionamiento contra PostgreSQL. | Ninguno | Subir la rama feature/HU025-ReporteMensual, abrir el pull request hacia develop después del de HU011 y grabar el video de demostración. |
| [HU008](HU008) | Juan Sebastian Martinez | Se revisó la configuración que necesita el backend para su despliegue: variables de entorno y conexión a la base de datos PostgreSQL. | Ninguno | Desplegar el backend en Render. |


**Daily 4. Fecha: 24/10/2026 - Hora: 20:00 p.m.**

**Asistentes - (Developers)** *Juan Pablo Garcia, Kevin Estupinan Sotelo, Juan Sebastian Martinez*

| HU | Development  | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:---:|:---|:---|:---|:---|
| [HU011](HU011) | Juan Pablo Garcia | Se desarrolló el backend de la HU011: dominio, servicio y endpoints POST /presupuestos y GET /presupuestos para definir el presupuesto de un mes y consultar lo gastado, el porcentaje utilizado y lo disponible, con pruebas unitarias, de servicio y de integración. | Ninguno | Desarrollar la pestaña Presupuesto en Flutter y conectarla con el backend. |
| [HU025](HU025) | Kevin Estupinan Sotelo | Se diseñó el endpoint del reporte mensual a partir del presupuesto de la HU011 y del resumen por categoría de movimientos (HU009). | El reporte depende de que la HU011 esté terminada. | Terminar el endpoint del reporte con sus pruebas y la sección "Gastos por categoría" en Flutter. |
| [HU008](HU008) | Juan Sebastian Martinez | Se documentaron los avances de la HU003 y la HU008 en la Review del sprint. | Ninguno | Preparar el despliegue del backend en Render. |


**Daily 3. Fecha: 21/10/2026 - Hora: 20:00 p.m.**

**Asistentes - (Developers)** *Juan Pablo Garcia, Kevin Estupinan Sotelo, Juan Sebastian Martinez*

| HU | Development  | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:---:|:---|:---|:---|:---|
| [HU011](HU011) | Juan Pablo Garcia | Se creó la rama feature/HU011-PresupuestoMensual desde develop y se definieron las reglas del presupuesto: solo se puede definir para el mes actual o meses futuros, existe un único presupuesto por mes y los abonos a deudas cuentan como gasto. | Ninguno | Desarrollar el backend en Quarkus de la HU011 (dominio, servicio, endpoint y pruebas) y su pantalla en Flutter. |
| [HU025](HU025) | Kevin Estupinan Sotelo | Se definió que el reporte mensual se muestre en la misma pantalla de presupuesto, debajo de la tarjeta de la HU011, reutilizando el resumen por categoría de movimientos (HU009) y el estado del presupuesto (HU011). | El reporte depende del presupuesto mensual de la HU011, que está en desarrollo. | Desarrollar el endpoint del reporte mensual en Quarkus y el desglose de gastos por categoría en Flutter. |
| [HU008](HU008) | Juan Sebastian Martinez | Se finalizó el desarrollo del frontend en Flutter para el historial de movimientos y se confirmó su funcionamiento con los recursos existentes del backend. Se consolidaron los avances de la historia de usuario. | No se presentan bloqueantes. El frontend y los recursos del backend revisados funcionan correctamente. | Documentar los avances realizados en la HU008 y mantener el proyecto preparado para continuar con las siguientes actividades del equipo. | 


**Daily 2. Fecha: 19/10/2026 - Hora: 20:00 p.m.**

**Asistentes - (Developers)** *Juan Pablo Garcia, Kevin Estupinan Sotelo, Juan Sebastian Martinez*

| HU | Development  | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:---:|:---|:---|:---|:---|
| [HU011](HU011) | Juan Pablo Garcia | Se hizo pullrequest de la rama correspondiente de Juan Martinez a develop, se verifica que las HU desorrolladas funcionen correctamente | Ninguno | Iniciar backend de la HU011 |
| [HU025](HU025) | Kevin Estupinan Sotelo | Se desarrolla prototipo en el backend de un reporte mensual vs gastos | Se esta validando la creacion o implementacion de un modulo de gastos o si se incluye en la misma pantalla | Validar con el develop Juan Garcia la organizacion de para la implementacion correcta de los modulos. |
| [HU008](HU008) | Juan Sebastian Martinez |Se revisó el backend integrado del proyecto mediante IntelliJ y Swagger para comprobar los endpoints existentes relacionados con los movimientos y las categorías. Se verificó que el endpoint de consulta de movimientos respondiera correctamente, aunque no se encontraron registros en la consulta realizada. Se identificó que el backend de movimientos ya estaba implementado y que el trabajo de la HU008 debía centrarse en el frontend de Flutter y su integración con los recursos disponibles. | No se identificaron bloqueantes que impidan continuar. Sin embargo, queda pendiente verificar que los recursos existentes permitan cumplir todos los criterios de aceptación de la HU008, especialmente los filtros combinados por fecha, tipo y categoría. | Continuar con el desarrollo del frontend de Flutter y realizar pruebas de integración con el backend existente, verificando la visualización cronológica de los movimientos y el funcionamiento de los filtros definidos para la HU008. | 


**Daily 1. Fecha: 17/10/2026 - Hora: 20:00 p.m.**

**Asistentes - (Developers)** *Juan Pablo Garcia, Kevin Estupinan Sotelo, Juan Sebastian Martinez*

| HU | Development  | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:---:|:---|:---|:---|:---|
| [HU011](HU011) | Juan Pablo Garcia | Verificacion con las ramas de los demas desarrolladores para confirmar pull request hacia la rama develop. | Ninguno | Iniciar con el sprint 2 |
| [HU025](HU025) | Kevin Estupinan Sotelo | Se valido funcionamiento de las HU desarrolladas, actualizo rama develop en local. |Ninguno| Empezar con desarrollo de backend para HU025. |
| [HU003](HU003) | Juan Sebastian Martinez | Se finalizó la integración de la creación de metas de ahorro con Flutter, conectando la interfaz con el backend en Quarkus. Se realizaron pruebas para verificar el envío de datos y la persistencia de la información en PostgreSQL. | Ninguno  | Verificar el funcionamiento general de la HU003 y se inicia el Sprint 2. | 
