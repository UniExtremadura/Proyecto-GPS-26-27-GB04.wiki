# Cálculo de la Capacidad del Equipo

En esta sección vamos a calcular las horas reales de trabajo que nuestro equipo puede dedicar al proyecto **El Hogar del Hobbit**. El objetivo es hacer una planificación realista, basándonos en el tiempo que de verdad tenemos disponible para programar después de restar reuniones, descansos y el trabajo de otras asignaturas.

El proyecto se organiza en 5 sprints de dos semanas, uno por cada una de las 5 entregas del proyecto. Aquí detallamos las horas diarias de cada integrante para una semana laborable de 5 días:

| Miembro (Rol) | Horas por día | Otros proyectos | Tiempo personal | Actividades gestión | Horas-esfuerzo disponibles |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **David Muñoz Torrero Pérez** (Scrum Master) | 5 | 2 | 1,5 | 0,5 | **1** |
| **Celia González Cerrato** (Product Owner) | 5 | 1,5 | 1 | 0,5 | **2** |
| **Adrián Muñoz Ruiz** (DevOps / QA) | 4 | 1,5 | 0,5 | 1 | **1** |
| **José Antonio Ramos Barragán** (Tech Lead) | 5 | 2 | 1 | 1 | **1** |
| **María Belén Muñoz Ortiz** (Developer) | 4,5 | 2 | 1 | 0,5 | **1** |
| **Total / Día** | | | | | **6** |
| **Total / Semana (5 días)** | | | | | **30** |
| **Total / Sprint (2 semanas, 10 días)** | | | | | **60** |
| **Total / Proyecto (5 sprints)** | | | | | **300** |

> **Nota:** Las "horas-esfuerzo disponibles" salen de coger nuestras horas base y restarles el tiempo que dedicamos a otras asignaturas, asuntos personales y tareas de gestión o reuniones de Scrum.

## Capacidad nominal y efectiva por persona

La capacidad nominal es el tiempo base de cada integrante (horas por día × 10 días del sprint). La capacidad efectiva es lo que queda tras los descuentos.
| Miembro | Capacidad nominal / sprint (h) | Descuentos / sprint (h) | Capacidad efectiva / sprint (h) | % efectivo |
| :--- | :--- | :--- | :--- | :--- |
| David (Scrum Master) | 50 | 40 | 10 | 20 % |
| Celia (Product Owner) | 50 | 30 | 20 | 40 % |
| Adrián (DevOps / QA) | 40 | 30 | 10 | 25 % |
| José Antonio (Tech Lead) | 50 | 40 | 10 | 20 % |
| María Belén (Developer) | 45 | 35 | 10 | 22,2 % |
| **Equipo** | **235** | **175** | **60** | **25,5 %** |


## Justificación de los Tiempos Descontados

Para cumplir con lo que pide la práctica, no hemos restado el mismo porcentaje de tiempo a todo el mundo de forma automática. Hemos ajustado los descuentos a la situación real y al rol de cada persona, y por eso el porcentaje efectivo resulta distinto en cada caso:

*   **Horas base y otros proyectos:** Partimos de unas 4 a 5 horas diarias según la disponibilidad de cada uno. A todos nos hemos restado entre 1,5 y 2 horas al día para cubrir la carga de estudio y trabajos de otras asignaturas.
*   **Tareas de gestión según el rol:**
    *   **DevOps/QA (Adrián Muñoz Ruiz) y Tech Lead (José Antonio Ramos Barragán):** Se les descuenta 1 hora diaria de programación porque necesitan ese tiempo para organizar cosas técnicas: automatizar las pruebas y tomar decisiones sobre cómo estructurar el código.
    *   **Scrum Master (David Muñoz Torrero Pérez) y Product Owner (Celia González Cerrato):** Tienen un descuento de 0,5 horas al día que usarán para organizar las reuniones del equipo, solucionar bloqueos y mantener al día la lista de tareas del proyecto.
    *   **Developer (María Belén Muñoz Ortiz):** Se le descuenta 0,5 horas diarias para coordinarse técnicamente con el Tech Lead y ayudar a revisar el trabajo de los compañeros.

## Estimación del Proyecto y Viabilidad

Para la estimación del proyecto, se ha elaborado una tabla que refleja las horas totales dedicadas a cada sprint, se ha calcualado sumando las horas estimadas (h-p) de las Historias de Usuario asignadas a lo largo de los 5 sprints de dos semanas. Cada sprint dispone de 60 horas de capacidad efectiva (30 h/semana × 2 semanas). 

| Sprint | Historias de usuario | Horas de desarrollo requeridas | Capacidad del sprint (h) | Margen (h) |
| :--- | :--- | :--- | :--- | :--- |
| Sprint 1 | US-01, US-04, US-05, US-09 | 8,5 | 60 | 51,5 |
| Sprint 2 | US-02, US-06, US-12, US-13 | 5,5 | 60 | 54,5 |
| Sprint 3 | US-03, US-07, US-16, US-17 | 5 | 60 | 55 |
| Sprint 4 | US-08, US-10, US-11 | 4,5 | 60 | 55,5 |
| Sprint 5 | US-14, US-15 | 3 | 60 | 57 |
| **Total** | | **26,5** | **300** | **273,5** |

Como se puede observar, para realizar el proyecto se van a necesitar unas **26,5 horas netas**. Para confirmar que este volumen de trabajo no satura al equipo, hemos comparado estos datos con nuestro tiempo disponible:

*   **Esfuerzo total necesario:** 26,5 horas.
*   **Capacidad real del equipo (5 sprints × 60 h/sprint):** 300,0 horas.
*   **Margen:** 273,5 horas.

**Conclusión:** El proyecto es asumible ya que tenemos un colchón de 273,5 horas que nos va a proteger frente a posibles bloqueos técnicos o retrasos, garantizando que no sobreasignamos tareas a ningún compañero.

## Presupuesto y Costes por Rol

Para calcular la viabilidad económica del sistema, hemos establecido tarifas por hora ajustadas a la realidad del mercado para cada perfil (esta información se ha sacado directamente de google).

| Miembro | Rol Asignado | Gestión (h/día) | Desarrollo (h/día) | Horas semana | Tarifa (€/h) | Coste Semanal (€) | Coste por Sprint (2 semanas) (€) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Celia** | Product Owner | 0,5 | 2 | 12,5 | 27 € | 337,50 € | 675,00 € |
| **David** | Scrum Master | 0,5 | 1 | 7,5 | 23 € | 172,50 € | 345,00 € |
| **José Antonio** | Tech Lead | 1 | 1 | 10 | 35 € | 350,00 € | 700,00 € |
| **Adrián** | DevOps / QA | 1 | 1 | 10 | 29 € | 290,00 € | 580,00 € |
| **María Belén** | Developer | 0,5 | 1 | 7,5 | 23 € | 172,50 € | 345,00 € |
| **Total del Equipo**| | 3,5 | 6 | **47,5** | | **1.322,50 €** | **2.645,00 €** |

### Método de Cálculo

Para obtener el total de cada integrante, asumimos semanas laborables de 5 días y sprints de 2 semanas (10 días), y aplicamos las siguientes fórmulas:

**Coste Semanal** = 5 días × (Horas de Gestión + Horas de Desarrollo) × Tarifa por Hora

**Coste por Sprint** = 10 días × (Horas de Gestión + Horas de Desarrollo) × Tarifa por Hora

### Horas de desarrollo, horas de gestión y coste

| Magnitud | Por semana | Por sprint (2 semanas) | Proyecto (5 sprints) |
| :--- | :--- | :--- | :--- |
| Horas de desarrollo | 30 h | 60 h | 300 h |
| Horas de gestión y reuniones + desarrollo | 47,5 h | 95 h | 475 h |
| Coste Máximo | 1.322,50 € | 2.645,00 € | 13.225,00 € |

### Conclusión Final 

El mantenimiento de todo el equipo supone una inversión de **1.322,50 € por semana**, es decir, **2.645,00 € por cada Sprint** de dos semanas.

Teniendo en cuenta que haremos exactamente 5 Sprints (10 semanas), el coste total máximo para entregar será de **13.225,00 €**.

Este presupuesto demuestra que "El Hogar del Hobbit" es un proyecto estructurado y viable desde el punto de vista financiero.