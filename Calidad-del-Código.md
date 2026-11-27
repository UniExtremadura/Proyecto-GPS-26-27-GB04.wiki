# Calidad del Código de la Práctica 4

Cada miembro del equipo GB04 ha analizado con **SonarCloud** su copia pública del proyecto, ha corregido al menos cinco incidencias de su componente y ha vuelto a analizarlo para comprobar la mejora. El reparto está en [Actas de Trabajo](https://github.com/UniExtremadura/Proyecto-GPS-26-27-GB04/wiki/Actas-de-Trabajo).

## Resumen del equipo

| Miembro | Componente | Repositorio GitHub | Proyecto SonarCloud | Incidencias al inicio | Incidencias al final |
|---|---|---|---|---|---|
| David Muñoz Torrero Pérez | Catálogo | [enlace]() | [enlace]() | | |
| Celia González Cerrato | Eventos y compra | [enlace]() | [enlace]() | | |
| José Antonio Ramos Barragán | Usuarios, moderación y base | [enlace]() | [enlace]() | | |
| Adrián Muñoz Ruiz | Foro y soporte | [enlace]() | [enlace]() | | |
| María Belén Muñoz Ortiz | Inventario, cesta y notificaciones | [enlace](https://github.com/meyrayo/Proyecto-GPS-26-27-GB04) | [enlace](https://sonarcloud.io/project/overview?id=meyrayo_Proyecto-GPS-26-27-GB04) | 7 | 0 |

---

## David Muñoz Torrero Pérez · Catálogo

### Análisis inicial y final

| Métrica | Inicial | Final |
|---|---|---|
| Bugs (Reliability) | | |
| Vulnerabilidades (Security) | | |
| Code Smells (Maintainability) | | |
| Security Hotspots | | |
| Cobertura | | |
| Duplicaciones | | |
| Quality Gate | | |

### Incidencias resueltas

| # | Regla | Tipo y severidad | Archivo y línea | Corrección | PR |
|---|---|---|---|---|---|
| 1 | | | | | [#]() |
| 2 | | | | | [#]() |
| 3 | | | | | [#]() |
| 4 | | | | | [#]() |
| 5 | | | | | [#]() |

---

## Celia González Cerrato · Eventos y compra

### Análisis inicial y final

| Métrica | Inicial | Final |
|---|---|---|
| Bugs (Reliability) | | |
| Vulnerabilidades (Security) | | |
| Code Smells (Maintainability) | | |
| Security Hotspots | | |
| Cobertura | | |
| Duplicaciones | | |
| Quality Gate | | |

### Incidencias resueltas

| # | Regla | Tipo y severidad | Archivo y línea | Corrección | PR |
|---|---|---|---|---|---|
| 1 | | | | | [#]() |
| 2 | | | | | [#]() |
| 3 | | | | | [#]() |
| 4 | | | | | [#]() |
| 5 | | | | | [#]() |

---

## José Antonio Ramos Barragán · Usuarios, moderación y base

### Análisis inicial y final

| Métrica | Inicial | Final |
|---|---|---|
| Bugs (Reliability) | | |
| Vulnerabilidades (Security) | | |
| Code Smells (Maintainability) | | |
| Security Hotspots | | |
| Cobertura | | |
| Duplicaciones | | |
| Quality Gate | | |

### Incidencias resueltas

| # | Regla | Tipo y severidad | Archivo y línea | Corrección | PR |
|---|---|---|---|---|---|
| 1 | | | | | [#]() |
| 2 | | | | | [#]() |
| 3 | | | | | [#]() |
| 4 | | | | | [#]() |
| 5 | | | | | [#]() |

---

## Adrián Muñoz Ruiz · Foro y soporte

### Análisis inicial y final

| Métrica | Inicial | Final |
|---|---|---|
| Bugs (Reliability) | | |
| Vulnerabilidades (Security) | | |
| Code Smells (Maintainability) | | |
| Security Hotspots | | |
| Cobertura | | |
| Duplicaciones | | |
| Quality Gate | | |

### Incidencias resueltas

| # | Regla | Tipo y severidad | Archivo y línea | Corrección | PR |
|---|---|---|---|---|---|
| 1 | | | | | [#]() |
| 2 | | | | | [#]() |
| 3 | | | | | [#]() |
| 4 | | | | | [#]() |
| 5 | | | | | [#]() |

---

## María Belén Muñoz Ortiz

### Análisis inicial y final

| Métrica | Inicial | Final |
|---|---|---|
| Bugs (Reliability) | 4 | 0 |
| Vulnerabilidades (Security) | 1 | 0 |
| Code Smells (Maintainability) | 0 | 0 |
| Security Hotspots | 0 | 0 |
| Cobertura | 95.6% | 95.6% |
| Duplicaciones | 00.0% | 00.0% |
| Quality Gate | Passed | Passed |

### Incidencias resueltas

| # | Regla | Tipo y severidad | Archivo y línea | Corrección | PR |
|---|---|---|---|---|---|
| 1 | Replace this assertion to not have the same actual and expected expression | Fiabilidad · Media | `Proyecto/tests/test_compra_gestor.py` L60 | Se guardan las dos llamadas a `nuevoCodigoCompra()` en variables antes de compararlas | [#1](https://github.com/meyrayo/Proyecto-GPS-26-27-GB04/pull/1) |
| 2 | Replace this assertion to not have the same actual and expected expression | Fiabilidad · Media | `Proyecto/tests/test_contacto_gestor.py` L88 | Se guardan las dos llamadas a `nuevoCodigoIncidencia()` en variables antes de compararlas | [#2](https://github.com/meyrayo/Proyecto-GPS-26-27-GB04/pull/2) |
| 3 | Simplify this regular expression to reduce its runtime (backtracking) | Fiabilidad · Media | `Proyecto/app/gestores/gestor_usuario.py` L14 | Regex de email: las partes del dominio excluyen el punto (`[^@\s.]+(?:\.[^@\s.]+)+`) | [#3](https://github.com/meyrayo/Proyecto-GPS-26-27-GB04/pull/3) |
| 4 | Simplify this regular expression to reduce its runtime (backtracking) | Fiabilidad · Media | `Proyecto/app/gestores/gestor_soporte.py` L15 | Misma corrección de la regex de email | [#4](https://github.com/meyrayo/Proyecto-GPS-26-27-GB04/pull/4) |
| 5 | Make sure disabling CSRF protection is safe here | Seguridad · Alta | `Proyecto/app/__init__.py` L21 | Se activa `CSRFProtect` (Flask-WTF), se añade el token a los formularios POST y solo se desactiva en la configuración de test | [#5](https://github.com/meyrayo/Proyecto-GPS-26-27-GB04/pull/5) |
| 6 | Using dependencies without locking resolved versions is security-sensitive | Seguridad · Media | `.github/workflows/ci.yml` | Corregida al preparar el entorno de CI (ver commit) | [`9467ca6`](https://github.com/meyrayo/Proyecto-GPS-26-27-GB04/commit/9467ca6) |
| 7 | Omitting "--only-binary :all:" can lead to the execution of setup scripts. Make sure it is safe here | Seguridad · Media | `.github/workflows/ci.yml` | Corregida al preparar el entorno de CI (ver commit) | [`9467ca6`](https://github.com/meyrayo/Proyecto-GPS-26-27-GB04/commit/9467ca6) |