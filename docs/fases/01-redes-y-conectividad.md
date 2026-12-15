# Fase 1. Red y conectividad

## 1. Creación de la VPC

Se ha creado una VPC llamada `odoo-vpc` en la región de AWS `us-east-1` (Norte de Virginia).

La VPC utiliza el rango CIDR `10.100.0.0/16`.

## 2. Subredes

He creado 6 subredes dentro de la VPC, repartidas entre dos zonas de disponibilidad (us-east-1a y us-east-1b).

- 2 subredes públicas: para los recursos que necesitan acceso directo a Internet.
- 2 subredes privadas de aplicación: para los servidores Odoo.
- 2 subredes privadas de datos: para la base de datos y el almacenamiento.

Cada subred utiliza un rango CIDR `/24`.

## 3. Conexión a Internet

He creado un Internet Gateway llamado `odoo-igw` y lo he asociado a la VPC.

También he creado una tabla de rutas pública (`odoo-public-rt`) y la he asociado a las dos subredes públicas.

He añadido la ruta `0.0.0.0/0` hacia el Internet Gateway para permitir la salida a Internet.

## 4. Conexión de las subredes privadas

He creado un NAT Gateway llamado `odoo-nat-a` en la subred pública `odoo-public-a`.

También he creado una tabla de rutas privada (`odoo-private-app-rt`) para las subredes de aplicación y otra (`odoo-data-rt`) para las subredes de datos.

Las subredes de aplicación utilizarán el NAT Gateway para salir a Internet, mientras que las subredes de datos solo tendrán comunicación dentro de la VPC.