# 10. Monitorización del servidor web Apache

Ejercicio dedicado a la instalación y monitorización de un servidor web **Apache HTTP Server** (`apache2`) mediante el exportador `prometheus-apache-exporter`, su integración en **Prometheus** y la visualización de métricas bajo carga en **Grafana**.

## 10.1 Instalación de Apache y habilitación de `mod_status`

Instala el servidor web Apache y habilita el módulo `status`, necesario para exponer las estadísticas internas del servidor en `/server-status?auto`:

```bash
sudo apt update && sudo apt install -y apache2
sudo a2enmod status
sudo systemctl enable --now apache2
sudo systemctl status apache2
```

Comprueba que el *endpoint* de estado local responde correctamente:

```bash
curl -s http://localhost/server-status?auto | head -n 15
```

![Estado del servicio Apache y endpoint server-status](../img/captura-apache-status.png)

| Recurso / Puerto | Descripción |
| --- | --- |
| `80` | Puerto HTTP predeterminado de Apache. |
| `http://localhost/server-status?auto` | Endpoint de métricas internas consumido por el exportador. |
| `/etc/apache2/mods-enabled/status.conf` | Configuración de acceso a `server-status` (restringido a `localhost`). |

## 10.2 Instalación y configuración de `prometheus-apache-exporter`

Instala el exportador de Apache para Prometheus:

```bash
sudo apt install -y prometheus-apache-exporter
```

En `/etc/default/prometheus-apache-exporter`, el exportador ya apunta por defecto a `http://localhost/server-status?auto` (por lo que `ARGS=""` funciona sin cambios adicionales en Debian):

```ini
ARGS=""
```

Habilita, inicia y comprueba el estado del servicio:

```bash
sudo systemctl enable --now prometheus-apache-exporter
sudo systemctl status prometheus-apache-exporter
```

| Puerto / Recurso | Descripción |
| --- | --- |
| `9117` | Puerto por defecto de `prometheus-apache-exporter`. |
| `http://172.26.2.59:9117/metrics` | Endpoint de métricas en formato Prometheus. |

![Interfaz web de Apache Exporter en el puerto 9117](../img/captura-apache-exporter.png)

## 10.3 Integración en Prometheus

Añade el nuevo *job* `apache` en `/etc/prometheus/prometheus.yml` apuntando al puerto `9117` del servidor (`172.26.2.59`) y reinicia Prometheus para aplicar la configuración:

```yaml
  - job_name: "apache"
    static_configs:
      - targets:
          - "172.26.2.59:9117"
        labels:
          instance: "apache"
```

```bash
sudo systemctl restart prometheus
```

En la interfaz web de Prometheus (`http://172.26.2.59:9090/classic/targets`), verifica que el *target* `http://172.26.2.59:9117/metrics` aparece en estado **UP**:

![Target de Apache activo en Prometheus](../img/captura-prometheus-apache.png)

## 10.4 Consultas PromQL y panel en Grafana

Principales métricas disponibles para crear paneles en Grafana (o importar un *dashboard* de Apache como el ID `3894`):

| Consulta PromQL | Descripción |
| --- | --- |
| `apache_up` | Indica si el servidor Apache está accesible (`1`) o caído (`0`). |
| `rate(apache_accesses_total[1m])` | Peticiones HTTP atendidas por segundo en el último minuto. |
| `rate(apache_sent_kilobytes_total[1m])` | Tráfico saliente en KB/s. |
| `apache_workers{state="busy"}` | Número de trabajadores (*workers*) procesando peticiones activamente. |
| `apache_workers{state="idle"}` | Número de trabajadores inactivos en espera. |

## 10.5 Pruebas de carga con `ab` (ApacheBench)

Para generar tráfico HTTP controlado y comprobar la respuesta de las gráficas en Grafana, utiliza la herramienta `ab` incluida en `apache2-utils`:

```bash
sudo apt install -y apache2-utils
ab -n 10000 -c 100 http://172.26.2.59/
```

| Parámetro | Descripción |
| --- | --- |
| `-n 10000` | Número total de peticiones HTTP a realizar. |
| `-c 100` | Número de peticiones simultáneas (concurrencia). |

![Prueba de carga sobre Apache con ApacheBench](../img/captura-estresar-apache.png)

![Gráfica de peticiones por segundo en Prometheus tras la prueba de carga](../img/captura-apache-grafica.png)
