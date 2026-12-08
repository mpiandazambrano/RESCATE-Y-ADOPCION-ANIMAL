# 3. Diagrama de clases UML

Diagrama de clases del sistema, donde se ven los objetos, sus relaciones y cómo se aplican los principios SOLID. Las clases propias de cada patrón se explican con más detalle en [04-patrones-de-diseno.md](04-patrones-de-diseno.md).

```mermaid
classDiagram
    direction TB

    class Usuario {
        <<abstract>>
        #int id
        #String nombres
        #String correo
        #String telefono
        +iniciarSesion(correo, clave) bool
    }
    class Encargado {
        <<interface>>
        +estaDisponible() bool
        +recibirAsignacion(caso) void
    }
    class Observador {
        <<interface>>
        +actualizar(caso) void
    }
    class Voluntario {
        -String turno
        -bool disponible
        +estaDisponible() bool
        +recibirAsignacion(caso) void
        +actualizar(caso) void
    }
    class Veterinario {
        -String registroProfesional
        -bool disponible
        +estaDisponible() bool
        +recibirAsignacion(caso) void
        +actualizar(caso) void
        +registrarTratamiento(expediente, tratamiento) void
    }
    class AdministradorRefugio {
        +categorizarEspecie(caso, especie) void
        +asignarEncargado(caso, encargado) void
        +registrarAdopcion(caso, adopcion) void
    }
    class Reportante {
        -String nombres
        -String telefono
    }

    class CasoRescate {
        -String codigo
        -Date fechaIngreso
        -String ubicacion
        -String descripcion
        -EstadoCaso estado
        +asignarEncargado(encargado) void
        +cambiarEstado(nuevo, responsable) void
        +getEstado() EstadoCaso
    }
    class CambioEstado {
        -Date fecha
        -EstadoCaso estadoAnterior
        -EstadoCaso estadoNuevo
        -String responsable
    }
    class Adopcion {
        -Date fecha
        -String nombreAdoptante
        -String cedulaAdoptante
        -String telefonoAdoptante
    }

    class Expediente {
        <<abstract>>
        #String nombreAnimal
        #String sexo
        #int edadAproximada
        #String condicionIngreso
        +agregarTratamiento(tratamiento) void
        +protocoloAtencion()* String
        +esAdoptable()* bool
    }
    class ExpedientePerro {
        -String raza
        -String tamanio
        +protocoloAtencion() String
        +esAdoptable() bool
    }
    class ExpedienteGato {
        -bool esterilizado
        +protocoloAtencion() String
        +esAdoptable() bool
    }
    class ExpedienteFaunaSilvestre {
        -String nombreCientifico
        -String autoridadAmbiental
        +protocoloAtencion() String
        +esAdoptable() bool
    }
    class Tratamiento {
        -Date fecha
        -String diagnostico
        -String medicacion
    }

    class CreadorExpediente {
        <<abstract>>
        +crearExpediente()* Expediente
    }
    class GestorCasos {
        <<singleton>>
        -GestorCasos instancia$
        -List~Observador~ observadores
        -GestorCasos()
        +getInstancia()$ GestorCasos
        +crearCaso(datos) CasoRescate
        +categorizar(caso, creador) void
        +suscribir(observador) void
        +notificar(caso) void
    }
    class RepositorioCasos {
        <<interface>>
        +guardar(caso) void
        +buscarPorCodigo(codigo) CasoRescate
    }

    class EstadoCaso {
        <<enumeration>>
        RESCATADO
        EN_TRATAMIENTO
        ADOPCION
    }
    class Especie {
        <<enumeration>>
        PERRO
        GATO
        FAUNA_SILVESTRE
    }

    Usuario <|-- Voluntario
    Usuario <|-- Veterinario
    Usuario <|-- AdministradorRefugio
    Encargado <|.. Voluntario
    Encargado <|.. Veterinario
    Observador <|.. Voluntario
    Observador <|.. Veterinario

    Expediente <|-- ExpedientePerro
    Expediente <|-- ExpedienteGato
    Expediente <|-- ExpedienteFaunaSilvestre

    Reportante "1" --> "1..*" CasoRescate : reporta
    CasoRescate "0..*" --> "0..1" Encargado : asignado a
    CasoRescate "1" *-- "0..1" Expediente : tiene
    CasoRescate "1" *-- "0..*" CambioEstado : historial
    CasoRescate "1" --> "0..1" Adopcion : termina en
    Expediente "1" *-- "0..*" Tratamiento : contiene
    Veterinario "1" --> "0..*" Tratamiento : registra

    GestorCasos "1" o-- "0..*" CasoRescate : gestiona
    GestorCasos "1" o-- "0..*" Observador : notifica
    GestorCasos ..> CreadorExpediente : usa
    GestorCasos ..> RepositorioCasos : usa
    CreadorExpediente ..> Expediente : crea

    CasoRescate ..> EstadoCaso
    Expediente ..> Especie
```

## 3.1 Relaciones

- **Herencia:** `Voluntario`, `Veterinario` y `AdministradorRefugio` heredan de `Usuario`. Los tres tipos de expediente heredan de `Expediente`.
- **Realización:** `Voluntario` y `Veterinario` implementan las interfaces `Encargado` (pueden recibir casos) y `Observador` (reciben notificaciones).
- **Composición:** el `Expediente`, el historial de `CambioEstado` y los `Tratamiento` no existen sin el objeto que los contiene.
- **Agregación:** el `GestorCasos` agrupa los casos y la lista de observadores.
- **Dependencia:** `GestorCasos` usa `CreadorExpediente` y `RepositorioCasos` sin conocer sus clases concretas.
- El `Reportante` no hereda de `Usuario` porque no necesita cuenta para reportar.

## 3.2 Principios SOLID en el diagrama

| Principio | Cómo se aplica |
|---|---|
| **S** – Responsabilidad única | Cada clase tiene un solo motivo para cambiar: `CasoRescate` maneja el estado del caso, `Expediente` los datos clínicos del animal, `CambioEstado` el historial, `GestorCasos` coordina y `RepositorioCasos` guarda los datos. |
| **O** – Abierto / cerrado | Para atender una nueva especie se agrega una subclase de `Expediente` y su creador, sin modificar `CasoRescate` ni `GestorCasos`. |
| **L** – Sustitución de Liskov | Cualquier subclase de `Expediente` se puede usar donde se espera un `Expediente`, y cualquier `Encargado` (voluntario o veterinario) puede recibir un caso. `ExpedienteFaunaSilvestre` no rompe el contrato: responde `esAdoptable()` con falso en lugar de lanzar un error. |
| **I** – Segregación de interfaces | Hay interfaces pequeñas y separadas: `Encargado` y `Observador`. Así una clase que solo deba recibir notificaciones no está obligada a implementar métodos de asignación. |
| **D** – Inversión de dependencias | `CasoRescate` depende de la interfaz `Encargado` y `GestorCasos` depende de `Observador`, `CreadorExpediente` y `RepositorioCasos` (abstracciones), no de clases concretas. |

## 3.3 Estados del caso

`RESCATADO` → `EN_TRATAMIENTO` → `ADOPCION`

La validación está en `CasoRescate.cambiarEstado()`: solo se pasa a `ADOPCION` si `expediente.esAdoptable()` es verdadero.
