---
layout: post
title: "Preparando los nodos Ubuntu 24.04 para OpenStack y Ceph"
date: 2026-11-21 00:00:00 +0100
categories: [OpenStack, Infraestructura]
tags: [openstack, ceph, ubuntu, netplan, lacp, docker]
toc: true
description: "Preparación de los tres nodos Ubuntu del laboratorio OpenStack con Netplan, LACP y las comprobaciones de red, almacenamiento y virtualización."
---

*Construyendo una nube privada con OpenStack, Kolla-Ansible y Ceph — Parte 6*

## Introducción

En el post anterior construimos las imágenes de OpenStack y las publicamos en el registro del bastión. Ahora vamos a preparar los tres nodos físicos para ejecutar Ceph y los servicios de OpenStack.

Partimos de Ubuntu Server 24.04 LTS, Docker operativo y acceso SSH desde el bastión. Configuraremos el bond LACP y las VLAN que definimos en el diseño de red. Después identificaremos el SSD destinado a Ceph en cada nodo y comprobaremos que los tres tienen acceso al registro y soporte para KVM.

## 1. Infraestructura de partida

Los tres nodos tienen la misma configuración de referencia.

| Recurso               | Configuración                  |
| --------------------- | ------------------------------ |
| Procesador            | 1 procesador físico            |
| Memoria RAM           | Aproximadamente 64 GB          |
| Sistema operativo     | Ubuntu Server 24.04 LTS        |
| Discos del sistema    | Discos dedicados               |
| Almacenamiento Ceph   | 1 SSD de aproximadamente 2 TB  |
| Networking            | 2 interfaces de 10 GbE en LACP |
| Motor de contenedores | Docker instalado y operativo   |
| Administración        | SSH desde el bastión           |

Identificaremos los equipos por su nombre y su IP de gestión.

| Equipo  | Nombre      | Management    |
| ------- | ----------- | ------------- |
| Bastión | openstack-0 | `10.70.40.40` |
| Nodo 1  | openstack-1 | `10.70.40.11` |
| Nodo 2  | openstack-2 | `10.70.40.12` |
| Nodo 3  | openstack-3 | `10.70.40.13` |

Podemos reutilizar el inventario de Ansible del bastión y actualizar los nombres de los nodos.

## 2. Preparación del sistema operativo

Aplicaremos la misma configuración de base en los tres nodos. Kolla-Ansible instalará los servicios de OpenStack durante el despliegue.

### Nombre de los nodos

Asignamos un nombre distinto a cada nodo. Empezamos por el primero.

```bash
sudo hostnamectl set-hostname openstack-1
```

En los otros dos se utilizarán `openstack-2` y `openstack-3`, respectivamente.

El bastión utilizará el nombre `openstack-0`.

Para simplificar la resolución de nombres en el laboratorio, se incorporarán las siguientes entradas a `/etc/hosts`, conservando las entradas existentes necesarias para el funcionamiento del sistema y evitando duplicidades:

```text
10.70.40.40    openstack-0
10.70.40.11    openstack-1
10.70.40.12    openstack-2
10.70.40.13    openstack-3
```

Estas entradas deberán estar disponibles en el bastión y en los tres nodos.

Desde cada equipo comprobamos que los cuatro nombres resuelven a las IP de gestión.

```bash
getent hosts openstack-0 openstack-1 openstack-2 openstack-3
```

Los nombres utilizados deberán mantenerse durante toda la serie, especialmente en el inventario de Kolla-Ansible y en la configuración de Ceph.  Pero lo ideal es que la resolución de nombres se realice mediante DNS, no mediante `/etc/hosts`.

### Paquetes básicos

Instalamos las herramientas de administración, red y almacenamiento en los tres nodos.

```bash
sudo apt update

sudo apt install -y \
    python3 \
    chrony \
    lvm2 \
    curl \
    jq \
    ethtool \
    pciutils \
    smartmontools \
    iputils-ping
```

La instalación de estos paquetes también puede realizarse desde el bastión mediante Ansible.

### Sincronización horaria

Activamos Chrony para sincronizar los relojes de los nodos.

```bash
sudo systemctl enable --now chrony
```

Configuramos la zona horaria local en los tres nodos.

```bash
sudo timedatectl set-timezone Europe/Madrid
```

Comprobamos el estado del reloj y las fuentes NTP.

```bash
timedatectl

chronyc tracking
chronyc sources -v
```

Los tres nodos deberán estar correctamente sincronizados, utilizando servidores NTP accesibles desde la infraestructura.

La zona horaria afecta a la representación local de la fecha y hora, no al funcionamiento de la sincronización NTP, importante para el análisis de logs y la coordinación de los servicios distribuidos.

## 3. Configuración de networking

Usaremos las cinco VLAN que definimos en el artículo de networking.

| VLAN | Red                       | Subred           |
| ---- | ------------------------- | ---------------- |
| 40   | Management + Internal API | `10.70.40.0/24`  |
| 41   | Tenant overlay            | `10.70.41.0/24`  |
| 30   | Ceph                      | `10.70.30.0/24`  |
| 51   | Provider                  | `203.0.113.0/24` |
| 42   | Public API                | `10.70.42.0/24`  |

Cada nodo dispondrá de dos interfaces físicas de 10 GbE agrupadas mediante un bond en modo LACP (802.3ad).

Se asumirá que la infraestructura de switching está configurada para soportar LACP y transportar las cinco VLAN.

### Distribución de interfaces

En los ejemplos agrupamos `eth0` y `eth1` en `bond0`.

```text
                  eth0        eth1
                    │           │
                    └─────┬─────┘
                          │
                   ┌──────┴──────┐
                   │    bond0    │
                   │ LACP 802.3ad│
                   └──────┬──────┘
                          │
    ┌──────────┬──────────┼──────────┬──────────┐
    │          │          │          │          │
 VLAN 40    VLAN 41    VLAN 30    VLAN 51    VLAN 42
    │          │          │          │          │
 MGMT/API    Tenant      Ceph     Provider   Public API
             Geneve
    │          │          │          │          │
 Capa 3     Capa 3     Capa 3     Capa 2     Capa 3
 IP nodo    IP nodo    IP nodo    Sin IP    IP nodo
```

La VLAN 51 transportará tráfico de capa 2 para la red Provider. Dejaremos `bond0.51` sin IP y más adelante la conectaremos al bridge externo de Open vSwitch.

### Direccionamiento

La distribución de direcciones será:

| Interfaz | openstack-1 | openstack-2 | openstack-3 |
| -------- | ----------- | ----------- | ----------- |
| bond0.40 | 10.70.40.11 | 10.70.40.12 | 10.70.40.13 |
| bond0.41 | 10.70.41.11 | 10.70.41.12 | 10.70.41.13 |
| bond0.30 | 10.70.30.11 | 10.70.30.12 | 10.70.30.13 |
| bond0.51 | Sin IP      | Sin IP      | Sin IP      |
| bond0.42 | 10.70.42.11 | 10.70.42.12 | 10.70.42.13 |

Reservamos las VIP y el rango de floating IPs que utilizaremos en OpenStack.

| Elemento             | Dirección                     |
| -------------------- | ----------------------------- |
| VIP interna          | `10.70.40.100`                |
| VIP Public API       | `10.70.42.100`                |
| Pool de floating IPs | `203.0.113.100–203.0.113.199` |

Kolla-Ansible desplegará los mecanismos de alta disponibilidad que gestionarán las VIP. En Netplan configuraremos las direcciones de cada nodo.

El rango `203.0.113.0/24` se utiliza exclusivamente como referencia documental y deberá sustituirse por el direccionamiento público real de la red Provider.

## 4. Configuración de networking mediante Netplan

Ubuntu Server utiliza Netplan para gestionar la configuración de networking.

Definiremos un único fichero de configuración por nodo, incluyendo las interfaces físicas, el bond LACP, las interfaces VLAN y el direccionamiento correspondiente.

Primero revisamos las interfaces, sus direcciones y las rutas actuales.

```bash
ls -l /etc/netplan/

sudo netplan get

ip -br link
ip -br address
ip route
```

Los nombres `eth0` y `eth1` son orientativos y deberán sustituirse por los nombres reales de las interfaces físicas si son diferentes.

Guardamos una copia de la configuración antes de cambiarla.

```bash
sudo cp -a /etc/netplan \
    /root/netplan-backup-$(date +%Y%m%d-%H%M%S)
```

### Configuración de openstack-1

En `openstack-1` creamos el fichero `/etc/netplan/01-openstack.yaml`.

```yaml
network:
  version: 2
  renderer: networkd

  ethernets:
    eth0:
      dhcp4: false
      dhcp6: false

    eth1:
      dhcp4: false
      dhcp6: false

  bonds:
    bond0:
      interfaces:
        - eth0
        - eth1

      dhcp4: false
      dhcp6: false
      accept-ra: false
      link-local: []

      parameters:
        mode: 802.3ad
        lacp-rate: fast
        transmit-hash-policy: layer3+4
        mii-monitor-interval: 100ms

  vlans:
    # Management + Internal API
    bond0.40:
      id: 40
      link: bond0
      dhcp4: false
      dhcp6: false
      accept-ra: false

      addresses:
        - 10.70.40.11/24

      routes:
        - to: default
          via: 10.70.40.1

      nameservers:
        addresses:
          - 10.70.40.5

    # Tenant overlay - Geneve
    bond0.41:
      id: 41
      link: bond0
      dhcp4: false
      dhcp6: false
      accept-ra: false

      addresses:
        - 10.70.41.11/24

    # Ceph
    bond0.30:
      id: 30
      link: bond0
      dhcp4: false
      dhcp6: false
      accept-ra: false

      addresses:
        - 10.70.30.11/24

    # Provider
    bond0.51:
      id: 51
      link: bond0
      dhcp4: false
      dhcp6: false
      accept-ra: false
      link-local: []

    # Public API
    bond0.42:
      id: 42
      link: bond0
      dhcp4: false
      dhcp6: false
      accept-ra: false

      addresses:
        - 10.70.42.11/24
```

En el ejemplo usamos `10.70.40.1` como gateway y `10.70.40.5` como DNS. Ajustamos esos valores a la red de gestión del laboratorio.

### Configuración del bond

Se utilizará el modo `802.3ad`, correspondiente a LACP.

| Parámetro            | Configuración |
| -------------------- | ------------- |
| Interfaces           | eth0 y eth1   |
| Modo                 | 802.3ad       |
| LACP rate            | fast          |
| Transmit hash policy | layer3+4      |
| MII monitoring       | 100 ms        |

Las interfaces físicas y el propio bond no tendrán direccionamiento IP asignado. Las direcciones se configurarán sobre las interfaces VLAN.

LACP permitirá agregar los enlaces físicos y proporcionar redundancia. La distribución del tráfico dependerá de la política de hash utilizada, por lo que una única conexión no necesariamente aprovechará la capacidad agregada de ambos enlaces.

### Configuración de openstack-2 y openstack-3

Reutilizamos el fichero de Netplan y cambiamos las direcciones de cada nodo según la tabla.

| VLAN | openstack-1 | openstack-2 | openstack-3 |
| ---- | ----------- | ----------- | ----------- |
| 40   | 10.70.40.11 | 10.70.40.12 | 10.70.40.13 |
| 41   | 10.70.41.11 | 10.70.41.12 | 10.70.41.13 |
| 30   | 10.70.30.11 | 10.70.30.12 | 10.70.30.13 |
| 42   | 10.70.42.11 | 10.70.42.12 | 10.70.42.13 |

La VLAN 51 permanecerá sin direccionamiento IP en los tres nodos. El gateway y el servidor DNS serán comunes.

### Consideraciones de routing

La ruta predeterminada se configurará únicamente sobre la VLAN 40, correspondiente a Management.

Las redes Tenant overlay y Ceph necesitan inicialmente conectividad directa entre los nodos de sus respectivas subredes.

La red Provider no necesita rutas IP en el sistema operativo.

Para Public API deberá garantizarse que las respuestas a las conexiones publicadas mediante NAT regresan por el firewall correspondiente.

Dependiendo de la configuración del firewall, podrá ser necesario incorporar rutas adicionales o routing basado en políticas.

Esta configuración se concretará durante la publicación de los endpoints.

### Aplicación de la configuración

Antes de aplicar el nuevo fichero, deberán retirarse de `/etc/netplan/` los ficheros YAML anteriores que definan las mismas interfaces, conservándolos en la copia de seguridad.

Netplan combina los distintos ficheros YAML presentes en el directorio, por lo que mantener configuraciones duplicadas podría provocar resultados inesperados.

Si la configuración anterior está gestionada por cloud-init, deberá evitarse que vuelva a generarse automáticamente.

Restringimos los permisos del fichero.

```bash
sudo chmod 600 /etc/netplan/01-openstack.yaml
```

Validamos la configuración antes de aplicarla.

```bash
sudo netplan generate
```

Probamos la configuración desde la consola fuera de banda, en un nodo cada vez.

```bash
sudo netplan try
```

Confirmamos los cambios después de comprobar que el nodo conserva el acceso por la red de gestión.

### Comprobación del bond

```bash
cat /proc/net/bonding/bond0
```

Comprobamos que los dos enlaces están activos y forman parte de la misma agregación LACP.

También se comprobará el estado de las interfaces:

```bash
ip -br link
ip -br address
ip route
```

En `openstack-1` se deberá obtener una configuración equivalente a:

```text
eth0        UP
eth1        UP
bond0       UP
bond0.40    UP    10.70.40.11/24
bond0.41    UP    10.70.41.11/24
bond0.30    UP    10.70.30.11/24
bond0.51    UP
bond0.42    UP    10.70.42.11/24
```

La VLAN 51 deberá estar disponible y sin direccionamiento IP.

Posteriormente Kolla-Ansible utilizará esta interfaz para conectar Open vSwitch con la red Provider.

## 5. Validación de conectividad

Comprobamos la conectividad entre nodos por cada VLAN con IP. Empezamos desde `openstack-1`.

### Tenant overlay — VLAN 41

```bash
ping -c 3 -I bond0.41 10.70.41.12
ping -c 3 -I bond0.41 10.70.41.13
```

### Ceph — VLAN 30

```bash
ping -c 3 -I bond0.30 10.70.30.12
ping -c 3 -I bond0.30 10.70.30.13
```

### Management — VLAN 40

```bash
ping -c 3 -I bond0.40 10.70.40.12
ping -c 3 -I bond0.40 10.70.40.13
ping -c 3 -I bond0.40 10.70.40.40
```

### Public API — VLAN 42

```bash
ping -c 3 -I bond0.42 10.70.42.12
ping -c 3 -I bond0.42 10.70.42.13
```

Estas comprobaciones deberán repetirse desde los tres nodos.

### Resolución DNS

Se comprobará que la interfaz de management utiliza el servidor DNS `10.70.40.5` y que la resolución de nombres funciona correctamente:

```bash
resolvectl status bond0.40
resolvectl query ubuntu.com
```

Desde cada nodo comprobamos también el acceso HTTP al registro del bastión.

```bash
curl -fsS http://10.70.40.40:5000/v2/
```

El resultado esperado será:

```json
{}
```

La prueba valida el acceso HTTP al registro privado.

## 6. Preparación del almacenamiento

Cada nodo dispone de un SSD de aproximadamente 2 TB destinado exclusivamente a Ceph.

El dispositivo se incorporará posteriormente como un OSD independiente mediante `cephadm`.

No se configurará RAID, LVM manualmente ni sistemas de archivos sobre estos discos.

### Identificación de dispositivos

Listamos los discos y sus puntos de montaje para distinguir el SSD de Ceph del disco del sistema.

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,MODEL,SERIAL
```

Consultamos también los identificadores persistentes para reconocer el mismo disco aunque cambie su nombre.

```bash
ls -l /dev/disk/by-id/
```

El objetivo es identificar claramente qué dispositivo contiene el sistema operativo y cuál se utilizará para Ceph.

Por ejemplo:

```text
NAME   SIZE TYPE FSTYPE MOUNTPOINTS
sda    240G disk
├─sda1   1G part vfat   /boot/efi
└─sda2 239G part ext4   /
sdb    1.8T disk
```

En este ejemplo, `sdb` sería el dispositivo destinado a Ceph.

### Comprobación del dispositivo

Consultamos el estado SMART del SSD que hemos identificado. En el ejemplo es `/dev/sdb`.

```bash
sudo smartctl -a /dev/sdb
```

Buscamos firmas de sistemas de archivos o de configuraciones anteriores.

```bash
sudo wipefs --no-act /dev/sdb
```

El comando anterior únicamente consulta las firmas existentes, sin eliminarlas.

El dispositivo destinado a Ceph deberá estar libre de particiones, sistemas de archivos, volúmenes LVM y datos que deban conservarse antes de incorporarlo como OSD.

## 7. Comprobación del soporte de virtualización

Los tres nodos ejecutarán instancias OpenStack mediante KVM.

Comprobamos si el procesador expone las extensiones de virtualización.

```bash
lscpu | grep -i virtualization

grep -Eoc '(vmx|svm)' /proc/cpuinfo
```

El segundo comando deberá devolver un valor superior a cero.

También se comprobarán los módulos disponibles:

```bash
lsmod | grep kvm
```

Y la existencia del dispositivo:

```bash
ls -l /dev/kvm
```

Si la virtualización por hardware no está disponible, será necesario revisar la configuración de BIOS o UEFI del servidor.

Si los módulos KVM todavía no están cargados, deberá comprobarse su disponibilidad antes de considerar que existe un problema de virtualización.

No será necesario instalar manualmente libvirt ni configurar los servicios de Nova. Kolla-Ansible se encargará de estas tareas durante el despliegue.

## 8. Validación de descarga de imágenes

Se parte de los tres nodos con Docker instalado, operativo y configurado para acceder al registro privado desplegado en el artículo anterior.

Desde cada nodo descargamos la imagen de Keystone del registro privado.

```bash
sudo docker pull \
  10.70.40.40:5000/openstacklab/keystone-api:2026.2-0
```

La descarga deberá completarse correctamente en `openstack-1`, `openstack-2` y `openstack-3`.

## 9. Correspondencia con Kolla-Ansible

Las interfaces preparadas mediante Netplan se utilizarán posteriormente en la configuración de Kolla-Ansible.

La correspondencia será:

| Variable                       | Interfaz |
| ------------------------------ | -------- |
| `network_interface`            | bond0.40 |
| `api_interface`                | bond0.40 |
| `tunnel_interface`             | bond0.41 |
| `storage_interface`            | bond0.30 |
| `neutron_external_interface`   | bond0.51 |
| `kolla_external_vip_interface` | bond0.42 |

Las direcciones virtuales serán:

```yaml
kolla_internal_vip_address: "10.70.40.100"
kolla_external_vip_address: "10.70.42.100"
```

La configuración del registro privado será:

```yaml
docker_registry: "10.70.40.40:5000"
docker_registry_insecure: "yes"
docker_namespace: "openstacklab"
openstack_tag: "2026.2-0"
```

Estos parámetros servirán como referencia para el artículo dedicado al inventario y la configuración de Kolla-Ansible.

## 10. Validaciones finales

Revsisamos en los tres nodos.

| Componente       | Validación                             |
| ---------------- | -------------------------------------- |
| Ubuntu 24.04     | Instalado y actualizado                |
| Nombres de nodos | Configurados y resolubles              |
| Chrony           | Sincronización horaria operativa       |
| Zona horaria     | Europe/Madrid                          |
| Netplan          | Un único fichero de configuración      |
| Bond             | LACP operativo con dos interfaces      |
| VLAN 40          | Management e Internal API              |
| VLAN 41          | Conectividad Tenant overlay            |
| VLAN 30          | Conectividad Ceph                      |
| VLAN 51          | Interfaz Provider disponible sin IP    |
| VLAN 42          | Conectividad Public API                |
| DNS              | Resolución mediante `10.70.40.5`       |
| Almacenamiento   | SSD identificados y comprobados        |
| Virtualización   | KVM disponible                         |
| Docker           | Servicio operativo                     |
| Registry         | Registro HTTP accesible                |
| Imágenes         | Descarga correcta desde los tres nodos |

Con estas comprobaciones, la infraestructura física y lógica estará preparada para continuar.

## 11. Conclusiones

Con estas comprobaciones podemos pasar al despliegue de Ceph. Tenemos identificada la red de almacenamiento, sabemos qué SSD corresponde a cada nodo y hemos probado el acceso al registro desde los tres servidores.
