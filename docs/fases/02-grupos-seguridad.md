# Fase 2. Grupos de seguridad

## 1. Creación de los Security Groups

He creado cinco grupos de seguridad para controlar las conexiones de nuestra infraestructura:

- SG-ALB
- SG-BASTION
- SG-ODOO
- SG-POSTGRES
- SG-EFS

## 2. Reglas de entrada

He configurado las reglas de entrada para controlar qué recursos pueden comunicarse entre sí.

- **SG-ALB:** permite conexiones HTTP por el puerto 80 desde cualquier dirección IPv4.
- **SG-BASTION:** permite conexiones SSH por el puerto 22 únicamente desde mi IP.
- **SG-ODOO:** permite HTTP desde SG-ALB y SSH desde SG-BASTION.
- **SG-POSTGRES:** permite conexiones PostgreSQL por el puerto 5432 desde SG-ODOO.
- **SG-EFS:** permite conexiones NFS por el puerto 2049 desde SG-ODOO.

## 3. Reglas de salida

He mantenido las reglas de salida predeterminadas de AWS en los cinco grupos de seguridad.

## 4. Objetivo de seguridad

El objetivo es limitar las conexiones entre los diferentes recursos y evitar que los servidores Odoo y la base de datos sean accesibles directamente desde Internet.