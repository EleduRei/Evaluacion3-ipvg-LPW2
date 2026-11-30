# Tablero Kanban

Tablero en GitHub: https://github.com/users/EleduRei/projects/1

Columnas: **Pendiente → En progreso → Terminado**. Cada tarea indica su responsable y el commit con que se cerró.

Integrantes: Eduardo Reinoso (`EleduRei`, `rama-integrante-1`) y Felipe Jara (`pipe-web`, `rama-integrante-2`).

## Terminado

| # | Tarea | Responsable | Commit |
|---|---|---|---|
| 1 | Estructura inicial: carpetas, package.json, .gitignore, .env.example y script SQL | Eduardo | `b1d071c` |
| 2 | Conexión a MySQL con TypeORM y módulo de usuarios (perfil) | Eduardo | `aa88dee` |
| 3 | Registro y login con JWT, bcrypt, JwtAuthGuard, RolesGuard y @Roles | Eduardo | `4aa8132` |
| 4 | Equipos (capitán e integrantes) y torneos (CRUD, filtros y ranking) | Eduardo | `9061262` |
| 5 | Base del frontend: router con rutas dinámicas y protección, sesión (useAuth) y cliente fetch | Eduardo | `cfb8977` |
| 6 | Componentes reutilizables: alertas, tarjetas, ranking, diálogo de confirmación | Eduardo | `ad57f1d` |
| 7 | Inscripciones con reglas de cupo, cierre y duplicados | Felipe | `77e6723` |
| 8 | Partidos entre equipos inscritos y registro de resultados oficiales | Felipe | `4b5be95` |
| 9 | Datos de prueba (seed) | Felipe | `5a108d7` |
| 10 | Vistas: login, registro, inicio, torneos, equipos, partidos y perfil | Felipe | `e34e243` |
| 11 | Documentación: pruebas manuales, Kanban y guía | Felipe | `459950a` |
| 12 | Integración de ambas ramas en `main` | Eduardo y Felipe | Pull Request #2 (`6123b2a`) |
| 13 | README final: reparto del trabajo, Kanban y autoevaluación de Eduardo | Eduardo | `caf72e8` |
| 14 | Autoevaluación y coevaluación de Felipe (`docs/AUTO_Y_COEVALUACION.md`) | Felipe | Commit en `rama-integrante-2` |

## En progreso

(sin tareas)

## Pendiente

| # | Tarea | Responsable |
|---|---|---|
| 15 | Prueba final con `main`: clonar, correr el seed y repetir las pruebas manuales | Eduardo y Felipe |

## Bitácora

| Fecha | Qué pasó | Decisión |
|---|---|---|
| 23-11-2026 | Planificación del proyecto | Se dividió por funcionalidades. Eduardo: base, usuarios, login, equipos, torneos y base del frontend. Felipe: inscripciones, partidos, resultados, datos de prueba, vistas y documentación |
| 23-11-2026 | Eduardo terminó su parte en `rama-integrante-1` | Felipe creó `rama-integrante-2` a partir de ella para usar los componentes y el router |
| 23-11-2026 | Integración en `main` | Se unió todo con el Pull Request #2 |
| 28-11-2026 | Se armó el tablero en GitHub Projects con las tareas ya hechas, enlazadas a sus commits | Se completaron el README, el Kanban y la autoevaluación de Eduardo |
| 30-11-2026 | Felipe subió su autoevaluación y coevaluación desde `rama-integrante-2` | Se integra a `main` con un Pull Request |

No tuvimos problemas relevantes durante el desarrollo.
