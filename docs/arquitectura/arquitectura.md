```bash

\#!/bin/bash

\# User-data para las instancias EC2 del Auto Scaling Group.

\# Se conecta a RDS y monta el EFS ya inicializado.

\# NO inicializa ni crea de nuevo la base de datos.



set -euo pipefail



\# ===== CONFIGURACIÓN DE NUESTRA ARQUITECTURA =====

DB\_HOST="database-1.crg40o88kwq2.us-east-1.rds.amazonaws.com"

DB\_PORT="5432"

DB\_NAME="odoo"

DB\_USER="odoo"

DB\_PASSWORD="odoo1994"

EFS\_DNS="fs-0edd328e1cb5396e1.efs.us-east-1.amazonaws.com"

ODOO\_VERSION="19.0"

\# ================================================



EFS\_MOUNT="/mnt/odoo-efs"



log() { echo "\[odoo-replica] $\*"; }

fail() { echo "\[odoo-replica] ERROR: $\*" >\&2; exit 1; }



log "Instalando Docker y NFS"

apt-get update -y

DEBIAN\_FRONTEND=noninteractive apt-get install -y docker.io nfs-common



mkdir -p "$EFS\_MOUNT" /opt/odoo/addons



log "Montando EFS compartido"

mount -t nfs4 -o nfsvers=4.1,hard,timeo=600,retrans=2,noresvport \\

&#x20; "${EFS\_DNS}:/" "$EFS\_MOUNT"



mountpoint -q "$EFS\_MOUNT" || fail "EFS no se ha montado"



printf '%s\\n' "${EFS\_DNS}:/ ${EFS\_MOUNT} nfs4 nfsvers=4.1,hard,timeo=600,retrans=2,noresvport,\_netdev 0 0" >> /etc/fstab



\# Evitar que Docker arranque antes que EFS después de reiniciar.

mkdir -p /etc/systemd/system/docker.service.d



cat > /etc/systemd/system/docker.service.d/odoo-efs.conf <<EOF

\[Unit]

RequiresMountsFor=${EFS\_MOUNT}

EOF



systemctl daemon-reload

systemctl enable --now docker



\# Esperar a que la primera instancia termine la inicialización.

log "Esperando a que la primera EC2 termine la inicialización"



READY=0



for intento in $(seq 1 120); do

&#x20; if \[\[ -f "$EFS\_MOUNT/.odoo-init-ready" \&\& -d "$EFS\_MOUNT/filestore/$DB\_NAME" ]]; then

&#x20;   READY=1

&#x20;   break

&#x20; fi

&#x20; sleep 5

done



\[\[ "$READY" == "1" ]] || fail "No hay instalación preparada en EFS"



log "Descargando y arrancando Odoo sin inicializar la base de datos"



docker pull "odoo:${ODOO\_VERSION}"



docker run -d \\

&#x20; --name odoo19 --restart unless-stopped \\

&#x20; -p 80:8069 -p 8072:8072 \\

&#x20; -e HOST="$DB\_HOST" \\

&#x20; -e PORT="$DB\_PORT" \\

&#x20; -e USER="$DB\_USER" \\

&#x20; -e PASSWORD="$DB\_PASSWORD" \\

&#x20; -e PGSSLMODE=require \\

&#x20; --mount "type=bind,src=$EFS\_MOUNT,dst=/var/lib/odoo" \\

&#x20; --mount "type=bind,src=/opt/odoo/addons,dst=/mnt/extra-addons" \\

&#x20; "odoo:${ODOO\_VERSION}" \\

&#x20; -d "$DB\_NAME" --db-filter="^${DB\_NAME}$" \\

&#x20; --proxy-mode --workers=2 --gevent-port=8072



log "Finalizado. Comprobar con docker ps y docker logs."

```

