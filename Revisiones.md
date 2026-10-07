En este apartado figuran las distintas revisiones de los apartados del proyecto. Estas revisiones han sido realizadas con dos agentes propuestos por el profesorado de la asignatura: `initial-planning-reviewer` y `requirementes-reviewer`.

# Requirements Report v01
* **Fecha**: miércoles 7 de octubre (semana 3)
* **Agente**: `requirements-reviewer`
* **Ubicación del reporte**: `docs/reports/requirements-report-v01.md`

Se ha empleado el agente para hacer una primera revisión de los requisitos inicialmente definidos en el proyecto. A continuación se adjunta una tabla a modo de resumen del reporte generado:

| **Agente e ID** | **Entrada (Archivos)** | **Propuesta de la IA** | **Justificación de la IA** | **Decisión del Equipo** |
|---|---|---|---|---|
| `requirements-reviewer` (`RR-001`) | `EP-03`, `goals.md` | Corregir trazabilidad del Foro y definir Accesibilidad (G-04). | El foro (EP-03) apuntaba a G-01 en lugar de G-03. Ninguna épica cubre G-04. | **Aceptada.** Se cambiará el Goal de EP-03 a G-03. G-04 (Accesibilidad) se tratará como un Requisito No Funcional transversal en el DoD. |
| `requirements-reviewer` (`RR-002`) | `US-09`, `goals.md` | Aclarar contradicción sobre el registro de usuarios. | US-09 permite registro libre, pero la exclusión E-03 prohíbe registros "no controlados". | **Aceptada.** Se añadirá a US-09 una regla de validación por correo electrónico simulada para evitar bots y cumplir con E-03. |
| `requirements-reviewer` (`RR-004`) | `EP-01`, `goals.md` | Aclarar si la "compra simulada" (S-01) entra en el alcance. | La misión habla de compra (S-01), pero no hay historias de carrito o pago simulado. | **Aceptada.** Para mantener el alcance como un MVP realista (solo catálogo y eventos), se eliminará la meta S-01 de `goals.md`. |
`requirements-reviewer` (`RR-005`) | `US-04` | Definir criterios transversales verificables para las pantallas incluidas, sin inventar estándares o umbrales no decididos. (G-04). | No se puede comprobar G-04 ni satisfacer el DoD sobre accesibilidad si no se realizan estos cambios | **Aceptada.**  |