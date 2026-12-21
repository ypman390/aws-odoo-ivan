# Fase 3: Bastion Host

## 1. Objetivo

He creado una instancia Bastion para poder acceder por SSH a las máquinas privadas sin tener que exponerlas a Internet.

## 2. Configuración

He creado una instancia EC2 con estos datos:

- **Nombre:** odoo-bastion
- **Sistema operativo:** Amazon Linux 2023
- **Tipo:** t3.micro
- **VPC:** odoo-vpc
- **Subred:** odoo-public-a
- **IP pública:** habilitada
- **Grupo de seguridad:** SG-BASTION
- **Par de claves:** vockey

## 3. Acceso SSH

Me he conectado a la instancia desde PowerShell utilizando SSH y el usuario `ec2-user`.

He comprobado la conexión ejecutando el comando `whoami`, que devuelve el usuario `ec2-user`.

## 4. Resultado

He comprobado que puedo acceder al Bastion desde mi ordenador y utilizarlo como punto de entrada para conectarme a las instancias privadas mediante sus IP privadas.

De esta forma, las máquinas privadas no necesitan tener una IP pública para poder administrarlas.