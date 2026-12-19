# Fase 5. RDS y primera instancia de Odoo

## 1. Amazon RDS

He creado una base de datos PostgreSQL en Amazon RDS llamada `database-1`, con la base de datos `odoo` y el usuario `odoo`.

He configurado el despliegue Multi-AZ y he comprobado que puedo conectarme desde la instancia EC2.

## 2. Primera instancia de Odoo

He preparado la instancia EC2 `odoo-app-1` con Ubuntu 24.04 e instalado Docker.

He ejecutado el script `odoo_ec2_01_inicializar.sh` para instalar y configurar Odoo 19.

La aplicación utiliza RDS para guardar la base de datos y EFS para almacenar los archivos.

## 3. Comprobaciones

He comprobado que:

- La conexión con RDS funciona.
- EFS está montado correctamente.
- El contenedor `odoo19` está en ejecución.
- Odoo responde correctamente a las peticiones HTTP.

## 4. Resultado

He conseguido poner en marcha Odoo 19 en una instancia EC2 privada, conectado a RDS y utilizando EFS como almacenamiento compartido.

La siguiente fase será configurar el balanceador de carga y el escalado automático.

