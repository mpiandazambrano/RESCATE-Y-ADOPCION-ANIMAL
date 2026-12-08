# 6. Uso de Gitflow

**Repositorio:** https://github.com/mpiandazambrano/RESCATE-Y-ADOPCION-ANIMAL

## 6.1 Justificación

Se usó Gitflow porque cumple el requerimiento no funcional de **trazabilidad de versiones**:

- `master` siempre tiene una versión estable y completa del diseño, que es la que se entrega.
- `develop` permite ir integrando los avances sin dañar la versión estable.
- Cada rama `feature/` aísla un avance, de modo que en el historial se ve qué se hizo, cuándo y en qué parte del diseño.
- Los merges con `--no-ff` dejan marcado en el historial de qué rama vino cada avance.

Es el mismo flujo que se usaría al implementar el sistema, por lo que el diseño y el código futuro quedarían bajo la misma forma de trabajo.

## 6.2 Estructura de ramas

| Rama | Uso |
|---|---|
| `master` | Versión estable del diseño. Solo recibe el merge de `develop` cuando el trabajo está completo. |
| `develop` | Rama de integración de los avances. |
| `feature/analisis-problema` | Actores, requerimientos funcionales y no funcionales. |
| `feature/diagramas-uml` | Diagrama de casos de uso y diagrama de clases. |
| `feature/patrones-diseno` | Patrones de diseño con sus diagramas de clases y secuencia. |
| `feature/arquitectura-gitflow` | Arquitectura general y documentación del flujo de versiones. |

```mermaid
%%{init: {'gitGraph': {'mainBranchName': 'master'}}}%%
gitGraph
    commit id: "Commit inicial"
    branch develop
    checkout develop
    branch feature/analisis-problema
    commit id: "Análisis"
    checkout develop
    merge feature/analisis-problema
    branch feature/diagramas-uml
    commit id: "Casos de uso"
    commit id: "Clases"
    checkout develop
    merge feature/diagramas-uml
    branch feature/patrones-diseno
    commit id: "Patrones"
    checkout develop
    merge feature/patrones-diseno
    branch feature/arquitectura-gitflow
    commit id: "Arquitectura"
    commit id: "Gitflow y README"
    checkout develop
    merge feature/arquitectura-gitflow
    checkout master
    merge develop
```

## 6.3 Comandos utilizados

Creación de la estructura:

```
git clone https://github.com/mpiandazambrano/RESCATE-Y-ADOPCION-ANIMAL.git
git add README.md
git commit -m "Commit inicial: README del proyecto"
git branch -M master
git push -u origin master
git checkout -b develop
git push -u origin develop
```

Por cada avance (ejemplo con el análisis):

```
git checkout -b feature/analisis-problema
git add docs/01-analisis-del-problema.md
git commit -m "Agrega analisis del problema: actores y requerimientos"
git push -u origin feature/analisis-problema
git checkout develop
git merge --no-ff feature/analisis-problema -m "Merge feature/analisis-problema en develop"
git push origin develop
```

Paso a la versión estable:

```
git checkout master
git merge --no-ff develop -m "Merge develop en master"
git push origin master
```

Revisión del historial:

```
git log --oneline --graph --all
```

## 6.4 Evidencias

El historial se puede verificar en el repositorio:

- Commits: https://github.com/mpiandazambrano/RESCATE-Y-ADOPCION-ANIMAL/commits/master
- Ramas: https://github.com/mpiandazambrano/RESCATE-Y-ADOPCION-ANIMAL/branches
- Gráfico de ramas: https://github.com/mpiandazambrano/RESCATE-Y-ADOPCION-ANIMAL/network

Las capturas de pantalla de la terminal y del historial de ramas/commits se incluyen en el informe PDF de la actividad.
