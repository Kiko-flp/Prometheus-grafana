# 5. Monitorización de varios servidores

Para recoger métricas del sistema operativo (CPU, memoria, disco y red) en múltiples nodos se utiliza **Node Exporter** en el puerto `9100`.

## 5.1 Instalación de Node Exporter en los nodos

```bash
sudo systemctl enable --now prometheus-node-exporter
sudo systemctl status prometheus-node-exporter
```

![Estado de Node Exporter](../img/captura-node-exporter.png)

## 5.2 Declaración de múltiples nodos en Prometheus

En [prometheus-2.yml](../ficheros/prometheus-2.yml) se definen los objetivos bajo el trabajo `node_exporter`:

```yaml
  - job_name: "node_exporter"
    static_configs:
      - targets:
          - "172.26.2.59:9100"
          - "172.26.2.109:9100"
          - "172.26.2.209:9100"
```

Tras modificar la configuración, reinicia Prometheus para aplicar los cambios:

```bash
sudo systemctl restart prometheus
```

## 5.3 Servidores monitorizados

Además del servidor principal (`172.26.2.59`), se han añadido dos nodos remotos con **Node Exporter** en el puerto `9100`:

| Servidor | Dirección IP | Puerto |
| --- | --- | --- |
| **Uganda** | `172.26.2.109` | `9100` |
| **Papúa Nueva Guinea** | `172.26.2.209` | `9100` |