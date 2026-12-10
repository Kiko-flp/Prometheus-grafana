# 9. Monitorización de bases de datos MariaDB

Ejercicio dedicado a la instalación, aseguramiento y monitorización de **MariaDB** mediante el exportador `prometheus-mysqld-exporter`, su integración en **Prometheus** y la visualización de métricas bajo carga en **Grafana**.

## 9.1 Instalación y aseguramiento de MariaDB

Tras instalar el servidor de bases de datos (`mariadb-server`), se ejecuta el asistente de seguridad para configurar la contraseña de `root`, eliminar los usuarios anónimos y deshabilitar el acceso remoto de `root`:

```bash
sudo apt update && sudo apt install -y mariadb-server
sudo mariadb-secure-installation
```

![Ejecución de mariadb-secure-installation](../img/captura-mariadb-install.png)

A continuación, comprueba el acceso al monitor de MariaDB como usuario `root`:

```bash
mariadb -u root -p
```

![Acceso al monitor de MariaDB](../img/captura-mariadb-acceso.png)

## 9.2 Creación del usuario de monitorización

Dentro del monitor de MariaDB, se crea un usuario específico (`exporter`) con límite de conexiones concurrentes y únicamente los permisos necesarios para recolectar métricas:

```sql
SELECT user, host FROM mysql.user;
SHOW GRANTS FOR 'root'@'localhost';

CREATE USER 'exporter'@'%' IDENTIFIED BY '<contraseña>' WITH MAX_USER_CONNECTIONS 3;
GRANT PROCESS, REPLICATION CLIENT, SELECT ON *.* TO 'exporter'@'%';
GRANT SLAVE MONITOR ON *.* TO 'exporter'@'%';
FLUSH PRIVILEGES;
```

| Privilegio / Límite | Finalidad |
| --- | --- |
| `MAX_USER_CONNECTIONS 3` | Limita las conexiones simultáneas que puede abrir el exportador. |
| `PROCESS` | Permite consultar los hilos y procesos activos en el servidor. |
| `REPLICATION CLIENT` / `SLAVE MONITOR` | Permite leer el estado de replicación. |
| `SELECT` | Permite consultar tablas de estado y rendimiento. |

![Creación del usuario exporter y asignación de privilegios en MariaDB](../img/captura-mariadb-usuarios.png)

## 9.3 Instalación y configuración de `prometheus-mysqld-exporter`

Instala el paquete del exportador para MySQL/MariaDB en el servidor:

```bash
sudo apt install -y prometheus-mysqld-exporter
```

Crea el fichero de credenciales `/etc/mysqld_exporter/.my.cnf` para que el exportador pueda autenticarse contra MariaDB sin exponer la contraseña en la línea de comandos:

```ini
[client]
user=exporter
password=<contraseña>
```

![Fichero de credenciales /etc/mysqld_exporter/.my.cnf](../img/captura-mariadb-credenciales.png)

Edita `/etc/default/prometheus-mysqld-exporter` para indicar la ruta al fichero de credenciales mediante `ARGS` y reinicia el servicio:

```ini
ARGS="--config.my-cnf=/etc/mysqld_exporter/.my.cnf"
```

```bash
sudo systemctl restart prometheus-mysqld-exporter
```

![Configuración de /etc/default/prometheus-mysqld-exporter](../img/captura-mariadb-conf.png)

Comprueba que el exportador responde correctamente accediendo desde el navegador al puerto `9104` (`http://172.26.2.59:9104`):

![Interfaz web de MySQLd Exporter en el puerto 9104](../img/captura-mariadb-exporter.png)

## 9.4 Integración en Prometheus

Añade el nuevo *job* `mariadb` en `/etc/prometheus/prometheus.yml` apuntando al puerto `9104` del servidor y reinicia Prometheus para aplicar la configuración:

```yaml
  - job_name: "mariadb"
    static_configs:
      - targets:
          - "172.26.2.59:9104"
        labels:
          instance: "mariadb"
```

```bash
sudo systemctl restart prometheus
```

En la interfaz web de Prometheus (`Status > Targets`), verifica que el *endpoint* `http://172.26.2.59:9104/metrics` aparece en estado **UP**:

![Target de MariaDB activo en Prometheus](../img/captura-prometheus-mariadb.png)

## 9.5 Pruebas de carga con `mysqlslap` y panel en Grafana

Para comprobar cómo refleja Grafana la actividad de la base de datos bajo carga, instala el paquete de compatibilidad que incluye `mysqlslap` y lanza una prueba con 200 conexiones concurrentes:

```bash
sudo apt install -y mariadb-client-compat

mysqlslap --user=root \
  --password=<contraseña> \
  --host=localhost \
  --concurrency=200 \
  --iterations=10 \
  --query="SELECT * FROM test_table" \
  --create-schema=testdb
```

| Parámetro | Descripción |
| --- | --- |
| `--concurrency=200` | Simula 200 clientes simultáneos realizando consultas. |
| `--iterations=10` | Repite la ejecución de la prueba 10 veces. |
| `--query` | Consulta SQL ejecutada durante la prueba de estrés. |
| `--create-schema=testdb` | Esquema de pruebas utilizado por `mysqlslap`. |

Durante la ejecución de `mysqlslap`, el panel de **Grafana** muestra el aumento inmediato en métricas como **Current QPS**, **MySQL Connections**, **MySQL Client Thread Activity**, **MySQL Questions** y **MySQL Thread Cache**:

![Métricas de MariaDB en Grafana durante la prueba de carga con mysqlslap](../img/captura-estresar-mariadb.png)
