# Retrospectiva – Sprint 3

## Información General

| Campo | Detalle |
|---|---|
| **Fecha** | 16/11/2026 |
| **Hora** | 21:00 |
| **Participantes** | Developers: Juan Pablo Garcia, Kevin Estupinan Sotelo, Juan Sebastian Martinez<br>Invitados: N.A. |

## ✅ Qué se hizo bien

| Desarrollador | Anotación |
|---|---|
| Juan Pablo Garcia | Antes de dar por terminada cada historia se revisó contra sus criterios de aceptación, lo que permitió encontrar que la HU004 y la HU019 no los cumplían todos. |
| Juan Pablo Garcia | Las correcciones se acompañaron de pruebas automatizadas (189 en el backend y 40 en Flutter) y de pruebas de punta a punta contra PostgreSQL y contra Render. |
| Kevin Estupinan Sotelo | El panel principal reutiliza los módulos existentes (movimientos, presupuesto, metas y deudas) sin repetir cálculos, y usa el mismo total de gastos que el presupuesto. |
| Kevin Estupinan Sotelo | Los gráficos circulares hacen la información más fácil de leer, y sus colores se validaron para que se distingan también con daltonismo. |
| Juan Sebastian Martinez | Se agregaron recordatorios y notificaciones para ayudar al usuario a mantener el hábito de ahorrar. |
| Juan Sebastian Martinez | Al eliminar una categoría, sus movimientos pasan a "Otros", así ningún movimiento queda sin categoría. |

## ❌ Qué se hizo mal

| Desarrollador | Anotación |
|---|---|
| Juan Pablo Garcia | Los aportes a las metas no se contaban como gasto, y el presupuesto mostraba más dinero disponible del real; se detectó en las pruebas manuales. |
| Juan Pablo Garcia | El proyecto de Flutter se trabajó sin control de versiones hasta el final del sprint. |
| Kevin Estupinan Sotelo | En su primera versión, el panel no mostraba el presupuesto del mes, aunque es una de las cifras más importantes para el usuario. |
| Kevin Estupinan Sotelo | La primera paleta de colores de las categorías no se distinguía bien con daltonismo y hubo que cambiarla. |
| Juan Sebastian Martinez | Los recordatorios y las notificaciones se desarrollaron sin una historia de usuario en la wiki y sin pruebas automatizadas. |
| Juan Sebastian Martinez | Algunos errores respondían 409 en lugar de 404 cuando el recurso no existía. |

## ✍️ Qué se aprendió

| Desarrollador | Anotación |
|---|---|
| Juan Pablo Garcia | Reutilizar el mismo mecanismo de eventos para los abonos y para los aportes mantiene coherentes el presupuesto, el reporte y el panel sin que esos módulos conozcan las metas. |
| Juan Pablo Garcia | Los servidores en la nube usan la hora UTC: hay que fijar la zona horaria de Colombia para que las fechas de "hoy" sean correctas. |
| Kevin Estupinan Sotelo | Un gráfico circular sirve para mostrar una proporción frente a un límite (anillo) o un total repartido en pocas partes (dona); con más de cinco partes conviene agrupar el resto en "Otras". |
| Kevin Estupinan Sotelo | Un mismo total debe alimentar todas las secciones que lo muestran, para que nunca aparezcan cifras distintas. |
| Juan Sebastian Martinez | En el plan gratuito de Render el servidor se apaga sin tráfico, así que las tareas programadas deben complementarse procesando lo pendiente cuando el usuario abre la aplicación. |
| Juan Sebastian Martinez | Cada funcionalidad nueva debe tener su historia de usuario antes de desarrollarse. |

## 🟡 Qué se debe cambiar

| Desarrollador | Anotación |
|---|---|
| Juan Pablo Garcia | Subir el proyecto de Flutter al repositorio del equipo y trabajarlo con ramas y pull requests. |
| Juan Pablo Garcia | Conectar la aplicación de Flutter al backend desplegado en Render para la demostración final. |
| Kevin Estupinan Sotelo | Definir los mockups de las pantallas antes de desarrollarlas. |
| Kevin Estupinan Sotelo | Revisar desde la planeación qué información debe mostrar cada pantalla. |
| Juan Sebastian Martinez | Crear la historia de usuario y sus criterios antes de empezar una funcionalidad nueva. |
| Juan Sebastian Martinez | Acompañar cada pull request de sus pruebas automatizadas. |
