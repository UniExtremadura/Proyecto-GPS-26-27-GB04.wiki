En este apartado figuran las distintas revisiones de los apartados del proyecto. Estas revisiones han sido realizadas con dos agentes propuestos por el profesorado de la asignatura: `initial-planning-reviewer` y `requirementes-reviewer`.

# Revisión de requisitos (`requirements-reviewer`)
| Informe | Fecha | Modo |
| :--- | :--- | :--- | 
| v01 | miércoles 7 de octubre (semana 3) | INITIAL (US-01 a US-15) | 
| v02 | jueves 15 de octubre | INITIAL (US-01 a US-17) | 
| v03 | viernes 16 de octubre | RECHECK (US-01 a US-17) | 

## Hallazgos y decisiones del equipo (informes v01 y v02)

| Agente e ID | Entrada (Archivos) | Propuesta / Hallazgo de la IA | Justificación de la IA | Decisión del Equipo |
| :--- | :--- | :--- | :--- | :--- |
| requirements-reviewer (RR-001) | EP-03, goals.md | Corregir trazabilidad del Foro y cobertura de Accesibilidad (G-04). | El foro (EP-03) apuntaba a G-01 en lugar de G-03. Ninguna épica cubre G-04 de forma explícita. | *Aceptada.* Se cambia el Goal de EP-03 a G-03. El objetivo G-04 (Accesibilidad) se evaluará como Requisito No Funcional en el DoD. |
| requirements-reviewer (RR-002) | US-09, goals.md | Aclarar la contradicción sobre el registro de usuarios. | US-09 permite registro libre, pero la exclusión E-03 prohíbe registros "no controlados". | *Aceptada.* Se ha añadido a US-09 una regla de validación mediante correo simulado (doble opt-in) para cumplir con E-03. |
| requirements-reviewer (RR-003) | US-07, US-08, US-10 | Definir roles (Admin vs Moderador) y secuencia de dependencias del foro. | No queda claro si leer es público y escribir requiere registro, ni la diferencia entre roles. | *Aceptada.* Se establece que lectura es pública, pero US-07 y US-08 dependen de US-09 (registro). En este MVP, Administrador y Moderador serán el mismo rol. |
| requirements-reviewer (RR-004) | EP-01, goals.md | Aclarar si la "compra simulada" entra en el alcance inicial. | La misión habla de compra (S-01), pero no hay historias de carrito, pago o selección. | *Aceptada.* Se crearán una serie de historias para la simulación de la compra. |
| requirements-reviewer (RR-005) | G-04, M-04 | Especificar criterios verificables para la accesibilidad. | "Verse bien en móvil" no equivale a accesibilidad real ni permite pruebas objetivas. | *Aceptada parcialmente.* Se medirá el diseño responsive y un contraste de colores estándar, pero no se harán pruebas avanzadas de lectores de pantalla. |
| requirements-reviewer (RR-006) | US-02, US-06, US-09... | Añadir estados vacíos, errores de red y validaciones de datos inválidos. | Las historias solo documentan el "camino feliz" sin contemplar casos límite. | *Aceptada parcialmente.* Se mostrarán mensajes de error genéricos para campos vacíos o sin resultados. Las caídas de red quedan fuera del alcance. |
| requirements-reviewer (RR-007) | US-06, US-10, US-12... | Hacer verificable la seguridad y especificar qué pasa en accesos no autorizados. | Falta definir el rechazo a usuarios sin permisos y el algoritmo de "encriptación". | *Aceptada.* Los accesos no autorizados al panel de Admin redirigirán obligatoriamente al Login. |
| requirements-reviewer (RR-008) | US-05, US-10, US-12, US-14 | Dividir historias demasiado grandes (problema de Granularidad). | Mezclan validaciones, panel privado, lógica de base de datos y publicación. | *Rechazada.* Se mantienen unidas. Debido al tamaño del equipo y la estimación (1-2 h-p), el frontend y backend de estas funciones se programarán juntos. |
| requirements-reviewer (RR-009) | US-05, US-11, US-13... | Faltan por definir algunas dependencias entre historias de usuarios. | Riesgo de eventos no notificados. | *Aceptada.* Se añadirán las dependencias faltantes entre las historias de usuario. |
| requirements-reviewer (RR-010, v02) | US-16, US-17 | Aclarar que US-17 no exige operaciones monetarias. | US-17 hablaba de «método de pago» sin indicar que fuese simulado, y la exclusión E-02 prohíbe operaciones monetarias reales. Severidad CRITICAL, confianza HIGH. | *Aceptada.* US-17 pasa a «Simular compra», sin cobros ni datos financieros reales. |

## Hallazgos nuevos del informe v03 (RECHECK)

| Agente e ID | Entrada | Propuesta / Hallazgo de la IA | Justificación de la IA (confianza) | Decisión del Equipo |
| :--- | :--- | :--- | :--- | :--- |
| requirements-reviewer (RR-011) | US-13 (EP-06) | Aclarar si la cantidad introducida es el nuevo stock o un ajuste sobre el existente. | Los criterios admiten ambas lecturas. Severidad MAJOR, confianza HIGH. | *Pendiente.* |
| requirements-reviewer (RR-012) | US-17, US-13 | Definir el resultado del stock y del pedido ante un fallo parcial del checkout. | No se declara si pedido y stock se confirman o se revierten como una unidad. Severidad MAJOR, confianza HIGH. | *Pendiente.* |
| requirements-reviewer (RR-013) | G-04, EP-01 a EP-07 | Acordar comprobaciones observables para verificar la accesibilidad. | Términos como «legible» o «perceptible» no indican cómo decidir si se cumplen. Severidad MAJOR, confianza HIGH. | *Pendiente.* |
| requirements-reviewer (RR-014) | US-09, US-14, `goals.md` | Aclarar cómo se mantiene que el «email sintético» sea realmente ficticio. | El formato válido no acredita que el dato no sea real. Pregunta, confianza MEDIUM. | *Pendiente.* |

# Revisión de la planificación inicial (`initial-planning-reviewer`)
| Informe | Fecha | Resultado | Bloqueos |
| :--- | :--- | :--- | :--- |
| v01 | 14 de octubre | NOT_READY | 3: carga no reconciliada (25,5 h-p frente a 22,5 h), Excel no verificable, capacidad neta frente a horas costeadas |
| v02 | 14 de octubre | NOT_READY | 3: carga oficial no reconciliada, Excel no verificable, capacidad neta frente a horas costeadas |
| v03 | 14 de octubre | NOT_READY | 4: carga no reconciliada, error de margen (67,5 h frente a 63,5 h), Excel no verificable, capacidad neta frente a horas costeadas |
| v04 | 14 de octubre | READY_WITH_NON_BLOCKING_QUESTIONS | 0 (3 preguntas no bloqueantes) |

## Decisiones del equipo sobre los hallazgos
| Agente e ID | Propuesta / Hallazgo de la IA | Decisión del Equipo |
| :--- | :--- | :--- |
| initial-planning-reviewer (IPR-v03-001) | La carga oficial no coincidía entre las especificaciones y la viabilidad. | *Aceptada con cambios.* La suma correcta es 26,5 h que coincide con la distribución por sprint. |
| initial-planning-reviewer (IPR-v03-002) | Margen incorrecto en la conclusión de viabilidad (67,5 h). | *Aceptada.* El margen se calcula como capacidad menos carga y se corrige en la Wiki. |
| initial-planning-reviewer (IPR-v03-003) | La asignación temporal del Excel externo no es verificable. | *Aceptada con cambios.* Se acepta el Excel de planificación como responsable de la asignación temporal. |
| initial-planning-reviewer (IPR-v03-004) | Diferencia no explicada entre capacidad neta y horas costeadas. | *Aceptada.* Ahora se explican en la wiki que es cada cosa. |
| initial-planning-reviewer (IPR-v03-005) | Coste semanal y total con soporte aritmético. | *Aceptada.* Se mantienen roles, tarifas y fórmula pero los importes se recalculan. |
| initial-planning-reviewer (IPR-v04-002) | Mantener etiquetadas por separado horas netas, horas costeadas y coste monetario. | *Aceptada.* Se ha añadido en la wiki de capacidad y viabilidad. |

Los informes v01 a v04 se hicieron con la idea de hacer 3 sprints de una semana (90 h de capacidad y 3.967,50 € de coste). Después, el equipo decidió hacer 5 sprints de dos semanas (300 h de capacidad y 13.225,00 € de presupuesto). Tras la corrección del profesor, la planificación final es de 6 sprints de una semana (180 h de capacidad y 7.935,00 € de presupuesto), como se recoge en la tabla siguiente.

# Correcciones del profesor (re-entrega P1)

| ID | Corrección | Decisión del equipo | 
|---|---|---|
| PROF-01 | La carga en tareas de desarrollo es muy reducida. | *Aceptada.* Reestimación con Planning Poker pasando de 26,5 h a 150 h (83 % de la capacidad). | 
| PROF-02 | Los gráficos por miembro no muestran la carga real. | *Aceptada.* La carga ya no se reparte en proporción a la capacidad: sale de las horas reales asignadas a cada persona.|
| PROF-03 | Reestimar con Planning Poker y asignar cada historia a quien la va a hacer. | *Aceptada.* La sesión queda registrada en el acta 8 |
| PROF-04 | Cinco sprints de dos semanas no es correcto según el enunciado. | *Aceptada.* 6 sprints de 1 semana que empiezan en miércoles y 3 releases de 2 semanas. | 
| PROF-05 | No hay reunión de seguimiento semanal y en los .pod las historias se hacen en 1-2 días. | *Aceptada.* Se hace el seguimiento semanal los viernes y en ProjectLibre cada persona trabaja a su ritmo diario y las historias duran 3-5 días. | 
| PROF-06 | Falta coherencia entre Wiki, Excel y specs. | *Aceptada.* Se hace una revisión cruzada para que coincida todo y sea coherente. | 
| PROF-07 | El coste no es coherente entre elementos. | *Aceptada.* Solo se usa una sola fórmula (Σ horas asignadas × tarifa) y una sola cifra: 7.119 € + 816 € de reserva = 7.935 €, igual en Excel, Wiki y ProjectLibre. |

# Correcciones del profesor (re-entrega P2)

| ID | Corrección | Decisión del equipo | 
|---|---|---|
| P2-01 | Los sprints deben tener objetivos. | *Aceptada.* Objetivo en IT-01 a IT-06. | 
| P2-02 | Ajustar las fechas de los sprints a la realidad. | *Aceptada.* 6 sprints de 1 semana (21/10 – 01/12), igual que la planificación corregida en la P1. | 
| P2-03 | El reparto de la Wiki no se refleja en Jira. | *Aceptada.* Responsable asignado en cada historia y tarea y subtareas por persona con sus horas. |
| P2-04 | No hay subtareas ni tareas. | *Aceptada.* 11 tareas (TK-001 a TK-011) y 98 subtareas. | 
| P2-05 | No aparecen las reuniones. | *Aceptada.* Una tarea de reuniones por sprint (TK-006 a TK-011). | 
| P2-06 | La descripción debe detallar qué hacer. | *Aceptada.* Descripción con qué hay que hacer, quién y dependencias. | 
| P2-07 | No se usan etiquetas en todas las historias. | *Aceptada.* Etiquetas de módulo, capa y release en todo. | 