---
layout: post
title: "Desplegando un clúster Ceph de tres nodos con cephadm"
date: 2026-11-22 00:00:00 +0100
categories: [OpenStack, Infraestructura]
tags: [openstack, ceph, cephadm, rbd, ubuntu]
toc: true
description: "Despliegue y validación de Ceph con cephadm en tres nodos, con un OSD por nodo, monitorización y Dashboard."
---

*Construyendo una nube privada con OpenStack, Kolla-Ansible y Ceph — Parte 7*

## Introducción

Una vez preparados los tres nodos e identificamos el SSD que dedicaremos a Ceph en cada uno, vamos a desplegar el clúster de almacenamiento sobre la VLAN 30.

Utilizaremos `cephadm` para desplegar los servicios de Ceph en contenedores, con su propio ciclo de vida. Comprobaremos el estado del clúster, el acceso al Dashboard y la escritura y lectura de un objeto.

## 1. Arquitectura del clúster Ceph

Partimos de tres nodos con un SSD de unos 2 TB por nodo para Ceph.

| Nodo        | Management  | Ceph        | Almacenamiento |
| ----------- | ----------- | ----------- | -------------- |
| openstack-1 | 10.70.40.11 | 10.70.30.11 | SSD 2 TB       |
| openstack-2 | 10.70.40.12 | 10.70.30.12 | SSD 2 TB       |
| openstack-3 | 10.70.40.13 | 10.70.30.13 | SSD 2 TB       |

Distribuiremos los tres servicios principales entre los nodos.

| Servicio | Instancias | Función                         |
| -------- | ---------: | ------------------------------- |
| MON      |          3 | Estado y mapas del clúster      |
| MGR      |          3 | Administración y monitorización |
| OSD      |          3 | Almacenamiento de datos         |

Los tres nodos ejecutarán un MON, un MGR y un OSD. Uno de los MGR estará activo y los otros dos permanecerán en espera.

```text
              VLAN 30 - CEPH
              10.70.30.0/24
                     |
     +---------------+---------------+
     |               |               |
 openstack-1     openstack-2     openstack-3
 10.70.30.11     10.70.30.12     10.70.30.13
     |               |               |
 +---------+     +---------+     +---------+
 |   MON   |     |   MON   |     |   MON   |
 |   MGR   |     |   MGR   |     |   MGR   |
 |   OSD   |     |   OSD   |     |   OSD   |
 +----+----+     +----+----+     +----+----+
      |               |              |
   SSD 2 TB        SSD 2 TB       SSD 2 TB
```

Además, se desplegarán los servicios de monitorización gestionados por `cephadm`.

El bastión `openstack-0` seguirá utilizándose como punto de administración, pero no formará parte del clúster Ceph.

### Capacidad de almacenamiento

Se utilizará una política de replicación de tres copias, distribuidas entre nodos diferentes.

| Concepto               | Capacidad |
| ---------------------- | --------: |
| Número de OSD          |         3 |
| Capacidad por OSD      |      2 TB |
| Capacidad bruta        |      6 TB |
| Factor de replicación  |         3 |
| Capacidad útil teórica |      2 TB |

La capacidad realmente disponible será inferior debido a la sobrecarga de almacenamiento y al espacio libre necesario para operar el clúster.

Con tres nodos y tres OSD, la pérdida de un nodo permitirá mantener el acceso a los datos con las condiciones de replicación adecuadas, pero no recuperar las tres copias hasta que vuelva a existir un tercer dominio de fallo disponible.

## 2. Componentes fundamentales de Ceph

### MON — Monitor

Mantiene los mapas y el estado del clúster, proporcionando una visión consistente de los componentes disponibles.

Se desplegará un MON en cada nodo.

### MGR — Manager

Proporciona funciones de administración, estadísticas, monitorización y orquestación.

El módulo de orquestación utilizado por `cephadm` se ejecuta dentro del MGR.

Se desplegarán tres instancias, una activa y dos en espera.

### OSD — Object Storage Daemon

Es el componente encargado de almacenar los datos y participar en las operaciones de replicación y recuperación.

Cada SSD dedicado a Ceph se utilizará como un OSD.

### RBD — RADOS Block Device

RBD proporciona dispositivos de almacenamiento de bloques sobre Ceph.

Será la tecnología utilizada posteriormente para integrar el almacenamiento con OpenStack.

RBD no requiere desplegar un servicio adicional específico en los nodos Ceph.

No se desplegarán servicios CephFS ni Object Gateway (RGW), ya que no forman parte de los requisitos iniciales de la plataforma.

## 3. Networking de Ceph

Ceph permite utilizar dos redes diferenciadas:

| Red             | Función                                            |
| --------------- | -------------------------------------------------- |
| Public network  | Acceso de clientes y comunicaciones de Ceph        |
| Cluster network | Replicación, recuperación y tráfico interno de OSD |

En este laboratorio se utilizará una única red para ambas funciones, aprovechando la conectividad redundante de 10 GbE configurada mediante LACP.

La red será:

```text
VLAN:       30
Subred:     10.70.30.0/24
Interfaz:   bond0.30
```

No se configurará una segunda red de replicación.

Cuando Ceph utiliza una única red, las comunicaciones internas y el tráfico generado por los clientes comparten la misma infraestructura.

En Ceph, `public network` es la red a la que se conectan los clientes. En el laboratorio será la VLAN privada de almacenamiento.

La administración mediante SSH se realizará a través de la VLAN 40, mientras que el tráfico de almacenamiento utilizará la VLAN 30.

## 4. Instalación de cephadm

Utilizaremos Ceph Tentacle, versión `20.2.5`.

Las imágenes de los servicios Ceph se descargarán directamente desde el registro oficial del proyecto, de forma independiente a las imágenes de OpenStack construidas anteriormente mediante Kolla.

El registro privado del bastión continuará utilizándose para las imágenes de OpenStack.

### Preparación del primer nodo

Desde el bastión nos conectamos al primer nodo.

```bash
ssh ubuntu@openstack-1
```

El despliegue inicial del clúster se realizará desde este nodo.

Descargamos e instalamos el ejecutable de `cephadm` para la versión elegida.

```bash
CEPH_RELEASE=20.2.5

curl -fL \
  https://download.ceph.com/rpm-${CEPH_RELEASE}/el9/noarch/cephadm \
  -o /tmp/cephadm

sudo install -m 0755 \
  /tmp/cephadm /usr/local/sbin/cephadm
```

El fichero descargado es el ejecutable independiente de `cephadm`, no es un paquete RPM.

Comprobamos la versión instalada.

```bash
sudo cephadm version
```

Comprobamos también los requisitos del nodo.

```bash
sudo cephadm check-host
```

Los requisitos principales ya se han preparado en el artículo anterior:

- Ubuntu Server 24.04 LTS.
- Python 3.
- Docker operativo.
- Chrony.
- LVM2.
- Conectividad entre nodos.
- Dispositivos de almacenamiento dedicados.

No será necesario instalar manualmente los servicios MON, MGR u OSD mediante APT.

Estos componentes se ejecutarán dentro de contenedores administrados por `cephadm`.

## 5. Bootstrap del clúster

El proceso de bootstrap crea el clúster inicial y despliega los primeros servicios necesarios para su funcionamiento.

Ejecutaremos el bootstrap en `openstack-1`.

Para evitar que una desconexión SSH interrumpa el proceso, se utilizará una sesión `tmux` (que deberá estar instalada en el nodo):

```bash
tmux new -s ceph-bootstrap
```

Creamos el fichero con la configuración inicial.

```bash
cat > /tmp/ceph-bootstrap.conf <<EOF_CONF
[global]
public_network = 10.70.30.0/24
osd_pool_default_size = 3
osd_pool_default_min_size = 2
EOF_CONF
```

Esta configuración establece la red de comunicaciones de Ceph y los valores iniciales de replicación para los nuevos pools.

Lanzamos el bootstrap con la IP de Ceph del primer nodo.

```bash
sudo cephadm \
  --image quay.io/ceph/ceph:v20.2.5 \
  bootstrap \
  --mon-ip 10.70.30.11 \
  --config /tmp/ceph-bootstrap.conf \
  --ssh-user ubuntu
```

Se utilizará el usuario administrativo `ubuntu`, que deberá disponer de acceso mediante SSH y permisos sudo sin contraseña en los tres nodos.

El parámetro `--mon-ip` establece la dirección del primer MON dentro de la VLAN 30.

Durante el bootstrap, `cephadm` desplegará la pila de monitorización predeterminada.

| Componente     | Función                        |
| -------------- | ------------------------------ |
| Prometheus     | Recopilación de métricas       |
| Grafana        | Visualización de métricas      |
| Alertmanager   | Gestión de alertas             |
| Node Exporter  | Métricas del sistema operativo |
| Ceph Exporter  | Métricas de Ceph               |
| Ceph Dashboard | Administración web del clúster |

Se mantendrá la distribución predeterminada de los servicios de monitorización establecida por `cephadm`.

El proceso de bootstrap realizará, entre otras, las siguientes operaciones:

- Descarga de la imagen oficial de Ceph.
- Creación de un identificador único del clúster (FSID).
- Despliegue del primer MON.
- Despliegue del primer MGR.
- Generación de las credenciales administrativas.
- Generación de las claves SSH utilizadas por el orquestador.
- Creación de la configuración inicial del clúster.
- Despliegue de la pila de monitorización y habilitación del Dashboard.

Al finalizar se mostrarán la URL y las credenciales iniciales del Dashboard. Estas credenciales deberán conservarse de forma segura.

Una vez finalizado el bootstrap, se dispondrá de un clúster Ceph inicial, aunque todavía sin almacenamiento.

### Primera comprobación

```bash
sudo cephadm shell -- ceph -s
```

En este punto tendremos un MON y un MGR.

Es normal que aparezcan advertencias relacionadas con la ausencia de OSD o la configuración incompleta del clúster.

## 6. Administración del clúster mediante cephadm

Para administrar Ceph no será necesario instalar todas sus herramientas directamente en el sistema operativo.

`cephadm` permite iniciar una shell utilizando la imagen de Ceph y la configuración administrativa existente en el nodo.

```bash
sudo cephadm shell
```

Dentro de esta shell estarán disponibles las herramientas de administración:

```bash
ceph -s
ceph health detail
ceph orch host ls
ceph orch ls
ceph orch ps
```

Para salir:

```bash
exit
```

También se pueden ejecutar comandos individuales sin mantener una sesión interactiva:

```bash
sudo cephadm shell -- ceph -s
```

En el resto del artículo, los comandos que comiencen por `ceph` se ejecutarán desde esta shell.

## 7. Incorporación de los otros nodos

Durante el bootstrap, `cephadm` genera un par de claves SSH que utilizará para administrar los nodos del clúster.

Estas claves son independientes de las utilizadas anteriormente por Ansible desde el bastión.

La clave pública estará disponible en `/etc/ceph/ceph.pub`.

Desde `openstack-1`, fuera de la shell de Ceph, se distribuirá mediante `ssh-copy-id`:

```bash
ssh-copy-id -f -i /etc/ceph/ceph.pub \
  ubuntu@openstack-1

ssh-copy-id -f -i /etc/ceph/ceph.pub \
  ubuntu@openstack-2

ssh-copy-id -f -i /etc/ceph/ceph.pub \
  ubuntu@openstack-3
```

Se utilizará el parámetro `-f` porque se está distribuyendo una clave pública cuya clave privada está gestionada internamente por Ceph. El bootstrap ya autoriza la clave en el primer nodo, por lo que repetir allí la operación es redundante y puede duplicar la entrada.

Los comandos requieren un método de autenticación SSH previamente disponible desde `openstack-1` hacia los tres nodos, así como acceso de lectura al fichero público.

### Registro de los nodos

Se accederá nuevamente a la shell:

```bash
sudo cephadm shell
```

Se comprobará la dirección registrada para el primer nodo:

```bash
ceph orch host ls
```

Si es necesario, se actualizará su dirección administrativa para utilizar Management:

```bash
ceph orch host set-addr \
  openstack-1 10.70.40.11
```

Se incorporarán los otros dos nodos:

```bash
ceph orch host add \
  openstack-2 10.70.40.12

ceph orch host add \
  openstack-3 10.70.40.13
```

Se comprobará el resultado:

```bash
ceph orch host ls
```

La salida deberá ser equivalente a:

```text
HOST         ADDR          LABELS
openstack-1  10.70.40.11   _admin
openstack-2  10.70.40.12
openstack-3  10.70.40.13
```

Las direcciones registradas por el orquestador corresponden a Management, pero los servicios de almacenamiento de Ceph utilizarán la red configurada durante el bootstrap.

## 8. Despliegue de MON y MGR

Una vez incorporados los tres nodos, se establecerá explícitamente la distribución de los servicios principales.

### Monitores

Primero comprobamos la red de los monitores.

```bash
ceph config get mon public_network
```

El resultado deberá corresponder a:

```text
10.70.30.0/24
```

Asignamos un MON a cada nodo.

```bash
ceph orch apply mon \
  --placement="openstack-1,openstack-2,openstack-3"
```

Se comprobará su estado:

```bash
ceph orch ps --daemon-type mon
```

También se verificará el quórum:

```bash
ceph quorum_status --format json-pretty
```

Los tres MON deberán estar operativos y formar parte del quórum.

### Managers

Asignamos un MGR a cada nodo.

```bash
ceph orch apply mgr \
  --placement="openstack-1,openstack-2,openstack-3"
```

Se comprobará su estado:

```bash
ceph orch ps --daemon-type mgr
ceph mgr dump
ceph -s
```

Uno de los MGR estará activo y los otros dos permanecerán disponibles para asumir sus funciones si se produce un fallo.

Los comandos del orquestador son asíncronos, por lo que los servicios pueden tardar unos minutos en aparecer como operativos.

## 9. Configuración de memoria para una arquitectura hiperconvergente

Los nodos no estarán dedicados exclusivamente a Ceph.

También ejecutarán los servicios de control de OpenStack, networking y las instancias virtuales.

Por tanto, es necesario ajustar el consumo de memoria de Ceph antes de desplegar los OSD.

Por defecto, el ajuste automático de memoria de `cephadm` utiliza una proporción del 70 % de la memoria total del nodo como presupuesto para sus cálculos.

Este valor resulta demasiado elevado para la arquitectura planteada.

En el laboratorio empezaremos con un 20 %.

```bash
ceph config set mgr \
  mgr/cephadm/autotune_memory_target_ratio 0.2
```

Mantenemos habilitado el ajuste automático de memoria.

```bash
ceph config set osd \
  osd_memory_target_autotune true
```

Se comprobará la configuración:

```bash
ceph config get mgr \
  mgr/cephadm/autotune_memory_target_ratio

ceph config get osd \
  osd_memory_target_autotune
```

Este porcentaje no representa un límite estricto de consumo de memoria.

Se trata de un parámetro utilizado por `cephadm` para calcular los objetivos de memoria de los OSD.

El consumo real deberá revisarse cuando OpenStack y las instancias comiencen a utilizar los recursos de los nodos.

## 10. Despliegue de los OSD

Cada nodo dispone de un SSD que se utilizará como OSD independiente.

### Inventario de dispositivos

Consultamos qué discos detecta el orquestador y cuáles están disponibles.

```bash
ceph orch device ls --wide --refresh
```

La salida deberá mostrar los discos disponibles en los tres nodos.

Por ejemplo:

```text
HOST         PATH      SIZE   AVAILABLE
openstack-1  /dev/sdb  1.8T   Yes
openstack-2  /dev/sdb  1.8T   Yes
openstack-3  /dev/sdb  1.8T   Yes
```

Los nombres de los dispositivos son orientativos.

Un dispositivo disponible para Ceph no deberá contener particiones, sistemas de archivos, volúmenes LVM existentes ni datos que deban conservarse.

### Creación de los OSD

Aunque `cephadm` permite incorporar automáticamente todos los discos disponibles, se seleccionarán explícitamente los dispositivos destinados a Ceph.

De esta forma se mantiene el control sobre el almacenamiento utilizado.

**La creación de un OSD implica utilizar y modificar el dispositivo seleccionado. Es imprescindible comprobar previamente que no corresponde al disco del sistema operativo ni contiene datos que deban conservarse. Es un proceso irreversible.**

Después de verificar los discos, añadimos un OSD por nodo.

```bash
ceph orch daemon add osd \
  openstack-1:/dev/sdb
```

```bash
ceph orch daemon add osd \
  openstack-2:/dev/sdb
```

```bash
ceph orch daemon add osd \
  openstack-3:/dev/sdb
```

`cephadm` preparará los dispositivos mediante `ceph-volume`, desplegará los contenedores correspondientes.

No será necesario crear previamente particiones ni volúmenes LVM.

### Comprobación de los OSD

```bash
ceph orch ps --daemon-type osd

ceph osd tree

ceph osd df tree
```

La topología deberá ser equivalente a:

```text
root default
|
+-- host openstack-1
|   +-- osd.0    ssd    up
|
+-- host openstack-2
|   +-- osd.1    ssd    up
|
+-- host openstack-3
    +-- osd.2    ssd    up
```

Los identificadores OSD pueden variar según el orden efectivo de creación.

Los tres OSD deberán encontrarse en estado `up` e `in`.

## 11. Replicación y distribución de datos

Ceph utiliza CRUSH para determinar la ubicación de los datos dentro del clúster.

En esta arquitectura, las copias de cada objeto deberán distribuirse entre nodos físicos diferentes.

Comprobamos los valores predeterminados de replicación.

```bash
ceph config get global osd_pool_default_size

ceph config get global osd_pool_default_min_size
```

Los valores esperados serán:

| Parámetro        | Valor |
| ---------------- | ----: |
| size             |     3 |
| min_size         |     2 |
| Dominio de fallo |  host |

Revisamos también la regla CRUSH que distribuye las réplicas.

```bash
ceph osd crush rule dump replicated_rule
```

La regla deberá distribuir las réplicas utilizando el nodo físico como dominio de fallo.

La distribución conceptual de un objeto será:

```text
                   OBJETO A
                       |
         +-------------+-------------+
         |             |             |
      Copia 1       Copia 2       Copia 3
         |             |             |
    openstack-1   openstack-2   openstack-3
       OSD 0         OSD 1         OSD 2
```

Con esta configuración, la pérdida de un nodo deja disponibles dos copias de los datos.

Mientras los PG afectados dispongan del número mínimo de réplicas y el clúster mantenga el quórum, podrán continuar las operaciones de lectura y escritura.

## 12. Administración desde otros nodos

Inicialmente, los ficheros de administración de Ceph estarán disponibles en `openstack-1`.

Para evitar depender exclusivamente de este nodo, se añadirá la etiqueta `_admin` a los otros dos:

```bash
ceph orch host label add openstack-2 _admin

ceph orch host label add openstack-3 _admin
```

Esta etiqueta indica a `cephadm` que debe distribuir la configuración del clúster y las credenciales administrativas a esos nodos.

Se comprobará:

```bash
ceph orch host ls
```

Los tres nodos deberán disponer de la etiqueta `_admin`.

Esto permitirá administrar Ceph desde cualquiera de ellos utilizando las herramientas correspondientes. Para utilizar `cephadm shell` desde los otros nodos, se deberá disponer también del ejecutable `cephadm`, que puede instalarse siguiendo el apartado 4.

Los ficheros `ceph.client.admin.keyring` contienen credenciales con privilegios completos sobre el clúster y no deberán almacenarse en el repositorio Git.

## 13. Acceso y configuración de Ceph Dashboard

Ceph Dashboard proporciona una interfaz web desde la que se puede administrar y monitorizar el clúster de almacenamiento.

Se ejecuta como un módulo de Ceph Manager y permite consultar, entre otros elementos:

- Estado general del clúster.
- Nodos y servicios desplegados.
- Estado de MON, MGR y OSD.
- Capacidad de almacenamiento y utilización.
- Pools, imágenes RBD y configuración CRUSH.
- Métricas de rendimiento y alertas.

Al haber desplegado Ceph mediante `cephadm` con la configuración predeterminada, el Dashboard y la pila de monitorización estarán instalados y configurados automáticamente.

### Comprobación del Dashboard

Desde la shell de Ceph:

```bash
ceph mgr module ls
```

Se comprobará que el módulo `dashboard` está habilitado.

En caso contrario, se podrá habilitar mediante:

```bash
ceph mgr module enable dashboard
```

Para consultar la URL de acceso:

```bash
ceph mgr services
```

La salida será similar a:

```json
{
    "dashboard": "https://openstack-1:8443/",
    "prometheus": "http://openstack-1:9283/"
}
```

La dirección dependerá del MGR activo y de la configuración efectiva del servicio.

### Acceso desde el navegador

El Dashboard estará disponible mediante HTTPS en el puerto TCP 8443.

Si escucha en las interfaces de Management, se podrá acceder utilizando las siguientes direcciones:

| Nodo        | URL                        |
| ----------- | -------------------------- |
| openstack-1 | `https://10.70.40.11:8443` |
| openstack-2 | `https://10.70.40.12:8443` |
| openstack-3 | `https://10.70.40.13:8443` |

Se comprobará la URL devuelta por `ceph mgr services`, incluyendo el destino de las redirecciones de los MGR en espera. Si fuera necesario limitar la escucha del Dashboard a Management, pueden configurarse las direcciones individuales mediante las opciones `mgr/dashboard/<id-mgr>/server_addr`, utilizando los identificadores reales que devuelve `ceph mgr dump`.

Por defecto, Ceph utiliza un certificado autofirmado, por lo que el navegador podrá mostrar una advertencia de seguridad.

Para este laboratorio se mantendrá el certificado generado durante el bootstrap, sin incorporar una infraestructura de certificados adicional.

El puerto 8443 deberá estar accesible desde los equipos de administración.

### Credenciales de acceso

Durante el bootstrap, `cephadm` genera las credenciales iniciales del Dashboard y las muestra al finalizar el proceso.

El usuario predeterminado será `admin`.

Para establecer una nueva contraseña, se ejecutará desde la shell de Ceph:

```bash
echo 'CephAdmin2026!' | ceph dashboard ac-user-set-password admin -i -
```

A partir de este momento se podrá acceder al Dashboard utilizando:

| Credencial | Valor            |
| ---------- | ---------------- |
| Usuario    | `admin`          |
| Contraseña | `CephAdmin2026!` |

La contraseña utilizada es ficticia y deberá sustituirse por una propia. Este método puede dejar la contraseña registrada en el historial de comandos.

### Interfaz de administración

Desde el Dashboard se podrá consultar el estado del clúster y realizar gran parte de las operaciones disponibles mediante la CLI. La vista general permite revisar la salud del clúster, la capacidad disponible, los OSD y las alertas de monitorización.

### Disponibilidad del Dashboard

Al disponer de tres instancias MGR, el Dashboard seguirá estando disponible cuando otro MGR asuma el rol activo.

```text
        Navegador web
              |
        HTTPS :8443
              |
   +----------+----------+
   |          |          |
openstack-1 openstack-2 openstack-3
   |          |          |
   MGR        MGR        MGR
  Activo    Standby    Standby
   |          |          |
   +----------+----------+
              |
         Cluster Ceph
```

Por defecto, las instancias en espera redirigirán las peticiones hacia el MGR activo.

No se configurará todavía una VIP específica para Ceph Dashboard. Si el nodo al que se está accediendo deja de estar disponible, será necesario utilizar la dirección de otro nodo.

### Integración con Grafana y Prometheus

Como la pila de monitorización se ha instalado durante el bootstrap, `cephadm` configurará automáticamente su integración con el Dashboard.

Comprobamos el estado de los servicios de monitorización.

```bash
ceph orch ps --daemon-type prometheus
ceph orch ps --daemon-type grafana
ceph orch ps --daemon-type alertmanager
ceph orch ps --daemon-type node-exporter
ceph orch ps --daemon-type ceph-exporter
```

También se podrá consultar la URL de Grafana configurada en el Dashboard:

```bash
ceph dashboard get-grafana-api-url
```

No será necesario configurar manualmente Grafana ni Prometheus si la integración automática se ha realizado correctamente.

La configuración avanzada se tratará en la entrega sobre monitorización.

## 14. Validación del clúster

Cuando estén desplegados los servicios, consultamos el estado general.

```bash
ceph -s
```

El resultado esperado será equivalente a:

```text
cluster:
  health: HEALTH_OK

services:
  mon: 3 daemons, quorum openstack-1,
       openstack-2,openstack-3

  mgr: 1 active, 2 standbys

  osd: 3 osds: 3 up, 3 in

data:
  usage: approximately 6 TB raw capacity
```

La salida real incluirá el FSID, información de los pools internos, capacidad, PG y estadísticas adicionales.

### Estado de los servicios

```bash
ceph orch ls

ceph orch ps

ceph versions
```

Se comprobará que todos los servicios necesarios se encuentran operativos y que los demonios Ceph utilizan la versión seleccionada.

### Estado de la monitorización

```bash
ceph orch ps --daemon-type prometheus
ceph orch ps --daemon-type grafana
ceph orch ps --daemon-type alertmanager
ceph orch ps --daemon-type node-exporter
ceph orch ps --daemon-type ceph-exporter
ceph mgr services
```

Se verificará también el acceso al Dashboard desde el navegador.

### Estado del almacenamiento

```bash
ceph osd stat

ceph osd tree

ceph df
```

Estos comandos permitirán comprobar la capacidad y distribución de los OSD.

### Estado de los PG

```bash
ceph pg stat
```

Una vez estabilizado el clúster, los PG existentes deberán encontrarse en estado `active+clean`.

## 15. Validaciones finales

Revisamos todos los componentes y su estado esperado.

| Componente                 | Estado esperado                     |
| -------------------------- | ----------------------------------- |
| Nodos Ceph                 | 3                                   |
| MON                        | 3 operativos                        |
| MGR                        | 1 activo y 2 en espera              |
| OSD                        | 3 up / 3 in                         |
| Capacidad bruta            | Aproximadamente 6 TB                |
| Replicación predeterminada | 3 copias                            |
| Réplicas mínimas           | 2                                   |
| Dominio de fallo           | host                                |
| Red Ceph                   | 10.70.30.0/24                       |
| Ajuste de memoria          | 20 % como presupuesto de autotuning |
| Monitorización             | Servicios operativos                |
| Dashboard                  | Acceso HTTPS desde Management       |
| PG                         | active+clean                        |
| Estado general             | HEALTH_OK                           |
| Escritura y lectura        | Correctas                           |

Con estas comprobaciones, Ceph estará preparado para proporcionar almacenamiento distribuido a OpenStack.

## 16. Conclusiones

Hemos desplegado Ceph Tentacle en tres nodos con un MON, un MGR y un OSD por nodo. El clúster queda configurado para replicar los datos entre hosts, con monitorización y Dashboard habilitados. Las validaciones confirman el quórum de los MON, los OSD `up` e `in`, los PG `active+clean`.

En la siguiente entrega prepararemos los pools RBD y las credenciales CephX que utilizarán Glance, Cinder, Nova y Cinder Backup, y configuraremos los ficheros necesarios para su integración con Kolla-Ansible.

## Referencias

- [Instalación y bootstrap de cephadm](https://docs.ceph.com/en/tentacle/cephadm/install/)
- [Administración de nodos](https://docs.ceph.com/en/tentacle/cephadm/host-management/)
- [Despliegue de OSD](https://docs.ceph.com/en/tentacle/cephadm/services/osd/)
- [Despliegue de MON](https://docs.ceph.com/en/tentacle/cephadm/services/mon/)
- [Ceph Dashboard](https://docs.ceph.com/en/tentacle/mgr/dashboard/)
