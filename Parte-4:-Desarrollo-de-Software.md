¿En base a lo trabajado en la cursada, cómo estructurar la gestión de este proyecto? 

## Respuesta
Para gestionar TaskFlow uso **Scrum**, la metodología ágil trabajada en la cursada: el trabajo se organiza en **sprints** cortos, con una **pila de producto** formada por **historias de usuario**, y el seguimiento se hace con **Issues, milestones y el tablero Kanban de GitHub**. El código se maneja con **GitFlow** (feature → develop → main), integrando cada funcionalidad mediante **Pull Request**. Como el proyecto es individual, cumplo los tres roles: **Product Owner, Scrum Master y Developer**.
## 1. Metodología: Scrum
Scrum es un marco de trabajo ágil, iterativo e incremental, basado en el empirismo (transparencia, inspección y adaptación), que entrega incrementos en sprints de duración fija. Lo elijo porque el proyecto tiene errores a corregir y funcionalidades a sumar (login, registro, roles, tareas por usuario), y Scrum permite ajustar el plan en cada iteración en lugar de seguir un plan fijo como el modelo en cascada.
## 2. Roles
| Rol | Responsabilidad | En TaskFlow |
|---|---|---|
| Product Owner | Define el QUÉ: ordena la pila de producto y acepta el incremento | Kevin Lorea Tannfeld |
| Scrum Master | Facilita el proceso y elimina impedimentos | Kevin Lorea Tannfeld |
| Developer | Define el CÓMO: construye el incremento cumpliendo la DoD | Kevin Lorea Tannfeld |
Partes interesadas: usuarios del sistema, administrador y mesa examinadora.
## 3. Artefactos
**Pila de producto (Product Backlog):** lista priorizada de historias de usuario:
- US01 Registro de usuario
- US02 Inicio de sesión
- US03 Registro y listado de tareas
- US04 Edición y eliminación de tareas
- US05 Gestión de usuarios y roles
- US06 Separación de tareas por usuario
- Corrección de los errores detectados en las Partes 1, 2 y 3
Cada historia se redacta como *"Como [rol], quiero [funcionalidad], para [beneficio]"*, con criterios de aceptación **Dado que / Cuando / Entonces**, prioridad **MoSCoW** (Must, Should, Could, Won't), estimación en **puntos de historia** y validación con **INVEST**.
**Pila del sprint (Sprint Backlog):** historias elegidas para el sprint, divididas en tareas de un día o menos.
**Incremento:** resultado usable de cada sprint (por ejemplo, la API de tareas funcionando con su listado en Angular).
## 4. Eventos
- **Sprint Planning:** se define el objetivo del sprint y qué historias entran.
- **Daily Scrum:** 15 minutos frente al tablero: qué hice, qué voy a hacer y qué impedimentos tengo.
- **Sprint Review:** se muestra el incremento funcionando.
- **Sprint Retrospective:** qué salió bien, qué salió mal y qué mejorar en el próximo sprint.
## 5. Seguimiento en GitHub
- **Issues:** una por historia de usuario, con etiquetas (`feature`, `bug`).
- **Milestones:** uno por sprint (Sprint 1, Sprint 2…), con fecha y sus Issues asignadas.
- **Tablero Kanban (GitHub Projects):** columnas **To do / Doing / Done**; cada Issue pasa a Done cuando cumple la DoD.
## 6. Gestión del código: GitFlow
- **main:** versión estable y entregable.
- **develop:** rama de integración y pruebas.
- **feature/…:** una rama por funcionalidad, creada desde develop (ej.: `feature/correcciones-backend`).
- **release / hotfix:** preparación de entregas y correcciones urgentes.
Cada funcionalidad pasa de feature a develop mediante **Pull Request**, y una vez validada, a main. Los commits son cortos y descriptivos, lo que da trazabilidad. Después de enviar el repositorio no se modifica main.
## 7. Definición de Terminado (DoD)
Una historia está terminada cuando:
- está implementada en backend y frontend;
- cumple sus criterios de aceptación;
- fue probada (login, registro, alta, listado, edición y borrado de tareas);
- está integrada a develop mediante Pull Request;
- está documentada en el README;
- su Issue está cerrada y en la columna Done.
Si no cumple la DoD, no se presenta en la review y vuelve a la pila de producto.
## Fuentes (material de la cursada)
- Material de estudio obligatorio: Metodología en el Desarrollo de Software
- Guía de Scrum (Detke y Finochietto) y Guía de Scrum 2020
- Proyecto: Cómo documentar las ceremonias de Scrum / Cómo crear un milestone y asignar issues
- Git y GitHub (proyectos, issues, hitos)
- Módulo Programador 03.01 y 03.02: GIT y GitFlow
- Actividad Nro 3: Documentación inicial de proyecto de software
- Guía para la redacción de requerimientos y README
- Scrum Manager: Historias de usuario (Definición de hecho)


