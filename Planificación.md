En esta página se resume la planificación de nuestro proyecto **El Hogar del Hobbit**. Los datos proceden del excel y de los ProjectLibre realizados:

- `GB04_Entrega01_Excel_Planificacion_y_viabilidad.xlsx`: incluye los requisitos, capacidad, viabilidad y costes.
- `GB04_Entrega01_ProjectLibre_Planificacion_por_Sprints.pod`: incluye la planificación ordenada por sprints.
- `GB04_Entrega01_ProjectLibre_Planificacion_por_Epicas.pod`: incluye la planificación ordenada por épicas.

## 1. Marco temporal 

El proyecto se planifica con iteraciones de 1 semana que empiezan en miércoles, ocupando el proyecto unas 6 semanas de ejecución real en **3 releases de 2 semanas**.

| Sprint | Release | Fechas | Hito |
|---|---|---|---|
| IT-01 | R1 | 21/10 – 27/10 (mié–mar) | Fin de sprint |
| IT-02 | R1 | 28/10 – 03/11 (mié–mar) | Cierre R1 |
| IT-03 | R2 | 04/11 – 10/11 (mié–mar) | Fin de sprint |
| IT-04 | R2 | 11/11 – 17/11 (mié–mar) | Cierre R2 |
| IT-05 | R3 | 18/11 – 24/11 (mié–mar) | Fin de sprint |
| IT-06 | R3 | 25/11 – 01/12 (mié–mar) | Cierre R3 |

## 2. Reuniones de cada sprint

| Reunión | Día | Duración por persona | Finalidad |
|---|---|---|---|
| Sprint Planning | Miércoles (día 1) | 1 h | Objetivo del sprint, selección del backlog y reparto de tareas. |
| Reunión de Seguimiento Semanal | Viernes (día 3) | 0,5 h | Avance, impedimentos, ajuste de la carga y preparación del siguiente sprint. |
| Sprint review | Martes (día 5) | 0,5 h | Reunión final del sprint en la que se enseña que se ha hecho |
| Sprint retrospective | Martes (día 5) | 0,5 h | Reunión final del sprint en la que se habla como ha trabajado el equipo y que se puede mejorar |
| Gestión técnica (Tech Lead / DevOps) | Diaria | 0,5 h/día | Trabajo de gestión técnica |

Total: 2,5 h por persona y el sprint (12,5 h de equipo) + 5 h de gestión técnica = **17,5 h de gestión por sprint, 105 h en el proyecto**. 

## 3. Reparto de historias y tareas por sprint

| Sprint | Release | Contenido | Carga (h) |
|---|---|---|---|
| IT-01 | R1 | TK-001 Arquitectura y proyecto base, TK-002 Pipeline CI/CD y entorno de pruebas, US-01 Ver catálogo general, US-15 Ver FAQs | 26 |
| IT-02 | R1 | US-09 Registro de usuario, US-04 Ver calendario de eventos, TK-003 Release R1: regresión y despliegue | 24 |
| IT-03 | R2 | US-05 Inscribirse en evento, US-12 Añadir producto, US-02 Buscar productos, US-03 Filtrar por categoría | 26 |
| IT-04 | R2 | US-07 Crear tema en foro, US-13 Modificar stock, US-16 Añadir productos a la cesta, TK-004 Release R2: regresión y despliegue | 24 |
| IT-05 | R3 | US-17 Simular compra, US-08 Responder en foro, US-06 Añadir evento | 26 |
| IT-06 | R3 | US-10 Moderar foro y bloquear cuentas, US-11 Notificación de eventos, US-14 Formulario de contacto, TK-005 Release R3: regresión y despliegue final | 24 |

Se ha decidido hacer primero lo que tenga como prioridad **Must** para poder desbloquear las dependencias. Además, hemos puesto que ninguna historia depende de otra del mismo sprint (los predecesores siempre terminan en un sprint anterior). 

## 4. Asignación Real por Persona 

Cada tarea/historia usuario tiene un **responsable** (quien lo desarrolla por lo tanto es el que más horas tiene) y uno o varios **apoyos**.

| ID | Nombre | Sprint | Est. (h) | Responsable | David | Celia | Adrián | José Antonio | María Belén | Fechas |
|---|---|---|---|---|---|---|---|---|---|---|
| TK-001 | Arquitectura y proyecto base | IT-01 | 5 | **José Antonio** | 1 | – | – | 4 | – | 21/10–26/10 |
| TK-002 | Pipeline CI/CD y entorno de pruebas | IT-01 | 5 | **Adrián** | – | – | 4 | 1 | – | 21/10–27/10 |
| US-01 | Ver catálogo general | IT-01 | 13 | **Celia** | 3 | 8 | – | – | 2 | 21/10–26/10 |
| US-15 | Ver FAQs | IT-01 | 3 | **María Belén** | – | 1 | – | – | 2 | 23/10–27/10 |
| US-09 | Registro de usuario | IT-02 | 13 | **Celia** | – | 7 | – | 4 | 2 | 28/10–02/11 |
| US-04 | Ver calendario de eventos | IT-02 | 8 | **Adrián** | 3 | 1 | 4 | – | – | 28/10–02/11 |
| TK-003 | Release R1: regresión y despliegue | IT-02 | 3 | **María Belén** | – | – | 1 | – | 2 | 02/11–03/11 |
| US-05 | Inscribirse en evento | IT-03 | 8 | **José Antonio** | – | 4 | – | 4 | – | 04/11–09/11 |
| US-12 | Añadir producto | IT-03 | 8 | **Adrián** | – | 4 | 4 | – | – | 04/11–09/11 |
| US-02 | Buscar productos | IT-03 | 5 | **David** | 4 | 1 | – | – | – | 04/11–10/11 |
| US-03 | Filtrar por categoría | IT-03 | 5 | **María Belén** | 1 | – | – | – | 4 | 04/11–10/11 |
| US-07 | Crear tema en foro | IT-04 | 8 | **David** | 4 | 4 | – | – | – | 11/11–16/11 |
| US-13 | Modificar stock | IT-04 | 5 | **María Belén** | – | 1 | 1 | – | 3 | 11/11–13/11 |
| US-16 | Añadir productos a la cesta | IT-04 | 8 | **José Antonio** | 1 | 3 | – | 4 | – | 11/11–17/11 |
| TK-004 | Release R2: regresión y despliegue | IT-04 | 3 | **Adrián** | – | 1 | 2 | – | – | 16/11–17/11 |
| US-17 | Simular compra | IT-05 | 13 | **Celia** | – | 6 | 1 | 3 | 3 | 18/11–20/11 |
| US-08 | Responder en foro | IT-05 | 5 | **Adrián** | 1 | – | 3 | – | 1 | 18/11–23/11 |
| US-06 | Añadir evento | IT-05 | 8 | **Celia** | 3 | 3 | – | 1 | 1 | 19/11–24/11 |
| US-10 | Moderar foro y bloquear cuentas | IT-06 | 8 | **José Antonio** | 1 | 3 | – | 4 | – | 25/11–30/11 |
| US-11 | Notificación de eventos | IT-06 | 8 | **María Belén** | 3 | 1 | – | – | 4 | 25/11–30/11 |
| US-14 | Formulario de contacto | IT-06 | 5 | **Adrián** | – | 2 | 3 | – | – | 25/11–27/11 |
| TK-005 | Release R3: regresión y despliegue final | IT-06 | 3 | **Adrián** | – | 1 | 2 | – | – | 30/11–01/12 |
| | **Total** | | **150** | | **25** | **51** | **25** | **25** | **24** | |

## 5. Carga por Persona y sprint frente a su Capacidad

| Sprint | David | Celia | Adrián | José Antonio | María Belén | Total |
|---|---|---|---|---|---|---|
| IT-01 | 4 | 9 | 4 | 5 | 4 | 26 |
| IT-02 | 3 | 8 | 5 | 4 | 4 | 24 |
| IT-03 | 5 | 9 | 4 | 4 | 4 | 26 |
| IT-04 | 5 | 9 | 3 | 4 | 3 | 24 |
| IT-05 | 4 | 9 | 4 | 4 | 5 | 26 |
| IT-06 | 4 | 7 | 5 | 4 | 4 | 24 |
| **Total** | **25** / 30 (83 %) | **51** / 60 (85 %) | **25** / 30 (83 %) | **25** / 30 (83 %) | **24** / 30 (80 %) | **150 / 180 (83 %)** |

Como se puede observar nadie supera su capacidad en ningún sprint y la reserva es de 30 h. En los gráficos por miembro de la hoja del Excel muestran esta carga real frente a la capacidad efectiva.

## 6. Coste

**Coste de personal = Σ (horas asignadas × tarifa).**

| Miembro | Tarifa (€/h) | Horas desarrollo | Horas gestión | Horas totales | Coste (€) |
|---|---|---|---|---|---|
| David | 23 | 25 | 15 | 40 | 920,00 € |
| Celia | 27 | 51 | 15 | 66 | 1.782,00 € |
| Adrián | 29 | 25 | 30 | 55 | 1.595,00 € |
| José Antonio | 35 | 25 | 30 | 55 | 1.925,00 € |
| María Belén | 23 | 24 | 15 | 39 | 897,00 € |
| **Total** | | **150** | **105** | **255** | **7.119,00 €** |

| Sprint | Release | Desarrollo (€) | Gestión (€) | Total (€) |
|---|---|---|---|---|
| IT-01 | R1 | 718,00 € | 502,50 € | 1.220,50 € | 
| IT-02 | R1 | 662,00 € | 502,50 € | 1.164,50 € | 
| IT-03 | R2 | 706,00 € | 502,50 € | 1.208,50 € | 
| IT-04 | R2 | 654,00 € | 502,50 € | 1.156,50 € | 
| IT-05 | R3 | 706,00 € | 502,50 € | 1.208,50 € | 
| IT-06 | R3 | 658,00 € | 502,50 € | 1.160,50 € | 
| **Total** | | **4.104,00 €** | **3.015,00 €** | **7.119,00 €** | 

| Presupuesto | Importe |
|---|---|
| Coste planificado de desarrollo + gestión | **7.119,00 €** |
| Reserva (30 h de margen × tarifa de cada persona) | 816,00 € |
| **Presupuesto total** | **7.935,00 €** |

Como podemos observar, ProjectLibre muestra el mismo coste (7.119,00 €) porque usa las mismas horas y las mismas tarifas, expresadas por día (tarifa €/h × 8 h: David 184 €/día, Celia 216, Adrián 232, José Antonio 280 y María Belén 184).

## 7. Hitos

| Hito | Fecha |
|---|---|
| Release R1 (catálogo, registro, calendario, FAQs) | 03/11/2026 |
| Release R2 (búsqueda y filtros, inscripción, inventario, cesta, crear tema) | 17/11/2026 |
| Release R3 (compra simulada, foro, eventos, moderación, notificaciones, contacto) | 01/12/2026 |

## 8. Implementación y seguimiento en Jira

### 8.1. Proceso seguido
1. Se creó la organización y el proyecto y se añadió a los 5 miembros como administradores y a los profesores.
2. Se configuró la estimación en horas, los informes y las versiones **R1, R2 y R3**.
3. Se crearon los **6 sprints IT-01 a IT-06** con sus fechas y su objetivo.
4. Se asignó a cada miembro los requisitos de los que es responsable. En la corrección, el Scrum Master cargó en Jira la planificación acordada por el equipo y cada responsable revisó lo que tiene que hacer.
5. Se añadieron las tareas técnicas (TK-001 a TK-005) y una tarea de reuniones por sprint (TK-006 a TK-011).
6. Se revisó en Jira que la carga coincide con el Excel y que nadie supera su capacidad.

### 8.2. Reparto: responsable de cada requisito en Jira
Cada persona es responsable de varias tareas e historias de usuarios y debe revisarlas en Jira. Cada historia o tarea tiene una subtarea por compañero que participa en la realización de la tarea.

| Miembro | Tarea / Historias que es responsable | Número |
|---|---|---|
| David | EP-01, US-02, US-07, TK-006 a TK-011 | 9 |
| Celia | EP-02, US-01, US-06, US-09, US-17 | 5 |
| Adrián | EP-03, EP-05, US-04, US-08, US-12, US-14, TK-002, TK-004, TK-005 | 9 |
| José Antonio | EP-04, US-05, US-10, US-16, TK-001 | 5 |
| María Belén | EP-06, EP-07, US-03, US-11, US-13, US-15, TK-003 | 7 |

### 8.3. Estructura en Jira
| Elemento | Cantidad | Cómo se ha hecho |
|---|---|---|
| Épicas | 7 | EP-01 a EP-07, con descripción y objetivo. |
| Historias | 17 | US-01 a US-17: historia, qué hay que hacer, criterios de aceptación, dependencias. |
| Tareas técnicas | 5 | TK-001 a TK-005. |
| Tareas de reuniones | 6 | TK-006 a TK-011, una por sprint: Planning, Seguimiento, Review y Retrospectiva. |
| Subtareas | 98 | 56 de desarrollo + 42 de reuniones y gestión técnica. |
| Sprints | 6 | IT-01 a IT-06, con fechas y objetivo. |
| Versiones | 3 | R1, R2 y R3. |

**Prioridad:** MoSCoW → Must = Highest/High, Should = Medium/Low, Could = Lowest.
**Etiquetas:** todas las historias y tareas llevan 3 tipos: módulo (Catalogo, Eventos, Foro, Usuarios, Notificaciones, Inventario, Soporte, Tecnica, Gestion), capa (Frontend, Backend, BaseDeDatos, Seguridad, DevOps, QA, Arquitectura) y release (R1, R2, R3).
**Dependencias:** enlaces *bloquea / está bloqueada por*.

### 8.4. Objetivos de los sprints
| Sprint | Fechas | Objetivo |
|---|---|---|
| IT-01 | 21/10 – 27/10 | Dejar lista la base técnica (arquitectura y CI/CD) y publicar el catálogo general y las FAQs. |
| IT-02 | 28/10 – 03/11 | Permitir el registro de usuarios y la consulta del calendario de eventos, y cerrar la Release R1. |
| IT-03 | 04/11 – 10/11 | Permitir inscribirse en eventos, dar de alta productos y buscar y filtrar el catálogo. |
| IT-04 | 11/11 – 17/11 | Abrir el foro (crear tema), gestionar el stock y la cesta, y cerrar la Release R2. |
| IT-05 | 18/11 – 24/11 | Completar la compra simulada, responder en el foro y publicar eventos desde administración. |
| IT-06 | 25/11 – 01/12 | Añadir moderación, notificaciones y contacto, y cerrar la Release R3 (entrega final). |

### 8.5. Análisis de la asignación con los informes de Jira

| Miembro | Desarrollo (h) | Gestión y reuniones (h) | Total Jira (h) | Capacidad desarrollo (h) | Ocupación |
|---|---|---|---|---|---|
| David | 25 | 15 | 40 | 30 | 83 % |
| Celia | 51 | 15 | 66 | 60 | 85 % |
| Adrián | 25 | 30 | 55 | 30 | 83 % |
| José Antonio | 25 | 30 | 55 | 30 | 83 % |
| María Belén | 24 | 15 | 39 | 30 | 80 % |
| **Total** | **150** | **105** | **255** | **180** | **83 %** |

- El total de Jira (255 h) coincide con el Excel y con el coste de 7.119 €.
- Ningún miembro supera su capacidad en ningún sprint (máximo por sprint: Celia 9 h de 10 h).
- Celia tiene más horas porque su capacidad es el doble, Adrián y José Antonio se le suma la gestión técnica.
- Las historias que son Must se concentran en los primeros sprints.

### 8.6. Conclusiones
Jira reúne en un único sitio requisitos, prioridad, estimación, responsable, sprint, dependencias y reuniones. Dividir cada historia en subtareas permite repartir las cosas de manera más fácil, los informes de carga muestran el reparto real y permiten comprobar durante el sprint que nadie supera su capacidad. La principal complicación ha sido mantener Jira sincronizado con la Wiki y el Excel.

