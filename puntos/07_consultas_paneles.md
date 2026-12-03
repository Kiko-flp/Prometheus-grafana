# 7. Consultas personalizadas y paneles

Creación de consultas en **PromQL** y diseño de paneles personalizados en Grafana.

## 7.1 Consultas PromQL habituales

| Métrica / Consulta | Descripción |
| --- | --- |
| `up` | Indica si cada *target* está accesible (`1`) o caído (`0`). |
| `node_cpu_seconds_total` | Tiempo acumulado de CPU por núcleo y modo (`idle`, `user`, `system`, etc.). |
| `rate(node_cpu_seconds_total{mode="idle"}[5m]) * 100` | Porcentaje medio de tiempo que la CPU permanece inactiva en los últimos 5 minutos. |
| `node_memory_MemAvailable_bytes` | Memoria disponible en el nodo (incluyendo caché y buffers recuperables). |

![Consultas PromQL en Prometheus](../img/captura-consultas.png)

![Panel de Grafana con métricas de Prometheus](../img/captura-grafana-dashboard.png)

## 7.2 Ejercicio práctico: Dashboard personalizado

Paneles creados en el dashboard personalizado (exportado en [kikomaquinote.json](../ficheros/kikomaquinote.json)):

### 1. CPU — Porcentaje de uso de CPU del sistema

```promql
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

### 2. Memoria (RAM) — Porcentaje de memoria libre

```promql
(node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100
```

### 3. Disco — Actividad de escritura por segundo

* **Operaciones de escritura por segundo (IOPS) agrupadas por servidor:**

```promql
sum by (instance) (rate(node_disk_writes_completed_total[5m]))
```

* **Bytes escritos por segundo agrupados por servidor:**

```promql
sum by (instance) (rate(node_disk_written_bytes_total[5m]))
```

### 4. Red — Tasa de bytes recibidos en la interfaz principal (último minuto)

```promql
rate(node_network_receive_bytes_total{device="eth0"}[1m])
```

*(Sustituye `eth0` por el nombre de la interfaz principal de tu sistema, o usa `{device!="lo"}` para excluir únicamente la interfaz local).*

![Dashboard personalizado en Grafana](../img/captura-tarea-7.png)
