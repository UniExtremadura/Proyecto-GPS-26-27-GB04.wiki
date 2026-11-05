En esta sección vamos a calcular las horas reales de trabajo que nuestro equipo puede dedicar al proyecto **El Hogar del Hobbit**. El objetivo es hacer una planificación realista, basándonos en el tiempo que de verdad tenemos disponible para programar después de restar reuniones, descansos y el trabajo de otras asignaturas.

## 1. Calendario

| Sprint | Release | Fechas | Hito |
|---|---|---|---|
| IT-01 | R1 | 21/10 – 27/10 (mié–mar) | Fin de sprint |
| IT-02 | R1 | 28/10 – 03/11 (mié–mar) | Cierre R1 |
| IT-03 | R2 | 04/11 – 10/11 (mié–mar) | Fin de sprint |
| IT-04 | R2 | 11/11 – 17/11 (mié–mar) | Cierre R2 |
| IT-05 | R3 | 18/11 – 24/11 (mié–mar) | Fin de sprint |
| IT-06 | R3 | 25/11 – 01/12 (mié–mar) | Cierre R3 |

## 2. Disponibilidad diaria (datos de cada integrante)

| Miembro (rol) | Horas/día | Otros proyectos | Tiempo personal | Gestión y reuniones | **Desarrollo (h/día)** |
|---|---|---|---|---|---|
| David Muñoz Torrero Pérez (Scrum Master) | 5 | 2 | 1,5 | 0,5 | **1** |
| Celia González Cerrato (Product Owner) | 5 | 1,5 | 1 | 0,5 | **2** |
| Adrián Muñoz Ruiz (DevOps / QA) | 4 | 1,5 | 0,5 | 1 | **1** |
| José Antonio Ramos Barragán (Tech Lead) | 5 | 2 | 1 | 1 | **1** |
| María Belén Muñoz Ortiz (Developer) | 4,5 | 2 | 1 | 0,5 | **1** |
| **Equipo** | **23,5** | **9** | **5** | **3,5** | **6** |

## 3. Capacidad nominal y efectiva (sprint de 1 semana = 5 días)

| Miembro | Capacidad Nominal / sprint (h) | Descuentos / sprint (h) | Capacidad Efectiva / sprint (h) | % efectivo | Capacidad Efectiva Proyecto |
|---|---|---|---|---|---|
| David | 25 | 20 | 5 | 20.0 % | 30 |
| Celia | 25 | 15 | 10 | 40.0 % | 60 |
| Adrián | 20 | 15 | 5 | 25.0 % | 30 |
| José Antonio | 25 | 20 | 5 | 20.0 % | 30 |
| María Belén | 22,5 | 17,5 | 5 | 22.2 % | 30 |
| **Equipo** | **117,5** | **87,5** | **30** | **25,5 %** | **180** |

### Justificación de los descuentos
Para cumplir con lo que pide la práctica, no hemos restado el mismo porcentaje de tiempo a todo el mundo de forma automática. Hemos ajustado los descuentos a la situación real y al rol de cada persona, y por eso el porcentaje efectivo resulta distinto en cada caso:
- **Horas base y otros proyectos:** Partimos de unas 4 a 5 horas diarias según la disponibilidad de cada uno. A todos nos hemos restado entre 1,5 y 2 horas al día para cubrir la carga de estudio y trabajos de otras asignaturas.
-   **Tareas de gestión según el rol:**
    -   **DevOps/QA (Adrián Muñoz Ruiz) y Tech Lead (José Antonio Ramos Barragán):** Se les descuenta 1 hora diaria de programación porque necesitan ese tiempo para organizar cosas técnicas: automatizar las pruebas y tomar decisiones sobre cómo estructurar el código.
    -   **Scrum Master (David Muñoz Torrero Pérez) y Product Owner (Celia González Cerrato):** Tienen un descuento de 0,5 horas al día que usarán para organizar las reuniones del equipo, solucionar bloqueos y mantener al día la lista de tareas del proyecto.
    -   **Reuniones del sprint:** el descuento de 0,5 h al día (2,5 h por semana) de todos los miembros cubre las reuniones de cada sprint: sprint planning 1 h, seguimiento semanal 0,5 h, review 0,5 h y retrospectiva 0,5 h.
    -   **Developer (María Belén Muñoz Ortiz):** Se le descuenta 0,5 horas diarias para coordinarse técnicamente con el Tech Lead y ayudar a revisar el trabajo de los compañeros.

## 4. Viabilidad

La estimación se ha rehecho con **Planning Poker**, además se añaden 5 tareas técnicas (arquitectura, CI/CD y cierre de cada release).

| Sprint | Elementos | Carga (h) | Capacidad (h) | Margen (h) | Ocupación |
|---|---|---|---|---|---|
| IT-01 | TK-001, TK-002, US-01, US-15 | 26 | 30 | 4 | 86.7 % |
| IT-02 | US-09, US-04, TK-003 | 24 | 30 | 6 | 80.0 % |
| IT-03 | US-05, US-12, US-02, US-03 | 26 | 30 | 4 | 86.7 % |
| IT-04 | US-07, US-13, US-16, TK-004 | 24 | 30 | 6 | 80.0 % |
| IT-05 | US-17, US-08, US-06 | 26 | 30 | 4 | 86.7 % |
| IT-06 | US-10, US-11, US-14, TK-005 | 24 | 30 | 6 | 80.0 % |
| **Total** | **17 US + 5 TK** | **150** | **180** | **30** | **83,3 %** |

**Conclusión:** como se puede comprobar el proyecto es viable. El equipo ocupa el 83 % de su capacidad de desarrollo, además, ninguna persona del equipo supera su capacidad en ningún sprint y queda una **reserva de 30 h** para imprevistos o desviaciones de estimación. 

## 5. Tarifas y coste

| Miembro | Rol | Tarifa (€/h) |
|---|---|---|
| David | Scrum Master | 23 |
| Celia | Product Owner | 27 |
| Adrián | DevOps / QA | 29 |
| José Antonio | Tech Lead | 35 |
| María Belén | Developer | 23 |

**Fórmula:** Coste de personal = Σ (horas asignadas × tarifa). Se cuentan las horas de desarrollo asignadas y las horas de gestión planificadas.

| Concepto | Importe |
|---|---|
| Coste de desarrollo (150 h) | 4.104,00 € |
| Coste de gestión (105 h) | 3.015,00 € |
| **Coste planificado de desarrollo + gestión** | **7.119,00 €** |
| Reserva (30 h de margen × tarifa de cada persona) | 816,00 € |
| **Presupuesto Total** | **7.935,00 €** |

**Conclusión:** la realización de este proyecto tendría un coste total de **7.935,00 €**.