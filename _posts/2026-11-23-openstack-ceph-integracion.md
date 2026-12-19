---
layout: post
title: "Configurando Ceph para su integración con OpenStack"
date: 2026-11-23 00:00:00 +0100
categories: [OpenStack, Infraestructura]
tags: [openstack, ceph, rbd, cephx, kolla-ansible]
toc: true
mermaid: true
description: "Preparación de pools RBD, permisos CephX y ficheros de configuración para integrar Ceph con OpenStack mediante Kolla-Ansible."
---

*Construyendo una nube privada con OpenStack, Kolla-Ansible y Ceph — Parte 8*

## Introducción

Después de desplegar Ceph en los tres nodos. Ahora vamos a preparar el almacenamiento que utilizarán Glance, Cinder, Nova y Cinder Backup.

Crearemos un pool RBD para cada servicio, asignaremos los permisos con CephX y guardaremos en el bastión los ficheros que utilizará Kolla-Ansible.

## 1. Arquitectura de almacenamiento

Ceph proporcionará almacenamiento a los siguientes servicios de OpenStack:

| Servicio      | Pool      | Contenido                        |
| ------------- | --------- | -------------------------------- |
| Glance        | `images`  | Imágenes de sistemas operativos  |
| Cinder        | `volumes` | Volúmenes persistentes           |
| Nova          | `vms`     | Discos de las instancias         |
| Cinder Backup | `backups` | Copias de seguridad de volúmenes |

Cada servicio utilizará Ceph mediante RBD (RADOS Block Device).

```mermaid
flowchart TB
    subgraph OpenStack
        glance["Glance"]
        cinder["Cinder"]
        nova["Nova"]
        backup["Cinder Backup"]
    end
    glance -->|RBD| images["Pool images"]
    cinder -->|RBD| volumes["Pool volumes"]
    nova -->|RBD| vms["Pool vms"]
    backup -->|RBD| backups["Pool backups"]
    subgraph Ceph["Ceph · VLAN 30"]
        images --> rados["Ceph RADOS"]
        volumes --> rados
        vms --> rados
        backups --> rados
        rados --> node1["openstack-1 · OSD de 2 TB"]
        rados --> node2["openstack-2 · OSD de 2 TB"]
        rados --> node3["openstack-3 · OSD de 2 TB"]
    end
```

*Red de almacenamiento de Ceph en la VLAN 30 (`10.70.30.0/24`).*

Los cuatro pools compartirán los mismos OSD físicos.

Cada pool constituye una separación lógica del almacenamiento, permitiendo establecer políticas de replicación, permisos y cuotas independientes.

## 2. Funcionamiento de RBD en OpenStack

RBD permite almacenar dispositivos de bloques distribuidos sobre Ceph.

A diferencia de una arquitectura basada en almacenamiento NFS, los servicios OpenStack accederán directamente al almacenamiento distribuido mediante las librerías cliente de Ceph.

No será necesario desplegar servidores NFS, utilizar iSCSI ni montar sistemas de archivos compartidos en los tres nodos.

### Glance

Glance almacenará las imágenes de sistemas operativos en el pool `images`.

Estas imágenes servirán como origen para crear instancias y volúmenes.

### Nova

Nova utilizará el pool `vms` para almacenar los discos gestionados por su backend de imágenes RBD.

Al utilizar almacenamiento compartido, los discos estarán disponibles desde cualquiera de los nodos de computación.

Esto facilitará operaciones como la migración de instancias entre nodos, sin necesidad de transferir previamente todo el contenido de sus discos locales.

### Cinder

Cinder utilizará el pool `volumes` para proporcionar almacenamiento persistente a las instancias.

Los volúmenes podrán conectarse y desconectarse de las máquinas virtuales independientemente del nodo de computación en el que se encuentren.

QEMU y libvirt accederán directamente a los dispositivos RBD utilizando las credenciales correspondientes.

### Cinder Backup

Cinder Backup utilizará el pool `backups` para almacenar las copias de seguridad de los volúmenes.

En este laboratorio, el pool estará ubicado dentro del mismo clúster Ceph, nos servirá para validar la integración y las operaciones de backup y restauración.

## 3. Creación de los pools RBD

Desde el bastión nos conectamos a `openstack-1`. Allí utilizaremos la shell de `cephadm`.

```bash
ssh ubuntu@openstack-1
```

Abrimos la shell de Ceph.

```bash
sudo cephadm shell
```

Antes de tocar los pools, comprobamos el estado del clúster.

```bash
ceph -s
```

El clúster deberá encontrarse operativo, con los tres OSD disponibles.

### Creación de los pools

Creamos un pool para cada servicio.

```bash
ceph osd pool create images

ceph osd pool create volumes

ceph osd pool create vms

ceph osd pool create backups
```

Los pools utilizarán inicialmente la configuración predeterminada de replicación establecida durante el despliegue de Ceph.

### Inicialización RBD

Inicializamos los cuatro pools para RBD.

```bash
rbd pool init images

rbd pool init volumes

rbd pool init vms

rbd pool init backups
```

La inicialización prepara los pools para almacenar imágenes RBD y establece la asociación con esta aplicación.

Revisamos la configuración que ha quedado aplicada.

```bash
ceph osd pool ls detail
```

También se podrá consultar la configuración desde Ceph Dashboard, en el apartado de administración de pools.

## 4. Configuración de replicación

En el artículo anterior se establecieron tres réplicas por objeto, con un mínimo de dos para permitir operaciones de entrada y salida.

Aplicamos esos mismos valores a los cuatro pools.

```bash
for pool in images volumes vms backups; do
    ceph osd pool set "$pool" size 3
    ceph osd pool set "$pool" min_size 2
done
```

La configuración será:

| Pool    | size | min_size |
| ------- | ---: | -------: |
| images  |    3 |        2 |
| volumes |    3 |        2 |
| vms     |    3 |        2 |
| backups |    3 |        2 |

Todos los pools utilizarán una regla CRUSH que distribuya las réplicas entre nodos físicos diferentes.

Consultamos la regla CRUSH predeterminada.

```bash
ceph osd crush rule dump replicated_rule
```

Después comprobamos qué regla y qué valores utiliza cada pool.

```bash
for pool in images volumes vms backups; do
    ceph osd pool get "$pool" size
    ceph osd pool get "$pool" min_size
    ceph osd pool get "$pool" crush_rule
done
```

Con esta configuración, todos los servicios OpenStack utilizarán la misma política de redundancia.

## 5. Configuración de Placement Groups

Los Placement Groups (PG) son unidades lógicas utilizadas por Ceph para distribuir los objetos entre los OSD.

En versiones actuales de Ceph no es necesario establecer manualmente un número fijo de PG para cada pool si se utiliza el mecanismo de ajuste automático.

Habilitamos el ajuste automático de PG en los cuatro pools.

```bash
for pool in images volumes vms backups; do
    ceph osd pool set "$pool" pg_autoscale_mode on
done
```

Consultamos el estado del autoscaler.

```bash
ceph osd pool autoscale-status
```

Ceph ajustará el número de PG teniendo en cuenta la capacidad del clúster, las políticas de replicación y la utilización de los pools.

Cuando OpenStack comience a almacenar imágenes, volúmenes e instancias, se podrá revisar su distribución y ajustar los parámetros si fuese necesario.

## 6. Capacidad y aprovisionamiento de almacenamiento

El clúster dispone de tres SSD de aproximadamente 2 TB.

Con un factor de replicación de tres, la capacidad útil teórica será de aproximadamente 2 TB.

Esta capacidad será compartida por los cuatro pools.

```mermaid
flowchart TB
    raw["6 TB de capacidad bruta"] -->|Tres réplicas| usable["≈ 2 TB de capacidad útil teórica compartida"]
    usable --> images["images"]
    usable --> volumes["volumes"]
    usable --> vms["vms"]
    usable --> backups["backups"]
```

RBD permite utilizar aprovisionamiento ligero o *thin provisioning*.

Esto significa que un disco virtual de 100 GB no necesita ocupar inicialmente 100 GB de almacenamiento físico.

La capacidad se irá consumiendo a medida que se escriban datos.

No se establecerán cuotas en los pools durante el despliegue inicial.

Será necesario monitorizar el consumo real del almacenamiento, evitando que el aprovisionamiento lógico supere de forma incontrolada la capacidad física disponible.

Se podrá consultar la capacidad mediante:

```bash
ceph df

rados df

ceph osd df tree
```

## 7. Autenticación mediante CephX

CephX es el mecanismo de autenticación utilizado por Ceph.

Cada cliente dispone de una identidad y una clave que le permiten autenticarse ante el clúster.

Además, cada identidad dispone de un conjunto de capacidades, denominadas `caps`, que determinan las operaciones que puede realizar.

Crearemos una identidad CephX por servicio y le daremos acceso a los pools que necesite.

| Servicio      | Usuario CephX          |
| ------------- | ---------------------- |
| Glance        | `client.glance`        |
| Cinder        | `client.cinder`        |
| Nova          | `client.nova`          |
| Cinder Backup | `client.cinder-backup` |

Las capacidades estarán limitadas a los pools que necesite cada servicio.

### Matriz de permisos

| Usuario              | images | volumes | vms | backups |
| -------------------- | ------ | ------- | --- | ------- |
| client.glance        | RW     | —       | —   | —       |
| client.cinder        | RO     | RW      | —   | —       |
| client.nova          | RO     | —       | RW  | —       |
| client.cinder-backup | —      | RW      | —   | RW      |

Donde:

- RW: acceso de lectura y escritura.
- RO: acceso de solo lectura.
- —: sin acceso directo al contenido del pool.

Aunque Nova utilizará su propia identidad para gestionar los discos del pool `vms`, también necesitará disponer de las credenciales de Cinder para acceder a los volúmenes conectados a las instancias.

Kolla-Ansible se encargará posteriormente de configurar estas credenciales en los contenedores correspondientes.

## 8. Creación de usuarios CephX

Creamos los usuarios con los perfiles RBD de Ceph.

Estos perfiles simplifican la asignación de capacidades necesarias para operar con dispositivos de bloques.

### Usuario de Glance

Glance necesita acceso de lectura y escritura al pool `images`.

```bash
ceph auth get-or-create client.glance \
    mon 'profile rbd' \
    osd 'profile rbd pool=images' \
    mgr 'profile rbd pool=images'
```

### Usuario de Cinder

Cinder necesita gestionar los volúmenes del pool `volumes` y acceder en modo lectura al pool `images`.

```bash
ceph auth get-or-create client.cinder \
    mon 'profile rbd' \
    osd 'profile rbd pool=volumes, profile rbd-read-only pool=images' \
    mgr 'profile rbd pool=volumes'
```

El acceso de lectura a `images` permitirá utilizar imágenes almacenadas por Glance como origen para crear volúmenes.

### Usuario de Nova

Nova utilizará el pool `vms` para gestionar los discos de las instancias y tendrá acceso de lectura al pool `images`.

```bash
ceph auth get-or-create client.nova \
    mon 'profile rbd' \
    osd 'profile rbd pool=vms, profile rbd-read-only pool=images' \
    mgr 'profile rbd pool=vms'
```

El acceso a los volúmenes Cinder conectados a las instancias se realizará mediante las credenciales específicas de Cinder.

### Usuario de Cinder Backup

Se creará una identidad independiente para las operaciones de backup.

```bash
ceph auth get-or-create client.cinder-backup \
    mon 'profile rbd' \
    osd 'profile rbd pool=backups, profile rbd pool=volumes' \
    mgr 'profile rbd pool=backups, profile rbd pool=volumes'
```

Este usuario podrá gestionar las copias de seguridad y acceder a los volúmenes de origen o destino durante las operaciones correspondientes.

Los comandos anteriores generan y muestran las claves CephX. Estas claves no deberán publicarse ni incorporarse al repositorio Git.

### Comprobación de usuarios

Se comprobarán las identidades y sus capacidades:

```bash
ceph auth get client.glance

ceph auth get client.cinder

ceph auth get client.nova

ceph auth get client.cinder-backup
```

Cada usuario deberá disponer únicamente de las capacidades definidas anteriormente.

## 9. Exportación de configuración y credenciales

Kolla-Ansible necesitará disponer del fichero `ceph.conf` y de los keyrings correspondientes a cada servicio.

Estos ficheros se almacenarán inicialmente en el bastión `openstack-0`.

### Preparación del directorio

Desde el bastión:

```bash
mkdir -p ~/openstack-lab/config/ceph

chmod 700 ~/openstack-lab/config/ceph

cd ~/openstack-lab/config/ceph

umask 077
```

La estructura será:

```text
~/openstack-lab/config/ceph/
├── ceph.conf
├── ceph.client.glance.keyring
├── ceph.client.cinder.keyring
├── ceph.client.nova.keyring
└── ceph.client.cinder-backup.keyring
```

### Exportación de ceph.conf

Desde el bastión generamos por SSH un `ceph.conf` con el FSID y las direcciones de los monitores.

```bash
ssh ubuntu@openstack-1 \
    'sudo cephadm shell -- ceph config generate-minimal-conf' \
    > ceph.conf
```

Comprobamos el contenido del fichero.

```bash
cat ceph.conf
```

El fichero será similar a:

```text
[global]
fsid = xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
mon_host = [v2:10.70.30.11:3300/0,v1:10.70.30.11:6789/0] [v2:10.70.30.12:3300/0,v1:10.70.30.12:6789/0] [v2:10.70.30.13:3300/0,v1:10.70.30.13:6789/0]
```

El FSID y el contenido exacto del fichero serán generados por el propio clúster.

Los clientes utilizarán las direcciones de los MON correspondientes a la VLAN 30.

No será necesario copiar toda la configuración interna de los servicios Ceph.

### Exportación de los keyrings

Desde el bastión:

```bash
for user in glance cinder nova cinder-backup; do
    ssh ubuntu@openstack-1 \
        "sudo cephadm shell -- ceph auth get client.${user}" \
        > "ceph.client.${user}.keyring"
done
```

Se protegerán los permisos de los ficheros:

```bash
chmod 600 ceph.conf *.keyring
```

Se comprobará su existencia:

```bash
ls -l
```

Los keyrings tendrán una estructura similar a:

```text
[client.glance]
    key = CLAVE_CEPHX_GENERADA_POR_CEPH
    caps mon = "profile rbd"
    caps osd = "profile rbd pool=images"
    caps mgr = "profile rbd pool=images"
```

La clave mostrada es ficticia.

Los ficheros reales contienen credenciales válidas y deberán permanecer protegidos.

## 10. Preparación para Kolla-Ansible

Los pools, las identidades y los ficheros necesarios para la integración ya están disponibles.

Kolla-Ansible utilizará Ceph como un backend de almacenamiento externo.

El término externo hace referencia a que Ceph dispone de un ciclo de despliegue y administración independiente de Kolla-Ansible, aunque se ejecute sobre los mismos nodos físicos.

Usaremos estos parámetros como referencia cuando preparemos `globals.yml`.

```yaml
glance_backend_ceph: "yes"
cinder_backend_ceph: "yes"
nova_backend_ceph: "yes"

ceph_glance_pool_name: "images"
ceph_glance_user: "glance"

ceph_cinder_pool_name: "volumes"
ceph_cinder_user: "cinder"

ceph_nova_pool_name: "vms"
ceph_nova_user: "nova"

ceph_cinder_backup_pool_name: "backups"
ceph_cinder_backup_user: "cinder-backup"
```

Posteriormente, los ficheros se distribuirán dentro de la estructura de configuración personalizada de Kolla-Ansible:

```text
/etc/kolla/config/
├── glance/
│   ├── ceph.conf
│   └── ceph.client.glance.keyring
│
├── cinder/
│   ├── ceph.conf
│   ├── cinder-volume/
│   │   └── ceph.client.cinder.keyring
│   └── cinder-backup/
│       ├── ceph.client.cinder.keyring
│       └── ceph.client.cinder-backup.keyring
│
└── nova/
    ├── ceph.conf
    ├── ceph.client.nova.keyring
    └── ceph.client.cinder.keyring
```

Kolla-Ansible se encargará de incorporar estos ficheros en los contenedores correspondientes y configurar los secretos necesarios para el acceso mediante libvirt.

La activación de Cinder Backup y las variables definitivas se revisarán durante la preparación de `globals.yml`.

## 11. Validaciones finales

Revisamos desde la shell de Ceph la salud del clúster, los pools y el estado del autoscaler.

```bash
ceph -s

ceph df

ceph osd pool ls detail

ceph osd pool autoscale-status
```

También se podrá consultar desde Ceph Dashboard el estado de los pools, su capacidad y configuración.

Los siguientes elementos deberán estar preparados:

| Componente            | Estado esperado         |
| --------------------- | ----------------------- |
| Clúster Ceph          | HEALTH_OK               |
| Pool images           | Creado e inicializado   |
| Pool volumes          | Creado e inicializado   |
| Pool vms              | Creado e inicializado   |
| Pool backups          | Creado e inicializado   |
| Replicación           | size 3                  |
| Réplicas mínimas      | min_size 2              |
| PG autoscaler         | Habilitado              |
| Usuario Glance        | Creado                  |
| Usuario Cinder        | Creado                  |
| Usuario Nova          | Creado                  |
| Usuario Cinder Backup | Creado                  |
| ceph.conf             | Exportado al bastión    |
| Keyrings              | Exportados y protegidos |

Con estas comprobaciones, Ceph estará preparado para su integración con OpenStack.

## 12. Conclusiones

Con los pools inicializados y los keyrings en el bastión, ya tenemos los ficheros que necesitaremos para configurar el acceso a Ceph desde OpenStack. Las pruebas de creación de imágenes, volúmenes e instancias llegarán cuando estén desplegados los servicios.
