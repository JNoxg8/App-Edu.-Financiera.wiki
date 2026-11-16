# Sprint Review – Sprint 2

## Información General

| Campo | Detalle |
|---|---|
| **Fecha** | 26/10/2026 |
| **Hora** | 21:00 |
| **Participantes** | Developers: Juan Pablo Garcia, Kevin Estupinan Sotelo, Juan Sebastian Martinez<br>Invitados: N.A. |

## Objetivo del Sprint

Terminar la integración de las metas de ahorro y avanzar en el control del gasto de Zenfi: que el usuario pueda definir su presupuesto mensual, consultar el historial de sus movimientos con filtros y ver un reporte mensual de sus gastos frente al presupuesto.

## Historias de Usuario Entregadas

| Código | Nombre de la Historia | Estado | Responsable | Descripción del Entregable |
|---|---|---|---|---|
| [HU011](HU011) | Presupuesto mensual | Completada ✓ | Juan Pablo Garcia | Backend en Quarkus y pantalla en Flutter para definir el presupuesto de un mes (actual o futuro, uno por mes) y consultar lo gastado, el porcentaje utilizado y lo disponible. Si el gasto supera el límite, se muestra como advertencia. |
| [HU025](HU025) | Reporte mensual de gastos vs presupuesto | Completada ✓ | Kevin Estupinan Sotelo | Endpoint en Quarkus y sección en Flutter que compara los gastos del mes con el presupuesto (límite, total gastado, diferencia y porcentaje utilizado) y los desglosa por categoría. Funciona también en meses sin presupuesto o sin gastos. |
| [HU003](HU003)| Crear meta de ahorro |Completada ✓| Juan Sebastian Martinez | Se completó el frontend en Flutter para la creación de metas de ahorro, permitiendo registrar la información de la meta e integrándose con el backend existente para guardar los datos. |
| [HU008](HU008)| Historial de movimientos |Completada ✓| Juan Sebastian Martinez | Frontend desarrollado en Flutter para consultar y filtrar el historial de movimientos, integrado con los recursos existentes del backend. |

> **Nota:** El backend de movimientos ya existía en el proyecto integrado. El trabajo correspondiente a HU008 se centró en el frontend de Flutter y en comprobar su funcionamiento.

## Resumen de Avances Técnicos

### Backend (Quarkus 3.39.4 – Java 21 – PostgreSQL)

- Se revisaron los endpoints existentes para movimientos y categorías mediante IntelliJ y Swagger.
- Se comprobó que el endpoint de consulta de movimientos respondiera correctamente.
- **HU011:** nuevo módulo `presupuesto` con arquitectura hexagonal y los endpoints `POST /presupuestos` y `GET /presupuestos?mes=AAAA-MM`. El porcentaje utilizado se recalcula en cada consulta a partir de los gastos del mes, incluidos los abonos a deudas.
- Restricción UNIQUE (usuario, año, mes) en la base de datos para impedir dos presupuestos para el mismo mes.
- **HU025:** nuevo módulo `reporte` con el endpoint `GET /reportes/mensual?mes=AAAA-MM`. Reutiliza el resumen por categoría de movimientos (HU009) y el estado del presupuesto (HU011) con un único total gastado.
- La suite completa del backend (142 pruebas unitarias, de servicio y de integración con H2) se ejecuta sin errores.



### Frontend (Flutter – Dart)
- Se desarrolló el frontend correspondiente a la HU008, Historial de movimientos.
- Integración del historial con los recursos existentes del backend.
- Verificación del funcionamiento de la consulta y visualización de movimientos.
- Comprobación del funcionamiento de la interfaz y los filtros contemplados en la historia de usuario.
- **HU011:** pestaña Presupuesto con selector de mes, formulario y tarjeta de progreso que cambia a rojo cuando se excede el límite. Se actualiza sola al registrar movimientos o abonos.
- **HU025:** sección "Gastos por categoría" con el monto, el porcentaje y el número de gastos de cada categoría, y mensajes para los meses sin presupuesto o sin gastos.
- Pruebas de los servicios de presupuesto y reporte con MockClient (23 pruebas del frontend en total, sin errores).



## Demostración

| **Historia de Usuario** | **Desarrollador** | **Demostración** |
|---|---|---|
| [HU011](HU011) | Juan Pablo Garcia | https://drive.google.com/file/d/1N7qoi6Km0w-lKdk7tk_YbxaJ8e2IFZFd/view?usp=sharing |
| [HU025](HU025) | Kevin Estupinan Sotelo | https://drive.google.com/file/d/1swIWeB4QCTX_fpApvKKVhBEdcZN7EPiF/view?usp=sharing |
| [HU008](HU008) | Juan Sebastian Martinez | https://github.com/user-attachments/assets/9ddbea96-c61b-487e-bd57-4383fb7a1978 |

## Cumplimiento del Sprint

| Métrica | Resultado |
|---|---|
| Historias planificadas | 4 |
| Historias completadas | 4 |
| Porcentaje de cumplimiento | 100% |

## Acciones para el Próximo Sprint

- Completar la gestión de movimientos, categorías, metas y deudas: modificar y eliminar (HU016 a HU019, HU021 a HU023) y el avance de las metas (HU004).
- Construir el panel principal de estado financiero (HU015).
- Desplegar el backend para que la aplicación funcione fuera de los equipos de desarrollo.
