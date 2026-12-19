# Fase 6. Application Load Balancer y Target Group

## 1. Target Group

He creado el grupo de destino `odoo-tg`, configurado para recibir tráfico HTTP por el puerto 80.

He registrado la instancia `odoo-app-1` y configurado la comprobación de salud para verificar que Odoo está funcionando.

## 2. Application Load Balancer

He creado el balanceador `odoo-alb` con acceso desde Internet, utilizando las dos subredes públicas.

He asociado el grupo de seguridad `SG-ALB` y configurado el listener HTTP en el puerto 80 para enviar las peticiones al Target Group `odoo-tg`.

## 3. Comprobaciones

He comprobado que la instancia aparece como `Healthy` y que puedo acceder correctamente a Odoo utilizando el DNS del balanceador.

## 4. Resultado

Odoo ya es accesible desde Internet a través del Application Load Balancer, sin necesidad de asignar una IP pública a la instancia EC2.

