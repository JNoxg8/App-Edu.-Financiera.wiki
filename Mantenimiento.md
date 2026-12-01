## Mantenimiento después del Sprint 3

**Periodo:** 17/11/2026 – 27/11/2026 · **Responsable:** Juan Pablo Garcia

Estos cambios no agregan historias de usuario nuevas: corrigen errores, refuerzan la seguridad y preparan el proyecto para seguir creciendo sin perder datos.

## Si ya tenías la aplicación instalada

- **Nueva dirección:** la aplicación ahora está en https://zenfiapp.onrender.com/zenfi/ (antes `app-edu-financiera.onrender.com`).
- **APK:** el APK anterior apunta a la dirección antigua y está firmado con otra clave, así que Android no deja instalar el nuevo encima. Desinstala la versión anterior e instala la de https://zenfiapp.onrender.com/zenfi/zenfi.apk. Después de reinstalar tendrás que volver a iniciar sesión.

## Backend (Quarkus – Java)

- **Errores con un solo formato.** Los errores del framework (ruta inexistente, método no permitido, JSON mal formado) conservan su código HTTP, pero ahora responden con el mismo formato `ResponseApi` que el resto de la API, así la app siempre sabe leerlos. Un registro duplicado responde 409. Un error 500 muestra un mensaje genérico con una referencia; el detalle técnico queda solo en el registro del servidor (*log*) y sin datos personales.
- **Limpieza de sesiones vencidas:** se borran al arrancar el servidor y todos los días a las 3:00 a. m. Si la base de datos aún no responde al arrancar, el servidor arranca igual y lo intenta al día siguiente.
- **Migraciones de base de datos con Flyway.** Las tablas ya no las crea Hibernate: salen de scripts versionados (`V1__esquema_inicial.sql`, `V2__...`) que se ejecutan en orden y quedan registrados. Hibernate solo valida que las tablas coincidan con las entidades; si falta un script, la aplicación no arranca en lugar de fallar después con errores 500. La base de Render, que ya existía, quedó marcada como versión 1 sin perder datos. Las pruebas usan las mismas migraciones.
- **Datos creados antes de las cuentas ([HU027](HU027)).** Antes del inicio de sesión todo pertenecía a un usuario fijo con id 1. Para que la primera persona que se registre no herede esos datos, se pasan a un dueño que ninguna cuenta puede tener o a la cuenta indicada en la variable `ZENFI_DATOS_HEREDADOS_CORREO`.
- **Inicio de sesión más seguro:** la contraseña se verifica con el mismo costo aunque el correo no exista, para que el tiempo de respuesta no revele qué correos tienen cuenta.
- **Deudas ([HU022](HU022)):** modificar una deuda y abonarle bloquean su registro mientras se guarda, para que dos operaciones al mismo tiempo no validen contra el mismo saldo.

## Frontend (Flutter – Dart)

- **Montos según la moneda del perfil ([HU001](HU001)):** en pesos se muestran como `$ 1.200.000`. Al escribir un monto, "1.500" es mil quinientos; antes la app lo tomaba como 1,5.
- **Sesión vencida:** si vence con un formulario o un diálogo abierto, la app los cierra y vuelve a la pantalla de acceso.
- **Aportes a metas ([HU004](HU004)):** el diálogo propone la fecha de hoy y se corrigió un error que aparecía al cerrarlo.
- **Perfil:** solo la respuesta "perfil no encontrado" del backend lleva al formulario de creación; otro error ya no hace creer a la app que el usuario entra por primera vez.
- **Ícono de Zenfi** para Android y para la versión web.

## Despliegue

| Medio | Enlace |
|---|---|
| Navegador | https://zenfiapp.onrender.com/zenfi/ |
| APK para Android | https://zenfiapp.onrender.com/zenfi/zenfi.apk |
| Documentación de la API (Swagger) | https://zenfiapp.onrender.com/zenfi/q/swagger-ui |

Render vuelve a desplegar solo cada vez que se actualiza la rama `develop`.
