# Fase 3: Bastion Host

## 1. Objetivo

Crear una instancia EC2 que nos permita acceder y administrar las futuras instancias privadas de Odoo mediante SSH, sin necesidad de exponerlas directamente a Internet.

## 2. Configuración de la instancia

Hemos creado una instancia EC2 con la siguiente configuración:

- **Nombre:** odoo-bastion
- **Sistema operativo:** Amazon Linux 2023
- **Tipo de instancia:** t3.micro
- **VPC:** odoo-vpc
- **Subred:** odoo-public-a
- **IP pública:** habilitada
- **Grupo de seguridad:** SG-BASTION
- **Par de claves:** vockey

## 3. Acceso SSH

Hemos utilizado PowerShell desde Windows para conectarnos a la instancia mediante SSH.

El usuario utilizado para la conexión es `ec2-user`.

Una vez conectados, hemos comprobado el acceso ejecutando el comando `whoami`, que devuelve `ec2-user`.

## 4. Función del Bastion

El Bastion actúa como punto de entrada para administrar los servidores privados.

El funcionamiento será el siguiente:

1. Nos conectamos desde nuestro ordenador al Bastion mediante su IP pública.
2. Desde el Bastion accedemos a las instancias privadas utilizando sus IP privadas.
3. Las instancias privadas no necesitan tener una IP pública para poder administrarlas.

El grupo de seguridad SG-ODOO permite conexiones SSH únicamente desde SG-BASTION.

## 5. Resultado

La instancia `odoo-bastion` está creada y funcionando. Hemos comprobado que podemos acceder a ella desde nuestro ordenador mediante SSH.

Con esto tenemos preparado el acceso de administración a nuestra infraestructura privada.

