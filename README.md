# Sistema de Control de Rescate y Adopción Animal

**Asignatura:** Desarrollo de Sistemas Informáticos
**Unidad 1:** Desarrollo de software: Introducción y Paradigmas de diseño
**Actividad #1:** Estudio de caso
**Autor:** Miguel Pianda Zambrano

Diseño de la arquitectura lógica de un sistema para gestionar los casos de un refugio animal: reportar el ingreso de animales rescatados (perros, gatos y fauna silvestre), asignar voluntarios o veterinarios encargados y gestionar los estados del proceso (Rescatado, En Tratamiento, Adopción).

> La actividad corresponde a la fase de análisis y diseño, por lo que no contiene código fuente.

## Contenido

| # | Documento | Descripción |
|---|---|---|
| 1 | [Análisis del problema](docs/01-analisis-del-problema.md) | Actores, requerimientos funcionales y no funcionales |
| 2 | [Diagrama de casos de uso](docs/02-diagrama-casos-de-uso.md) | Interacciones de los actores con la plataforma |
| 3 | [Diagrama de clases UML](docs/03-diagrama-de-clases.md) | Objetos, relaciones y principios SOLID |
| 4 | [Patrones de diseño](docs/04-patrones-de-diseno.md) | Singleton, Observer, Factory Method y MVC, con diagramas de clases y secuencia |
| 5 | [Arquitectura general](docs/05-arquitectura-general.md) | Capas del sistema e integración con el flujo de versiones |
| 6 | [Gitflow](docs/06-gitflow.md) | Justificación, ramas y comandos utilizados |

Los diagramas están en Mermaid, por lo que GitHub los muestra al abrir cada documento. El diagrama de casos de uso está además en PlantUML en [`diagramas/casos-de-uso.puml`](diagramas/casos-de-uso.puml).

## Estructura del repositorio

```
├── README.md
├── diagramas/
│   └── casos-de-uso.puml
└── docs/
    ├── 01-analisis-del-problema.md
    ├── 02-diagrama-casos-de-uso.md
    ├── 03-diagrama-de-clases.md
    ├── 04-patrones-de-diseno.md
    ├── 05-arquitectura-general.md
    └── 06-gitflow.md
```

## Ramas (Gitflow)

- `master`: versión estable para la entrega.
- `develop`: integración de los avances.
- `feature/analisis-problema`, `feature/diagramas-uml`, `feature/patrones-diseno`, `feature/arquitectura-gitflow`: un avance por rama.
