# 🗓️ Actas de reuniones

Esta página reúne las actas de las reuniones del equipo. Cada acta recoge los asistentes, el orden del día, las decisiones tomadas y los compromisos adquiridos, con su responsable y fecha límite. Las decisiones se registran en [[Decisiones]] con su identificador `D-NNN`, y cada acta indica qué entradas aprobó.

## 📋 Reuniones celebradas

| Nº | Acta | Fase · Iteración | Temas principales | Decisiones |
|---|---|---|---|---|
| 1 | [Acta 19/10](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Acta-19-10) | Inicio · It. 0 | Creación del proyecto en Maven y estructura de módulos servidor y cliente | D-001, D-002 |
| 2 | [Acta 26/10](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Acta-26-10) | Inicio · It. 0 | Definición de los requisitos y creación de los casos de uso | D-003 |
| 3 | [Acta 09/11](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Acta-09-11) | Inicio · It. 0 | Agrupación de casos de uso y módulos, replanificación, responsables de la gestión de configuración y características de calidad | D-004 a D-007 |
| 4 | [Acta 30/11](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Acta-30%E2%80%9011) | Elaboración · It. 4 | Planificación y trabajo en paralelo, versionado de módulos y primera release, arquitectura, pruebas y calidad | D-008 a D-014 y D-034 |
| 5 | [Acta 07/12](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Acta-07-12) | Construcción · It. 5 a 12 | Cierre de la iteración 4 y v0.2.0, decisiones de diseño, procedimiento de cierre de releases, desviaciones y estado de Construcción | D-015 a D-024 |
| 6| [Acta 15/12](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Acta%E2%80%9015%E2%80%9012) | Transición · It. 14 | Cierre de Construcción y Transición, publicación de la v1.0.0 y ratificación de decisiones | D-025 a D-039 y D-041 |
## 📝 Formato de las actas

Cada acta se crea como una página nueva llamada `Acta-DD-MM` y se añade a la tabla anterior. Sigue esta plantilla:

```markdown
# Acta DD/MM · Reunión N

**Fecha:** DD/MM/AAAA  
**Iteración:** Fase · It. N  
**Asistentes:** Nombre1, Nombre2…  
**Redacta el acta:** Nombre

## Orden del día
1. Punto 1
2. Punto 2

## Decisiones
| Id | Decisión | Motivo | Entrada en DECISIONS.md |
|----|----------|--------|--------------------------|
| 1 | Decisión acordada | Por qué se toma | D-NNN |

## Compromisos
| Tarea | Responsable | Fecha límite | Issue |
|-------|-------------|--------------|-------|
| Tarea | Nombre | DD/MM | #N |

## Próxima reunión
Temas previstos para la siguiente reunión.
```
