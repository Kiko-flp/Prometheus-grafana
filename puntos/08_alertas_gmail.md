# 8. Alertas por correo electrónico con Gmail

Configuración de notificaciones por correo electrónico en Grafana mediante el servidor SMTP de Gmail y creación de reglas de alerta.

## 8.1 Configuración SMTP en `/etc/grafana/grafana.ini`

Edita el fichero `/etc/grafana/grafana.ini` y descomenta/configura la sección `[smtp]`:

```bash
sudo nano /etc/grafana/grafana.ini
```

```ini
[smtp]
enabled = true
host = smtp.gmail.com:587
user = tu_usuario@gmail.com
password = <contraseña_de_aplicacion>
skip_verify = yes
from_address = tu_usuario@gmail.com
from_name = Grafana
```

| Parámetro | Valor |
| --- | --- |
| `enabled` | `true` para activar el envío de correos. |
| `host` | `smtp.gmail.com:587` |
| `user` / `from_address` | Cuenta de correo emisora. |
| `password` | Contraseña de aplicación (*App Password*) generada en la cuenta de Google. |
| `skip_verify` | `yes` |
| `from_name` | `Grafana` |

Tras guardar los cambios, reinicia el servicio de Grafana para aplicar la configuración:

```bash
sudo systemctl restart grafana-server
```

![Configuración de SMTP en /etc/grafana/grafana.ini](../img/captura-grafana-gmail.png)

## 8.2 Punto de contacto (*Contact point*) y prueba de envío

En la interfaz web de Grafana, accede a **Alerting > Contact points** (o **Notification configuration**) y crea un punto de contacto de tipo **Email** indicando las direcciones destinatarias.

Pulsa **Test** > **Send test notification** para comprobar que el correo de prueba se envía correctamente:

![Prueba de envío de notificación en Grafana](../img/captura-grafana-testeo.png)

## 8.3 Regla de alerta y comprobación en Gmail

Como prueba de funcionamiento, se crea una regla de alerta (**Alto uso de ram**) sobre la métrica de memoria disponible en MiB:

```promql
node_memory_MemAvailable_bytes/1024^2
```

| Ajuste de la alerta | Valor |
| --- | --- |
| **Nombre** | `Alto uso de ram` |
| **Condición (*Threshold*)** | `Is below 400` |
| **Intervalo de evaluación** | `Every 1m` |

Al superar la carga de memoria y bajar de `400` MiB disponibles, la alerta pasa al estado **Firing** y Grafana envía la notificación al correo de Gmail configurado:

![Alerta Firing en Grafana y notificación recibida en Gmail](../img/captura-grafana-testeo-alerta.png)
