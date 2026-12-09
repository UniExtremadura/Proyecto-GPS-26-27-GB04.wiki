# 1. Objetivo y arquitectura

Se monitoriza la **web de El Hogar del Hobbit** para conocer en tiempo real cuántas visitas recibe, cuánto tarda en responder y si da errores.

```mermaid
flowchart LR
    A[Web Flask<br/>El Hogar del Hobbit] --> B[OpenTelemetry]
    B -->|envía los datos por internet| C[Grafana Cloud]
    C --> D[Métricas<br/>]
    C --> E[Logs<br/>]
    C --> F[Trazas<br/>]
    D --> G[Dashboard]
    E --> G
```

La web usa **OpenTelemetry** para mandar cada 10 segundos tres tipos de datos a Grafana Cloud:

| Tipo | Qué es | Ejemplo |
|---|---|---|
| Métricas | Números que cambian con el tiempo |
| Trazas | El recorrido de cada visita | 
| Logs | Los mensajes que escribe la web | 

# 2. Configuración

La dirección de Grafana y la clave van en el archivo `Proyecto/.env`. Pero este archivo no se sube a GitHub porque la clave es privada.

```properties
OTEL_SERVICE_NAME=hogar-del-hobbit
OTEL_RESOURCE_ATTRIBUTES=deployment.environment.name=practica,service.version=1.0.0
OTEL_EXPORTER_OTLP_ENDPOINT=https://otlp-gateway-prod-eu-west-8.aws-eu-west-3-0.grafana.net/otlp
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_EXPORTER_OTLP_HEADERS=Authorization=Basic%20<TOKEN>
OTEL_METRICS_EXPORTER=otlp
OTEL_TRACES_EXPORTER=otlp
OTEL_LOGS_EXPORTER=otlp
OTEL_METRIC_EXPORT_INTERVAL=10000
OTEL_SEMCONV_STABILITY_OPT_IN=http
MIEMBRO_EQUIPO=<nombre>
```

| Variable | Para qué sirve |
|---|---|
| `OTEL_SERVICE_NAME` | Nombre de la web en Grafana |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | Dirección de Grafana a la que se envían los datos |
| `OTEL_EXPORTER_OTLP_HEADERS` | La clave de acceso |
| `OTEL_METRIC_EXPORT_INTERVAL` | Envía los datos cada 10 segundos |
| `MIEMBRO_EQUIPO` | Nombre de quien arranca la web |

Para arrancar la web con la monitorización:

```powershell
cd Proyecto
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python run.py
```

# 3. Generación de tráfico

Hicimos un programa, `Proyecto/generar_trafico.py`, que simula personas usando la web. Con la web arrancada, en otro terminal:

```powershell
.venv\Scripts\python generar_trafico.py --usuarios 3 --minutos 15
```

Simula 3 personas a la vez durante 15 minutos. Miran el catálogo, buscan productos, ven eventos y el foro, inician sesión, compran, se apuntan a eventos, escriben en el formulario y entran en páginas que no existen. Los errores los provoca a propósito para que también se vean en el Dashboard.

<img width="1517" height="777" alt="Captura de pantalla 2026-12-02 110718" src="https://github.com/user-attachments/assets/9232769a-1137-4352-af1c-cc831aa00694" />

# 4. Dashboard

**Consultas** (`M` = `http_server_request_duration_seconds`, todas con `job="hogar-del-hobbit"`)

| # | Consulta |
|---|---|
| 1 | `sum(increase(M_count[$__range]))` |
| 2 | `histogram_quantile(0.95, sum by (le) (rate(M_bucket[$__range])))` |
| 3 | `100 * sum(increase(M_count{http_response_status_code=~"4..\|5.."}[$__range])) / sum(increase(M_count[$__range]))` |
| 4 | `sum(increase(M_sum[$__range])) / sum(increase(M_count[$__range]))` |
| 5 | `sum by (http_route) (rate(M_count[$__rate_interval]))` |
| 6 | `histogram_quantile(0.95, sum by (le) (rate(M_bucket[$__rate_interval])))`, igual con 0.50 y 0.99 |
| 7 | `sum by (http_response_status_code) (increase(M_count[$__range]))` |
| 8 | `topk(10, sum by (http_route) (increase(M_count[$__range])))` |
| 9 | `sum by (accion, resultado) (increase(hobbit_acciones_total[$__range]))` |
| 10 | `sum by (instance) (rate(M_count[$__rate_interval]))` |
| 11 | `{service_name="hogar-del-hobbit"}` (LogQL) |

| # | Panel | Qué mide | Tipo | Cómo leerlo |
|---|---|---|---|---|
| 1 | Peticiones atendidas | Cuántas visitas ha recibido la web | Stat | Cuanto más alto, más uso |
| 2 | Latencia p95 | Lo que tarda el 95 % de las visitas | Gauge | Verde si es menos de 0,2 s y rojo a partir de 0,5 s |
| 3 | Tasa de errores | Qué parte de las visitas acaba en error | Stat | Verde si es menos del 5 % |
| 4 | Tiempo medio de respuesta | Lo que tarda de media cada visita | Stat | Cuanto más bajo mejor |
| 5 | Peticiones por segundo por endpoint | Visitas de cada página | Time series | Se ve cómo sube y baja el tráfico |
| 6 | Tiempo de respuesta | Lo que tardan las visitas normales y las más lentas | Time series | Si las líneas suben, la web va lenta |
| 7 | Peticiones por código de estado | Cuántas visitas salieron bien, se redirigieron o dieron error | Pie chart | La mayoría deben salir bien |
| 8 | Total por endpoint | Las 10 páginas más visitadas | Bar gauge | La primera es la más usada |
| 9 | Acciones de los usuarios | Compras, inicios de sesión, inscripciones y mensajes | Table | Cuántas salieron bien (`ok`) y cuántas mal (`fallo`) |
| 10 | Peticiones por miembro del equipo | Visitas que llegan desde el ordenador de cada uno | Time series | Una línea por persona |

Capturas con tráfico real:

<img width="1522" height="901" alt="Captura de pantalla 2026-12-02 110351" src="https://github.com/user-attachments/assets/8dd23340-f0cb-48ad-ae8c-d9cd26a74b46" />

<img width="1517" height="910" alt="Captura de pantalla 2026-12-02 110402" src="https://github.com/user-attachments/assets/42ef40c4-f888-46ea-b489-827f53c4dc65" />

<img width="1518" height="898" alt="Captura de pantalla 2026-12-02 110512" src="https://github.com/user-attachments/assets/a2de1735-ccac-46fa-bd5a-cdbc3961823a" />

<img width="1496" height="421" alt="Captura de pantalla 2026-12-02 110623" src="https://github.com/user-attachments/assets/fd2146f0-855f-4bb1-b65d-d4e07f6ec6a6" />

<img width="1520" height="912" alt="Captura de pantalla 2026-12-02 110652" src="https://github.com/user-attachments/assets/86dadf7c-298f-4eb0-9c88-041e18bded9f" />

<img width="1517" height="777" alt="Captura de pantalla 2026-12-02 110718" src="https://github.com/user-attachments/assets/c4f0f731-73cb-451b-af53-42b01aaffb09" />

# 5. URL pública 

- **Dashboard público:** https://chippercarnation1743.grafana.net/public-dashboards/8e2f9efd32d84c998030c82d9e67fc65
- **JSON del Dashboard:** [docs/grafana/dashboard-hogar-del-hobbit.json](https://github.com/UniExtremadura/Proyecto-GPS-26-27-GB04/blob/main/docs/grafana/dashboard-hogar-del-hobbit.json)

Lo comprobamos en una ventana de incógnito, sin iniciar sesión:

<img width="1916" height="1002" alt="Captura de pantalla 2026-12-02 110755" src="https://github.com/user-attachments/assets/98784f47-03fc-4437-96f6-f377c499aec5" />


# 6. Problemas encontrados

| Problema | Cómo lo resolvimos |
|---|---|
| Con Flask la medición automática no funciona | Activamos la medición desde dentro de la web. |
| La clave de Grafana no puede estar en GitHub | Va en el `.env` y nos la pasamos por privado |
| Las pruebas no deben enviar datos a Grafana | La web solo envía datos si hay `.env` y nunca durante las pruebas |
| El panel de acciones salía con cada fila en una página | Lo pusimos en formato tabla |

# 7. Reparto de tareas

| Miembro | Tarea |
|---|---|
| David | Código en el repositorio y Wiki |
| María Belén | Cuenta de Grafana, Dashboard y URL pública |
| Celia, Adrián y José Antonio | Revisión y tráfico |
