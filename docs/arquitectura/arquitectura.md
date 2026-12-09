# Arquitectura de la infraestructura

## 1. Descripción general

El proyecto consiste en desplegar Odoo 19 en Amazon Web Services (AWS), utilizando una arquitectura de tres capas y alta disponibilidad.

## 2. Objetivos de diseño

- Separar la capa de red, aplicación y datos.
- Distribuir los recursos entre dos zonas de disponibilidad.
- Permitir el acceso público a Odoo mediante un balanceador de carga.
- Mantener los servidores de aplicación y la base de datos en subredes privadas.
- Compartir los archivos de Odoo mediante Amazon EFS.
- Garantizar la disponibilidad de la base de datos mediante Amazon RDS Multi-AZ.

## 3. Servicios AWS previstos

| Servicio | Función |
|---|---|
| Amazon VPC | Red privada de la infraestructura |
| Amazon EC2 | Servidores de aplicación |
| Application Load Balancer | Distribución del tráfico |
| Auto Scaling | Escalabilidad y autorreparación |
| Amazon RDS | Base de datos PostgreSQL |
| Amazon EFS | Almacenamiento compartido |

## 4. Zonas de disponibilidad

La infraestructura se distribuirá entre dos zonas de disponibilidad de la región Norte de Virginia (us-east-1).