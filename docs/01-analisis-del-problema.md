# 1. Análisis del problema

## 1.1 Descripción del caso

Un refugio animal recibe animales rescatados (perros, gatos y fauna silvestre). Cada ingreso se maneja como un **caso de rescate** que pasa por varios estados hasta que el animal es adoptado. El refugio necesita un sistema que permita:

- Reportar el ingreso de un animal rescatado.
- Categorizar la especie del animal (perro, gato o fauna silvestre).
- Asignar un voluntario o veterinario encargado del caso.
- Gestionar los estados del proceso: **Rescatado → En Tratamiento → Adopción**.

Hoy esto se lleva de forma manual, por lo que no se sabe quién está a cargo de cada animal ni en qué estado se encuentra, y los voluntarios se enteran tarde de los nuevos rescates.

## 1.2 Actores principales

| Actor | Descripción | Qué hace en el sistema |
|---|---|---|
| Ciudadano / Reportante | Persona que encuentra un animal en riesgo o lo entrega al refugio. | Reporta el ingreso del animal y consulta el estado de su reporte. |
| Voluntario / Veterinario | Personal encargado de los casos. El voluntario se ocupa del cuidado y traslado; el veterinario de la atención médica. | Recibe notificaciones de nuevos rescates, atiende los casos asignados, registra tratamientos y actualiza el estado. |
| Administrador del Refugio | Responsable de la operación del refugio. | Valida los casos, categoriza la especie, asigna al encargado, registra la adopción y gestiona al personal. |

## 1.3 Requerimientos funcionales

| Código | Requerimiento | Actor |
|---|---|---|
| RF01 | **Crear caso de rescate:** el sistema debe permitir registrar el ingreso de un animal rescatado con fecha, ubicación, descripción y datos del reportante. | Ciudadano / Reportante |
| RF02 | **Categorizar especie:** el sistema debe clasificar al animal como perro, gato o fauna silvestre y crear el expediente que corresponde a esa especie. | Administrador del Refugio |
| RF03 | **Asignar voluntario:** el sistema debe permitir asignar a cada caso un voluntario o veterinario encargado que esté disponible. | Administrador del Refugio |
| RF04 | El sistema debe notificar automáticamente a los voluntarios y veterinarios cuando ingresa un nuevo rescate. | Sistema |
| RF05 | El sistema debe permitir cambiar el estado del caso (Rescatado, En Tratamiento, Adopción) y guardar el historial de esos cambios. | Voluntario / Veterinario, Administrador |
| RF06 | El sistema debe permitir al veterinario registrar los tratamientos aplicados en el expediente del animal. | Veterinario |
| RF07 | El sistema debe permitir al personal consultar los casos que tiene asignados. | Voluntario / Veterinario |
| RF08 | El sistema debe permitir al reportante consultar el estado de su reporte con el código del caso. | Ciudadano / Reportante |
| RF09 | El sistema debe permitir registrar la adopción del animal y cerrar el caso. | Administrador del Refugio |
| RF10 | El sistema debe permitir gestionar al personal (voluntarios y veterinarios). | Administrador del Refugio |

## 1.4 Requerimientos no funcionales

| Código | Requerimiento | Cómo se atiende en el diseño |
|---|---|---|
| RNF01 | **Escalabilidad:** el sistema debe poder crecer en número de casos, de especies atendidas y de usuarios sin rediseñarlo. | Separación en capas con MVC y creación de expedientes con Factory Method (agregar una especie no modifica lo existente). |
| RNF02 | **Mantenibilidad:** los cambios en una parte no deben obligar a modificar las demás. | Clases con una sola responsabilidad, dependencias hacia interfaces (principios SOLID) y notificaciones desacopladas con Observer. |
| RNF03 | **Trazabilidad de versiones:** debe poder verificarse qué se cambió en el diseño, cuándo y en qué avance. | Repositorio público en GitHub con Gitflow (`master`, `develop`, `feature/`) y commits descriptivos. |
| RNF04 | **Seguridad:** solo el personal autenticado puede asignar casos o cambiar estados. | Control de acceso por rol. |
| RNF05 | **Usabilidad:** el reporte de un rescate debe poder hacerse desde un celular en pocos pasos. | Formulario único de reporte. |

## 1.5 Reglas del negocio

- Todo caso inicia en estado **Rescatado**.
- Un caso solo pasa a **En Tratamiento** si tiene un encargado asignado.
- Solo los perros y gatos pasan a **Adopción**. La fauna silvestre no se da en adopción: al recuperarse se libera o se entrega a la autoridad ambiental.
- Cada cambio de estado queda registrado con fecha y responsable.
