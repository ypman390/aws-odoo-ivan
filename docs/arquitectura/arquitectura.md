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

## 5. Diseño de red

### Red privada

- Nombre: odoo-vpc
- Región: us-east-1
- Rango CIDR: 10.100.0.0/16

### Distribución de subredes

| Subred | Zona | CIDR |
|---|---|---|
| Pública A | us-east-1a | 10.100.1.0/24 |
| Pública B | us-east-1b | 10.100.2.0/24 |
| Aplicación A | us-east-1a | 10.100.3.0/24 |
| Aplicación B | us-east-1b | 10.100.4.0/24 |
| Datos A | us-east-1a | 10.100.5.0/24 |
| Datos B | us-east-1b | 10.100.6.0/24 |

## 6. Direccionamiento IP

### Rango de la VPC

La VPC utilizará el rango CIDR 10.100.0.0/16.

Este rango dispone de 65.536 direcciones IPv4 posibles.

### División en subredes

Cada subred utilizará una máscara /24, que proporciona 256 direcciones IPv4 totales.

AWS reserva 5 direcciones por subred, dejando 251 direcciones asignables.

### Distribución

Se crearán 6 subredes /24 distribuidas entre dos zonas de disponibilidad.