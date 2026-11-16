# Product Backlog

En esta página se encuentra el catálogo de requisitos de **El Hogar del Hobbit**. 

## 1. Roles del sistema
| Rol | Permisos |
| :--- | :--- |
| **Visitante** | Consulta el catálogo, los eventos, el foro, las FAQs y el formulario de contacto. |
| **Cliente** | Tiene que tener cuenta activa y verificada: se inscribe en eventos, crea temas y responde en el foro, y recibe notificaciones. Las cuentas nuevas son siempre Clientes. |
| **Moderador** | Puede retirar mensajes del foro pero no puede bloquear cuentas ni gestionar usuarios, eventos o productos. |
| **Administrador** | Crea eventos y productos, actualiza el stock, borra mensajes y bloquea o desbloquea cuentas. |

## 2. Catálogo de Épicas

La prioridad se expresa con la escala MoSCoW y se justifica por valor, riesgo y dependencias, siguiendo esta regla:
| MoSCoW | Rango de escala |
| :--- | :--- |
| Must Have | 8-10 |
| Should Have | 5-7 |
| Could Have | 2-4 | 
| Won't Have | 0-1 |

| Identificador | Épica (Descripción) | Objetivos | Prioridad (MoSCoW) y Justificación | Est. (h) | Dependencias |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **EP-01** | **Gestión del Catálogo:** Permitir a cualquier persona ver, buscar y filtrar los productos disponibles, añadirlos a una cesta y completar una compra simulada. | G-01, G-04 | **Must:** Es la característica base del proyecto. | 44 | EP-06 |
| **EP-02** | **Gestión de Eventos:** Permitir consultar los próximos torneos y actividades del local, inscribirse en ellos y que el administrador los publique. | G-02, G-04 | **Must:** Es una característica base del proyecto. | 24 | EP-04 |
| **EP-03** | **Gestión de Foro:** Permite a los usuarios comunicarse y debatir mediante temas y respuestas de foro. | G-03, G-04 | **Should:** No es una característica crítica, pero aporta una comunicación adecuada para los usuarios. | 13 | EP-04 |
| **EP-04** | **Gestión de Usuarios:** Permite a los administradores gestionar las cuentas de usuarios y moderar los foros. | G-01, G-02, G-03, G-04 | **Must:** Es una característica base para el correcto funcionamiento del sistema. | 21 | EP-03 (solo US-10, que necesita US-07 y US-08) |
| **EP-05** | **Sistema de Notificaciones:** Permite el envío y recepción de notificaciones sobre eventos del local. | G-02, G-04 | **Could:** No es una funcionalidad base del proyecto pero sería un añadido extra. | 8 | EP-02, EP-04 |
| **EP-06** | **Gestión de Inventario:** Permitir a los administradores añadir productos al catálogo y mantener actualizado su stock. | G-01, G-04 | **Must:** Necesario para mantener la tienda actualizada con el stock real. | 13 | Ninguna |
| **EP-07** | **Soporte y contacto:** Permite a los usuarios consultar preguntas frecuentes o reportar una incidencia. | G-01, G-04 | **Should:** No es una funcionalidad base, pero permite mejorar la comunicación y la fiabilidad del proyecto. | 8 | Ninguna |

## 3. Historias de Usuario

| ID | Épica | Historia de Usuario | Prioridad (MoSCoW) y Justificación | Est. (h-p) | Predecesoras | Sprint | Responsable |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **US-01** | EP-01 | **Ver catálogo general:** Como usuario, quiero ver los productos disponibles para saber qué vende la tienda. | **Must:** Requisito fundamental para la visibilidad de la tienda. | 13 | Ninguna | IT-01 | Celia |
| **US-02** | EP-01 | **Buscar productos:** Como usuario, quiero buscar productos por nombre para encontrarlos rápidamente. | **Must:** Facilita la navegación en catálogos extensos. | 5 | US-01 | IT-03 | David |
| **US-03** | EP-01 | **Filtrar por categoría:** Como usuario, quiero filtrar productos por tipo para acotar la búsqueda. | **Should:** Mejora la usabilidad del catálogo. | 5 | US-01 | IT-03 | María Belén |
| **US-04** | EP-02 | **Ver calendario de eventos:** Como usuario, quiero ver un calendario con los próximos torneos y actividades. | **Must:** Es la base de la gestión de eventos. | 8 | Ninguna | IT-02 | Adrián |
| **US-05** | EP-02 | **Inscribirse en evento:** Como usuario con cuenta verificada, quiero apuntarme a un evento para asegurar mi plaza. | **Must:** Es la base de la gestión de eventos. | 8 | US-04, US-09 | IT-03 | José Antonio |
| **US-06** | EP-02 | **Añadir evento:** Como administrador, quiero crear la ficha de un nuevo evento. | **Must:** Esencial para crear y actualizar el catálogo de eventos. | 8 | Ninguna | IT-05 | Celia |
| **US-07** | EP-03 | **Crear tema en foro:** Como usuario con cuenta verificada, quiero crear un hilo de discusión para interactuar con la comunidad. | **Should:** Fomenta la interacción de los usuarios en el foro de la comunidad. | 8 | US-09 | IT-04 | David |
| **US-08** | EP-03 | **Responder en foro:** Como usuario con cuenta verificada, quiero responder en hilos existentes para participar en debates. | **Should:** Necesario para mantener activa la comunidad. | 5 | US-07, US-09 | IT-05 | Adrián |
| **US-09** | EP-04 | **Registro de usuario:** Como usuario invitado previamente, quiero activar una cuenta de cliente con email y contraseña para participar en la web. | **Must:** Obligatorio para poder interactuar con los eventos de la tienda. | 13 | Ninguna | IT-02 | Celia |
| **US-10** | EP-04 | **Moderar foro y bloquear cuentas:** Como administrador, quiero retirar mensajes que incumplan las normas o bloquear cuentas para proteger a la comunidad. | **Must:** Imprescindible para mantener el control. | 8 | US-07, US-08, US-09 | IT-06 | José Antonio |
| **US-11** | EP-05 | **Notificación de eventos:** Como usuario con cuenta activa, quiero recibir alertas internas cuando se publique un nuevo evento. | **Could:** Aporta más cercanía a la tienda, pero no es esencial para el funcionamiento. | 8 | US-04, US-06, US-09 | IT-06 | María Belén |
| **US-12** | EP-06 | **Añadir producto:** Como administrador, quiero crear la ficha de un nuevo producto para mostrarlo en tienda. | **Must:** Esencial para crear el catálogo de productos. | 8 | Ninguna | IT-03 | Adrián |
| **US-13** | EP-06 | **Modificar stock:** Como administrador, quiero actualizar las unidades disponibles de un artículo. | **Must:** Esencial para mantener el stock del iventario actualziado. | 5 | US-12 | IT-04 | María Belén |
| **US-14** | EP-07 | **Formulario de contacto:** Como usuario, quiero rellenar un formulario para enviar incidencias a la tienda. | **Should:** Ofrece una vía oficial de comunicación y ayuda. | 5 | Ninguna | IT-06 | Adrián |
| **US-15** | EP-07 | **Ver FAQs:** Como usuario, quiero leer una sección de preguntas frecuentes para resolver dudas rápidas. | **Should:** Reduce la carga de trabajo de soporte técnico. | 3 | Ninguna | IT-01 | María Belén |
| **US-16** | EP-01 | **Añadir productos a la cesta:** Como usuario, quiero añadir a una cesta los productos que tengo intención de comprar para no comprarlos de forma individual. | **Should:** Es un añadido que mejora la experiencia del usuario. | 8 | US-01 | IT-04 | José Antonio |
| **US-17** | EP-01 | **Simular compra:** Como usuario, quiero completar una compra simulada de los productos de mi cesta para ver el resultado de mi pedido. | **Must:** Es una funcionalidad base de la tienda, el usuario debe poder realizar pedidos en línea. | 13 | US-01, US-13, US-16 | IT-05 | Celia |

## 3.1. Tareas técnicas
| ID | Tarea técnica | Est. (h-p) | Sprint | Responsable |
|---|---|---|---|---|
| TK-001 | Arquitectura y proyecto base | 5 | IT-01 | José Antonio |
| TK-002 | Pipeline CI/CD y entorno de pruebas | 5 | IT-01 | Adrián |
| TK-003 | Release R1: regresión y despliegue | 3 | IT-02 | María Belén |
| TK-004 | Release R2: regresión y despliegue | 3 | IT-04 | Adrián |
| TK-005 | Release R3: regresión y despliegue final | 3 | IT-06 | Adrián |

### Resumen de la carga por prioridad
| Prioridad | Elementos | Carga (h) |
|---|---|---|
| Must | US-01, US-02, US-04, US-05, US-06, US-09, US-10, US-12, US-13, US-17 + TK-001 a TK-005 | 108 |
| Should | US-03, US-07, US-08, US-14, US-15, US-16 | 34 |
| Could | US-11 | 8 |
| **Total** | 17 historias + 5 tareas | **150** |


## 4. Diagrama de dependencias
Se ha definido el siguiente diagrama de dependencias de las historias de usuario para ver la estructura de estas de una forma más clara y visual:

```mermaid
graph LR
    US01["US-01 Ver catálogo"] --> US02["US-02 Buscar"]
    US01 --> US03["US-03 Filtrar"]
    US01 --> US16["US-16 Cesta"]
    US01 --> US17["US-17 Simular compra"]
    US12["US-12 Añadir producto"] --> US13["US-13 Modificar stock"]
    US13 --> US17
    US16 --> US17
    US04["US-04 Calendario"] --> US05["US-05 Inscribirse"]
    US04 --> US11["US-11 Notificaciones"]
    US06["US-06 Añadir evento"] --> US11
    US09["US-09 Registro"] --> US05
    US09 --> US07["US-07 Crear tema"]
    US09 --> US08["US-08 Responder"]
    US09 --> US10["US-10 Moderar y bloquear"]
    US09 --> US11
    US07 --> US08
    US07 --> US10
    US08 --> US10
    US14["US-14 Contacto"]
    US15["US-15 FAQs"]
```