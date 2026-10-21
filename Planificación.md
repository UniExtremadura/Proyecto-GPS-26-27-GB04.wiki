# Planificación

En esta página se resume la planificación de nuestro proyecto **El Hogar del Hobbit**. Los datos proceden del excel y de los ProjectLibre realizados:

- `GB04_Entrega01_Excel_Planificacion_y_viabilidad.xlsx`: incluye los requisitos, capacidad, viabilidad y costes.
- `GB04_Entrega01_ProjectLibre_Planificacion_por_Sprints.pod`: incluye la planificación ordenada por sprints.
- `GB04_Entrega01_ProjectLibre_Planificacion_por_Epicas.pod`: incluye la planificación ordenada por épicas.

## 1. Marco temporal y calendario

El proyecto se planifica en **5 sprints de dos semanas**, uno por cada una de las 5 entregas. 

| Sprint | Fechas | Entrega (Fin de Sprint) |
| :--- | :--- | :--- |
| IT 1. Sprint 1 | 5 – 16 de octubre de 2026 | 16 de octubre |
| IT 2. Sprint 2 | 19 – 30 de octubre de 2026 | 30 de octubre |
| IT 3. Sprint 3 | 2 – 13 de noviembre de 2026 | 13 de noviembre |
| IT 4. Sprint 4 | 16 – 27 de noviembre de 2026 | 27 de noviembre |
| IT 5. Sprint 5 | 30 de noviembre – 11 de diciembre de 2026 | 11 de diciembre |

## 2. Recursos, capacidad y tarifas

| Recurso | Rol | Tarifa (€/h) | Tarifa en ProjectLibre (€/día de 8 h) | Horas diarias de gestión + desarrollo | Capacidad efectiva (h) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Celia | Product Owner | 27 | 216 | 2,5 | 20 |
| David | Scrum Master | 23 | 184 | 1,5 | 10 |
| Adrián | DevOps / QA | 29 | 232 | 2 | 10 |
| José Antonio | Tech Lead | 35 | 280 | 2 | 10 |
| María Belén | Developer | 23 | 184 | 1,5 | 10 |

## 3. Tareas de gestión

| Tarea | Duración por persona | Cuándo (semana del sprint) | Trabajo (h) |
| :--- | :--- | :--- | :--- |
| MGT IT n. Sprint planning | 1,5 h | Lunes de la 1.ª semana | 7,5 |
| MGT IT n. Sprint grooming | 1 h | Lunes de la 2.ª semana | 5 |
| MGT IT n. Sprint review | 1 h | Jueves de la 2.ª semana | 5 |
| MGT IT n. Sprint retrospective | 1 h | Viernes de la 2.ª semana | 5 |
| **Total por sprint** | 4,5 h por persona | | **22,5** |

En total, la gestión suma 112,5 horas en los 5 sprints (22,5 h por sprint).

## 4. Reparto de historias por sprint y dependencias

| Sprint | Historias de usuario | Estimación (h) | Fecha prevista | Predecesoras |
| :--- | :--- | :--- | :--- | :--- |
| Sprint 1 | US-01, US-04, US-09, US-05 | 8,5 | 14 de octubre | US-05: US-04, US-09 |
| Sprint 2 | US-02, US-06, US-12, US-13 | 5,5 | 20 de octubre | US-02: US-01 · US-13: US-12 |
| Sprint 3 | US-03, US-16, US-17, US-07 | 5 | 3 de noviembre | US-03, US-16: US-01 · US-17: US-01, US-13, US-16 · US-07: US-09 |
| Sprint 4 | US-08, US-10, US-11 | 4,5 | 17 de noviembre | US-08: US-07, US-09 · US-10: US-07, US-08, US-09 · US-11: US-04, US-06, US-09 |
| Sprint 5 | US-14, US-15 | 3 | 1 de diciembre | Ninguna |
| **Total** | 17 historias | **26,5** | | |

## 5. Asignación de esfuerzo y capacidad

| Sprint | David | Celia | Adrián | José Antonio | María Belén | Total (h) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Sprint 1 | 1,42 | 2,83 | 1,42 | 1,42 | 1,42 | 8,5 |
| Sprint 2 | 0,92 | 1,83 | 0,92 | 0,92 | 0,92 | 5,5 |
| Sprint 3 | 0,83 | 1,67 | 0,83 | 0,83 | 0,83 | 5 |
| Sprint 4 | 0,75 | 1,5 | 0,75 | 0,75 | 0,75 | 4,5 |
| Sprint 5 | 0,5 | 1 | 0,5 | 0,5 | 0,5 | 3 |
| **Total** | 4,42 | 8,83 | 4,42 | 4,42 | 4,42 | 26,5 |
| **Capacidad efectiva por sprint** | 10 | 20 | 10 | 10 | 10 | 60 |

Ninguna persona supera su capacidad efectiva en ningún sprint y no queda trabajo sin asignar.

## 6. Coste

El coste planificado es la suma de las horas asignadas por su respectiva tarifa:

| Sprint | Historias (€) | Gestión (€) | Total (€) |
| :--- | :--- | :--- | :--- |
| Sprint 1 | 232,33 | 616,50 | 848,83 |
| Sprint 2 | 150,33 | 616,50 | 766,83 |
| Sprint 3 | 136,67 | 616,50 | 753,17 |
| Sprint 4 | 123,00 | 616,50 | 739,50 |
| Sprint 5 | 82,00 | 616,50 | 698,50 |
| **Total** | **724,33** | **3.082,50** | **3.806,83** |

| Recurso | Horas en historias | Horas de gestión | Total horas | Coste (€) |
| :--- | :--- | :--- | :--- | :--- |
| Celia | 8,83 | 22,5 | 31,33 | 846,00 |
| David | 4,42 | 22,5 | 26,92 | 619,08 |
| José Antonio | 4,42 | 22,5 | 26,92 | 942,08 |
| Adrián | 4,42 | 22,5 | 26,92 | 780,58 |
| María Belén | 4,42 | 22,5 | 26,92 | 619,08 |
| **Total** | **26,5** | **112,5** | **139** | **3.806,83** |

El **presupuesto máximo** del proyecto es de **13.225,00 €**, de modo que quedan 9.418,17 € de capacidad sin planificar. 

## 7. Hitos

Cada entrega coincide con el final del sprint (16 de octubre, 30 de octubre, 13 de noviembre, 27 de noviembre y 11 de diciembre de 2026). 

## 8. Implementación y Seguimiento en Jira

**Proceso de Configuración**
Para la realización de esta práctica, se ha creado la organización y el proyecto **GB04-GPS26** en Jira. Todos los miembros han sido añadidos con rol de administrador. Se ha configurado el seguimiento de tiempo global a 8 horas diarias y 5 días laborables por semana para alinear Jira con nuestra capacidad real.

### 8.1. Reparto de Tareas y Requisitos
Para trasladar la planificación al entorno ágil, la introducción de las Épicas, Tareas (Historias de Usuario) y Subtareas en Jira se ha distribuido de la siguiente manera:

| Miembro del Equipo | Rol Principal | Requisitos y Épicas Asignadas en Jira |
| :--- | :--- | :--- |
| **David** | Scrum Master | **EP-01 (Catálogo):** US-01, US-02, US-03, US-16, US-17 |
| **Celia** | Product Owner | **EP-02 (Eventos):** US-04, US-05, US-06 |
| **Adrián** | DevOps / QA | **EP-03 (Foro):** US-07, US-08 <br> **EP-05 (Notificaciones):** US-11 |
| **José Antonio** | Tech Lead | **EP-04 (Usuarios):** US-09, US-10 |
| **María Belén** | Developer | **EP-06 (Inventario):** US-12, US-13 <br> **EP-07 (Soporte):** US-14, US-15 |

### 8.2. Análisis de la Asignación (Informes de Jira)
*(Insertar aquí las capturas de pantalla de los informes de Jira, por ejemplo, el informe del Sprint o el resumen de carga de trabajo).*

Basándonos en los informes de Jira adjuntos, se puede observar que la asignación de tareas... *(explicar brevemente que el trabajo está equilibrado y que las horas estimadas cuadran con la capacidad del equipo)*.

### 8.3. Conclusiones
*(Reflexión final sobre el uso de Jira, la facilidad para gestionar dependencias respecto a ProjectLibre y cómo ayuda al seguimiento de los Sprints).*