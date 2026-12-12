# Autoevaluación y experiencia

## 1. Diario del proyecto

> Aspectos más importantes del proyecto, sobre todo los errores o imprevistos que nos obligaron a cambiar la planificación, y lo aprendido con GitHub y Maven.

### 1.1. Cronología por iteración

| Iteración | Fechas | Qué pasó | Impacto en la planificación | Enlace (acta / issue / PR) |
|---|---|---|---|---|
| It. 1 | <dd/mm – dd/mm> | <hecho relevante> | <qué se replanificó> | <enlace> |
| It. 2 | … | … | … | … |
| … | | | | |

### 1.2. Errores que cambiaron la planificación

#### <Título del problema>
- **Cuándo:** <fecha / iteración>
- **Qué ocurrió:** <descripción>
- **Cómo nos afectó:** <retrasos, casos de uso movidos de iteración, etc.>
- **Cómo lo resolvimos:** <solución>
- **Qué haríamos distinto:** <lección aprendida>

<!-- Repetir por cada problema importante -->

### 1.3. GitHub
- **Flujo de ramas (main / develop / feature / release / chore):** <qué funcionó, qué costó>
- **Pull requests y revisiones:** <conflictos, aprobaciones, PR grandes…>
- **Issues y tablero:** <uso real frente a lo planificado>
- **CI (GitHub Actions):** <fallos de CI, qué los causaba>
- **Wiki y actas:** <cómo nos organizamos>

### 1.4. Maven
- **Estructura multimódulo y POM padre:** <problemas con versiones, `<parent>`, dependencias internas>
- **Versionado y releases (`-SNAPSHOT`, `release/x.y.z`, etiquetas):** <incidencias al cerrar v0.1.0, v0.2.0, v0.3.0…>
- **Pruebas y cobertura (Surefire, JaCoCo, umbral del 75 %):** <dificultades>
- **Generación del sitio (`site`, `site:stage`):** <incidencias>

---

## 2. Autoevaluación del grupo

**Nota que creemos que vamos a obtener:** <X / 10>

### 2.1. Justificación
- **Puntos fuertes:** <…>
- **Puntos débiles:** <…>
- **Grado de cumplimiento de lo planificado:** <casos de uso completados / planificados, iteraciones cerradas>

### 2.2. Traza de un requisito funcional (de requisito a release)

**Requisito elegido:** <RF-xx – nombre>

| Paso | Artefacto | Enlace |
|---|---|---|
| 1 | Requisito funcional | <enlace a la wiki> |
| 2 | Caso de uso y ficha | <CUxx> |
| 3 | Diagramas de análisis y diseño | <enlace> |
| 4 | Issue | <#nº> |
| 5 | Rama `feature/CUxx` | <enlace> |
| 6 | Commits principales | <hash> |
| 7 | Pruebas JUnit, tabla de casos y resultados | <enlace a docs/pruebas/CUxx.md / Informes de pruebas> |
| 8 | Pull request a `develop` (CI en verde y aprobación) | <PR #nº> |
| 9 | Rama `release/x.y.z` y PR a `main` | <enlace> |
| 10 | Etiqueta y Release en GitHub | <vX.Y.Z> |
| 11 | Acta en la que se registra | <fecha> |

<Comentario breve: qué demuestra esta traza sobre nuestro proceso.>

---

## 3. Autoevaluación personal

### Iván Mozos Cabañas (Coordinador del equipo)
- **Nota individual que creo merecer:** <X / 10>
- **Justificación:** <aportaciones: casos de uso, PR, coordinación…>
- **Qué he aprendido / en qué he mejorado:** <…>

### Álvaro García Alonso (Ingeniero de casos de uso)
- **Nota individual que creo merecer:** <X / 10>
- **Justificación:** <…>
- **Qué he aprendido / en qué he mejorado:** <…>

### Carlos González Navarro (Analista de sistemas)
- **Nota individual que creo merecer:** <X / 10>
- **Justificación:** <…>
- **Qué he aprendido / en qué he mejorado:** <…>

### Miguel Ángel Molina Soto (Arquitecto)
- **Nota individual que creo merecer:** <X / 10>
- **Justificación:** <…>
- **Qué he aprendido / en qué he mejorado:** <…>

### Rodrigo Nieto de la Mata (Ingeniero de pruebas)
- **Nota individual que creo merecer:** <X / 10>
- **Justificación:** <…>
- **Qué he aprendido / en qué he mejorado:** <…>

### Javier Sánchez-Bermejo Raez (Diseñador de interfaces)
- **Nota individual que creo merecer:** <X / 10>
- **Justificación:** <…>
- **Qué he aprendido / en qué he mejorado:** <…>

---

## 4. Evaluación de la asignatura

- **Valoración general:** <qué nos ha parecido>
- **Lo que nos ha gustado:**
  - <…>
- **Lo que no nos ha gustado:**
  - <…>
- **Qué cambiaríamos:**
  - <…>

---

## 5. Consejos para los alumnos del próximo curso

1. <Consejo sobre planificación / iteraciones>
2. <Consejo sobre GitHub: ramas, PR, revisiones>
3. <Consejo sobre Maven: versiones, POM padre, releases>
4. <Consejo sobre pruebas y cobertura>
5. <Consejo sobre organización del equipo y actas>
6. <…>