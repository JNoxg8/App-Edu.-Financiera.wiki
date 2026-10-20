# Daily's Sprint 1

**Daily 5. Fecha: 30/09/2026 - Hora: 20:00 p.m.**


**Asistentes - (Developers)** *Juan Pablo Garcia, Kevin Estupinan Sotelo, Juan Sebastian Martinez*

| HU | Development  | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:---:|:---|:---|:---|:---|
| [HU001](HU001) | Juan Pablo Garcia | HU001 terminada en Flutter: pantalla de arranque que verifica si existe el perfil, formulario de creación con validación de nombre, moneda y nivel, pestaña de perfil y barra de navegación principal. Pruebas del servicio y del formulario. | Ninguno | Subir el progeso al repositorio y verificar con los otros developers para hacer pull request y organizar el sprint 2. |
| [HU009](HU009) | Kevin Estupinan Sotelo | Se realizan ultimos ajustes en pantalla de movimientos en el flutter, se corrigen funciones logicas que retornaban datos irelevantes y se borraron imports innecesarios, además se trabajaron pruebas de manejo de api para validacion de resultados. | Ninguno | Hacer la review y validacion de la historia de usuario. |
| [HU003](HU003) | Juan Sebastian Martinez | Se realizaron las pruebas del endpoint de creación de metas de ahorro y se verificó la persistencia de la información en PostgreSQL. Los cambios fueron subidos al repositorio.| Ninguno | Continuar con la integración de la meta de ahorro en Flutter y realizar las pruebas de integración. |


**Daily 4. Fecha: 28/09/2026 - Hora: 20:00 p.m.**


**Asistentes - (Developers)** *Juan Pablo Garcia, Kevin Estupinan Sotelo, Juan Sebastian Martinez*

| HU | Development  | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:---:|:---|:---|:---|:---|
| [HU001](HU001) | Juan Pablo Garcia | Backend de la HU001 implementado: creación y consulta del perfil, validación de campos obligatorios y pruebas. | El criterio "habilitar módulos educativos del nivel" depende de un módulo que aún no existe; se deja preparado guardando el nivel. | Desarrollar en Flutter el formulario de creación de perfil y la navegación principal de la app. | 
| [HU009](HU009) | Kevin Estupinan Sotelo | Se termina el desarrollo del front con flutter ajustado a al back | Ninguno | Ajustar los últimos detalles de pariedad entre el back y el front y hacer pruebas. |
| [HU003](HU003) | Juan Sebastian Martinez | Se finalizó la implementación del backend para la creación de metas de ahorro en Quarkus, incluyendo validaciones y persistencia en PostgreSQL.  | Ninguno | Realizar las pruebas del endpoint y preparar los cambios para subirlos al repositorio. |

---

**Daily 3. Fecha: 26/09/2026 - Hora: 20:00 p.m.**


**Asistentes - (Developers)** *Juan Pablo Garcia, Kevin Estupinan Sotelo, Juan Sebastian Martinez*

| HU | Development  | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:---:|:---|:---|:---|:---|
| [HU007](HU007) | Juan Pablo Garcia | Pantalla de deudas en Flutter conectada al backend (registro, edición y abonos). HU007 terminada y probada en emulador y navegador. | Ninguno. El bloqueo de tráfico HTTP en Android se resolvió con la configuración de seguridad de red. | Iniciar la HU001: backend del perfil con nombre, moneda y nivel de conocimiento. | 
| [HU009](HU009) | Kevin Estupinan Sotelo | Se dejo el front (flutter) conectado con el back. | Ninguno | Desarrollar el front ajustandolo al back. |
| [HU003](HU003) | Juan Sebastian Martinez | Se avanzó en la implementación del backend de la meta de ahorro en Quarkus, creando el modelo, repositorio, DTO y servicio con las validaciones correspondientes. |Se presentaron dificultades con la configuración de la conexión a PostgreSQL y el puerto de la base de datos. | Finalizar la implementación del backend, conectar la persistencia con PostgreSQL y realizar las pruebas del endpoint. |

---

**Daily 2. Fecha: 23/09/2026 - Hora: 20:00 p.m.**


**Asistentes - (Developers)** *Juan Pablo Garcia, Kevin Estupinan Sotelo, Juan Sebastian Martinez*

| HU | Development  | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:---:|:---|:---|:---|:---|
| [HU007](HU007) | Juan Pablo Garcia | Se corrigió la estructura de paquetes y se implementó el backend de la HU007 | Ninguno | Desarrollar la pantalla de deudas en Flutter y conectarla con el backend. | 
| [HU009](HU009) | Kevin Estupinan Sotelo | Registro de ingresos y gastos implementado en el backend. | Ninguno | Conectar el registro con la pantalla en Flutter. |
| [HU003](HU003) | Juan Sebastian Martinez | Se inició el análisis de la HU003 y se definió la estructura necesaria para implementar la creación de metas de ahorro en el backend. | Ninguno | Comenzar la implementación del backend de la meta de ahorro en Quarkus. |

---

**Daily 1. Fecha: 21/09/2026 - Hora: 21:00 p.m.**


**Asistentes - (Developers)** *Juan Pablo Garcia, Kevin Estupinan Sotelo, Juan Sebastian Martinez*

| HU | Development  | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:---:|:---|:---|:---|:---|
| [HU007](HU007) | Juan Pablo Garcia | Creación de HU en la Wiki y montaje de la estructura del proyecto Quarkus: arquitectura hexagonal, dependencias y conexión a PostgreSQL. | Errores en la estructura de paquetes al crear el proyecto Quarkus. | Desarrollar el backend de la HU007 |
| [HU009](HU009) | Kevin Estupinan Sotelo | Creación de HU en la Wiki, definición de modelo de datos para ingresos y gastos | Ninguno. | Implementar de registro de ingresos y gastos. |
| [HU003](HU003) | Juan Sebastian Martinez | Sin avance reportado en esta daily. | Ninguno reportado. | Iniciar el análisis de la HU003 y definir la estructura necesaria para la creación de metas de ahorro en el backend. |
