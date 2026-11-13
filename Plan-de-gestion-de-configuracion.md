# Plan de gestión de configuración

El presente plan define cómo se controlan los cambios del Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica: qué elementos se versionan, cómo se ramifica el desarrollo, cómo se identifican las versiones y cómo se revisa e integra el trabajo. Se estructura en cuatro apartados: gestión de cambios, gestión de versiones, construcción del sistema y gestión de entregas.

## 2.1 Gestión de cambios

### 2.1.1 Registro de cambios mediante issues
Los cambios se registran en GitHub Issues, con un issue por caso de uso (D-004). Cada issue se titula `CUxx – Nombre (módulo vX.Y.Z)`, utiliza la plantilla `caso-de-uso.md` (ubicada en `.github/ISSUE_TEMPLATE/`) e incluye las disciplinas RADIT como lista de tareas. Los issues se agrupan por iteración.

### 2.1.2 Estrategia de ramas
| Rama | Función | Reglas |
|---|---|---|
| `main` | Versiones entregables | Solo recibe merges desde `develop` al cerrar una entrega |
| `develop` | Integración | Nunca se trabaja directamente en ella; todo entra por PR |
| `feature/<CUxx>-<nombre>` | Desarrollo de un caso de uso o componente | Sale de `develop` y vuelve a `develop` por PR |
| `fix/<descripcion>` | Corrección de errores o conflictos | Igual que `feature` |
| `docs/<descripcion>` | Cambios solo de documentación (p. ej. `docs/decisiones-d004-d005`) | Igual que `feature` |

Cada rama se borra una vez fusionada.

### 2.1.3 Pull requests y revisión
1. El título describe brevemente el cambio y la base de la PR es `develop`.
2. La descripción indica qué cambia y por qué, con enlace al issue o a la decisión si existe.
3. Debe revisarla al menos un miembro distinto del autor (propuesta: otro miembro del equipo).
4. El check de Maven debe estar en verde.
5. Los cambios que modifican decisiones de grupo no se fusionan hasta contar con el visto bueno en acta.
6. El autor realiza el merge tras la aprobación y, a continuación, actualiza `develop` en local (`git checkout develop`, `git pull`).

### 2.1.4 Aspectos pendientes
- Decidir si se exige la aprobación de un revisor como regla de protección de rama en GitHub.

## 2.2 Gestión de versiones

### 2.2.1 Elementos de configuración
El control de versiones se realiza con Git y GitHub (`ivanmc28/ISO26-ISO2-3C1.01`). Los elementos sometidos a control de configuración son:
- **Código:** módulos Maven y sus `pom.xml`.
- **Decisiones:** `DECISIONS.md` (D-001 en adelante), versionado en el repositorio.
- **Plantillas y CI:** `.github/ISSUE_TEMPLATE/` y `.github/workflows/`.
- **Documentación:** páginas de la wiki del proyecto (repositorio `.wiki`): actas, planificación, requisitos y casos de uso, y este plan.

### 2.2.2 Versionado semántico (SemVer)
Las versiones siguen el esquema `MAJOR.MINOR.PATCH`:
- **MAJOR:** cambios incompatibles en la interfaz de un módulo.
- **MINOR:** funcionalidad nueva compatible (normalmente, un caso de uso nuevo).
- **PATCH:** correcciones.

La versión actual del `pom` padre es `0.1.0-SNAPSHOT`. Cada módulo lleva su propia versión (D-002) y, cuando cambia la del padre, se actualiza `<parent>` en los hijos. La versión inicial de cada módulo figura en la tabla del apartado 2.3.2.

### 2.2.3 Aspectos pendientes
- Fijar las versiones definitivas de los módulos.

## 2.3 Construcción del sistema

### 2.3.1 Herramienta de construcción
La construcción se realiza con Maven como proyecto multimódulo bajo el `pom` padre `radiodiagnostico`.

### 2.3.2 Estructura de módulos (propuesta según D-005)
Cada iteración de desarrollo genera un módulo Maven bajo `radiodiagnostico`, con el nombre propuesto `it<NN>-<tema>`. Los casos de uso de cada iteración proceden de la planificación:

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

### 2.3.3 Integración continua
La construcción se automatiza con GitHub Actions (`maven.yml`), que ejecuta `mvn -B verify` con Java 21 en cada push y en cada PR a `main` y `develop`.

### 2.3.4 Aspectos pendientes
- Acordar el nombre temático de cada módulo y su relación con `servidor` y `cliente` (D-002).
- Confirmar D-004 y D-005 en acta.

## 2.4 Gestión de entregas

### 2.4.1 Línea base y entregas
- Cada iteración cerrada deja `develop` en estado verde (`mvn verify`).
- La entrega se etiqueta en `main` con un tag `vX.Y.Z`.
- La fecha final de entrega de la práctica es el 15/12.