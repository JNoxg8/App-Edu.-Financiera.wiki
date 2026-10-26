# Daily's Sprint 2

**Daily 4. Fecha: 26/10/2026 - Hora: 20:00 p.m.**

**Asistentes - (Developers)** *Juan Pablo Garcia, Kevin Estupinan Sotelo, Juan Sebastian Martinez*

| HU | Development  | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:---:|:---|:---|:---|:---|
| [HU011](HU011) | Juan Pablo Garcia | Se completó la HU011: backend en Quarkus para definir y consultar el presupuesto de un mes, con lo gastado, el porcentaje utilizado, lo disponible y la advertencia cuando se excede el límite, y la pestaña Presupuesto en Flutter con selector de mes y formulario. Se agregaron pruebas unitarias, de servicio y de integración. | Ninguno. Se ajustó la configuración local (archivo .env y base de datos PostgreSQL) para ejecutar el backend. | Ejecutar las pruebas manuales en la aplicación, subir la rama y abrir el pull request hacia develop. |
| [HU025](HU025) | Kevin Estupinan Sotelo | Se completó la HU025: endpoint GET /reportes/mensual que compara los gastos del mes con el presupuesto y los desglosa por categoría, y la sección "Gastos por categoría" en la pestaña Presupuesto de Flutter. Se agregaron pruebas unitarias, de servicio y de integración. | Ninguno | Subir la rama feature/HU025-ReporteMensual y abrir el pull request hacia develop después del de HU011. |
| [HU008](HU008) | Juan Sebastian Martinez |  |  |  |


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
