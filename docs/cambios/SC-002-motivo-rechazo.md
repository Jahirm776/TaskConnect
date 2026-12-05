# SC-002 — Motivo obligatorio al rechazar una propuesta

| Campo | Valor |
|---|---|
| Código | SC-002 |
| Issue | #2 (etiqueta «solicitud de cambio») — registro posterior al PR #1 |
| Fecha de registro | 05/12/2026 |
| Solicitante | Representante del cliente (ConecTados) |
| Origen | Retroalimentación de freelancers: reciben rechazos sin explicación |
| Tipo de cambio | Evolutivo (añade una regla de negocio a una función existente) |
| Prioridad propuesta | Media · Impacto alto (transversal) |
| Línea base de partida | LB-5 — v1.1.0 (etiqueta `v1.1.0`, commit `15eed52`, PR #25) |
| Versión de destino | 1.2.0 (MINOR) — LB-6 (etiqueta `v1.2.0`, merge `e2c20a6`, PR #1) |
| Rama | `feature/SC-002-motivo-rechazo` |
| Decisión del CCB | Aprobada con condiciones (05/12/2026) |
| Estado | Integrada · cierre pendiente de las condiciones C1–C5 |

## Descripción

Cuando el cliente rechaza una propuesta pendiente, el sistema debe exigirle un
motivo de 10 a 300 caracteres. El motivo se guarda junto con la propuesta y el
freelancer lo puede consultar en «Mis propuestas».

Las propuestas que se rechazan de forma automática al aceptar otra propuesta
(trigger `trg_cerrar_propuestas`) quedan con el motivo vacío; la interfaz muestra
para ellas el texto «Se aceptó otra propuesta para este proyecto».

## Criterios de aceptación

1. **CA-1.** Si el motivo falta o tiene menos de 10 o más de 300 caracteres, el sistema responde con HTTP 400 y la propuesta conserva su estado.
2. **CA-2.** Con un motivo válido, la propuesta cambia a «rechazada» y el motivo se guarda sin espacios al inicio, al final ni repetidos.
3. **CA-3.** Solo el cliente dueño del proyecto puede rechazar, y solo propuestas pendientes (se conserva la regla vigente de RF-011).
4. **CA-4.** El freelancer ve el motivo de sus propuestas rechazadas en «Mis propuestas».
5. **CA-5.** Las propuestas registradas antes del cambio y las que se rechazan automáticamente cuando el cliente acepta otra propuesta del mismo proyecto pueden quedar sin motivo, sin generar errores.

## Elementos de configuración afectados

Códigos según la nomenclatura TC-[TIPO]-[NNN] del Plan de Gestión de Configuración.
Los mensajes de commit de la rama usan el número de inventario (EC-NN) indicado entre paréntesis.

| Nivel | Código (inventario) | Elemento | Archivo(s) / ubicación | Versión |
|---|---|---|---|---|
| Requisitos | TC-REQ-001 (EC-01) | ERS — RF-011 | Documento del proyecto | v1.0 → v1.1 |
| Diseño | TC-DIS-001 (EC-02) | Casos de uso «Gestionar propuestas recibidas» / «Consultar mis propuestas» | Documento del proyecto | v1.0 → v1.1 |
| Diseño / datos | TC-BD-001 (EC-03) | Scripts de base de datos | `Backend/database/migraciones/001_motivo_rechazo_propuesta.sql` | 1.0.9 → 1.2.0 |
| Código | TC-SRC-001 (EC-04) | Frontend | `propuesta.model.ts`, `propuesta.service.ts`, `propuestas-cliente.*`, `mis-propuestas.html` | 1.0.9 → 1.2.0 |
| Código | TC-SRC-002 (EC-05) | Backend: dominio y aplicación | `rechazar-propuesta.dto.js`, `rechazar-propuesta.js`, `propuesta-repository.js` | 1.1 → 1.2.0 |
| Código | TC-SRC-003 (EC-06) | Backend: infraestructura | `propuesta.schema.js`, `typeorm-propuesta-repository.js` | 1.1 → 1.2.0 |
| Código | TC-SRC-004 (EC-07) | Backend: presentación | `propuesta.controller.js` | 1.1 → 1.2.0 |
| Configuración | TC-CFG-001 (EC-08) | Dependencias | `Backend/package.json`, `Frontend/package.json` | 1.1 → 1.2.0 |
| Pruebas | TC-PRU-001 (EC-11) | Scripts y pruebas del backend | `Backend/test/rechazar-propuesta.test.js`, `scripts/comprobar-casos-c.js`, `scripts/flujo-completo.js` | 1.1 → 1.2.0 |
| Pruebas | TC-PRU-002 (EC-12) | Catálogo de casos de prueba | CP-18 nuevo; CP-04 y CP-17 actualizados | v1.1 → v1.2 |
| Pruebas | TC-PRU-003 (EC-13) | Matriz de trazabilidad | RF-011 → CP-04, CP-18 | v1.1 → v1.2 |
| Documentación | TC-DOC-003 (EC-18) | README | `README.md` | 1.0.6 → 1.2.0 |
| Gestión | TC-GES-003 (EC-19) | Registro de solicitudes de cambio | `docs/cambios/`, issue #2 | v1.0 → v1.1 |
| Gestión | TC-GES-004 (EC-20) | Historial de versiones | `README.md` (sección Historial de versiones) | 1.0.9 → 1.2.0 |

## Condiciones del CCB para el cierre

- [ ] C1. Respaldar Supabase y ejecutar la migración 001 antes de desplegar el backend 1.2.0.
- [ ] C2. Desplegar el backend y después el frontend en la misma ventana de liberación.
- [ ] C3. Compilar el frontend (`ng build`) y ejecutar CP-04, CP-17 y `flujo-completo.js` contra la base de pruebas.
- [ ] C4. Actualizar la ERS (RF-011 → v1.1), el diagrama de casos de uso, el catálogo de casos de prueba y la matriz de trazabilidad.
- [ ] C5. Revisar el pull request por un integrante distinto del autor.
