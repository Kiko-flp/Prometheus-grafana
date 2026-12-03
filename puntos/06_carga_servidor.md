# 6. Pruebas de carga del servidor

Las pruebas de carga consisten en someter al servidor de forma controlada a una carga intensa de trabajo (CPU, memoria, disco y red) para comprobar cómo responden las métricas en **Prometheus** y **Grafana**.

## 6.1 Instalación de `stress-ng`

```bash
sudo apt update && sudo apt install -y stress-ng
```

## 6.2 Pruebas de CPU

Puedes lanzar una prueba con `stress` o `stress-ng` (usando `nproc` para detectar automáticamente el número de núcleos disponibles):

```bash
# Saturar 2 núcleos durante 60 segundos
stress --cpu 2 --timeout 60s

# Consultar el número de núcleos disponibles
nproc

# Saturar todos los núcleos disponibles durante 60 segundos
stress-ng --cpu $(nproc) --timeout 60s
```

| Parámetro | Descripción |
| --- | --- |
| `--cpu 2` / `--cpu $(nproc)` | Lanza procesos para saturar 2 o todos los núcleos de CPU. |
| `--timeout 60s` | Mantiene la prueba de carga durante 60 segundos. |

## 6.3 Pruebas de memoria (RAM)

Reserva y mantiene ocupada memoria virtual/RAM durante un tiempo determinado:

```bash
stress-ng --vm 1 --vm-bytes 1200M --vm-hang 0 --timeout 120s
```

| Parámetro | Descripción |
| --- | --- |
| `--vm 1` | Lanza 1 proceso de prueba de memoria. |
| `--vm-bytes 1200M` | Reserva 1200 MB de memoria. |
| `--vm-hang 0` | Mantiene la memoria asignada sin liberarla hasta finalizar el tiempo. |
| `--timeout 120s` | Duración de la prueba (120 segundos). |

## 6.4 Pruebas de disco

Genera escritura intensiva en disco para observar tanto **DISK IOPS** (operaciones de entrada/salida por segundo) como **DISK Throughput** (cantidad de datos transferidos por segundo):

```bash
stress-ng --hdd 1 --hdd-bytes 100M --timeout 60s
```

| Métrica de disco | Significado |
| --- | --- |
| **DISK IOPS** | Número de operaciones de lectura/escritura por segundo. |
| **DISK Throughput** | Volumen de datos leídos o escritos por segundo (MB/s o bytes/s). |

## 6.5 Pruebas de red con `iperf3`

Para medir el ancho de banda y generar tráfico de red entre nodos:

```bash
sudo apt install -y iperf3
```

1. En el servidor receptor (`172.26.2.59`), inicia `iperf3` en modo servidor:

```bash
iperf3 -s
```

2. Desde el servidor cliente, lanza la prueba apuntando a la IP del servidor:

```bash
iperf3 -c 172.26.2.59
```

## 6.6 Capturas de las pruebas

![Prueba de carga en el servidor 1](../img/captura-estresando.png)

![Prueba de carga en el servidor 2](../img/captura-estresando-2.png)

![Prueba de carga en el servidor 3](../img/captura-estresando-3.png)

![Prueba de carga en el servidor 4](../img/captura-estresando-4.png)