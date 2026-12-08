# 4. Aplicación de patrones de diseño

Se aplican los cuatro patrones recomendados en la guía. Para cada uno se explica su propósito, el problema específico que resuelve en el Sistema de Rescate y se incluye su diagrama de clases y de secuencia.

| # | Patrón | Tipo | Problema que resuelve en el sistema |
|---|---|---|---|
| 1 | Singleton | Creacional | Tener un solo motor de gestión de casos y una sola conexión a datos |
| 2 | Observer | Comportamiento | Avisar automáticamente a los voluntarios cuando ingresa un rescate |
| 3 | Factory Method | Creacional | Crear el expediente correcto según la especie |
| 4 | MVC | Estructural / arquitectura | Separar la lógica de negocio de la interfaz |

---

## 4.1 Singleton

**Propósito.** Garantizar que una clase tenga una única instancia y dar un punto de acceso global a ella.

**Problema en el sistema.** Los casos de rescate llegan desde varias pantallas (reporte del ciudadano, panel del administrador, panel del voluntario). Si cada pantalla creara su propio gestor, cada uno tendría su lista de casos y de voluntarios suscritos, y se podrían generar códigos de caso repetidos o notificaciones que no llegan. Lo mismo pasa con la conexión a datos: abrir una conexión por cada operación desperdicia recursos.

**Solución.** `GestorCasos` (motor central de gestión de casos) y `ConexionBD` (conexión a datos) tienen constructor privado y un método estático `getInstancia()` que devuelve siempre el mismo objeto.

```mermaid
classDiagram
    class GestorCasos {
        <<singleton>>
        -GestorCasos instancia$
        -List~CasoRescate~ casos
        -GestorCasos()
        +getInstancia()$ GestorCasos
        +crearCaso(datos) CasoRescate
        +buscarCaso(codigo) CasoRescate
    }
    class ConexionBD {
        <<singleton>>
        -ConexionBD instancia$
        -ConexionBD()
        +getInstancia()$ ConexionBD
        +ejecutar(sentencia) void
    }
    class CasoController
    class PersonalController

    CasoController ..> GestorCasos : getInstancia()
    PersonalController ..> GestorCasos : getInstancia()
    GestorCasos ..> ConexionBD : getInstancia()
```

```mermaid
sequenceDiagram
    participant C1 as CasoController
    participant C2 as PersonalController
    participant G as GestorCasos

    C1->>G: getInstancia()
    Note right of G: instancia == null,<br/>se crea por única vez
    G-->>C1: instancia
    C2->>G: getInstancia()
    Note right of G: ya existe,<br/>no se crea otra
    G-->>C2: la misma instancia
    C1->>G: crearCaso(datos)
    C2->>G: buscarCaso(codigo)
    G-->>C2: el caso creado por C1
```

**Justificación.** Todos los controladores trabajan sobre el mismo estado, así que un caso creado desde una pantalla se ve de inmediato en las demás, los códigos no se repiten y se usa una sola conexión a datos.

---

## 4.2 Observer

**Propósito.** Definir una dependencia de uno a muchos, de modo que cuando un objeto cambia, todos los que dependen de él sean notificados automáticamente.

**Problema en el sistema.** Cuando ingresa un nuevo rescate los voluntarios y veterinarios deben enterarse enseguida, porque el animal puede estar herido. Si `GestorCasos` llamara directamente a cada voluntario, tendría que conocer a todo el personal y habría que modificarlo cada vez que entra o sale alguien, o cuando se quiera avisar por otro medio.

**Solución.** `GestorCasos` es el sujeto: mantiene una lista de observadores y los notifica al crear un caso. `Voluntario` y `Veterinario` implementan la interfaz `Observador` y cada uno decide qué hacer con el aviso.

```mermaid
classDiagram
    class Sujeto {
        <<interface>>
        +suscribir(observador) void
        +desuscribir(observador) void
        +notificar(caso) void
    }
    class Observador {
        <<interface>>
        +actualizar(caso) void
    }
    class GestorCasos {
        -List~Observador~ observadores
        +suscribir(observador) void
        +desuscribir(observador) void
        +notificar(caso) void
        +crearCaso(datos) CasoRescate
    }
    class Voluntario {
        +actualizar(caso) void
    }
    class Veterinario {
        +actualizar(caso) void
    }

    Sujeto <|.. GestorCasos
    Observador <|.. Voluntario
    Observador <|.. Veterinario
    GestorCasos "1" o-- "0..*" Observador : notifica
```

```mermaid
sequenceDiagram
    participant V1 as Voluntario
    participant V2 as Veterinario
    participant G as GestorCasos
    participant C as CasoController

    V1->>G: suscribir(this)
    V2->>G: suscribir(this)
    C->>G: crearCaso(datos)
    G->>G: notificar(caso)
    loop por cada observador suscrito
        G->>V1: actualizar(caso)
        G->>V2: actualizar(caso)
    end
    V1-->>V1: muestra aviso de nuevo rescate
    V2-->>V2: muestra aviso de nuevo rescate
```

**Justificación.** El gestor no conoce a los voluntarios concretos, solo la interfaz `Observador`. Se puede sumar o quitar personal en tiempo de ejecución, y agregar otro tipo de observador (por ejemplo un notificador por correo) sin tocar `GestorCasos`. Es la base de la programación reactiva: los observadores reaccionan al evento "nuevo rescate".

---

## 4.3 Factory Method

**Propósito.** Definir una interfaz para crear un objeto, dejando que las subclases decidan qué clase concreta instanciar.

**Problema en el sistema.** Al categorizar la especie se debe crear un expediente distinto: el de un perro guarda raza y tamaño, el de un gato si está esterilizado, y el de fauna silvestre el nombre científico y la autoridad ambiental, además de que no es adoptable. Si `GestorCasos` creara los expedientes con condicionales por especie, habría que modificarlo cada vez que el refugio atienda una especie nueva.

**Solución.** `CreadorExpediente` declara el método fábrica `crearExpediente()` y cada creador concreto devuelve el expediente de su especie. `GestorCasos` solo conoce al creador abstracto.

```mermaid
classDiagram
    class CreadorExpediente {
        <<abstract>>
        +crearExpediente()* Expediente
        +abrirExpediente(caso) Expediente
    }
    class CreadorExpedientePerro {
        +crearExpediente() Expediente
    }
    class CreadorExpedienteGato {
        +crearExpediente() Expediente
    }
    class CreadorExpedienteFaunaSilvestre {
        +crearExpediente() Expediente
    }
    class Expediente {
        <<abstract>>
        +protocoloAtencion()* String
        +esAdoptable()* bool
    }
    class ExpedientePerro
    class ExpedienteGato
    class ExpedienteFaunaSilvestre

    CreadorExpediente <|-- CreadorExpedientePerro
    CreadorExpediente <|-- CreadorExpedienteGato
    CreadorExpediente <|-- CreadorExpedienteFaunaSilvestre
    Expediente <|-- ExpedientePerro
    Expediente <|-- ExpedienteGato
    Expediente <|-- ExpedienteFaunaSilvestre
    CreadorExpedientePerro ..> ExpedientePerro : crea
    CreadorExpedienteGato ..> ExpedienteGato : crea
    CreadorExpedienteFaunaSilvestre ..> ExpedienteFaunaSilvestre : crea
```

```mermaid
sequenceDiagram
    actor A as Administrador
    participant C as CasoController
    participant G as GestorCasos
    participant F as CreadorExpedienteFaunaSilvestre
    participant E as ExpedienteFaunaSilvestre

    A->>C: categorizarEspecie(codigo, FAUNA_SILVESTRE)
    C->>G: categorizar(caso, creador)
    G->>F: abrirExpediente(caso)
    F->>F: crearExpediente()
    F->>E: new
    E-->>F: expediente
    F-->>G: expediente
    G->>G: caso.setExpediente(expediente)
    G-->>C: caso categorizado
    C-->>A: muestra expediente de fauna silvestre
```

**Justificación.** Agregar una especie (por ejemplo aves) solo requiere una nueva subclase de `Expediente` y su creador; `GestorCasos` y `CasoRescate` no cambian (principio abierto/cerrado). Además, las reglas propias de cada especie quedan dentro de su expediente y no regadas en condicionales.

---

## 4.4 MVC (Model-View-Controller)

**Propósito.** Separar la aplicación en tres partes: el modelo (datos y lógica de negocio), la vista (interfaz) y el controlador (recibe las acciones del usuario y coordina a los otros dos).

**Problema en el sistema.** El sistema tiene varias interfaces (formulario de reporte, panel del administrador, panel del voluntario) que trabajan sobre la misma lógica. Si las reglas, como validar un cambio de estado, estuvieran escritas dentro de las pantallas, se repetirían en cada una y un cambio visual podría dañar la lógica.

**Solución.** Las vistas solo muestran datos y capturan acciones, los controladores traducen esas acciones en llamadas al modelo, y el modelo contiene las clases del dominio y las reglas del negocio.

```mermaid
classDiagram
    class VistaReporte {
        +mostrarFormulario() void
        +mostrarCodigo(codigo) void
    }
    class VistaPanelCasos {
        +mostrarCasos(casos) void
        +mostrarMensaje(texto) void
    }
    class CasoController {
        +crearCaso(datos) void
        +categorizarEspecie(codigo, especie) void
        +asignarEncargado(codigo, idEncargado) void
        +cambiarEstado(codigo, estado) void
    }
    class GestorCasos {
        +crearCaso(datos) CasoRescate
        +buscarCaso(codigo) CasoRescate
    }
    class CasoRescate {
        +asignarEncargado(encargado) void
        +cambiarEstado(nuevo, responsable) void
    }

    VistaReporte --> CasoController : envía acciones
    VistaPanelCasos --> CasoController : envía acciones
    CasoController --> GestorCasos : usa el modelo
    CasoController ..> VistaPanelCasos : actualiza
    GestorCasos o-- CasoRescate
```

```mermaid
sequenceDiagram
    actor V as Veterinario
    participant Vi as VistaPanelCasos
    participant C as CasoController
    participant G as GestorCasos
    participant K as CasoRescate

    V->>Vi: selecciona "En Tratamiento"
    Vi->>C: cambiarEstado(codigo, EN_TRATAMIENTO)
    C->>G: buscarCaso(codigo)
    G-->>C: caso
    C->>K: cambiarEstado(EN_TRATAMIENTO, veterinario)
    K->>K: valida y registra CambioEstado
    K-->>C: estado actualizado
    C->>Vi: mostrarCasos(casos)
    Vi-->>V: muestra el caso En Tratamiento
```

**Justificación.** Cada parte se puede cambiar sin afectar a las otras: se puede rediseñar una pantalla o agregar una aplicación móvil reutilizando el mismo modelo. También ordena el trabajo en el repositorio, porque los avances de vistas, controladores y modelo pueden ir en ramas `feature/` distintas.

---

## 4.5 Los patrones trabajando juntos

Secuencia completa del caso de uso **Crear caso de rescate**, donde participan los cuatro patrones:

```mermaid
sequenceDiagram
    actor R as Reportante
    participant Vi as VistaReporte
    participant C as CasoController
    participant G as GestorCasos
    participant BD as ConexionBD
    participant O as Voluntario / Veterinario

    R->>Vi: llena y envía el reporte
    Vi->>C: crearCaso(datos)
    Note over Vi,C: MVC
    C->>G: getInstancia()
    Note over C,G: Singleton
    G-->>C: instancia única
    C->>G: crearCaso(datos)
    G->>G: new CasoRescate (estado RESCATADO)
    G->>BD: getInstancia().ejecutar(guardar caso)
    Note over G,BD: Singleton
    G->>O: actualizar(caso)
    Note over G,O: Observer
    G-->>C: caso
    C->>Vi: mostrarCodigo(codigo)
    Vi-->>R: muestra el código del caso
```

Después, cuando el administrador categoriza la especie, interviene **Factory Method** para crear el expediente (secuencia del punto 4.3).
