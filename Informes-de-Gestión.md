# Informes de Gestión de la Práctica 3

Cada miembro del equipo GB04 describe su papel en la gestión del proyecto durante los sprints IT-01, IT-02 e IT-03, el trabajo que ha hecho, cómo se ha coordinado con el resto y qué mejoraría.

| Miembro | Rol | Desarrollo y revisión | Reuniones y gestión | Total |
|---|---|---|---|---|
| Celia González Cerrato | Product Owner | 20 h | 7 h 30 min | 27 h 30 min |
| David Muñoz Torrero Pérez | Scrum Master | 12 h 15 min | 7 h 5 min | 19 h 20 min |
| José Antonio Ramos Barragán | Tech Lead | 15 h | 14 h 5 min | 29 h 5 min |
| Adrián Muñoz Ruiz | DevOps / QA | 11 h | 13 h 50 min | 24 h 50 min |
| María Belén Muñoz Ortiz | Developer | 11 h 45 min | 6 h 35 min | 18 h 20 min |
| **Equipo** | | **70 h** | **49 h 5 min** | **119 h 5 min** |

---

## David Muñoz Torrero Pérez · Scrum Master

### Responsabilidades
Como Scrum Master he facilitado el proceso Scrum: he preparado y moderarado las reuniones de cada sprint, configurarado y mantenenido Jira, creaando las ramas de cada historia, eliminanado los bloqueos del equipo, comprobanado que se seguía GitFlow con smart commits y redactar las actas.

### Trabajo realizado

| Sprint | Subtarea | Horas |
|---|---|---|
| IT-01 | GB04-126 · Revisión de la arquitectura y el proyecto base (TK-001) | 1 h |
| IT-01 | GB04-80 · Interfaz de «ver catálogo general» (US-01) | 3 h 45 min |
| IT-02 | GB04-88 · Interfaz de «ver calendario de eventos» (US-04) | 2 h 30 min |
| IT-03 | GB04-95 · «Buscar productos» completa (US-02) | 3 h 30 min |
| IT-03 | GB04-97 · Revisión de «filtrar por categoría» (US-03) | 45 min |
| IT-03 | GB04-137 · Revisión de «añadir producto» (US-12) | 45 min |
| IT-01 a IT-03 | Preparación y moderación de las reuniones | 7 h 5 min |

### Gestión y coordinación
- Al empezar cada sprint lo inicié en Jira con su objetivo y sus fechas, y creé desde Jira una rama `feature/` por historia a partir de develop.
- Seguí el avance en Jira y en GitHub durante cada sprint y avisé al equipo de lo que se podía hacer en cada momento y de lo que estaba bloqueado.
- En IT-03 hice los merges de las cuatro historias en develop.
- Redacté las actas de cada Sprint Planning y de cada Review y Retrospectiva, y completé los tres sprints en Jira.

### Problemas y cómo se resolvieron
- En la planning de IT-03 detecté la sobrecarga de Celia y propuse pasar GB04-93 a José Antonio.
- US-05 y US-12 no tenían subtarea de revisión. Durante el sprint añadí GB04-136 y GB04-137 para que todo el trabajo lo revisase otra persona, aunque el sprint pasó de 43 h 30 min a 45 h 30 min.
- En IT-03 repetí por error el merge de US-02 y quedaron dos commits de merge vacíos en develop. No cambian ningún archivo y se dejaron para no reescribir el historial.

### Valoración y mejoras
Los tres sprints se cerraron con su objetivo cumplido y el equipo aplicó la mayoría de las mejoras de cada retrospectiva. Para IT-04 quiero repartir los merges con el Tech Lead y el DevOps, que en IT-03 hice casi todos yo, y comprobar la rama antes de ejecutar cada paso.

---

## Celia González Cerrato · Product Owner

### Responsabilidades
Como Product Owner me he encargado de que el producto que se construye sea el que necesita nuestro proyecto: mantener el Product Backlog ordenado por prioridad, aclarar al equipo los criterios de aceptación de cada historia y aceptar o rechazar lo entregado en cada Sprint Review.

### Trabajo realizado

| Sprint | Subtarea | Horas |
|---|---|---|
| IT-01 | GB04-81 · Lógica y datos de «ver catálogo general» (US-01) | 8 h |
| IT-01 | GB04-83 · Revisión de «ver FAQs» (US-15) | 1 h |
| IT-02 | GB04-85 · Lógica y datos de «registro de usuario» (US-09) | 6 h |
| IT-02 | GB04-89 · Revisión de «ver calendario de eventos» (US-04) | 45 min |
| IT-03 | GB04-91 · Interfaz de «inscribirse en evento» (US-05) | 3 h 30 min |
| IT-03 | GB04-96 · Revisión de «buscar productos» (US-02) | 45 min |
| IT-01 a IT-03 | Reuniones de los tres sprints | 7 h 30 min |

### Gestión y coordinación
- En cada Sprint Planning confirmé qué historias entraban según su prioridad, empezando por las Must de catálogo, eventos y usuarios.
- En cada Sprint Review comprobé las historias contra sus criterios de aceptación y acepté las nueve historias entregadas en los tres sprints.
- En las revisiones que me tocaron, comprobé cada criterio de aceptación en la web y dejé el informe en `docs/revisiones`.

### Problemas y cómo se resolvieron
- En la planning de IT-03 tenía tres subtareas, dos de ellas a la espera de que otro compañero terminase. Para no pasar el límite de dos tareas en curso, la interfaz de US-12 pasó a José Antonio y pude terminar las mías a tiempo.
- En el merge de US-09 en IT-02 integré la rama en develop sin traer antes develop a la rama. Quedó anotado en el acta y en los sprints siguientes se comprobó siempre ese paso.

### Valoración y mejoras
Para IT-04 propongo revisar en la planning que cada historia tenga su subtarea de revisión y que nadie tenga más de dos tareas que dependan de otros.

---

## José Antonio Ramos Barragán · Tech Lead

### Responsabilidades
Como Tech Lead he definido la arquitectura del producto y he velado por la calidad técnica.

### Trabajo realizado

| Sprint | Subtarea | Horas |
|---|---|---|
| IT-01 | GB04-127 · Arquitectura y proyecto base (TK-001) | 4 h |
| IT-01 | GB04-129 · Revisión del pipeline de CI (TK-002) | 45 min |
| IT-02 | GB04-86 · Interfaz de «registro de usuario» (US-09) | 3 h 15 min |
| IT-03 | GB04-92 · Lógica y datos de «inscribirse en evento» (US-05) | 3 h 30 min |
| IT-03 | GB04-93 · Interfaz de «añadir producto» (US-12) | 3 h 30 min |
| IT-01 a IT-03 | Reuniones de los tres sprints | 6 h 50 min |
| IT-01 a IT-03 | Gestión técnica de los tres sprints | 7 h 15 min |

### Gestión y coordinación
- Definí la arquitectura en capas, rutas, gestores, repositorios y SQLite, con Python, Flask y pytest, y dejé el proyecto base preparado para que cada historia se añadiese sin tocar lo anterior.
- En la gestión técnica de cada sprint revisé las ramas, los merges y que el código nuevo respetase la arquitectura.
- En IT-03 hice la interfaz de US-12 para quitarle trabajo a Celia.

### Problemas y cómo se resolvieron
- La inscripción en eventos tenía que funcionar aunque llegasen varias peticiones a la vez por la última plaza. La plaza se reserva en una sola operación de la base de datos y comprueba con varias peticiones simultáneas que nunca hay plazas negativas ni inscripciones duplicadas.
- GB04-93 dependía de la lógica de GB04-94 y no pude empezarla hasta que estuvo subida.

### Valoración y mejoras
Hemos podido trabajar en paralelo en cuatro historias sin ningún conflicto en IT-03. Para IT-04 me ocuparé también de parte de los merges, como se acordó en la retrospectiva.


---

## Adrián Muñoz Ruiz · DevOps / QA

### Responsabilidades
Como DevOps me he encargado de la integración continua, del entorno de pruebas y del despliegue de las releases, para que cada cambio se compruebe automáticamente antes de llegar a develop y a main.

### Trabajo realizado

| Sprint | Subtarea | Horas |
|---|---|---|
| IT-01 | GB04-128 · Pipeline de CI y entorno de pruebas (TK-002) | 4 h |
| IT-02 | GB04-90 · Lógica y datos de «ver calendario de eventos» (US-04) | 2 h 45 min |
| IT-02 | GB04-130 · Despliegue de la Release R1 (TK-003) | 45 min |
| IT-03 | GB04-94 · Lógica y datos de «añadir producto» (US-12) | 3 h 30 min |
| IT-01 a IT-03 | Reuniones de los tres sprints | 6 h 50 min |
| IT-01 a IT-03 | Gestión técnica de los tres sprints | 7 h |

### Gestión y coordinación
- Configuré el CI en GitHub Actions para que ejecute todas las pruebas en cada push a develop.
- En IT-02 desplegué la Release R1: llevé develop a main y creé la etiqueta R1.

### Problemas y cómo se resolvieron
- En IT-02 se creó un commit de merge de más en develop por hacer `git pull` sin `--ff-only`. Desde entonces el equipo usa siempre `git pull --ff-only`.
- En IT-03 subí GB04-94 más tarde de lo previsto y eso retrasó la interfaz de José Antonio. En la retrospectiva se acordó hacer primero las tareas que bloquean a otros y avisar al terminar.

### Valoración y mejoras
Para IT-04 prepararé la Release R2 y me ocuparé de parte de los merges.

---

## María Belén Muñoz Ortiz · Developer

### Responsabilidades
Como Developer he desarrollado y revisado historias de usuario y he hecho la regresión de la Release R1 para comprobar que todo lo anterior seguía funcionando.

### Trabajo realizado

| Sprint | Subtarea | Horas |
|---|---|---|
| IT-01 | GB04-84 · «Ver FAQs» completa (US-15) | 2 h |
| IT-01 | GB04-82 · Revisión de «ver catálogo general» (US-01) | 2 h 30 min |
| IT-02 | GB04-87 · Revisión de «registro de usuario» (US-09) | 1 h 30 min |
| IT-02 | GB04-131 · Regresión de la Release R1 (TK-003) | 1 h 30 min |
| IT-03 | GB04-98 · «Filtrar por categoría» completa (US-03) | 3 h 30 min |
| IT-03 | GB04-136 · Revisión de «inscribirse en evento» (US-05) | 45 min |
| IT-01 a IT-03 | Reuniones de los tres sprints | 6 h 35 min |

### Gestión y coordinación
- En las revisiones comprobé cada criterio de aceptación en la web y dejé el informe en `docs/revisiones`.
- En la regresión de R1 volví a comprobar el catálogo, las FAQs, el calendario y el registro antes de llevar develop a main.

### Problemas y cómo se resolvieron
- El informe de la regresión de R1 se guardó primero en una carpeta equivocada y hubo que moverlo a `docs/revisiones`. 

### Valoración y mejoras
Revisar el trabajo de otros compañeros me ha ayudado a entender todo el producto. Para IT-04 propongo seguir avisando en el grupo al terminar cada tarea, para que quien depende de ella pueda empezar cuanto antes.

