# 1. Introducción a Prometheus y Grafana

**Prometheus** y **Grafana** forman una de las combinaciones más utilizadas para la monitorización de sistemas, servicios web y bases de datos. Juntos permiten recolectar métricas en tiempo real, almacenarlas como series temporales y visualizarlas en paneles interactivos con alertas automáticas.

## 1.1 ¿Qué aporta cada herramienta?

| Herramienta | Función principal | Puerto por defecto |
| --- | --- | --- |
| **Prometheus** | Recolecta métricas mediante *scraping* HTTP, las almacena como series temporales y permite consultarlas con **PromQL**. | `9090` |
| **Grafana** | Se conecta a Prometheus como fuente de datos para crear *dashboards* interactivos y gestionar alertas (por ejemplo, vía Gmail). | `3000` |
| **Exporters** | Agentes ligeros (`node_exporter`, `mysqld_exporter`, `apache_exporter`) que exponen métricas de cada servicio en formato Prometheus. | `9100` / `9104` / `9117` |

## 1.2 Arquitectura de monitorización

```mermaid
flowchart LR
    N["Node Exporter (:9100)"] -->|scrape HTTP| P["Prometheus (:9090)"]
    M["MySQLd Exporter (:9104)"] -->|scrape HTTP| P
    A["Apache Exporter (:9117)"] -->|scrape HTTP| P
    P -->|PromQL| G["Grafana (:3000)"]
    G -->|Alertas SMTP| E["Correo Gmail"]
```

![Arquitectura conjunta de Prometheus y Grafana](../img/captura-prometheus-grafana.png)

## 1.3 Flujo de trabajo de la práctica

1. **Despliegue base**: instalación de Prometheus (`9090`) y Grafana (`3000`) y conexión entre ambos.
2. **Monitorización de nodos**: recogida de métricas de CPU, RAM, disco y red con `node_exporter` (`9100`) en varios servidores.
3. **Pruebas y paneles**: generación de carga controlada (`stress-ng`, `iperf3`), consultas PromQL y creación de *dashboards*.
4. **Alertas y servicios**: notificaciones por correo con Gmail y monitorización específica de **MariaDB** (`9104`) y **Apache** (`9117`).
