# Auditoría de documentación

## Contexto

- **Alcance:** documentación de raíz, backend, frontend, `docs/`, OpenSpec, instrucciones para agentes, configuración, rutas, migraciones y pruebas disponibles.
- **Método de revisión:** inspección estática y contraste de documentos con scripts, configuración y código. No se instalaron dependencias, ejecutaron migraciones, pruebas ni servicios.
- **Limitaciones:** no se verificó comportamiento en tiempo de ejecución. Se excluyó `docs/NOTAS-FORMADOR.md` y no se usaron comentarios identificados como notas para el formador. El PRD se trató como producto planificado, no como evidencia de funcionalidades implementadas.

## Criterios de evaluación

- **Completa:** existe, está actualizada y cumple su función.
- **Parcial o pobre:** existe, pero está incompleta, desactualizada, desorganizada o no cumple completamente su función.
- **Inexistente:** no existe documentación que cubra esa necesidad.
- **No aplica:** no corresponde al proyecto y se incluye una justificación concreta.

## Matriz de auditoría

| # | Tipo de documentación | Alcance | Estado | Observación específica | Evidencia revisada | Ubicación |
|---|---|---|---|---|---|---|
| 1 | README de proyecto | Onboarding de raíz, backend y frontend | **Parcial o pobre** | El README raíz permite instalar, configurar y arrancar ambas apps; la falta de README de frontend queda compensada para ese flujo. Faltan instrucciones de tests, build/lint, SQLite y troubleshooting, lo que dificulta el onboarding más allá del arranque inicial. | Scripts, variables de entorno, migraciones y tests disponibles. | `README.md`, `backend/README.md`, `backend/.env.example`, `frontend/.env.example`, `backend/package.json`, `frontend/package.json` |
| 2 | Descripción de la arquitectura general | Componentes, responsabilidades y relación entre apps | **Parcial o pobre** | Se describen monorepo, stack, estructura backend, `docs/` y OpenSpec. El flujo frontend → API, la persistencia de sesión y SQLite se deducen de código/configuración; no hay diagramas ni explicación explícita de la interacción. | Documentación contrastada con estructura y cliente de autenticación. | `README.md`, `CLAUDE.md`, `backend/README.md`, `docs/README.md`, `frontend/src/services/authService.ts`, `backend/start/routes.ts` |
| 3 | Documentación de la API o endpoints | API backend | **Parcial o pobre** | README y OpenSpec cubren las rutas principales, pero `GET /` no está documentado y falta un contrato unificado de payloads, errores y códigos. La spec de usuarios declara `/users/active` como implementada, aunque no existe en rutas ni controller. | Rutas, controllers, validadores, transformer, middleware y specs. | `README.md`, `backend/start/routes.ts`, `backend/app/controllers/`, `backend/app/validators/auth.ts`, `backend/app/transformers/user_transformer.ts`, `openspec/specs/` |
| 4 | Docstrings y comentarios significativos | Backend y autenticación frontend | **Parcial o pobre** | Controllers, validators, transformer y middleware documentan validación, serialización y Bearer token. Faltan explicaciones de decisiones no evidentes en el modelo de tokens y en la persistencia de sesión del frontend; varios comentarios de configuración son scaffolding del framework. | Comentarios técnicos de componentes relevantes. | `backend/app/controllers/`, `backend/app/validators/auth.ts`, `backend/app/transformers/user_transformer.ts`, `backend/app/middleware/auth_middleware.ts`, `backend/app/models/user.ts`, `frontend/src/services/authService.ts` |
| 5 | Decisiones técnicas registradas | Arquitectura y evolución | **Inexistente** | No hay ADRs, RFCs ni documentos equivalentes con contexto, decisión, alternativas y consecuencias. La lista de tecnologías y convenciones no sustituye ese registro; `docs/README.md` anuncia ADRs posteriores, pero no están presentes. | Búsqueda de ADR, RFC y diseño; README, memoria y OpenSpec. | `docs/README.md`, `README.md`, `CLAUDE.md`, `openspec/config.yaml`; **No encontrada** |
| 6 | Guía operacional | Desarrollo local y operación básica | **Parcial o pobre** | Cubre entorno, arranque y migraciones locales; backend documenta test y frontend build desde la memoria de proyecto. Faltan guía de logs, health check operativo, build backend, despliegue y troubleshooting. `logger.ts` usa `APP_NAME`, no documentada en el ejemplo de entorno ni en el esquema de entorno. | Scripts, env, SQLite, migraciones, logger, health y búsqueda de CI/despliegue. | `README.md`, `CLAUDE.md`, `backend/README.md`, `backend/.env.example`, `frontend/.env.example`, `backend/config/database.ts`, `backend/config/logger.ts`, `backend/start/env.ts`, `backend/start/routes.ts` |
| 7 | Convenciones de código del proyecto | Backend, frontend y flujo OpenSpec | **Parcial o pobre** | Backend tiene reglas claras y aplicadas: controllers, VineJS, transformers, aliases y auth; ESLint, Prettier y EditorConfig las refuerzan. Frontend no tiene guía escrita, lint ni formatter configurado; conventional commits se menciona sin procedimiento. | Documentación, configuración ejecutable y estructura real. | `CLAUDE.md`, `backend/README.md`, `openspec/config.yaml`, `backend/eslint.config.js`, `backend/.editorconfig`, `frontend/package.json`, `frontend/tsconfig.app.json`, `.claude/`, `.cursor/` |
| 8 | OpenSpec y trazabilidad con el código | Autenticación y usuarios | **Parcial o pobre** | La spec de autenticación coincide estáticamente con sus cuatro endpoints. La de usuarios coincide en listado y consulta por id, pero incluye `/users/active`, inexistente. Health y `GET /` no tienen spec; además no hay casos de prueba que validen escenarios. | Specs, rutas, controllers, validator, middleware y bootstrap de tests. | `openspec/specs/authentication/spec.md`, `openspec/specs/users/spec.md`, `backend/start/routes.ts`, `backend/app/controllers/`, `backend/tests/bootstrap.ts` |

## Documentación adicional detectada

| Ruta | Tipo | Observación |
|---|---|---|
| `docs/PRD.md` | PRD de producto | Define el MVP de FlowSync y sus riesgos, pero incluye tareas, CSV y Google Calendar no implementados ni especificados actualmente; se interpreta como visión planificada. |
| `.claude/commands/opsx/`, `.claude/skills/`, `.cursor/commands/`, `.cursor/skills/` | Instrucciones para agentes de IA | Documentan el flujo OpenSpec para Claude Code y Cursor; complementan las convenciones, pero su duplicación entre herramientas requiere sincronización. |

## Top 3 carencias que más duelen

1. **Trazabilidad API/OpenSpec rota**: `GET /api/v1/users/active` se declara implementado en la spec, pero no figura en rutas ni controller; además `GET /` carece de documentación. Es importante porque puede provocar integraciones fallidas y decisiones basadas en contratos incorrectos.
2. **Ausencia de decisiones y arquitectura explícita**: no hay ADRs, RFCs ni una explicación completa de cómo interactúan frontend, API, autenticación y persistencia. Es importante porque aumenta el coste de mantenimiento y de incorporación de desarrolladores.
3. **Operación y pruebas insuficientemente documentadas**: faltan guía de logs, troubleshooting, despliegue y casos de prueba; la configuración de logs además requiere una variable no documentada. Es importante porque dificulta diagnosticar fallos y verificar cambios con seguridad.

## Top 3 cosas que ya están bien

1. **Arranque local coherente**: README raíz, ejemplos de entorno y scripts permiten preparar backend, SQLite y frontend con comandos que existen en los paquetes. Conviene conservar esta ruta de onboarding única.
2. **Contrato de autenticación detallado**: la spec de autenticación está alineada estáticamente con rutas, validadores, controllers y transformer. Aporta una base verificable para las rutas ya implementadas.
3. **Convenciones backend reforzadas**: la memoria de proyecto, README backend, ESLint, Prettier, EditorConfig y la estructura real sostienen controllers, VineJS y transformers. Conviene mantener esa consistencia al ampliar la API.

## Conclusión

La documentación actual permite entender y arrancar el starter kit, y presenta una base sólida para la autenticación del backend. Sin embargo, la mayoría de las categorías son parciales: falta consolidar el contrato de API, explicar explícitamente la arquitectura y completar la guía operacional.

Los riesgos principales son la divergencia entre OpenSpec y rutas, la falta de decisiones registradas y la ausencia de pruebas y procedimientos operativos. La coherencia entre scripts, ejemplos de entorno y convenciones backend ofrece una base clara sobre la que corregir esas carencias.
