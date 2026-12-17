# Fase 4: Amazon EFS

He creado un sistema de archivos compartido llamado `odoo-efs`.

- **Tipo:** Regional.
- **VPC:** odoo-vpc.
- **Rendimiento:** General Purpose.
- **Throughput:** Elastic.
- **Cifrado:** Activado.

He creado dos puntos de montaje:
- `odoo-app-a` (us-east-1a).
- `odoo-app-b` (us-east-1b).

He utilizado el grupo de seguridad `SG-EFS`, que permite conexiones NFS por el puerto 2049 desde `SG-ODOO`.

**Función:** permitir que todas las instancias Odoo accedan a los mismos archivos, aunque estén en distintas zonas de disponibilidad.

