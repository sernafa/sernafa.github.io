---
layout: post
title: "Construyendo imágenes de OpenStack con Kolla y desplegando un registro Docker privado"
date: 2026-11-20 00:00:00 +0100
categories: [OpenStack, Infraestructura]
tags: [openstack, kolla, kolla-ansible, docker, registry]
toc: true
description: "Construcción de imágenes de OpenStack con Kolla y publicación en un registro Docker privado en el bastión."
---

*Construyendo una nube privada con OpenStack, Kolla-Ansible y Ceph — Parte 5*

## Introducción

En la entrega anterior preparamos el bastión y comprobamos el acceso a los tres nodos. Ahora vamos a utilizarlo para construir las imágenes de los servicios de OpenStack y publicarlas en un registro Docker privado en la red de gestión.

## 1. Kolla y Kolla-Ansible

Aunque ambos proyectos están relacionados, sus responsabilidades son diferentes.

**Kolla** proporciona las herramientas y plantillas necesarias para construir las imágenes de contenedores.

**Kolla-Ansible** utiliza Ansible para desplegar y administrar los servicios de OpenStack mediante esas imágenes.

```text
              PROYECTO KOLLA
                    |
            Construcción de imágenes
                    |
                    v
          +----------------------+
          |   REGISTRO PRIVADO   |
          |                      |
          |   10.70.40.40:5000   |
          +----------+-----------+
                     |
              Descarga de imágenes
                     |
          +----------+----------+
          |          |          |
          v          v          v
        Nodo 1     Nodo 2     Nodo 3
          |          |          |
          +----------+----------+
                     |
                Kolla-Ansible
              despliega OpenStack
```

El registro almacena los artefactos. Los nodos descargan las imágenes necesarias y Kolla-Ansible se encarga de crear y configurar los contenedores.

## 2. Docker en el bastión

Partimos del bastión que preparamos en la entrega anterior, con Docker Engine instalado.

| Recurso           | Configuración                                 |
| ----------------- | --------------------------------------------- |
| Sistema operativo | Ubuntu Server 24.04 LTS                       |
| Dirección IP      | `10.70.40.40`                                 |
| Python            | Entorno virtual `~/openstack-lab/venvs/kolla` |
| Automatización    | Ansible y Kolla-Ansible 2026.2                |
| Contenedores      | Docker Engine instalado                       |
| Herramientas      | Git y tmux                                    |

Comprobamos el estado de Docker y que tenemos disponibles Buildx y Compose.

```bash
sudo systemctl is-active docker

docker version
docker buildx version
docker compose version
```

Utilizaremos Buildx para construir las imágenes con Kolla y Docker Compose para gestionar el registro.

## 3. Despliegue del registro privado

Para el laboratorio utilizaremos Distribution Registry por **HTTP sin autenticación**.

### Directorios

```bash
sudo mkdir -p /opt/openstack-registry/data

sudo chown -R "$USER:$USER" /opt/openstack-registry
```

La estructura será:

```text
/opt/openstack-registry/
├── compose.yaml
└── data/
```

El directorio `data` almacenará las imágenes y deberá disponer de espacio suficiente para conservar las distintas versiones.

### Docker Compose

Creamos el fichero `/opt/openstack-registry/compose.yaml`.

```yaml
services:
  registry:
    image: registry:3
    container_name: openstack-registry
    restart: unless-stopped

    ports:
      - "5000:5000"

    environment:
      REGISTRY_STORAGE_FILESYSTEM_ROOTDIRECTORY: /var/lib/registry

    volumes:
      - ./data:/var/lib/registry
```

Arrancamos el servicio con Compose.

```bash
cd /opt/openstack-registry

docker compose up -d
```

Comprobamos el estado del contenedor y consultamos la API del registro.

```bash
docker compose ps

curl http://10.70.40.40:5000/v2/
```

La respuesta esperada será:

```json
{}
```

El registro estará disponible en `10.70.40.40:5000`.

### Configuración de Docker para HTTP

Docker necesita conocer expresamente los registros que utilizan HTTP.

Añadimos la entrada del registro a `/etc/docker/daemon.json`.

```json
{
  "insecure-registries": [
    "10.70.40.40:5000"
  ]
}
```

Si el fichero ya tiene otras opciones, añadimos la entrada al JSON existente.

Reiniciamos Docker.

```bash
sudo systemctl restart docker
```

Consultamos la configuración activa.

```bash
docker info
```

La salida deberá incluir `10.70.40.40:5000` entre los registros inseguros.

Esta configuración también será necesaria en los tres nodos OpenStack y se aplicará durante su preparación.

## 4. Instalación de Kolla

Ya tenemos Kolla-Ansible en el bastión. Ahora instalamos Kolla para disponer de `kolla-build`.

Activamos el entorno virtual.

```bash
source ~/openstack-lab/venvs/kolla/bin/activate
```

Instalamos Kolla desde la rama estable de la misma serie.

```bash
python -m pip install \
  'git+https://opendev.org/openstack/kolla@stable/2026.2'
```

Instalamos el SDK de Docker en ese mismo entorno.

```bash
python -m pip install docker
```

Comprobamos que podemos ejecutar `kolla-build`.

```bash
kolla-build --help
```

Las versiones de Kolla y Kolla-Ansible deben corresponder a la misma serie de OpenStack.

## 5. Selección de imágenes para el despliegue base

Antes de comenzar la construcción conviene identificar qué servicios formarán parte del despliegue inicial.

La plataforma estará formada por tres nodos hiperconvergentes, con control, computación y networking mediante OVN.

Ceph se desplegará de forma independiente con `cephadm`, por lo que no será necesario construir sus imágenes de servicios mediante Kolla.

### Servicios de infraestructura

OpenStack necesita componentes que proporcionen bases de datos, mensajería, balanceo y otras funciones auxiliares.

Estas son las familias de imágenes que construiremos.

| Componente    | Función                                 |
| ------------- | --------------------------------------- |
| MariaDB       | Base de datos                           |
| ProxySQL      | Acceso y distribución de conexiones SQL |
| RabbitMQ      | Mensajería                              |
| Memcached     | Caché                                   |
| HAProxy       | Balanceo                                |
| Keepalived    | VIP y redundancia                       |
| Fluentd       | Gestión de logs                         |
| Cron          | Tareas programadas                      |
| Kolla Toolbox | Operaciones auxiliares                  |
| Open vSwitch  | Conmutación virtual                     |
| OVN           | Networking virtual                      |

También se construirán las dependencias de imágenes que Kolla determine necesarias.

### Servicios OpenStack

| Servicio  | Función      |
| --------- | ------------ |
| Keystone  | Identidad    |
| Glance    | Imágenes     |
| Placement | Recursos     |
| Nova      | Computación  |
| Neutron   | Networking   |
| Horizon   | Interfaz web |
| Cinder    | Volúmenes    |

Cinder se incluye porque formará parte de la plataforma base integrada con Ceph.

### Perfil de construcción

Kolla permite construir imágenes individualmente, seleccionar familias mediante expresiones regulares o utilizar perfiles.

Agrupamos las familias en un perfil llamado `openstack-base`. Lo definimos en `~/openstack-lab/config/kolla-build.conf`.

```ini
[DEFAULT]
base = ubuntu
namespace = openstacklab
registry = 10.70.40.40:5000
tag = 2026.2-0
openstack_release = 2026.2
threads = 2

[profiles]
openstack-base = cron,fluentd,kolla-toolbox,haproxy,keepalived,mariadb,proxysql,rabbitmq,memcached,openvswitch,ovn,keystone,glance,placement,nova-,neutron,horizon,cinder
```

El perfil agrupa las familias de imágenes necesarias para la arquitectura seleccionada.

La opción `threads = 2` limita la concurrencia de construcción. Podrá ajustarse según los recursos disponibles en el bastión.

### Comprobación de la selección

Antes de construir, listamos las imágenes que selecciona Kolla.

```bash
kolla-build \
  --config-file ~/openstack-lab/config/kolla-build.conf \
  --profile openstack-base \
  --list-images
```

Esto permitirá comprobar los nombres y dependencias que Kolla haya identificado.

Conviene revisar especialmente las imágenes de Nova, Neutron y OVN, ya que cada servicio puede necesitar varios contenedores.

La selección deberá contrastarse con las imágenes requeridas por el inventario definitivo de Kolla-Ansible antes del despliegue.

## 6. Construcción y publicación de imágenes

La construcción se realizará directamente contra el registro privado.

Todas las imágenes utilizarán inicialmente la etiqueta:

`2026.2-0`

Incrementaremos el sufijo en cada construcción. Empezamos por `2026.2-0`, seguimos con `2026.2-1` y así sucesivamente.

Las versiones anteriores se conservarán para poder identificar los artefactos utilizados en cada despliegue.

### Ejecución mediante tmux

La construcción completa puede durar bastante tiempo.

Abrimos una sesión de `tmux` para que la construcción pueda seguir si se corta SSH.

```bash
tmux new -s kolla-build
```

Dentro de la sesión activamos el entorno Python.

```bash
source ~/openstack-lab/venvs/kolla/bin/activate
```

Creamos un directorio para guardar los logs.

```bash
mkdir -p ~/openstack-lab/docs/build-logs
```

### Construcción completa

Con el registro operativo, lanzamos la construcción y guardamos la salida con `tee`. `pipefail` permite detectar un fallo de `kolla-build` aunque `tee` termine correctamente.

```bash
set -o pipefail

kolla-build \
  --config-file ~/openstack-lab/config/kolla-build.conf \
  --profile openstack-base \
  --push \
  2>&1 | tee \
  ~/openstack-lab/docs/build-logs/kolla-2026.2-0.log
```

Kolla procesará las imágenes seleccionadas, construirá las dependencias necesarias y publicará los artefactos en el registro configurado.

El proceso puede requerir bastante tiempo y consumir una cantidad considerable de CPU, memoria y almacenamiento.

Para salir de la sesión de `tmux` pulsamos `Ctrl+b`, soltamos ambas teclas y pulsamos `d`.

Volvemos a la sesión con este comando.

```bash
tmux attach -t kolla-build
```

Si se produce algún error, el log permitirá identificar qué imagen ha fallado.

### Consideración sobre BuildKit

Kolla 2026.2 utiliza Docker BuildKit por defecto.

En este laboratorio se empleará el builder Docker predeterminado, con el daemon configurado para permitir el registro HTTP.

## 7. Comprobación de las imágenes publicadas

Al terminar, consultamos el registro y probamos una descarga.

### Consultar el catálogo

```bash
curl -s \
  http://10.70.40.40:5000/v2/_catalog | jq
```

La respuesta mostrará los repositorios publicados.

### Consultar las etiquetas

Consultamos las etiquetas de la imagen de Keystone.

```bash
curl -s \
  http://10.70.40.40:5000/v2/openstacklab/keystone-api/tags/list | jq
```

La respuesta debería incluir la etiqueta `2026.2-0`, siempre que la imagen correspondiente se haya construido correctamente.

### Validar una descarga

Probamos a descargar la imagen con Docker.

```bash
docker pull \
  10.70.40.40:5000/openstacklab/keystone-api:2026.2-0
```

La descarga deberá completarse sin errores.

También se pueden consultar las imágenes disponibles localmente:

```bash
docker image ls | grep openstacklab
```

### Comprobar el conjunto construido

Una descarga comprueba el acceso al registro para esa imagen. Revisamos también el resumen de la construcción y comprobamos que el registro contiene las imágenes previstas.

- Los servicios de infraestructura: MariaDB, ProxySQL, RabbitMQ, HAProxy y componentes auxiliares.
- Los servicios principales: Keystone, Glance, Placement, Nova, Neutron, Horizon y Cinder.
- Las imágenes de OVN y Open vSwitch.
- Las dependencias que Kolla haya incorporado durante el proceso.

Una construcción puede finalizar con errores en imágenes concretas. Por tanto, deberá revisarse el resumen final antes de considerar válido el conjunto publicado.

## 8. Preparación para Kolla-Ansible

El registro privado será la fuente de imágenes utilizada durante el despliegue de OpenStack.

La configuración correspondiente se realizará posteriormente en `/etc/kolla/globals.yml`.

En `globals.yml` indicaremos el registro, el espacio de nombres y la etiqueta de las imágenes.

```yaml
docker_registry: "10.70.40.40:5000"
docker_registry_insecure: "yes"
docker_namespace: "openstacklab"
openstack_tag: "2026.2-0"
```

La etiqueta deberá coincidir exactamente con la utilizada durante la construcción.

Los tres nodos deberán poder descargar las imágenes desde `10.70.40.40:5000`.

Antes de iniciar `kolla-ansible deploy`, se verificará que todas las imágenes requeridas por esa configuración se encuentran disponibles en el registro.

## 9. Validaciones finales

| Componente   | Validación                                   |
| ------------ | -------------------------------------------- |
| Docker       | Servicio operativo                           |
| Registry     | Disponible en `10.70.40.40:5000`             |
| HTTP         | Registro configurado como inseguro en Docker |
| Kolla        | `kolla-build` operativo                      |
| Perfil       | Servicios base seleccionados                 |
| Construcción | Imágenes generadas correctamente             |
| Publicación  | Imágenes disponibles en el registro          |
| Versionado   | Etiqueta `2026.2-0`                          |
| Descarga     | `docker pull` correcto                       |
| Logs         | Resultado de construcción documentado        |

La configuración definitiva de Kolla-Ansible permitirá realizar una última comprobación entre las imágenes disponibles y las que realmente requiere el despliegue.

## 10. Conclusiones

Una vez publicado el conjunto de imágenes, ya podemos comprobar qué repositorios y etiquetas hay en el registro. Usaremos la etiqueta `2026.2-0` para referenciar esta primera construcción en Kolla-Ansible.
