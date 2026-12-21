### Prueba 1: Persistencia

He instalado la aplicación Facturación en Odoo y he creado una factura de proveedor para TECH SUPPLIES S.L.

He adjuntado el archivo `factura_demo.jpg` a la factura y la he publicado.

Después he recargado varias veces la página y he comprobado que la factura y su archivo adjunto siguen disponibles.

Con esta prueba he comprobado la persistencia de los datos en RDS y del almacenamiento compartido de Odoo.

### Prueba 2: Autorreparación

He terminado manualmente una de las instancias EC2 gestionadas por el Auto Scaling Group `odoo-asg`.

El grupo ha detectado que faltaba una instancia y ha creado automáticamente otra utilizando el Launch Template versión 2.

La nueva instancia `i-0c747acc3cf5b6496` se ha creado en la zona de disponibilidad `us-east-1a` y ha alcanzado los estados `InService` y `Healthy`.

También he comprobado mediante el comando `sudo docker ps` que el contenedor `odoo19` se ha iniciado correctamente.

Con esta prueba he comprobado que el Auto Scaling Group puede sustituir automáticamente una instancia terminada y recuperar la capacidad deseada de la infraestructura.

### Prueba 3: Escalado automático

He modificado la capacidad deseada del Auto Scaling Group `odoo-asg`, pasando de 2 a 3 instancias.

El grupo ha creado automáticamente una nueva instancia EC2 utilizando el Launch Template versión 2.

La nueva instancia `i-004df9525263fc0f9` se ha creado en la zona de disponibilidad `us-east-1a` y ha alcanzado los estados `InService` y `Healthy`.

Con esta prueba he comprobado que el Auto Scaling Group puede aumentar la capacidad de la infraestructura.

### Prueba 4: Failover de la base de datos

He realizado un reinicio de la instancia RDS `database-1` utilizando la opción `Reboot with failover`.

Durante el proceso, RDS pasó al estado `Rebooting` y posteriormente volvió a `Available`.

Mientras se realizaba el failover, comprobé que Odoo seguía siendo accesible mediante el DNS del Application Load Balancer.

El proceso tardó aproximadamente 1 minuto.

Con esta prueba he comprobado el funcionamiento del despliegue Multi-AZ de RDS y su capacidad para cambiar a la instancia standby.

*Nota: el tiempo es una estimación basada en mi observación.*

