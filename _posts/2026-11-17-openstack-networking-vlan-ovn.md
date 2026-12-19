---
layout: post
title: "Arquitectura de networking para OpenStack: VLAN, OVN y conectividad pública"
date: 2026-11-17 00:00:00 +0100
categories: [OpenStack, Infraestructura]
tags: [openstack, neutron, ovn, ceph, networking, vlan]
toc: true
description: "Diseño de las cinco VLAN del laboratorio OpenStack, los túneles Geneve y el acceso público a las instancias y las API."
---

*Construyendo una nube privada con OpenStack, Kolla-Ansible y Ceph — Parte 3*

## Introducción

En el artículo anterior vimos cómo distribuiremos los servicios de OpenStack entre los tres nodos. Ahora vamos a definir cómo se comunicarán esos nodos y por dónde entrará el tráfico de usuarios e instancias.

Si conocemos las VLAN y los bridges de Proxmox, la parte física nos resultará familiar. Sobre esa infraestructura, Neutron y OVN nos permiten crear redes de proyecto y transportar su tráfico entre nodos mediante túneles Geneve.

Definiremos cinco VLAN y su direccionamiento. También veremos dos recorridos distintos desde Internet: el de una conexión a una instancia con floating IP y el de una petición a Horizon o a las API.

## 1. Infraestructura de partida

Partimos de tres nodos con Ubuntu Server 24.04 LTS y enlaces redundantes de 10 GbE preparados para transportar VLAN. El bastión se conectará a la red de gestión. Usaremos el mismo esquema de referencia en las siguientes entregas.

### Redes de infraestructura y redes virtuales

Conviene distinguir dos niveles.

**Redes de infraestructura.** Proporcionan conectividad a los nodos, servicios de OpenStack, Ceph y componentes de OVN. Se apoyan en VLAN y direccionamiento definidos sobre la infraestructura física.

**Redes de proyecto.** Son redes creadas por los usuarios mediante Neutron. Pueden estar aisladas unas de otras y utilizar direccionamientos independientes, incluso coincidentes.

Las redes de proyecto no necesitan corresponderse directamente con VLAN físicas. OVN permite transportar su tráfico mediante redes overlay.

Esta separación es una de las bases del networking de OpenStack.

## 2. Redes funcionales

Utilizaremos cinco VLAN, cada una con una función en el laboratorio.

| Red                       | Función                                            |
| ------------------------- | -------------------------------------------------- |
| Management + Internal API | Administración y comunicación interna de OpenStack |
| Tenant overlay            | Transporte Geneve de las redes virtuales           |
| Ceph                      | Comunicaciones del almacenamiento distribuido      |
| Provider                  | Conectividad pública de las instancias             |
| Public API                | Publicación de Horizon y API mediante NAT          |

### Management + Internal API

Usaremos la misma VLAN para administrar los nodos desde el bastión y para la comunicación interna de OpenStack. Así podemos concentrar ambos usos en una subred privada y reservar otras VLAN para el acceso público.

### Tenant overlay

Cada nodo tendrá una dirección IP para los túneles Geneve. Por esos túneles circulará el tráfico de las redes de proyecto, que tendrán su propio direccionamiento.

### Ceph

Dedicaremos una VLAN a Ceph. En el laboratorio usaremos esa misma red para el acceso de los clientes y para la replicación entre nodos.

### Provider

La red Provider permitirá conectar las instancias con la infraestructura externa mediante routers virtuales y floating IPs.

Dispondrá de direccionamiento público directamente accesible desde Internet.

Los tres nodos participarán como posibles gateways OVN, evitando concentrar esta función en un único servidor.

### Public API

Horizon y las API tendrán una VIP privada en una VLAN dedicada. El firewall perimetral recibirá las conexiones HTTPS en una IP pública y las redirigirá a esa VIP mediante DNAT.

## 3. Diseño de VLAN y direccionamiento

Usaremos subredes privadas `10.70.x.0/24` para las redes de infraestructura y un rango de documentación como ejemplo para Provider.

| VLAN | Red funcional             | Subred           |
| ---- | ------------------------- | ---------------- |
| 40   | Management + Internal API | `10.70.40.0/24`  |
| 41   | Tenant overlay            | `10.70.41.0/24`  |
| 30   | Ceph                      | `10.70.30.0/24`  |
| 51   | Provider                  | `203.0.113.0/24` |
| 42   | Public API                | `10.70.42.0/24`  |

El rango `203.0.113.0/24` está reservado para documentación. En el despliegue se sustituirá por el rango público asignado a la infraestructura.

### Direccionamiento de los nodos

Los tres servidores dispondrán de direcciones en las redes donde necesiten comunicarse mediante IP.

| Red                       | Nodo 1        | Nodo 2        | Nodo 3        |
| ------------------------- | ------------- | ------------- | ------------- |
| Management + Internal API | `10.70.40.11` | `10.70.40.12` | `10.70.40.13` |
| Tenant overlay            | `10.70.41.11` | `10.70.41.12` | `10.70.41.13` |
| Ceph                      | `10.70.30.11` | `10.70.30.12` | `10.70.30.13` |

La red Provider no necesitará una dirección IP convencional en el sistema operativo de cada nodo.

Su conectividad se implementará mediante Open vSwitch y los gateways de OVN.

### Bastión, VIP y floating IPs

Reservaremos estas direcciones para el bastión, las VIP y las floating IPs.

| Elemento                  | Dirección                     |
| ------------------------- | ----------------------------- |
| Bastión de administración | `10.70.40.40`                 |
| VIP interna OpenStack     | `10.70.40.100`                |
| VIP Public API            | `10.70.42.100`                |
| Pool de floating IPs      | `203.0.113.100–203.0.113.199` |

La VIP interna permitirá acceder a los endpoints internos de OpenStack.

La VIP Public API se utilizará para publicar Horizon y las API a través del firewall perimetral.

El pool de floating IPs proporcionará direcciones públicas a las instancias mediante Neutron.

La asignación definitiva de estas direcciones se realizará durante los artículos de implementación.

## 4. Neutron, OVN y Open vSwitch

**Neutron** proporciona las API y administra recursos como redes, subredes, puertos, routers, security groups y floating IPs.

**OVN** implementa las funciones de networking virtual mediante un plano de control distribuido.

**Open vSwitch (OVS)** proporciona los mecanismos de conmutación y procesamiento del tráfico en los nodos.

Cuando un usuario crea una red privada, Neutron administra el recurso y OVN determina cómo implementar su conectividad. OVS participa en el procesamiento del tráfico correspondiente.

### Redes overlay mediante Geneve

Si dos instancias de la misma red privada están en nodos distintos, OVN transportará su tráfico por un túnel Geneve entre esos nodos. La red física proporciona conectividad IP entre los extremos del túnel en `10.70.41.0/24`. Así podemos tener varias redes de proyecto sobre la misma VLAN de transporte. Durante el despliegue ajustaremos la MTU para dejar espacio a las cabeceras de Geneve.

## 5. Conectividad externa de las instancias

Las instancias utilizarán redes privadas creadas mediante Neutron.

Por ejemplo, un proyecto podría disponer de una red con direccionamiento `192.168.10.0/24`.

Las instancias conectadas a esa red podrán comunicarse entre ellas y, mediante un router virtual, acceder a la red Provider.

### Routers y floating IPs

Para proporcionar acceso desde Internet se podrán asociar floating IPs públicas a las instancias.

En este ejemplo asociamos la floating IP `203.0.113.120` a una instancia en la red privada del proyecto.

| Recurso                     | Dirección         |
| --------------------------- | ----------------- |
| Red privada del proyecto    | `192.168.10.0/24` |
| IP privada de una instancia | `192.168.10.20`   |
| Floating IP                 | `203.0.113.120`   |

OVN implementará los mecanismos de routing y traducción de direcciones necesarios.

La instancia continuará utilizando su dirección privada, mientras que la floating IP permitirá establecer conectividad desde el exterior.

A diferencia de la publicación de las API, **las floating IPs no necesitarán una segunda traducción NAT en el firewall perimetral**.

La red Provider dispondrá de direccionamiento público directamente accesible, con las rutas y políticas de filtrado correspondientes.

### Gateways OVN

Los tres nodos participarán en las funciones de gateway de OVN.

Esto permitirá distribuir la conectividad externa y evitar que dependa exclusivamente de un único servidor.

No significa que cada conexión sea procesada simultáneamente por los tres nodos. OVN utilizará sus mecanismos de selección y recuperación según la topología configurada.

La configuración detallada de gateways, bridges y mappings se abordará durante el despliegue de Neutron.

## 6. Publicación de Horizon y las API

La publicación de los servicios de OpenStack seguirá un esquema diferente al de las floating IPs.

Los endpoints públicos de Horizon y las API utilizarán una dirección privada, publicada hacia Internet mediante el firewall perimetral.

El tráfico HTTPS seguirá este recorrido.

```text
                  INTERNET
                     |
                     v
           +--------------------+
           | FIREWALL PERIMETRAL|
           |                    |
           | IP publica :443    |
           |        |           |
           |       DNAT         |
           +--------+-----------+
                    |
                    v
              PUBLIC API
               VLAN 42
            10.70.42.0/24
                    |
                    v
           VIP 10.70.42.100
                    |
                  HAProxy
                    |
          +---------+---------+
          |         |         |
          v         v         v
        Nodo 1    Nodo 2    Nodo 3
                    |
             Servicios OpenStack
```

La publicación mediante NAT permite centralizar en el firewall las políticas de exposición y filtrado de los servicios.

La VIP privada se utilizará como destino de la traducción, mientras que el catálogo de endpoints de Keystone deberá anunciar los nombres DNS y las URL accesibles para los usuarios.

Los certificados TLS tendrán que ser válidos para esos nombres.

El diseño concreto del firewall y las reglas NAT quedan fuera del alcance de la serie.

## 7. Arquitectura de red resultante

El diagrama reúne las cinco VLAN y muestra cómo llegan al clúster las conexiones externas.

```text
                         INTERNET
                            |
              +-------------+-------------+
              |                           |
              v                           v
        FIREWALL NAT                 RED PROVIDER
              |                        VLAN 51
              |                     IP publicas
              v                           |
         PUBLIC API                 Gateways OVN
          VLAN 42                        |
       10.70.42.0/24                Floating IPs
              |                           |
              +-------------+-------------+
                            |
                   CLUSTER OPENSTACK
              +-------------+-------------+
              |             |             |
            Nodo 1        Nodo 2        Nodo 3
              |             |             |
           Control       Control       Control
           Compute       Compute       Compute
           Ceph OSD      Ceph OSD      Ceph OSD
           OVN GW        OVN GW        OVN GW
              |             |             |
              +-------------+-------------+
                            |
                 REDES DE INFRAESTRUCTURA
                            |
             +--------------+--------------+
             |              |              |
          MGMT/API        TENANT          CEPH
          VLAN 40         VLAN 41        VLAN 30
        10.70.40.0/24   10.70.41.0/24  10.70.30.0/24
             |
          BASTION
        10.70.40.40
```

Durante la implementación definiremos las interfaces VLAN, los bridges de Open vSwitch y las configuraciones correspondientes de Kolla-Ansible.

## 8. Alta disponibilidad y aislamiento

Las VLAN separan el tráfico de cada red, pero los enlaces físicos siguen siendo compartidos. Si Ceph está recuperando datos, por ejemplo, ese tráfico puede competir con los túneles Geneve por el ancho de banda disponible.

Cuando probemos la pérdida de un nodo, comprobaremos por separado si podemos acceder a Horizon y a las API a través de la VIP y si las floating IPs siguen accesibles a través de los gateways de OVN.

## 9. Conclusiones

Con este diseño tenemos cinco VLAN. Gestión y las API internas comparten una subred. Ceph y los túneles Geneve tienen sus propias redes. Hacia el exterior, las instancias usan floating IPs de la red Provider, mientras que Horizon y las API se publican mediante DNAT hacia una VIP privada.
