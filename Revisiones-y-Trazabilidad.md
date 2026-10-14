En este apartado figuran las distintas revisiones de los apartados del proyecto. Estas revisiones han sido realizadas con dos agentes propuestos por el profesorado de la asignatura: `initial-planning-reviewer` y `requirementes-reviewer`.

# Requirements Report v01
* **Fecha**: miércoles 7 de octubre (semana 3)
* **Agente**: `requirements-reviewer`
* **Ubicación del reporte**: `docs/reports/requirements-report-v01.md`

Se ha empleado el agente para hacer una primera revisión de los requisitos inicialmente definidos en el proyecto. A continuación se adjunta una tabla a modo de resumen del reporte generado:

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