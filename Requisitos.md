# Product Backlog

## 1. Catálogo de Épicas
Se han definido varias épicas e historias de usuario para obtener una primera lista detallada de requisitos que añadir al proyecto durante su desarrollo. Cada Épica tiene un identificador, una descripción y una justificación, además de la estimación en horas que podría tardarse en implementar la épica y sus dependencias.

Se ha utilizado como medida para identificar las prioridades la escala de MoSCoW, siguiendo la siguiente regla:
| MoSCoW | Rango de escala |
| :--- | :--- |
| Must Have | 8-10 |
| Should Have | 5-7 |
| Could Have | 2-4 | 
| Won't Have | 0-1 |

De esta forma, la tabla de épicas figura así:

| Identificador | Épica (Descripción) | Prioridad (MoSCoW) y Justificación | Est. (h) | Dependencias |
| :--- | :--- | :--- | :--- | :--- |
| **EP-01** | **Gestión del Catálogo:** Permitir a los usuarios explorar en la página de la tienda los productos disponibles. | **Must:** Es la característica base del proyecto. | 5 | Ninguna |
| **EP-02** | **Gestión de Eventos:** Permitir a los usuarios explorar los eventos activos en el local. | **Must:** Es una característica base del proyecto. | 5 | Ninguna |
| **EP-03** | **Gestión de Foro:** Permite a los usuarios interactuar entre ellos mediante mensajes de foro. | **Should:** No es una característica crítica, pero aporta una comunicación adecuada para los usuarios. | 3 | Ninguna |
| **EP-04** | **Gestión de Usuarios:** Permite a los administradores gestionar las cuentas de usuarios y moderar los foros. | **Must:** Es una característica base para el correcto funcionamiento del sistema. | 3,5 | Ninguna |
| **EP-05** | **Sistema de Notificaciones:** Permite el envío y recepción de notificaciones sobre eventos del local. | **Could:** No es una funcionalidad base del proyecto pero sería un añadido extra. | 1,5 | EP-02 |
| **EP-06** | **Gestión de Inventario:** Permitir a los administradores añadir, modificar y eliminar productos del catálogo de la tienda. | **Must:** Necesario para mantener la tienda actualizada con el stock real. | 3 | EP-01 |
| **EP-07** | **Soporte y contacto:** Permite a los usuarios reportar incidencias o consultar dudas. | **Should:** No es una funcionalidad base, pero permite mejorar la comunicación y la fiabilidad del proyecto. | 3 | Ninguna |

## 2. Historias de Usuario
A partir de las épicas de usuario, se han podido delimitar un conjunto de historias de usuarios. Estas historias de usuario tienen un identificador, la épica de la que derivan, una historia de usuario, una prioridad utilizando el esquema MoSCoW anteriormente descrito y la justificación de dicha historia, junto con la estimación en horas de la tarea y las dependencias que tiene.

| ID | Épica | Historia de Usuario | Prioridad (MoSCoW) y Justificación | Est. (h) | Dep. |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **US-01** | EP-01 | **Ver catálogo general:** Como usuario, quiero ver los productos disponibles para saber qué vende la tienda. | **Must:** Requisito fundamental para la visibilidad de la tienda. | 3 | Ninguna |
| **US-02** | EP-01 | **Buscar productos:** Como usuario, quiero buscar productos por nombre para encontrarlos rápidamente. | **Must:** Facilita la navegación en catálogos extensos. | 1 | US-01 |
| **US-03** | EP-01 | **Filtrar por categoría:** Como usuario, quiero filtrar productos por tipo para acotar la búsqueda. | **Should:** Mejora la usabilidad del catálogo. | 1 | US-01 |
| **US-04** | EP-02 | **Ver calendario de eventos:** Como usuario, quiero ver un calendario con los próximos torneos y actividades. | **Must:** Es la base de la gestión de eventos. | 2 | Ninguna |
| **US-05** | EP-02 | **Inscribirse en evento:** Como usuario, quiero apuntarme a un evento para asegurar mi plaza. | **Must:** Gestiona de forma adecuada las plazas de las actividades para los usuarios. | 1,5 | US-04 |
| **US-06** | EP-02 | **Añadir evento:** Como administrador, quiero crear la ficha de un nuevo evento. | **Must:** Esencial para crear y actualizar el catálogo de eventos. | 1,5 | Ninguna |
| **US-07** | EP-03 | **Crear tema en foro:** Como usuario, quiero crear un hilo de discusión para interactuar con la comunidad. | **Should:** Fomenta la interacción de los usuarios en el foro de la comunidad. | 1,5 | US-09 |
| **US-08** | EP-03 | **Responder en foro:** Como usuario, quiero responder en hilos existentes para participar en debates. | **Should:** Necesario para mantener activa la comunidad. | 1,5 | US-07, US-09  |
| **US-09** | EP-04 | **Registro de usuario:** Como usuario, quiero crear una cuenta con email y contraseña para registrarme en la web. | **Must:** Obligatorio para poder interactuar con los eventos de la tienda. | 2 | Ninguna |
| **US-10** | EP-04 | **Moderar foro:** Como administrador, quiero poder eliminar mensajes o bloquear cuentas que incumplan las normas. | **Must:** Imprescindible para mantener el control. | 1,5 | US-06 |
| **US-11** | EP-05 | **Notificación de eventos:** Como usuario, quiero recibir alertas cuando se publique un nuevo evento. | **Could:** Aporta más cercanía a la tienda, pero no es esencial para el funcionamiento. | 1,5 | US-04, US-06 |
| **US-12** | EP-06 | **Añadir producto:** Como administrador, quiero crear la ficha de un nuevo producto para mostrarlo en tienda. | **Must:** Esencial para crear el catálogo de productos. | 2 | Ninguna |
| **US-13** | EP-06 | **Modificar stock:** Como administrador, quiero actualizar las unidades disponibles de un artículo. | **Must:** Mantiene el stock del inventario actualizado. | 1 | US-12 |
| **US-14** | EP-07 | **Formulario de contacto:** Como usuario, quiero rellenar un formulario para enviar incidencias a la tienda. | **Should:** Ofrece una vía oficial de comunicación y ayuda. | 1 | Ninguna |
| **US-15** | EP-07 | **Ver FAQs:** Como usuario, quiero leer una sección de preguntas frecuentes para resolver dudas rápidas. | **Should:** Reduce la carga de trabajo de soporte técnico. | 2 | Ninguna |
| **US-16** | EP-01 | **Añadir productos a la cesta:** Como usuario quiero añadir a una cesta los productos que tengo intención de comprar para no comprarlos de forma individual. | **Should:** Es un añadido que mejora con creces la experiencia del usuario. | 1 | US-01 |
| **US-17** | EP-01 | **Compra:** Como usuario quiero poder comprar los productos con el método de pago que quiera entre los diferentes disponibles. | **Must:** Es una funcionalidad base de la tienda, el usuario debe poder realizar pedidos en línea. | 1.5 | US-01, US-13 |

## Diagrama de dependencias
Se ha definido el siguiente diagrama de dependencias de las historias de usuario para ver la estructura de estas de una forma más clara y visual:

![Dependencias](https://drive.google.com/file/d/1oRvcdhVe4Tl9OCPh_lqaB2tJVFM1Xzrr/view?usp=drive_link)
