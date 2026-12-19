---
layout: post
title: "Preparando el bastión de administración y automatización para OpenStack"
date: 2026-11-19 00:00:00 +0100
categories: [OpenStack, Infraestructura]
tags: [openstack, kolla-ansible, ansible, ubuntu, tmux]
toc: true
description: "Preparación del bastión de OpenStack con un entorno Python, Kolla-Ansible y un inventario para comprobar el acceso a los tres nodos."
---

*Construyendo una nube privada con OpenStack, Kolla-Ansible y Ceph — Parte 4*

## Introducción

En los artículos anteriores definimos la arquitectura del clúster y sus redes. Ahora vamos a preparar el **bastión de administración**, la máquina virtual desde la que gestionaremos los tres nodos con Ansible y Kolla-Ansible.

Instalaremos las herramientas en un entorno Python independiente, organizaremos los ficheros de trabajo y comprobaremos por SSH y Ansible que podemos ejecutar tareas en los nodos. Más adelante también utilizaremos el bastión para construir las imágenes de OpenStack y alojar el registro privado.

## 1. Características del bastión

Utilizaremos una máquina virtual independiente del clúster para ejecutar las herramientas de administración.

| Recurso           | Configuración           |
| ----------------- | ----------------------- |
| Sistema operativo | Ubuntu Server 24.04 LTS |
| CPU               | 4 vCPU                  |
| Memoria RAM       | 16 GB                   |
| Disco             | 100 GB iniciales        |
| Red               | Management, VLAN 40     |
| Dirección IP      | `10.70.40.40/24`        |

Los recursos indicados son una propuesta inicial. La construcción de imágenes y el almacenamiento del registro privado pueden requerir ampliar la capacidad de CPU, memoria o disco.

En la VLAN 40 utilizaremos las direcciones de gestión que definimos en el artículo anterior.

| Equipo  | Dirección IP  |
| ------- | ------------- |
| Bastión | `10.70.40.40` |
| Nodo 1  | `10.70.40.11` |
| Nodo 2  | `10.70.40.12` |
| Nodo 3  | `10.70.40.13` |

Partimos de una instalación de Ubuntu con acceso a los nodos y a los repositorios de paquetes.

## 2. Preparación del sistema

Actualizamos Ubuntu e instalamos las herramientas de administración y las dependencias de Python.

```bash
sudo apt update
sudo apt upgrade -y

sudo apt install -y \
    git \
    curl \
    wget \
    vim \
    jq \
    rsync \
    tmux \
    openssh-client \
    python3 \
    python3-pip \
    python3-venv \
    python3-dev \
    libffi-dev \
    libssl-dev \
    libdbus-glib-1-dev \
    build-essential
```

### Uso de tmux para tareas de larga duración

Para las tareas largas, como construir imágenes o ejecutar un despliegue, utilizaremos `tmux`.

`tmux` permite mantener sesiones de terminal independientes de la conexión SSH, facilitando que los procesos continúen ejecutándose aunque se cierre la terminal o se interrumpa la conexión con el bastión.

Abrimos una sesión llamada `openstack`.

```bash
tmux new -s openstack
```

Para desconectarnos de la sesión pulsamos `Ctrl+b`, soltamos ambas teclas y pulsamos `d`.

Volvemos a la sesión con este comando.

```bash
tmux attach -t openstack
```

Podemos listar las sesiones con `tmux ls`.

```bash
tmux ls
```

En los siguientes artículos se utilizará este mecanismo para ejecutar operaciones prolongadas sin mantener una conexión SSH permanente. Conviene recordar que `tmux` protege frente a la desconexión de la sesión, pero no frente a un reinicio o fallo del propio bastión.

### Comprobación de Python

Comprobamos qué versión de Python tenemos en el bastión.

```bash
python3 --version
```

Ubuntu 24.04 incorpora Python 3.12 como versión predeterminada.

### Usuario de administración

En los ejemplos trabajaremos con el usuario `ubuntu`, que ya dispone de permisos `sudo`.

Las operaciones de automatización se ejecutarán desde este usuario y Ansible utilizará escalado de privilegios cuando sea necesario.

## 3. Entorno virtual de Python

Instalaremos Kolla-Ansible y sus dependencias en un entorno virtual de Python. Así podremos gestionar las versiones del proyecto por separado de los paquetes de Ubuntu.

Creamos los directorios de trabajo dentro de nuestra carpeta personal.

```bash
mkdir -p ~/openstack-lab/{venvs,inventory,config,docs}
```

La organización inicial será:

```text
openstack-lab/
├── venvs/
├── inventory/
├── config/
└── docs/
```

El directorio `venvs` contendrá los entornos Python.

El resto se utilizará para inventarios, configuraciones y documentación.

### Crear el entorno virtual

```bash
python3 -m venv ~/openstack-lab/venvs/kolla

source ~/openstack-lab/venvs/kolla/bin/activate
```

Con el entorno activo, actualizamos las herramientas de instalación.

```bash
python -m pip install --upgrade pip setuptools wheel
```

A partir de este momento, los paquetes instalados mediante `pip` quedarán dentro del entorno virtual.

Para comprobarlo:

```bash
which python
which pip
```

Ambos comandos deberán mostrar rutas dentro de `~/openstack-lab/venvs/kolla/`.

## 4. Instalación de Ansible y Kolla-Ansible

Kolla-Ansible utiliza Ansible para desplegar y configurar los servicios de OpenStack.

La compatibilidad entre versiones es importante. No conviene instalar indiscriminadamente la última versión disponible de Ansible sin comprobar los requisitos de la versión de Kolla-Ansible seleccionada.

Para esta serie se utilizará como referencia **OpenStack 2026.2**, con la correspondiente rama estable de Kolla-Ansible.

### Instalación de Ansible

Para la combinación de versiones propuesta se utilizará inicialmente Ansible Core 2.20, sujeto a la validación de compatibilidad de la versión definitiva de Kolla-Ansible.

```bash
python -m pip install 'ansible-core>=2.20,<2.21'
```

Comprobamos las versiones instaladas.

```bash
ansible --version
ansible-playbook --version
```

### Instalación de Kolla-Ansible

Instalamos Kolla-Ansible desde la rama elegida para la serie.

```bash
python -m pip install \
  'git+https://opendev.org/openstack/kolla-ansible@stable/2026.2'
```

Una vez terminada la instalación:

```bash
kolla-ansible --version
```

Instalamos las dependencias de Ansible Galaxy que utiliza Kolla-Ansible.

```bash
kolla-ansible install-deps
```

Con estos pasos, el bastión dispondrá de las herramientas básicas necesarias para administrar el despliegue.

En una infraestructura productiva conviene fijar versiones exactas de paquetes y dependencias, evitando que diferentes ejecuciones del procedimiento produzcan entornos distintos.

Guardamos las versiones que ha resuelto `pip` como referencia para el laboratorio.

```bash
python -m pip freeze > ~/openstack-lab/docs/python-packages.txt
```

Este archivo permitirá consultar las versiones del entorno utilizado. No sustituye un mecanismo completo de bloqueo de dependencias, pero resulta útil como referencia.

## 5. Organización del proyecto

La configuración de OpenStack debe mantenerse separada de las herramientas utilizadas para desplegarla.

Kolla-Ansible proporciona los playbooks y roles, mientras que los inventarios y variables contienen las decisiones específicas de cada infraestructura.

Por tanto, resulta conveniente mantener estos elementos organizados y versionados.

La estructura de trabajo será:

```text
openstack-lab/
├── venvs/
│   └── kolla/
│
├── inventory/
│   ├── bootstrap.ini
│   └── multinode
│
├── config/
│   ├── globals.yml
│   └── ansible.cfg
│
└── docs/
    └── python-packages.txt
```

`bootstrap.ini` será un inventario sencillo para validar la conectividad inicial.

`multinode` contendrá posteriormente la distribución de roles de Kolla-Ansible.

`globals.yml` almacenará los parámetros generales del despliegue.

El fichero `ansible.cfg` permitirá establecer opciones específicas de Ansible.

### Preparación de los archivos de Kolla-Ansible

Preparamos el directorio de configuración de Kolla-Ansible.

```bash
sudo mkdir -p /etc/kolla
sudo chown "$USER:$USER" /etc/kolla
```

Los archivos de ejemplo se encuentran dentro del entorno virtual.

Pueden localizarse mediante:

```bash
find ~/openstack-lab/venvs/kolla/share/kolla-ansible \
  -name globals.yml -o -name multinode
```

Copiamos los ejemplos de configuración y el inventario `multinode`.

```bash
cp -a \
  ~/openstack-lab/venvs/kolla/share/kolla-ansible/etc_examples/kolla/. \
  /etc/kolla/

cp \
  ~/openstack-lab/venvs/kolla/share/kolla-ansible/ansible/inventory/multinode \
  ~/openstack-lab/inventory/multinode
```

Estos archivos todavía no se configurarán para desplegar OpenStack.

La definición del inventario multinodo, las interfaces de red, las VIP y los servicios habilitados se realizará en el artículo dedicado a la configuración de Kolla-Ansible.

### Control de versiones

Git permitirá mantener un historial de los cambios realizados sobre las configuraciones.

No obstante, las credenciales y secretos no deben almacenarse en texto plano dentro del repositorio.

El archivo `passwords.yml`, las claves SSH privadas y los certificados con claves privadas deberán mantenerse fuera del control de versiones o protegerse mediante mecanismos de cifrado adecuados.

También se excluirán los entornos virtuales, que pueden reconstruirse a partir de las dependencias documentadas.

## 6. Acceso SSH a los nodos

Ansible necesita conectividad SSH con los servidores que administrará.

Se asumirá que **el acceso mediante claves SSH desde el bastión a los tres nodos ya está configurado y funciona correctamente**.

También se considera que el usuario administrativo dispone de los permisos `sudo` necesarios para ejecutar tareas de automatización.

Por tanto, no será necesario generar claves ni modificar la configuración SSH de los nodos.

### Verificación de conectividad

Desde el bastión comprobamos el acceso a cada nodo. Cerramos cada sesión con `exit` antes de abrir la siguiente.

```bash
ssh ubuntu@10.70.40.11
ssh ubuntu@10.70.40.12
ssh ubuntu@10.70.40.13
```

Las conexiones deberán completarse utilizando la autenticación SSH previamente configurada.

Con esta comprobación se valida que el bastión dispone de acceso administrativo a los tres servidores.

## 7. Primer inventario de Ansible

Para comprobar SSH y la ejecución remota con Ansible, creamos el fichero `~/openstack-lab/inventory/bootstrap.ini`.

```bash
[openstack_nodes]
node01 ansible_host=10.70.40.11
node02 ansible_host=10.70.40.12
node03 ansible_host=10.70.40.13

[openstack_nodes:vars]
ansible_user=ubuntu
ansible_python_interpreter=/usr/bin/python3
ansible_become=true
```

Este inventario no será el utilizado para desplegar OpenStack.

Únicamente servirá para validar la conexión y preparar la automatización inicial.

### Comprobación mediante Ansible

Con el entorno virtual activado:

```bash
ansible -i ~/openstack-lab/inventory/bootstrap.ini \
  openstack_nodes -m ping
```

El resultado esperado será una respuesta `pong` de cada nodo.

```text
node01 | SUCCESS => {
    "ping": "pong"
}

node02 | SUCCESS => {
    "ping": "pong"
}

node03 | SUCCESS => {
    "ping": "pong"
}
```

Este módulo no realiza un ping ICMP, comprueba que Ansible puede conectarse mediante SSH y ejecutar Python en el nodo remoto.

También se puede verificar la versión del sistema operativo:

```bash
ansible -i ~/openstack-lab/inventory/bootstrap.ini \
  openstack_nodes \
  -m command -a "cat /etc/os-release"
```

Y comprobar el usuario con el que se ejecutan las tareas:

```bash
ansible -i ~/openstack-lab/inventory/bootstrap.ini \
  openstack_nodes \
  -m command -a "whoami"
```

Como el inventario tiene habilitado `ansible_become`, este último comando debería ejecutarse con privilegios de `root`, siempre que el usuario disponga de la configuración `sudo` adecuada.

## 8. Validaciones finales

Revisamos que el bastión está preparado.

| Componente     | Validación                              |
| -------------- | --------------------------------------- |
| Ubuntu 24.04   | Sistema actualizado                     |
| Networking     | Acceso a los tres nodos                 |
| Python         | Entorno virtual operativo               |
| Ansible        | Instalación y ejecución correctas       |
| Kolla-Ansible  | Herramienta instalada y accesible       |
| Ansible Galaxy | Dependencias instaladas                 |
| SSH            | Autenticación mediante claves operativa |
| tmux           | Creación y recuperación de sesiones     |
| Inventario     | Acceso correcto a los tres nodos        |
| Git            | Estructura preparada para versionado    |

Todavía no se ejecutarán los comandos `bootstrap-servers`, `prechecks` ni `deploy` de Kolla-Ansible, porque estas operaciones requieren que los nodos, las redes, los servicios y el inventario definitivo estén correctamente preparados.

## 9. Conclusiones

El inventario inicial nos permite comprobar desde el bastión que los tres nodos responden por SSH, que Ansible puede ejecutar Python y que podemos elevar privilegios con `sudo`. Utilizaremos ese mismo entorno de trabajo cuando preparemos el inventario de despliegue.
