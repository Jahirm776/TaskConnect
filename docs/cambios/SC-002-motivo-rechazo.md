# SC-002 — Motivo obligatorio al rechazar una propuesta

| Campo | Valor |
|---|---|
| Código | SC-002 |
| Fecha de registro | 05/12/2026 |
| Solicitante | Representante del cliente (ConecTados) |
| Origen | Retroalimentación de freelancers: reciben rechazos sin explicación |
| Tipo de cambio | Evolutivo (añade una regla de negocio a una función existente) |
| Prioridad propuesta | Media |
| Línea base de partida | LB-5 — v1.1.0 (etiqueta `v1.1.0`, commit `15eed52`, PR #25) |
| Versión de destino | 1.2.0 (MINOR) |
| Rama | `feature/SC-002-motivo-rechazo` |

## Descripción

Cuando el cliente rechaza una propuesta pendiente, el sistema debe exigirle un
motivo de 10 a 300 caracteres. El motivo se guarda junto con la propuesta y el
freelancer lo puede consultar en «Mis propuestas».

Las propuestas que se rechazan de forma automática al aceptar otra propuesta
(trigger `trg_cerrar_propuestas`) quedan con el motivo vacío; la interfaz muestra
para ellas el texto «Se aceptó otra propuesta para este proyecto».

## Criterios de aceptación

1. Rechazar sin motivo, con menos de 10 o más de 300 caracteres devuelve 400 y no cambia el estado.
2. Con un motivo válido la propuesta pasa a «rechazada» y guarda el motivo sin espacios sobrantes.
3. Solo el cliente dueño del proyecto puede rechazar, y solo propuestas pendientes (se mantiene RF-011).
4. El freelancer ve el motivo de sus propuestas rechazadas.
5. Las propuestas existentes y las rechazadas automáticamente siguen funcionando (motivo nulo permitido).

## Elementos de configuración afectados

| Nivel | Elemento | Archivo(s) |
|---|---|---|
| Requisitos | EC-01 ERS — RF-011 | Documento del proyecto (v1.0 → v1.1) |
| Diseño | EC-02 Casos de uso — «Gestionar propuestas recibidas» | Documento del proyecto |
| Diseño / datos | EC-03 Scripts de base de datos | `Backend/database/migraciones/001_motivo_rechazo_propuesta.sql` |
| Código | EC-05 Dominio y aplicación | `rechazar-propuesta.dto.js`, `rechazar-propuesta.js`, `propuesta-repository.js` |
| Código | EC-06 Infraestructura | `propuesta.schema.js`, `typeorm-propuesta-repository.js` |
| Código | EC-07 Presentación | `propuesta.controller.js` |
| Código | EC-04 Frontend | `propuesta.model.ts`, `propuesta.service.ts`, `propuestas-cliente.*`, `mis-propuestas.html` |
| Pruebas | EC-11 / EC-12 / EC-13 | `Backend/test/rechazar-propuesta.test.js`; CP-18 nuevo; CP-04 y CP-17 actualizados |
| Configuración | EC-08 Dependencias | `Backend/package.json` (script `test`, versión 1.2.0) |
| Gestión | EC-19 / EC-20 | Registro de solicitudes e historial de versiones |
