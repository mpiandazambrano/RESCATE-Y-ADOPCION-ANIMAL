# 5. Arquitectura general del sistema

La arquitectura lógica se organiza con MVC y una capa de datos. Dentro de cada capa se ubican los patrones explicados en [04-patrones-de-diseno.md](04-patrones-de-diseno.md).

## 5.1 Capas y componentes

```mermaid
flowchart TB
    Reportante(["Ciudadano / Reportante"])
    Personal(["Voluntario / Veterinario"])
    Admin(["Administrador del Refugio"])

    subgraph Vista["VISTA"]
        VR["VistaReporte"]
        VP["VistaPanelCasos"]
    end

    subgraph Controlador["CONTROLADOR"]
        CC["CasoController"]
        PC["PersonalController"]
    end

    subgraph Modelo["MODELO"]
        GC["GestorCasos (Singleton y Sujeto)"]
        CR["CasoRescate y CambioEstado"]
        FM["CreadorExpediente (Factory Method)"]
        EX["Expediente: Perro, Gato, Fauna Silvestre"]
        OB["Observador: Voluntario, Veterinario"]
    end

    subgraph Datos["DATOS"]
        RP["RepositorioCasos"]
        BD[("ConexionBD (Singleton)")]
    end

    Reportante --> VR
    Personal --> VP
    Admin --> VP
    VR --> CC
    VP --> CC
    VP --> PC
    CC --> GC
    PC --> GC
    GC --> CR
    GC --> FM
    FM --> EX
    GC -. notifica .-> OB
    GC --> RP
    RP --> BD
```

| Capa | Componentes | Responsabilidad |
|---|---|---|
| Vista | `VistaReporte`, `VistaPanelCasos` | Mostrar información y capturar las acciones de los actores. |
| Controlador | `CasoController`, `PersonalController` | Recibir las acciones, llamar al modelo y actualizar la vista. |
| Modelo | `GestorCasos`, `CasoRescate`, `Expediente`, creadores, observadores | Reglas del negocio: crear casos, categorizar especie, asignar encargado, cambiar estados y notificar. |
| Datos | `RepositorioCasos`, `ConexionBD` | Guardar y recuperar los casos. |

Las dependencias van en un solo sentido (vista → controlador → modelo → datos), por eso se puede cambiar una capa sin afectar a las de arriba.

## 5.2 Integración con el flujo de versiones

Cada parte del diseño se trabajó en su propia rama `feature/`, se integró en `develop` y al final pasó a `master`. Así cada componente de la arquitectura tiene su avance identificado en el historial.

```mermaid
flowchart LR
    F1["feature/analisis-problema<br/>actores y requerimientos"] --> D
    F2["feature/diagramas-uml<br/>casos de uso y clases"] --> D
    F3["feature/patrones-diseno<br/>Singleton, Observer,<br/>Factory Method, MVC"] --> D
    F4["feature/arquitectura-gitflow<br/>arquitectura y flujo de versiones"] --> D
    D["develop<br/>integración del diseño"] --> M["master<br/>versión estable para entrega"]
```

| Parte del diseño | Documento | Rama |
|---|---|---|
| Actores y requerimientos | `docs/01-analisis-del-problema.md` | `feature/analisis-problema` |
| Casos de uso y clases (modelo del dominio) | `docs/02-...`, `docs/03-...` | `feature/diagramas-uml` |
| Patrones (modelo, vista, controlador) | `docs/04-patrones-de-diseno.md` | `feature/patrones-diseno` |
| Arquitectura general y Gitflow | `docs/05-...`, `docs/06-...` | `feature/arquitectura-gitflow` |

Si el sistema pasara a la fase de implementación, se mantendría la misma idea: una rama `feature/` por componente (por ejemplo `feature/modelo-casos`, `feature/vista-reporte`), lo que permite que varias personas trabajen capas distintas sin estorbarse, gracias a la separación de MVC.
