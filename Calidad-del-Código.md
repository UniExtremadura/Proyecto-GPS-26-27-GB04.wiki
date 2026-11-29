# Calidad del Código de la Práctica 4

Cada miembro del equipo GB04 ha hecho un fork público del proyecto, lo ha analizado con **SonarCloud** mediante GitHub Actions, ha corregido las incidencias detectadas (una rama y una Pull Request por incidencia) y ha vuelto a analizarlo para comprobar la mejora. El reparto y las decisiones están en [Actas de Trabajo](https://github.com/UniExtremadura/Proyecto-GPS-26-27-GB04/wiki/Actas-de-Trabajo).

## Resumen del equipo

| Miembro | Componente | Repositorio GitHub | Proyecto SonarCloud | Incidencias al inicio | Incidencias al final |
|---|---|---|---|---|---|
| David Muñoz Torrero Pérez | Aplicación completa | [enlace](https://github.com/Daviiiidmtp/Proyecto-GPS-26-27-GB04) | [enlace](https://sonarcloud.io/project/overview?id=Daviiiidmtp_Proyecto-GPS-26-27-GB04) | 8 | 0 |
| Celia González Cerrato | Aplicación completa | [enlace](https://github.com/cgzrrt/Proyecto-GPS-26-27-GB04) | [enlace](https://sonarcloud.io/project/overview?id=cgzrrt_Proyecto-GPS-26-27-GB04) | 7 | 0 |
| José Antonio Ramos Barragán | Aplicación completa | [enlace](https://github.com/josentoniorbex/Proyecto-GPS-26-27-GB04) | [enlace](https://sonarcloud.io/project/overview?id=josentoniorbex_Proyecto-GPS-26-27-GB04) | 9 | 0 |
| Adrián Muñoz Ruiz | Aplicación completa | [enlace](https://github.com/Adriotus2003/Proyecto-GPS-26-27-GB04) | [enlace](https://sonarcloud.io/project/overview?id=Adriotus2003_Proyecto-GPS-26-27-GB04) | 5 | 0 |
| María Belén Muñoz Ortiz | Aplicación completa | [enlace](https://github.com/meyrayo/Proyecto-GPS-26-27-GB04) | [enlace](https://sonarcloud.io/project/overview?id=meyrayo_Proyecto-GPS-26-27-GB04) | 7 | 0 |

---

## David Muñoz Torrero Pérez

### Análisis inicial y final

| Métrica | Inicial | Final |
|---|---|---|
| Bugs (Reliability) | 4 (C) | 0 (A) |
| Vulnerabilidades (Security) | 4 (D) | 0 (A) |
| Code Smells (Maintainability) | 0 (A) | 0 (A) |
| Security Hotspots | 0 | 0 |
| Cobertura | 95,3 % | 95,3 % |
| Duplicaciones | 0,0 % | 0,0 % |
| Quality Gate | Failed | Passed |

El análisis inicial es el primero con GitHub Actions, incluye las 7 incidencias del proyecto más una de `sonar.yml`, que apareció al añadir el workflow. El final corresponde al merge de la PR #7 con 0 incidencias abiertas.

### Incidencias resueltas

| # | Regla | Tipo y severidad | Archivo y línea | Corrección | PR |
|---|---|---|---|---|---|
| 1 | python:S5863 · la aserción compara la misma expresión | Fiabilidad · Media | `Proyecto/tests/test_compra_gestor.py` L60 | La prueba genera 20 códigos de compra y comprueba que no se repite ninguno | [#1](https://github.com/Daviiiidmtp/Proyecto-GPS-26-27-GB04/pull/1) |
| 2 | python:S5863 · la aserción compara la misma expresión | Fiabilidad · Media | `Proyecto/tests/test_contacto_gestor.py` L88 | La prueba genera 20 códigos de incidencia y comprueba que no se repite ninguno | [#2](https://github.com/Daviiiidmtp/Proyecto-GPS-26-27-GB04/pull/2) |
| 3 | python:S8786 · expresión regular con backtracking | Fiabilidad · Media | `Proyecto/app/gestores/gestor_soporte.py` L15 | Las partes del dominio excluyen el punto | [#3](https://github.com/Daviiiidmtp/Proyecto-GPS-26-27-GB04/pull/3) |
| 4 | python:S8786 · expresión regular con backtracking | Fiabilidad · Media | `Proyecto/app/gestores/gestor_usuario.py` L14 | Misma corrección que la anterior | [#4](https://github.com/Daviiiidmtp/Proyecto-GPS-26-27-GB04/pull/4) |
| 5 | python:S4502 · protección CSRF desactivada | Seguridad · Alta | `Proyecto/app/__init__.py` L21 | Se activa `CSRFProtect` añadiendo el token a los 20 formularios POST y solo se desactiva en la configuración de pruebas | [#5](https://github.com/Daviiiidmtp/Proyecto-GPS-26-27-GB04/pull/5) |
| 6 | githubactions:S8541 · pip sin `--only-binary :all:` | Seguridad · Media | `.github/workflows/ci.yml` L34 | pip solo instala paquetes ya compilados, que no ejecutan nada al instalarse | [#6](https://github.com/Daviiiidmtp/Proyecto-GPS-26-27-GB04/pull/6) |
| 7 | githubactions:S8544 · dependencias sin versiones bloqueadas | Seguridad · Media | `.github/workflows/ci.yml` L34 | Instalación desde `requirements-lock.txt` con versión y hash de cada paquete | [#7](https://github.com/Daviiiidmtp/Proyecto-GPS-26-27-GB04/pull/7) |
| 8 | githubactions:S8544 · dependencias sin versiones bloqueadas | Seguridad · Media | `.github/workflows/sonar.yml` L21 | Misma corrección en el workflow de SonarCloud | [#7](https://github.com/Daviiiidmtp/Proyecto-GPS-26-27-GB04/pull/7) |

---

## Celia González Cerrato

### Análisis inicial y final

| Métrica | Inicial | Final |
|---|---|---|
| Bugs (Reliability) | 4 (C) | 0 (A) |
| Vulnerabilidades (Security) | 3 (D) | 0 (A) |
| Code Smells (Maintainability) | 0 (A) | 0 (A) |
| Security Hotspots | 0 | 0 |
| Cobertura | 95,6 % | 95,6 % |
| Duplicaciones | 0,0 % | 0,0 % |
| Quality Gate | Failed | Failed |

### Incidencias resueltas

| # | Regla | Tipo y severidad | Archivo y línea | Corrección | PR |
|---|---|---|---|---|---|
| 1 | S5863 · la aserción compara la misma expresión | Fiabilidad · Media | `Proyecto/tests/test_compra_gestor.py` L60 | Se generan códigos de compra distintos antes de compararlos para evitar comparar la misma expresión | [#5](https://github.com/cgzrrt/Proyecto-GPS-26-27-GB04/pull/5) |
| 2 | S5863 · la aserción compara la misma expresión | Fiabilidad · Media | `Proyecto/tests/test_contacto_gestor.py` L88 | Se generan códigos de incidencia distintos antes de compararlos para evitar comparar la misma expresión | [#1](https://github.com/cgzrrt/Proyecto-GPS-26-27-GB04/pull/1) |
| 3 | S8786 · expresión regular con backtracking | Fiabilidad · Media | `Proyecto/app/gestores/gestor_soporte.py` L15 | Se simplifica la expresión regular del correo excluyendo el punto en los segmentos del dominio para evitar backtracking | [#2](https://github.com/cgzrrt/Proyecto-GPS-26-27-GB04/pull/2) |
| 4 | S4502 · protección CSRF desactivada | Seguridad · Alta | `Proyecto/app/__init__.py` L21 | Se activa `CSRFProtect` de Flask-WTF, se añade el token oculto en los formularios POST y se desactiva solo en `test_config` | [#4](https://github.com/cgzrrt/Proyecto-GPS-26-27-GB04/pull/4) |
| 5 | S8786 · expresión regular con backtracking | Fiabilidad · Media | `Proyecto/app/gestores/gestor_usuario.py` L14 | Misma corrección en la expresión regular de validación de correo electrónico | [#3](https://github.com/cgzrrt/Proyecto-GPS-26-27-GB04/pull/3)  |

---
## José Antonio Ramos Barragán

### Análisis inicial y final

| Métrica | Inicial | Final |
|---|---|---|
| Bugs (Reliability) | 2 (C) | 0 (A) |
| Vulnerabilidades (Security) | 5 (D) | 0 (A) |
| Code Smells (Maintainability) | 2 (A) | 0 (A) |
| Security Hotspots | 0 | 0 |
| Cobertura | 95,3 % | 95,3 % |
| Duplicaciones | 0,0 % | 0,0 % |
| Quality Gate | Failed | Passed |

El análisis inicial es el primero con GitHub Actions. Incluye las 7 incidencias del proyecto y 2 de `sonar.yml`, que aparecieron al añadir el workflow. El final corresponde al merge de la PR #9, con 0 incidencias abiertas.

### Incidencias resueltas

| # | Regla | Tipo y severidad | Archivo y línea | Corrección | PR |
|---|---|---|---|---|---|
| 1 | githubactions:S7637 · acción sin fijar a un commit SHA | Seguridad · Alta | `.github/workflows/sonar.yml` L27 | La acción de SonarCloud se fija al SHA completo de su versión, con la versión en un comentario | [#1](https://github.com/josentoniorbex/Proyecto-GPS-26-27-GB04/pull/1) |
| 2 | githubactions:S8544 · dependencias sin versiones bloqueadas | Seguridad · Media | `.github/workflows/sonar.yml` L23 | Instalación desde `requirements-lock.txt` con versión y hash de cada paquete (`--require-hashes`) | [#2](https://github.com/josentoniorbex/Proyecto-GPS-26-27-GB04/pull/2) |
| 3 | python:S8786 · expresión regular con backtracking | Fiabilidad · Media | `Proyecto/app/gestores/gestor_soporte.py` L15 | Las partes del dominio del email excluyen el punto, así no hay backtracking | [#3](https://github.com/josentoniorbex/Proyecto-GPS-26-27-GB04/pull/3) |
| 4 | python:S8786 · expresión regular con backtracking | Fiabilidad · Media | `Proyecto/app/gestores/gestor_usuario.py` L14 | Misma corrección que la anterior | [#4](https://github.com/josentoniorbex/Proyecto-GPS-26-27-GB04/pull/4) |
| 5 | python:S5863 · la aserción compara la misma expresión | Fiabilidad · Media | `Proyecto/tests/test_compra_gestor.py` L60 | Los dos códigos se guardan en variables antes de compararlos | [#5](https://github.com/josentoniorbex/Proyecto-GPS-26-27-GB04/pull/5) |
| 6 | python:S5863 · la aserción compara la misma expresión | Fiabilidad · Media | `Proyecto/tests/test_contacto_gestor.py` L88 | Los dos códigos se guardan en variables antes de compararlos | [#6](https://github.com/josentoniorbex/Proyecto-GPS-26-27-GB04/pull/6) |
| 7 | python:S4502 · protección CSRF desactivada | Seguridad · Alta | `Proyecto/app/__init__.py` L21 | Se activa `CSRFProtect` de Flask-WTF, se añade el token a los 20 formularios POST y solo se desactiva en la configuración de pruebas | [#7](https://github.com/josentoniorbex/Proyecto-GPS-26-27-GB04/pull/7) |
| 8 | githubactions:S8541 · pip sin `--only-binary :all:` | Seguridad · Media | `.github/workflows/ci.yml` L34 | pip solo instala paquetes ya compilados, que no ejecutan nada al instalarse | [#8](https://github.com/josentoniorbex/Proyecto-GPS-26-27-GB04/pull/8) |
| 9 | githubactions:S8544 · dependencias sin versiones bloqueadas | Seguridad · Media | `.github/workflows/ci.yml` L34 | Instalación desde `requirements-lock.txt` con versión y hash de cada paquete | [#9](https://github.com/josentoniorbex/Proyecto-GPS-26-27-GB04/pull/9) |

## Adrián Muñoz Ruiz 

Nota: las fichas 6 y 7 (`ci.yml`) no aparecen en mi análisis porque `sonar.sources` solo incluye `Proyecto/app`.

### Análisis inicial y final

| Métrica | Inicial | Final |
|---|---|---|
| Bugs (Reliability) | 4 (C) | 0 (A) |
| Vulnerabilidades (Security) | 1 (D) | 0 (A) |
| Code Smells (Maintainability) | 0 (A) | 0 (A) |
| Security Hotspots | 0 | 0 |
| Cobertura | 95,6 % | 95,6 % |
| Duplicaciones | 0,0 % | 0,0 % |
| Quality Gate | Passed | Passed |

### Incidencias resueltas

| # | Regla | Tipo y severidad | Archivo y línea | Corrección | PR |
|---|---|---|---|---|---|
| 1 | python:S5863 | Reliability · Medium | `Proyecto/tests/test_compra_gestor.py`, L60 | La prueba genera 20 códigos de compra y comprueba que no se repite ninguno | [#1](https://github.com/Adriotus2003/Proyecto-GPS-26-27-GB04/pull/1) |
| 2 | python:S5863 | Reliability · Medium | `Proyecto/tests/test_contacto_gestor.py`, L88 | La prueba genera 20 códigos de incidencia y comprueba que no se repite ninguno | [#2](https://github.com/Adriotus2003/Proyecto-GPS-26-27-GB04/pull/2) |
| 3 | python:S8786 | Reliability · Medium | `Proyecto/app/gestores/gestor_soporte.py`, L15 | Expresión regular del email sin backtracking: el dominio se valida por trozos sin puntos | [#3](https://github.com/Adriotus2003/Proyecto-GPS-26-27-GB04/pull/3) |
| 4 | python:S8786 | Reliability · Medium | `Proyecto/app/gestores/gestor_usuario.py`, L14 | Expresión regular del email sin backtracking: el dominio se valida por trozos sin puntos | [#4](https://github.com/Adriotus2003/Proyecto-GPS-26-27-GB04/pull/4) |
| 5 | python:S4502 | Security · High | `Proyecto/app/__init__.py`, L21 | Se activa CSRFProtect de Flask-WTF y los 20 formularios POST llevan el token oculto | [#5](https://github.com/Adriotus2003/Proyecto-GPS-26-27-GB04/pull/5) |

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