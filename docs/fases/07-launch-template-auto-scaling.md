# Fase 7: Launch Template y Auto Scaling Group

En esta fase he configurado un Launch Template para automatizar la creación de nuevas instancias EC2 que ejecutan Odoo 19 mediante Docker.

He creado el Launch Template `odoo-launch-template` utilizando Ubuntu Server 24.04 LTS, una instancia `t3.small` y el grupo de seguridad `SG-ODOO`.

He configurado el User Data con el script `odoo_ec2_02_y_siguientes.sh`, que instala Docker, monta el sistema de archivos EFS y conecta Odoo con la base de datos PostgreSQL de RDS.

Después he creado el Auto Scaling Group `odoo-asg` con estas características:

- Instancias mínimas: 2.
- Instancias deseadas: 2.
- Instancias máximas: 4.
- Subredes privadas de aplicación en dos zonas de disponibilidad.
- Application Load Balancer y Target Group asociados.
- Comprobaciones de estado mediante ELB.
- Política de escalado basada en una utilización media de CPU del 50 %.

Durante las pruebas tuve que corregir el User Data del Launch Template, ya que inicialmente había incluido las marcas de formato Markdown y el script no se ejecutaba correctamente. Creé una segunda versión del Launch Template y actualicé el Auto Scaling Group.

Finalmente comprobé que las dos instancias se encuentran en estado Healthy, que ambas ejecutan el contenedor Docker `odoo19` y que la aplicación es accesible mediante el DNS del Application Load Balancer.