# Autoevaluación y coevaluación

Cada integrante se evalúa a sí mismo y evalúa a su compañero. Cada criterio vale 1 punto si va acompañado de evidencia (tarea Kanban, commit, Pull Request o archivo).

| Evaluador | Autoevaluación | Coevaluación |
|---|:-:|:-:|
| Eduardo Reinoso (`EleduRei`, `rama-integrante-1`) | 5 / 5 | Felipe Jara: 5 / 5 |
| Felipe Jara (`pipe-web`, `rama-integrante-2`) | 5 / 5 | Eduardo Reinoso: 5 / 5 |

## 1. Evaluación de Eduardo Reinoso

**Evaluador:** Eduardo Reinoso (`EleduRei`, `rama-integrante-1`)
**Compañero evaluado:** Felipe Jara (`pipe-web`, `rama-integrante-2`)

### Autoevaluación — Eduardo Reinoso (5 / 5)

| Criterio | Evidencia | Puntaje |
|---|---|---|
| **Cumplimiento**: cumplí las tareas comprometidas. | Terminé las tareas 1 a 6 del Kanban (base del proyecto, usuarios, login, equipos, torneos, base del frontend y componentes). | 1 |
| **Aporte técnico**: aportes en frontend y backend. | Backend: `aa88dee` (MySQL y usuarios), `4aa8132` (JWT y roles), `9061262` (equipos y torneos). Frontend: `cfb8977` (router, sesión, fetch), `ad57f1d` (componentes). | 1 |
| **Git/GitHub**: uso correcto de rama, commits y PR. | 6 commits en `rama-integrante-1`, con mensajes que describen cada avance; integración a `main` por Pull Request #2. | 1 |
| **Trabajo colaborativo**: integración, revisión y problemas. | Dejé lista la base (router y componentes) sobre la que Felipe construyó sus vistas; revisamos y unimos las ramas en el PR #2. | 1 |
| **Comprensión**: puedo explicar el sistema completo. | Puedo explicar el flujo de login (JWT, guards), las reglas de inscripción, el cálculo del ranking y cómo el frontend consume la API. | 1 |

### Coevaluación — Felipe Jara (5 / 5)

| Criterio | Evidencia | Puntaje |
|---|---|---|
| **Responsabilidad**: cumplió las tareas y acuerdos. | Terminó las tareas 7 a 11 del Kanban que le correspondían. | 1 |
| **Aporte técnico**: aportes relevantes y verificables. | Backend: `77e6723` (inscripciones con cupo, cierre y duplicados), `4b5be95` (partidos y resultados), `5a108d7` (datos de prueba). Frontend: `e34e243` (vistas). | 1 |
| **Git/GitHub**: trabajo ordenado en su rama y PR. | 5 commits propios en `rama-integrante-2`; abrió el Pull Request #2 que integró el trabajo en `main`. | 1 |
| **Colaboración**: integración, pruebas y problemas. | Documentó las pruebas manuales (`459950a`) y sus vistas usan los componentes y el router de mi rama, lo que permitió integrar sin conflictos. | 1 |
| **Comprensión y comunicación**: explicó avances y decisiones. | Coordinamos el reparto por funcionalidades y me explicó cómo implementó las reglas de inscripción y el registro de resultados. | 1 |

## 2. Evaluación de Felipe Jara

**Evaluador:** Felipe Jara (`pipe-web`, `rama-integrante-2`)
**Compañero evaluado:** Eduardo Reinoso (`EleduRei`, `rama-integrante-1`)

### Autoevaluación — Felipe Jara (5 / 5)

| Criterio | Evidencia | Puntaje |
|---|---|---|
| **Cumplimiento**: cumplí las tareas comprometidas. | Terminé las tareas 7 a 11 del Kanban (inscripciones, partidos y resultados, datos de prueba, vistas del frontend y documentación de pruebas) y la tarea 14 (esta evaluación). | 1 |
| **Aporte técnico**: aportes en frontend y backend. | Backend: `77e6723` (inscripciones con cupo, cierre y duplicados), `4b5be95` (partidos entre equipos inscritos y resultados oficiales), `5a108d7` (seed con datos de prueba). Frontend: `e34e243` (vistas de login, registro, inicio, torneos, equipos, partidos y perfil). | 1 |
| **Git/GitHub**: uso correcto de rama, commits y PR. | Mis commits están en `rama-integrante-2`, cada uno con un mensaje que describe el avance (`feat:` / `docs:`); el trabajo se integró a `main` con el Pull Request #2 y esta evaluación también se sube desde mi rama con un Pull Request. | 1 |
| **Trabajo colaborativo**: integración, revisión y problemas. | Creé `rama-integrante-2` a partir de `rama-integrante-1` para reutilizar el router, la sesión y los componentes de Eduardo, por eso la integración en el PR #2 se hizo sin conflictos. Documenté las pruebas manuales (`459950a`) para revisar entre los dos el sistema completo. | 1 |
| **Comprensión**: puedo explicar el sistema completo. | Puedo explicar las reglas de inscripción (cupo, cierre y duplicados), cómo se valida que un partido sea entre equipos inscritos, por qué no hay empates en eliminación directa, cómo se calcula el ranking a partir de los resultados y cómo las vistas consumen la API con el token JWT. | 1 |

### Coevaluación — Eduardo Reinoso (5 / 5)

| Criterio | Evidencia | Puntaje |
|---|---|---|
| **Responsabilidad**: cumplió las tareas y acuerdos. | Terminó las tareas 1 a 6 del Kanban que le correspondían y la tarea 13 (README final, Kanban y su autoevaluación). | 1 |
| **Aporte técnico**: aportes relevantes y verificables. | Backend: `b1d071c` (estructura inicial y script SQL), `aa88dee` (MySQL y usuarios), `4aa8132` (registro, login con JWT y roles), `9061262` (equipos y torneos con filtros y ranking). Frontend: `cfb8977` (router, sesión y cliente fetch), `ad57f1d` (componentes reutilizables). | 1 |
| **Git/GitHub**: trabajo ordenado en su rama y PR. | Trabajó en `rama-integrante-1` con commits descriptivos e integró su trabajo a `main` con Pull Requests (#1, #3 y #19); también unió mi rama con el Pull Request #2. | 1 |
| **Colaboración**: integración, pruebas y problemas. | Dejó lista la base (router, sesión con `useAuth`, cliente `fetch` y componentes) sobre la que construí mis vistas, y armó el tablero Kanban en GitHub Projects enlazando cada tarea con su commit. | 1 |
| **Comprensión y comunicación**: explicó avances y decisiones. | Coordinamos el reparto por funcionalidades en la planificación (bitácora del 23-11-2026) y dejó documentadas las decisiones del proyecto en el README (roles, reglas, problemas que tuvimos) y en `docs/KANBAN.md`. | 1 |
