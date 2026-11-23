# Informes de Gestión de la Práctica 3

Cada miembro del equipo GB04 describe su papel en la gestión del proyecto durante los seis sprints, de IT-01 a IT-06, el trabajo que ha hecho, cómo se ha coordinado con el resto y qué mejoraría.

| Miembro | Rol | Desarrollo y revisión | Reuniones y gestión | Total |
|---|---|---|---|---|
| Celia González Cerrato | Product Owner | 38 h 30 min | 15 h | 53 h 30 min |
| David Muñoz Torrero Pérez | Scrum Master | 23 h 30 min | 14 h 35 min | 38 h 5 min |
| José Antonio Ramos Barragán | Tech Lead | 25 h 45 min | 29 h 5 min | 54 h 50 min |
| Adrián Muñoz Ruiz | DevOps / QA | 22 h 15 min | 28 h 50 min | 51 h 5 min |
| María Belén Muñoz Ortiz | Developer | 25 h 15 min | 14 h 5 min | 39 h 20 min |
| **Equipo** | | **135 h 15 min** | **101 h 35 min** | **236 h 50 min** |

---

## David Muñoz Torrero Pérez · Scrum Master

### Responsabilidades
Como Scrum Master he preparado y moderado las reuniones de cada sprint, configurado y mantenido Jira, creado las ramas de cada historia, eliminado los bloqueos del equipo, comprobado que se seguía GitFlow con smart commits y redactado las actas.

### Trabajo realizado

| Sprint | Subtarea | Horas |
|---|---|---|
| IT-01 | GB04-126 · Revisión de la arquitectura y el proyecto base (TK-001) | 1 h |
| IT-01 | GB04-80 · Interfaz de «ver catálogo general» (US-01) | 3 h 45 min |
| IT-02 | GB04-88 · Interfaz de «ver calendario de eventos» (US-04) | 2 h 30 min |
| IT-03 | GB04-95 · «Buscar productos» completa (US-02) | 3 h 30 min |
| IT-03 | GB04-97 · Revisión de «filtrar por categoría» (US-03) | 45 min |
| IT-03 | GB04-137 · Revisión de «añadir producto» (US-12) | 45 min |
| IT-04 | GB04-99 · Lógica y datos de «crear tema en foro» (US-07) | 3 h 30 min |
| IT-04 | GB04-104 · Revisión de «añadir productos a la cesta» (US-16) | 45 min |
| IT-05 | GB04-111 · Revisión de «responder en foro» (US-08) | 45 min |
| IT-05 | GB04-114 · Interfaz de «añadir evento» (US-06) | 2 h 45 min |
| IT-06 | GB04-121 · Interfaz de «notificación de eventos» (US-11) | 2 h 45 min |
| IT-06 | GB04-118 · Revisión de «moderar foro y bloquear cuentas» (US-10) | 45 min |
| IT-01 a IT-03 | Preparación y moderación de las reuniones | 7 h 5 min |
| IT-04 a IT-06 | Preparación y moderación de las reuniones | 7 h 30 min |

### Gestión y coordinación
- Al empezar cada sprint lo inicié en Jira con su objetivo y sus fechas, y creé desde Jira una rama `feature/` por historia a partir de develop.
- Seguí el avance en Jira y en GitHub durante cada sprint y avisé al equipo de lo que se podía hacer en cada momento y de lo que estaba bloqueado.
- En IT-03 hice los merges de las cuatro historias en develop. Desde IT-04 los merges se repartieron entre los responsables de cada historia, y en IT-05 hice el de US-06.
- En IT-06 repartí el trabajo en cuatro rondas para que tres personas trabajasen a la vez sin pasar de dos tareas en curso.
- Redacté las actas de cada Sprint Planning y de cada Review y Retrospectiva, publiqué la versión R3 y completé los seis sprints en Jira.

### Problemas y cómo se resolvieron
- En la planning de IT-03 detecté la sobrecarga de Celia y propuse pasar GB04-93 a José Antonio.
- US-05 y US-12 no tenían subtarea de revisión. Durante el sprint añadí GB04-136 y GB04-137 para que todo el trabajo lo revisase otra persona, aunque el sprint pasó de 43 h 30 min a 45 h 30 min.
- En IT-03 repetí por error el merge de US-02 y quedaron dos commits de merge vacíos en develop. No cambian ningún archivo y se dejaron para no reescribir el historial.
- En IT-04 José Antonio estuvo enfermo y no podía hacer sus merges. Pasé los de US-13 y US-07 a María Belén y el sprint se cerró con todo integrado.
- En IT-06 registré primero mis horas de reuniones en la tarea TK-011 en vez de en mi subtarea. Lo corregí borrando ese registro y poniéndolo en GB04-73.

### Valoración y mejoras
Los seis sprints se cerraron con su objetivo cumplido y las tres releases están en `main` y publicadas en Jira. Lo que mejor ha funcionado ha sido dar solo el trabajo que se podía hacer a la vez y comprobar Jira y GitHub antes de pasar a lo siguiente. Para la Práctica 4 quiero que cada persona compruebe su subtarea en Jira justo después de cada commit, para no tener que corregir estados y horas al final.

---

## Celia González Cerrato · Product Owner

### Responsabilidades
Como Product Owner me he encargado de que el producto que se construye sea el que necesita nuestro proyecto: mantener el Product Backlog ordenado por prioridad, aclarar al equipo los criterios de aceptación de cada historia, aceptar o rechazar lo entregado en cada Sprint Review y validar cada release.

### Trabajo realizado

| Sprint | Subtarea | Horas |
|---|---|---|
| IT-01 | GB04-81 · Lógica y datos de «ver catálogo general» (US-01) | 8 h |
| IT-01 | GB04-83 · Revisión de «ver FAQs» (US-15) | 1 h |
| IT-02 | GB04-85 · Lógica y datos de «registro de usuario» (US-09) | 6 h |
| IT-02 | GB04-89 · Revisión de «ver calendario de eventos» (US-04) | 45 min |
| IT-03 | GB04-91 · Interfaz de «inscribirse en evento» (US-05) | 3 h 30 min |
| IT-03 | GB04-96 · Revisión de «buscar productos» (US-02) | 45 min |
| IT-04 | GB04-100 · Interfaz de «crear tema en foro» (US-07) | 2 h 45 min |
| IT-04 | GB04-101 · Revisión de «modificar stock» (US-13) | 45 min |
| IT-04 | GB04-132 · Validación de la Release R2 (TK-004) | 45 min |
| IT-05 | GB04-107 · Lógica y datos de «simular compra» (US-17) | 5 h 30 min |
| IT-05 | GB04-115 · Lógica y datos de «añadir evento» (US-06) | 2 h 45 min |
| IT-06 | GB04-119 · Interfaz de «moderar foro y bloquear cuentas» (US-10) | 2 h 45 min |
| IT-06 | GB04-124 · Revisión de «formulario de contacto» (US-14) | 1 h 45 min |
| IT-06 | GB04-122 · Revisión de «notificación de eventos» (US-11) | 45 min |
| IT-06 | GB04-134 · Validación de la Release R3 (TK-005) | 45 min |
| IT-01 a IT-03 | Reuniones de los tres sprints | 7 h 30 min |
| IT-04 a IT-06 | Reuniones de los tres sprints | 7 h 30 min |

### Gestión y coordinación
- En cada Sprint Planning confirmé qué historias se hacian según su prioridad, empezando por las Must de catálogo, eventos y usuarios.
- En cada Sprint Review comprobé las historias contra sus criterios de aceptación y acepté las 17 historias del proyecto.
- En las revisiones que me tocaron, comprobé cada criterio de aceptación en la web y dejé el informe en `docs/revisiones`.
- Validé las releases R2 y R3 recorriendo en la web todas sus historias antes de llevarlas a `main`.

### Problemas y cómo se resolvieron
- En la planning de IT-03 tenía tres subtareas, dos de ellas a la espera de que otro compañero terminase. Para no pasar el límite de dos tareas en curso, la interfaz de US-12 pasó a José Antonio y pude terminar las mías a tiempo.
- En el merge de US-09 en IT-02 integré la rama en develop sin traer antes develop a la rama. Quedó anotado en el acta y en los sprints siguientes se comprobó siempre ese paso.
- En IT-05 la lógica de US-17 bloqueaba dos interfaces, así que la hice la primera, antes que la de US-06.
- En IT-06 era quien más horas de desarrollo tenía, 7 h. Se ordenaron mis tareas para no tener nunca más de dos a la vez.

### Valoración y mejoras
Las 17 historias se han entregado y cumplen sus criterios de aceptación. Revisar en la planning que cada historia tuviese su subtarea de revisión, como propuse en IT-03, ha funcionado desde IT-04. Para la Práctica 4 propongo dejar escritas en la spec las aclaraciones de alcance en cuanto se acuerden, para no tener que resolverlas durante la revisión.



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
| IT-04 | GB04-106 · Lógica y datos de «añadir productos a la cesta» (US-16) | 3 h 30 min |
| IT-05 | GB04-109 · Interfaz de «simular compra»: resumen y método de pago (US-17) | 2 h 45 min |
| IT-05 | GB04-116 · Revisión de «añadir evento» (US-06) | 45 min |
| IT-06 | GB04-120 · Lógica y datos de «moderar foro y bloquear cuentas» (US-10) | 3 h 45 min |
| IT-01 a IT-03 | Reuniones de los tres sprints | 6 h 50 min |
| IT-01 a IT-03 | Gestión técnica de los tres sprints | 7 h 15 min |
| IT-04 a IT-06 | Reuniones de los tres sprints | 7 h 30 min |
| IT-04 a IT-06 | Gestión técnica de los tres sprints | 7 h 30 min |

### Gestión y coordinación
- Definí la arquitectura en capas, rutas, gestores, repositorios y SQLite, con Python, Flask y pytest, y dejé el proyecto base preparado para que cada historia se añadiese sin tocar lo anterior.
- En la gestión técnica de cada sprint revisé las ramas, los merges y que el código nuevo respetase la arquitectura.
- En IT-03 hice la interfaz de US-12 para quitarle trabajo a Celia.
- En IT-05 integré US-17 en develop y en IT-06 integré US-10, el último merge de historias del proyecto.

### Problemas y cómo se resolvieron
- La inscripción en eventos tenía que funcionar aunque llegasen varias peticiones a la vez por la última plaza. La plaza se reserva en una sola operación de la base de datos y comprueba con varias peticiones simultáneas que nunca hay plazas negativas ni inscripciones duplicadas.
- GB04-93 dependía de la lógica de GB04-94 y no pude empezarla hasta que estuvo subida.
- En IT-04 estuve enfermo y no pude hacer los merges de US-13 y US-07, que hizo María Belén.
- En IT-06, al bloquear una cuenta había que cerrar también su sesión abierta. Se comprueba la cuenta en cada petición y se cambiaron tres pruebas antiguas del foro que esperaban otro comportamiento.
- En IT-06 empecé GB04-120 más tarde de lo previsto, y la interfaz de Celia y la revisión de David tuvieron que esperar.

### Valoración y mejoras
Cada historia se ha añadido con archivos nuevos y cambios pequeños, y no ha habido ningún conflicto en los merges de IT-04 a IT-06. Para la Práctica 4 quiero empezar el mismo día las tareas que bloquean a otros.

---

## Adrián Muñoz Ruiz · DevOps / QA

### Responsabilidades
Como DevOps me he encargado de la integración continua, del entorno de pruebas y del despliegue de las releases, para que cada cambio se compruebe automáticamente antes de llegar a develop y a main. Como QA he hecho la regresión de R2 y R3.

### Trabajo realizado

| Sprint | Subtarea | Horas |
|---|---|---|
| IT-01 | GB04-128 · Pipeline de CI y entorno de pruebas (TK-002) | 4 h |
| IT-02 | GB04-90 · Lógica y datos de «ver calendario de eventos» (US-04) | 2 h 45 min |
| IT-02 | GB04-130 · Despliegue de la Release R1 (TK-003) | 45 min |
| IT-03 | GB04-94 · Lógica y datos de «añadir producto» (US-12) | 3 h 30 min |
| IT-04 | GB04-102 · Revisión de «modificar stock» (US-13) | 45 min |
| IT-04 | GB04-138 · Revisión de «crear tema en foro» (US-07) | 45 min |
| IT-04 | GB04-133 · Regresión y despliegue de la Release R2 (TK-004) | 1 h 45 min |
| IT-05 | GB04-112 · «Responder en foro» completa (US-08) | 2 h 45 min |
| IT-05 | GB04-108 · Revisión de «simular compra» (US-17) | 45 min |
| IT-06 | GB04-125 · «Formulario de contacto» completa (US-14) | 2 h 45 min |
| IT-06 | GB04-135 · Regresión final y despliegue de la Release R3 (TK-005) | 1 h 45 min |
| IT-01 a IT-03 | Reuniones de los tres sprints | 6 h 50 min |
| IT-01 a IT-03 | Gestión técnica de los tres sprints | 7 h |
| IT-04 a IT-06 | Reuniones de los tres sprints | 7 h 30 min |
| IT-04 a IT-06 | Gestión técnica de los tres sprints | 7 h 30 min |

### Gestión y coordinación
- Desplegué las tres releases: llevé develop a `main` y creé las etiquetas R1, R2 y R3.
- Integré US-16 en IT-04, US-08 en IT-05 y US-14 en IT-06, la primera de su sprint.
- En la regresión final comprobé con 481 pruebas automáticas y en la web que R1, R2 y R3 seguían funcionando juntas.

### Problemas y cómo se resolvieron
- En IT-02 se creó un commit de merge de más en develop por hacer `git pull` sin `--ff-only`. Desde entonces el equipo usa siempre `git pull --ff-only`.
- En IT-03 subí GB04-94 más tarde de lo previsto y eso retrasó la interfaz de José Antonio. En la retrospectiva se acordó hacer primero las tareas que bloquean a otros y avisar al terminar.
- En la revisión de US-17 encontré un fallo: al volver al resumen con el botón Atrás del navegador, el botón de confirmar se quedaba desactivado. Lo corregí en la misma revisión, con una prueba nueva, antes de integrar.

### Valoración y mejoras
Las tres releases están en `main` con su etiqueta y todas las pruebas en verde. Para la Práctica 4 quiero comprobar la ruta de la terminal antes de descomprimir o ejecutar cualquier paso.


---

## María Belén Muñoz Ortiz · Developer

### Responsabilidades
Como Developer he desarrollado y revisado historias de usuario, he hecho la regresión de la Release R1 y he integrado historias en develop cuando hacía falta.

### Trabajo realizado

| Sprint | Subtarea | Horas |
|---|---|---|
| IT-01 | GB04-84 · «Ver FAQs» completa (US-15) | 2 h |
| IT-01 | GB04-82 · Revisión de «ver catálogo general» (US-01) | 2 h 30 min |
| IT-02 | GB04-87 · Revisión de «registro de usuario» (US-09) | 1 h 30 min |
| IT-02 | GB04-131 · Regresión de la Release R1 (TK-003) | 1 h 30 min |
| IT-03 | GB04-98 · «Filtrar por categoría» completa (US-03) | 3 h 30 min |
| IT-03 | GB04-136 · Revisión de «inscribirse en evento» (US-05) | 45 min |
| IT-04 | GB04-103 · «Modificar stock» completa (US-13) | 2 h 45 min |
| IT-04 | GB04-105 · Interfaz de «añadir productos a la cesta» (US-16) | 2 h 45 min |
| IT-05 | GB04-110 · Interfaz de «simular compra»: confirmación y pedido (US-17) | 2 h 45 min |
| IT-05 | GB04-113 · Revisión de «responder en foro» (US-08) | 45 min |
| IT-05 | GB04-117 · Revisión de «añadir evento» (US-06) | 45 min |
| IT-06 | GB04-123 · Lógica y datos de «notificación de eventos» (US-11) | 3 h 45 min |
| IT-01 a IT-03 | Reuniones de los tres sprints | 6 h 35 min |
| IT-04 a IT-06 | Reuniones de los tres sprints | 7 h 30 min |

### Gestión y coordinación
- En las revisiones comprobé cada criterio de aceptación en la web y dejé el informe en `docs/revisiones`.
- En la regresión de R1 volví a comprobar el catálogo, las FAQs, el calendario y el registro antes de llevar develop a main.
- En IT-04 hice los merges de US-13 y US-07 en lugar de José Antonio, que estaba enfermo, y en IT-06 integré US-11.

### Problemas y cómo se resolvieron
- El informe de la regresión de R1 se guardó primero en una carpeta equivocada y hubo que moverlo a `docs/revisiones`.
- En IT-05 el `#done` no movió a «Listo» GB04-110 ni GB04-117, y en IT-06 GB04-123 se quedó «En curso». Las pasé a mano y desde entonces compruebo Jira después de cada commit.

### Valoración y mejoras
Revisar el trabajo de otros compañeros y hacer merges que no eran míos me ha ayudado a entender todo el proyecto. Para la Práctica 4 propongo seguir avisando en el grupo al terminar cada tarea, para que quien depende de ella pueda empezar cuanto antes.
