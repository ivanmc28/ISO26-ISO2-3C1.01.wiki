> **Estado: BORRADOR.** Pendiente de aprobar en acta por el grupo. Las propuestas dependen de D-004 y D-005 (PR #11), aún sin confirmar.

# Plan de gestión de configuración

## 1. Objetivo y alcance
Este plan define cómo se controlan los cambios del Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica: qué elementos se versionan, cómo se ramifica, cómo se nombran commits y versiones, y cómo se revisa e integra el trabajo.

## 2. Herramientas
| Herramienta | Uso |
|---|---|
| Git + GitHub (`ivanmc28/ISO26-ISO2-3C1.01`) | Control de versiones del código y de `DECISIONS.md` |
| GitHub Wiki (repositorio `.wiki`) | Documentación: actas, planificación, requisitos |
| GitHub Issues | Un issue por caso de uso, con la plantilla `caso-de-uso.md` |
| GitHub Actions (`maven.yml`) | `mvn -B verify` con Java 21 en cada push y PR a `main` y `develop` |
| Maven | Construcción multimódulo bajo el `pom` padre `radiodiagnostico` |

## 3. Elementos de configuración
- **Código:** módulos Maven y sus `pom.xml`.
- **Decisiones:** `DECISIONS.md` (D-001 en adelante).
- **Plantillas y CI:** `.github/ISSUE_TEMPLATE/`, `.github/workflows/`.
- **Documentación:** páginas de la wiki (actas, planificación, requisitos y casos de uso, este plan).

## 4. Estrategia de ramas
| Rama | Función | Reglas |
|---|---|---|
| `main` | Versiones entregables | Solo recibe merges desde `develop` al cerrar una entrega |
| `develop` | Integración | Nunca se trabaja directamente en ella; todo entra por PR |
| `feature/<CUxx>-<nombre>` | Desarrollo de un caso de uso o componente | Sale de `develop`, vuelve a `develop` por PR |
| `fix/<descripcion>` | Corrección de errores o conflictos | Igual que `feature` |
| `docs/<descripcion>` | Cambios solo de documentación (p. ej. `docs/decisiones-d004-d005`) | Igual que `feature` |

Se borra la rama una vez fusionada.

## 5. Convención de commits
Formato: `tipo: descripción en minúsculas, en español, en imperativo`.

Tipos usados: `feat`, `fix`, `docs`, `ci`, `test`, `refactor`, `merge`.

Ejemplos del repositorio: `docs: añadir D-004 y D-005`, `ci: workflow de Maven`, `fix: mover plantilla de issues a su ruta`.
Si el commit pertenece a un issue, se referencia con `(#nº)`.

## 6. Pull requests y revisión
1. Título con el mismo formato que los commits; base `develop`.
2. Descripción breve de qué cambia y por qué; enlace al issue o decisión si existe.
3. Al menos un revisor distinto del autor (propuesta: otro miembro del equipo).
4. El check de Maven debe estar en verde.
5. Los cambios que modifican decisiones de grupo no se fusionan hasta tener visto bueno en acta.
6. Merge por parte del autor tras la aprobación; después se actualiza `develop` en local (`git checkout develop`, `git pull`).

## 7. Versionado (SemVer)
Versión `MAJOR.MINOR.PATCH`:
- **MAJOR:** cambios incompatibles en la interfaz de un módulo.
- **MINOR:** funcionalidad nueva compatible (normalmente, un caso de uso nuevo).
- **PATCH:** correcciones.

Versión actual del padre: `0.1.0-SNAPSHOT`. Cada módulo lleva su propia versión (D-002) y, al cambiar la del padre, se actualiza `<parent>` en los hijos.

## 8. Estructura de módulos (propuesta según D-005)
Cada iteración de desarrollo genera un módulo Maven bajo `radiodiagnostico`. Nombre propuesto: `it<NN>-<tema>`. Los casos de uso de cada iteración salen de la planificación:

| Iteración | Casos de uso | Módulo propuesto | Versión inicial |
|---|---|---|---|
| 1 | CU37, CU38, CU39, CU40 | `it01-...` | 0.1.0 |
| 2 | CU33, CU34 | `it02-...` | 0.1.0 |
| 3 | CU35, CU36 | `it03-...` | 0.1.0 |
| 4 | CU20, CU21, CU22 | `it04-...` | 0.1.0 |
| 5 | CU23, CU24, CU25, CU29 | `it05-...` | 0.1.0 |
| 6 | CU01, CU02, CU03, CU04 | `it06-...` | 0.1.0 |
| 7 | CU11, CU12, CU13 | `it07-...` | 0.1.0 |
| 8 | CU14, CU26, CU27, CU28 | `it08-...` | 0.1.0 |
| 9 | CU05, CU06, CU07, CU09 | `it09-...` | 0.1.0 |
| 10 | CU15, CU16, CU17, CU18 | `it10-...` | 0.1.0 |
| 11 | CU08, CU10 | `it11-...` | 0.1.0 |
| 12 | CU30, CU31, CU32 | `it12-...` | 0.1.0 |
| 13 | CU19, CU41 | `it13-...` | 0.1.0 |

**Pendiente:** acordar el nombre temático de cada módulo y cómo se relacionan con `servidor` y `cliente` (D-002).

## 9. Issues
Un issue por caso de uso (D-004), con título `CUxx – Nombre (módulo vX.Y.Z)`, la plantilla `caso-de-uso.md` y las disciplinas RADIT como lista de tareas. Se agrupan por iteración.

## 10. Línea base y entregas
- Cada iteración cerrada deja `develop` en estado verde (`mvn verify`).
- La entrega se etiqueta en `main` con un tag `vX.Y.Z`.
- Fecha final de entrega de la práctica: 15/12.

## 11. Puntos abiertos
- Confirmar D-004 y D-005 en acta.
- Fijar nombres de módulos y versiones definitivas.
- Decidir si se exige aprobación de revisor como regla de protección de rama en GitHub.