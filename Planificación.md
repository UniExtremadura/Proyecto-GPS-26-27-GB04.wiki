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

## 8. Implementación y seguimiento en Jira

### Proceso de configuración
Para la realización de esta práctica se ha hecho la organización del proyecto en Jira. En la que todos los miembros del equipo han sido añadidos con rol de administrador y también se han añadido los profesores para que puedan corregir la práctica. 

En Jira, en modo resumen se ha hecho lo siguiente:
- Se han creado las 7 épicas (EP-01 a EP-07) y las 17 historias de usuario (US-01 a US-17), cada una con su nombre, descripción, prioridad, etiquetas, estimación y persona responsable.
- Se han adaptado las prioridades en Jira siguiendo la escala MoSCoW: Must → Highest/High, Should → Medium/Low y Could → Lowest.
- Las dependencias entre historias se han registrado como enlaces de bloqueo entre actividades.
- Se han creado los 5 sprints de dos semanas.

### 8.1. Reparto de tareas y requisitos

Se han repartido las historias de manera que queden la participación de los sprint equilibrada.

| Miembro | Rol | Épicas | Historias asignadas |
|---|---|---|---|
| David | Scrum Master | EP-01 (Catálogo) | US-01, US-02, US-07 |
| Celia | Product Owner | EP-02 (Eventos) | US-06, US-09, US-17 |
| Adrián | DevOps / QA | EP-03 (Foro), EP-05 (Notificaciones) | US-04, US-08, US-12 |
| José Antonio | Tech Lead | EP-04 (Usuarios) | US-05, US-10, US-14, US-16 |
| María Belén | Developer | EP-06 (Inventario), EP-07 (Soporte) | US-03, US-11, US-13, US-15 |

### 8.2. Análisis de la asignación
En este apartado vamos a insertar las fotos de Jira a modo resumen:

Backlog con los 5 sprints:
<img width="1527" height="210" alt="image" src="https://github.com/user-attachments/assets/0fd5cc6a-3831-405f-9a65-b1a34ec90340" />
<img width="1530" height="213" alt="image" src="https://github.com/user-attachments/assets/ac350be3-b7f2-4875-ae0f-ab33a3f5f757" />
<img width="1518" height="201" alt="image" src="https://github.com/user-attachments/assets/b9adfb82-e1ab-4d82-9df1-12142d69578b" />
<img width="1516" height="161" alt="image" src="https://github.com/user-attachments/assets/524aa749-eaf6-49fa-90af-2f3352c9ba88" />
<img width="1515" height="122" alt="image" src="https://github.com/user-attachments/assets/86d5b64a-fe23-4531-8f69-85b5ea291d96" />

Cronograma:
<img width="1463" height="347" alt="image" src="https://github.com/user-attachments/assets/05bd0b2f-09d4-49fd-88b0-bb07e9ec75b2" />

Lista de épicas:
<img width="1517" height="321" alt="image" src="https://github.com/user-attachments/assets/58f778f0-d015-4e07-9da6-5a52095cfe30" />

Resumen con la carga de trabajo del equipo:
<img width="945" height="548" alt="image" src="https://github.com/user-attachments/assets/4c7f7c09-7bee-4b85-8e9b-e5d80e6e1b46" />

Horas de historias por persona y sprint según Jira:

| Sprint | David | Celia | Adrián | José Antonio | María Belén | Total (h) |
|---|---|---|---|---|---|---|
| Sprint 1 | 3 | 2 | 2 | 1,5 | 0 | 8,5 |
| Sprint 2 | 1 | 1,5 | 2 | 0 | 1 | 5,5 |
| Sprint 3 | 1,5 | 1,5 | 0 | 1 | 1 | 5 |
| Sprint 4 | 0 | 0 | 1,5 | 1,5 | 1,5 | 4,5 |
| Sprint 5 | 0 | 0 | 0 | 1 | 2 | 3 |
| **Total** | **5,5** | **5** | **5,5** | **5** | **5,5** | **26,5** |
| Capacidad efectiva por sprint | 10 | 20 | 10 | 10 | 10 | 60 |

Como podemos ver cada persona carga entre 5 y 5,5 horas de historias en todo el proyecto y la mayor carga de una persona en un solo sprint es de 3 horas de las 10 horas de capacidad efectiva, por lo que nadie supera su capacidad en ningún sprint.

En modo resumen, en el diagrama de carga de trabajo podemos ver el repart del proyecto: María Belén 25 %, Adrián 21 %, José Antonio 21 %, Celia 17 % y David 17 %. En los sprints 4 y 5, con solo 3 y 2 historias, no es posible que participen los cinco miembros pero esa carga se compensa con las tareas de gestión en las que participa todo el equipo en cada sprint.

### 8.3. Conclusiones
Jira nos ha permitido tener en un único sitio los requisitos, su prioridad, su estimación, su responsable y el sprint en el que se desarrollan. Además, las dependencias se gestionan como enlaces entre actividades y el cronograma muestra de forma visual cómo se reparten las épicas, algo que en ProjectLibre había que hacerlo a mano.

Como limitaciones, Jira exige mantener la coherencia entre la herramienta y los documentos de planificación (prioridades MoSCoW, reparto de horas y costes), y sus informes de carga cuentan actividades en lugar de horas. Al no haberse iniciado los sprints, los informes de ciclo, tiempo de entrega y finalización no tienen datos todavía; una vez se ejecute el trabajo permitirán hacer el seguimiento real de cada sprint.