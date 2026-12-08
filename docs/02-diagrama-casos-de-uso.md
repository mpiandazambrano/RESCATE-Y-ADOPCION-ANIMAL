# 2. Diagrama de casos de uso

Muestra cómo interactúan el reportante y el personal del refugio con la plataforma. El diagrama en notación UML está en [`diagramas/casos-de-uso.puml`](../diagramas/casos-de-uso.puml) (PlantUML); abajo está el mismo diagrama en Mermaid para verlo directamente en GitHub.

```mermaid
flowchart LR
    Reportante(["👤 Ciudadano / Reportante"])
    Voluntario(["👤 Voluntario"])
    Veterinario(["👤 Veterinario"])
    Admin(["👤 Administrador del Refugio"])

    subgraph Sistema["Sistema de Control de Rescate y Adopción Animal"]
        CU01(["CU01 Crear caso de rescate"])
        CU02(["CU02 Consultar estado del reporte"])
        CU03(["CU03 Categorizar especie"])
        CU04(["CU04 Asignar voluntario o veterinario"])
        CU05(["CU05 Notificar al personal"])
        CU06(["CU06 Consultar casos asignados"])
        CU07(["CU07 Cambiar estado del caso"])
        CU08(["CU08 Registrar tratamiento"])
        CU09(["CU09 Registrar adopción"])
        CU10(["CU10 Gestionar personal"])
    end

    Reportante --- CU01
    Reportante --- CU02
    Voluntario --- CU06
    Voluntario --- CU07
    Veterinario --- CU06
    Veterinario --- CU07
    Veterinario --- CU08
    Admin --- CU03
    Admin --- CU04
    Admin --- CU07
    Admin --- CU09
    Admin --- CU10

    CU01 -. include .-> CU05
    CU04 -. include .-> CU05
    CU09 -. include .-> CU07
    CU08 -. extend .-> CU07
```

## 2.1 Relaciones

- **CU01 incluye CU05:** cada vez que se crea un caso de rescate el sistema notifica automáticamente a los voluntarios y veterinarios.
- **CU04 incluye CU05:** al asignar un caso se notifica al encargado elegido.
- **CU09 incluye CU07:** registrar la adopción siempre cambia el estado del caso.
- **CU08 extiende CU07:** al registrar el primer tratamiento el caso puede pasar a *En Tratamiento*, pero no siempre (si ya estaba en ese estado no cambia).
- Voluntario y Veterinario son dos tipos de personal encargado, por eso comparten CU06 y CU07. Solo el veterinario registra tratamientos.
- Los casos de uso del personal y del administrador requieren haber iniciado sesión (precondición).

## 2.2 Especificación de los casos de uso principales

### CU01 – Crear caso de rescate

| Campo | Detalle |
|---|---|
| Actor | Ciudadano / Reportante |
| Precondición | Ninguna. |
| Flujo principal | 1. El reportante abre el formulario de reporte. 2. Ingresa ubicación, descripción del animal, especie que observa y sus datos de contacto. 3. El sistema valida los datos. 4. El sistema crea el caso en estado *Rescatado* y le asigna un código. 5. El sistema notifica al personal (CU05). 6. El sistema muestra el código al reportante. |
| Flujo alterno | 3a. Faltan datos obligatorios: el sistema indica cuáles y no crea el caso. |
| Postcondición | Existe un caso de rescate registrado y el personal fue notificado. |

### CU03 – Categorizar especie

| Campo | Detalle |
|---|---|
| Actor | Administrador del Refugio |
| Precondición | Existe un caso en estado *Rescatado*. |
| Flujo principal | 1. El administrador abre el caso. 2. Selecciona la especie: perro, gato o fauna silvestre. 3. El sistema crea el expediente correspondiente a esa especie. 4. El sistema guarda el expediente en el caso. |
| Flujo alterno | 2a. El caso ya tiene expediente: el sistema avisa y no crea otro. |
| Postcondición | El caso tiene un expediente del tipo que corresponde a su especie. |

### CU04 – Asignar voluntario o veterinario

| Campo | Detalle |
|---|---|
| Actor | Administrador del Refugio |
| Precondición | El caso tiene su especie categorizada. |
| Flujo principal | 1. El administrador abre el caso. 2. El sistema muestra el personal disponible. 3. El administrador selecciona al encargado. 4. El sistema registra la asignación. 5. El sistema notifica al encargado (CU05). |
| Flujo alterno | 2a. No hay personal disponible: el caso queda pendiente de asignación. |
| Postcondición | El caso tiene un encargado asignado. |

### CU07 – Cambiar estado del caso

| Campo | Detalle |
|---|---|
| Actor | Voluntario / Veterinario, Administrador del Refugio |
| Precondición | El usuario inició sesión y el caso tiene un encargado. |
| Flujo principal | 1. El usuario abre el caso. 2. Selecciona el nuevo estado (*En Tratamiento* o *Adopción*). 3. El sistema valida que el cambio sea permitido. 4. El sistema actualiza el estado y registra el cambio en el historial con fecha y responsable. |
| Flujo alterno | 3a. El cambio no es válido (por ejemplo, fauna silvestre a *Adopción*): el sistema lo rechaza e indica el motivo. |
| Postcondición | El caso queda en el nuevo estado y el cambio consta en el historial. |
