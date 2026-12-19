---
layout: post
title: "Recuperando un nodo Proxmox con OpenCode: los agentes de IA en el día a día de un sysadmin"
date: 2026-12-19 00:00:00 +0100
categories: [Proxmox, Automatización]
tags: [proxmox, proxmenux, opencode, ia, sysadmin, disaster-recovery, zfs]
toc: true
description: "Recuperación real de un nodo de un clúster Proxmox tras el fallo de su disco de sistema, utilizando OpenCode como agente de IA para el diagnóstico y la intervención."
---

El disco NVMe de sistema de uno de los nodos de mi clúster Proxmox había fallado y el sistema había quedado inservible. Tocaba sustituirlo, reinstalar Proxmox y recuperar la configuración del nodo a partir de un backup que había realizado previamente con **ProxMenux**.

Hasta aquí, nada especialmente novedoso para quienes llevamos tiempo administrando sistemas. Sustituir hardware, reinstalar un sistema y recuperar su configuración forma parte de nuestro trabajo.

Lo interesante en esta ocasión es que, durante buena parte de la recuperación, estuve trabajando con **OpenCode**, un agente de IA desde el que podemos ejecutar comandos, consultar ficheros y analizar los resultados de esas operaciones.

Y, curiosamente, uno de los momentos más importantes de toda la intervención fue un comando que **no llegamos a ejecutar**.

No quiero que este artículo sea otro procedimiento de recuperación de un nodo Proxmox. Me interesa contar lo que ocurrió durante la intervención y, a partir de ahí, qué pueden aportar herramientas como OpenCode al trabajo diario de un administrador de sistemas.

> Los nombres de los nodos y los datos identificativos de la infraestructura se han anonimizado. Las versiones, los problemas encontrados y los resultados corresponden a la recuperación real. Algunas operaciones son específicas de este escenario y no deben utilizarse como procedimiento genérico de recuperación.

## 1. El escenario de partida

El clúster está formado por tres NUCs con Proxmox VE 9.2.2. Cada uno de ellos tiene dos discos:

- Un NVMe para el sistema operativo y el almacenamiento `local-lvm`.
- Un SSD SATA de 2 TB con un pool ZFS local (`zfs-0`), en el que almaceno la mayor parte de los discos de las máquinas virtuales y los contenedores.

Dispongo también de dos servidores Proxmox Backup Server (PBS), un almacenamiento NFS para ISOs y plantillas y backups de la configuración de Proxmox realizados con ProxMenux 1.2.9. Buena parte de las máquinas virtuales y los contenedores se gestionan mediante Terraform desde un repositorio de infraestructura.

El nodo que había fallado era `pve-node-2`. Los otros dos seguían funcionando y mantenían el quórum del clúster.

Tras sustituir el disco, instalé Proxmox desde cero manteniendo el nombre del nodo y su direccionamiento original y restauré la configuración con ProxMenux.

El resultado, aparentemente, era bastante bueno. El nodo arrancaba, podía acceder a la interfaz web y volvían a aparecer las máquinas virtuales y los contenedores.

Pero el nodo todavía no estaba integrado correctamente en el clúster y sus máquinas no podían arrancar. Y, como veremos más adelante, las configuraciones que aparecían en la interfaz web tampoco eran las que esperaba encontrar allí.

## 2. OpenCode: algo más que un chatbot que nos proporciona comandos

Normalmente asociamos herramientas como OpenCode al desarrollo de software, pero buena parte de lo que hacemos administrando sistemas también consiste en trabajar con ficheros, ejecutar comandos, interpretar resultados y tomar decisiones en función de ellos.

Si le preguntamos a un chatbot cómo recuperar un nodo de Proxmox, probablemente recibamos una respuesta razonable con una serie de pasos. Después tendremos que ejecutarlos, interpretar las salidas y volver al chat con los resultados cuando encontremos algo que no encaje con el procedimiento.

Con un agente podemos trabajar de otra forma. Si dispone de acceso al sistema y de los permisos adecuados, puede ejecutar esas consultas directamente, analizar la información que obtiene y relacionarla con la de otras comprobaciones que ha ido realizando.

En este caso, el primer trabajo con OpenCode consistió en realizar una auditoría del nodo a través de SSH, en modo de solo lectura. Revisamos desde los discos y sus datos SMART hasta los servicios de Proxmox, la configuración de red, los almacenamientos, los certificados y el estado del clúster.

Algunos de los comandos utilizados durante esa auditoría fueron:

```shell
pveversion
systemctl --failed
pvecm status
journalctl -p 3 -b
lsblk
pvesm status
zpool status -v
qm list
pct list
```

Lo interesante no es que el agente sepa qué hace `systemctl --failed` o que sea capaz de ejecutar un `pvecm status`. Eso lo podemos hacer nosotros sin demasiado esfuerzo.

Lo interesante es que pueda manejar toda esa información de forma conjunta e ir profundizando allí donde encuentra algo que no cuadra. En lugar de ir lanzando uno a uno todos esos comandos y anotando los resultados, puedo concentrarme en interpretar junto a él qué significa el estado que estamos viendo.

## 3. Lo que había recuperado realmente ProxMenux

La auditoría inicial nos permitió distinguir bastante bien qué cosas estaban funcionando y cuáles no.

| Componente | Estado tras restaurar la configuración |
| --- | --- |
| Hardware | NVMe nuevo y SSD de datos sin errores SMART detectados |
| Red | Bond 802.3ad, bridges y VLANs correctamente configurados |
| Servicios base | Servicios de Proxmox activos |
| Configuración de almacenamientos | Restaurada, incluida la de PBS |
| Pool ZFS de datos | No importado |
| Corosync | No arrancaba por la ausencia de la clave de autenticación |
| `/etc/pve` | En modo de solo lectura por falta de quórum en el nodo |

ProxMenux había hecho un buen trabajo recuperando la configuración que contenía el backup. El problema es que recuperar esa configuración no equivale a recuperar el estado actual de un sistema distribuido.

Había tres ámbitos sobre los que trabajar: los datos, el clúster y las máquinas virtuales y los contenedores. El orden era importante, porque había operaciones de configuración que no podíamos realizar hasta recuperar el quórum.

### Recuperar el almacenamiento

El pool ZFS seguía en el SSD SATA. Sin embargo, al haber instalado de nuevo el sistema operativo, el nodo tenía un `hostid` diferente y el servicio encargado de importar el pool estaba fallando.

El pool estaba sano. Una vez identificado y comprobado que era un almacenamiento local que no estaba siendo utilizado por otra máquina, pudimos importarlo forzando la operación:

```shell
zpool import -f zfs-0
zpool status
zfs list
```

El pool quedó `ONLINE`, sin errores. A partir de ese momento teníamos acceso a los discos de las máquinas que habían sobrevivido al fallo del NVMe.

Y es precisamente al relacionar el inventario de los volúmenes del pool con las configuraciones restauradas cuando apareció el problema más interesante de toda la recuperación.

### Nueve configuraciones que no deberían estar allí

Las nueve configuraciones de guests que habíamos recuperado del backup no se correspondían con los discos del pool de ese nodo.

Al consultar el resto del clúster encontramos la explicación. Esas máquinas virtuales y contenedores se habían migrado a `pve-node-1` después de que se realizara el backup de ProxMenux. Seguían existiendo, con sus discos en el almacenamiento de ese otro nodo, y las cargas activas continuaban prestando sus servicios.

A su vez, el clúster que seguía funcionando conservaba las configuraciones correctas de `pve-node-2`: tres VMs y seis contenedores. Los discos que seguían existiendo en el pool recuperado encajaban con ese inventario, salvo los recursos que dependían del NVMe averiado.

Teníamos, por tanto, dos fotografías de momentos diferentes:

- La configuración antigua del nodo, recuperada desde el backup.
- La configuración vigente del clúster, incluidos los cambios realizados después del backup.

No teníamos que recuperar las nueve configuraciones antiguas. Teníamos que evitar que interfirieran con las máquinas que ya existían en el clúster. Reincorporar el nodo sin resolver antes esta discrepancia suponía arriesgarnos a introducir definiciones de VMIDs que ya estaban siendo utilizadas en otro nodo.

Es un buen ejemplo de por qué resulta tan interesante que el agente pueda consultar varios sistemas durante una incidencia. Si solo hubiéramos analizado el servidor averiado, podríamos haber dado por buenas las configuraciones que había restaurado ProxMenux.

## 4. El comando que no ejecutamos

Una vez recuperados los datos, la decisión fue reincorporar el nodo al clúster existente. El planteamiento inicial contemplaba eliminar la antigua entrada del nodo con `pvecm delnode` y añadirlo de nuevo mediante `pvecm add`.

Hasta cierto punto, tenía sentido. Pero antes de realizar la operación se estableció una condición muy concreta: comprobar, desde uno de los nodos que seguía en funcionamiento, que el directorio correspondiente a `pve-node-2` bajo `/etc/pve/nodes/` no contenía configuraciones de máquinas virtuales o contenedores que necesitáramos conservar.

La comprobación reveló que sí contenía las configuraciones válidas de las máquinas que queríamos recuperar.

**Se canceló la operación.** No queríamos eliminar ese estado del clúster ni arriesgarnos a perderlo durante el proceso de retirada y reincorporación del nodo.

Me parece especialmente interesante este punto cuando hablamos de utilizar agentes de IA para administrar sistemas. No basta con que el agente sea capaz de seguir un procedimiento conocido. Necesita comprobar que las condiciones en las que ese procedimiento es válido se cumplen en nuestra infraestructura.

Y nosotros necesitamos entender suficientemente bien el sistema como para saber qué condiciones debemos exigirle.

### Intervenir sobre `pmxcfs`

El problema que quedaba por resolver era algo particular. Necesitábamos eliminar las configuraciones obsoletas de la copia local del nodo reinstalado, pero `/etc/pve` estaba en modo de solo lectura al no disponer este de quórum. Incluso un simple `qm unlock` sobre un lock de backup que había quedado obsoleto fallaba con `Permission denied`.

`pmxcfs` es el sistema de ficheros que utiliza Proxmox para mantener y distribuir la configuración del clúster. En el nodo recuperado, su base de datos local estaba en:

```text
/var/lib/pve-cluster/config.db
```

En este caso se optó por una intervención directa sobre esa base de datos SQLite, después de realizar una copia de seguridad y con `pve-cluster` detenido. Es una operación excepcional, no el mecanismo que utilizaría habitualmente para reincorporar un nodo.

Aquí también hubo que revisar el procedimiento. La tabla `tree` de la base de datos no tenía una columna `path`; había que reconstruir la ubicación de cada fichero a partir de sus relaciones de ascendencia. Una primera aproximación suponía que la raíz tenía un determinado identificador y falló sin modificar nada.

La operación definitiva localizó las nueve configuraciones por su nombre exacto y comprobó que pertenecían al directorio del nodo y al tipo de guest esperado antes de eliminarlas.

En lugar de intentar borrarlas una a una utilizando SQL directamente, el agente podía preparar y ejecutar una pequeña operación en Python, inspeccionar previamente la estructura real de los datos e incorporar esas comprobaciones. Pero la decisión sobre **qué configuraciones debían desaparecer y cuáles debían permanecer intactas** seguía siendo una cuestión de arquitectura del clúster, no de programación.

### Un pequeño detalle: nos quedamos sin acceso por SSH

Durante esta parte apareció otro problema que merece la pena contar, aunque no formara parte del fallo original.

En estos nodos, `/root/.ssh/authorized_keys` es un enlace simbólico a un fichero que reside en `pmxcfs`:

```text
/root/.ssh/authorized_keys -> /etc/pve/priv/authorized_keys
```

Al detener `pve-cluster`, `/etc/pve` deja de estar montado y ese enlace deja de resolver. El problema no afecta necesariamente a la sesión SSH que ya tenemos abierta, pero sí a las nuevas conexiones que intentemos establecer usando autenticación por clave pública.

El agente estaba ejecutando operaciones mediante SSH. Después de parar el servicio, las nuevas conexiones por clave comenzaron a fallar.

Pudimos recuperar el acceso mediante la autenticación por contraseña y volver a levantar el servicio. A partir de ahí, la intervención se completó utilizando una única sesión SSH que detenía el servicio, realizaba la operación en la base de datos y volvía a arrancarlo.

De aquí salió una lección muy concreta: cuando un agente ejecuta comandos remotos, no podemos asumir que va a mantener abierta la misma sesión de un comando al siguiente. Y cuando vamos a intervenir sobre un servicio del que depende nuestro propio acceso al sistema, interesa disponer de una vía alternativa, como la consola física o IPMI.

No es un problema exclusivo de los agentes de IA. Nos podría haber ocurrido exactamente lo mismo realizando la operación a mano o desde un script. Pero muestra por qué debemos entender cómo está trabajando el agente sobre la infraestructura.

### Tres nodos, de nuevo

Quedaba resolver por qué no arrancaba Corosync. El error era bastante explícito:

```text
Could not open /etc/corosync/authkey: No such file or directory
```

La configuración de Corosync sí estaba restaurada y coincidía con la de los otros dos nodos. Sin embargo, su clave de autenticación se encuentra en `/etc/corosync/authkey`, fuera del ámbito de `/etc/pve` que había respaldado ProxMenux.

Después de comprobar que las configuraciones de Corosync coincidían, recuperamos la clave de uno de los nodos activos y arrancamos el servicio en el nodo recuperado. El clúster pasó a disponer de nuevo de sus tres nodos con quórum.

En ese momento se sincronizó `pmxcfs` y aparecieron las configuraciones correctas de las máquinas del nodo. Comprobamos también que los ficheros de configuración de los almacenamientos, usuarios, realms y jobs de backup coincidían en los tres nodos.

En cuanto a los certificados, el backup había incluido la CA del clúster y no fue necesario volver a generarlos.

Faltaba reconstruir la confianza SSH entre los nodos, ya que el nodo reinstalado tenía nuevas claves. Una vez actualizadas las correspondientes claves públicas y las entradas de `known_hosts`, se comprobó la comunicación SSH entre los tres nodos tanto por la red de gestión como por la del clúster.

## 5. Recuperar las máquinas y los contenedores

Llegados a este punto, realizamos un reinicio controlado del nodo para verificar que no dependíamos de ninguna operación manual realizada durante la sesión.

Al volver a arrancar, el pool ZFS se importó automáticamente, el nodo recuperó el quórum y no había ninguna unidad de systemd en estado `failed`. La recuperación de las cargas pudo continuar, aunque no todas estaban en la misma situación.

- Un contenedor tenía su `rootfs` en `local-lvm`. Sus datos habían desaparecido con el NVMe del sistema y lo restauré desde PBS.
- Una máquina virtual no encontraba un fichero YAML utilizado por cloud-init. Su configuración hacía referencia a un *snippet* que residía en `/var/lib/vz/snippets` y que tampoco había sobrevivido al fallo del NVMe. En este caso concreto, cloud-init ya había aplicado su configuración al sistema invitado, por lo que pudimos retirar temporalmente la referencia a `cicustom` y arrancar la máquina. Quedaba regenerar el fichero desde el repositorio de infraestructura.
- Una pequeña VM auxiliar utilizada para PXE también había perdido su disco y no tenía backup. Decidí eliminarla, ya que no era necesario recuperar sus datos.

En una misma incidencia hemos utilizado tres cosas diferentes: el backup de configuración de ProxMenux, la información que conservaba el propio clúster y las copias de seguridad de las máquinas en PBS. Ninguna sustituye a las otras.

También aprovechamos para revisar el uso del pool ZFS. Encontramos volúmenes de antiguas máquinas que llevaban tiempo eliminadas y cuyos snapshots de replicación seguían ocupando espacio.

Antes de eliminar nada, comprobamos que los VMIDs no existían en ningún nodo, que los volúmenes exactos no estaban referenciados por otras máquinas y que no había jobs de replicación asociados. Durante esa revisión incluso apareció un falso positivo al buscar por subcadena: `vm-112` coincidía también con los discos de la VM 1122.

Tras verificar los nombres exactos y eliminar los volúmenes huérfanos, la ocupación del pool pasó de **332 GB a 14,8 GB**, unos 317 GB recuperados.

## 6. Ya que estábamos, ¿cómo estaban los otros nodos?

Después de recuperar el nodo, extendimos la auditoría con OpenCode a otro miembro del clúster. En `pve-node-3` había un pool ZFS que llevaba meses en estado `DEGRADED`.

Al revisar el estado del pool, sin embargo, encontramos unos resultados que no parecían corresponder con un disco que estuviera fallando en ese momento: contadores de errores ZFS a cero, el último scrub sin errores, SMART sin errores de medios detectados y un enlace SATA estable.

Todo apuntaba a que el estado `DEGRADED` procedía de un episodio anterior. Después de revisar esas evidencias, se limpió el estado de error del pool y se realizó un nuevo scrub para validar el resultado. Terminó en 18 minutos, sin errores y sin datos que reparar.

Lo curioso es que hacía meses que no se ejecutaba ningún scrub sobre ese pool. Al investigar la tarea mensual de mantenimiento de ZFS de ese nodo encontramos un filtro equivalente a este:

```shell
zpool list -H -o health,name | awk -F'\t' '$1 == "ONLINE" {print $2}'
```

La tarea solo seleccionaba los pools en estado `ONLINE`. El estado degradado que había quedado registrado era precisamente lo que provocaba que se omitieran los scrubs mensuales. Al devolver el pool a `ONLINE`, la ejecución mensual volvía a poder incluirlo sin necesidad de modificar el cron.

La revisión de SMART de ese mismo nodo proporcionó otro dato bastante más preocupante que el estado del pool: el NVMe de sistema mostraba un `Percentage Used` del **63%**, unos **270 TB escritos** y **86 apagados inseguros** registrados. Aunque SMART no registraba errores de medios ni advertencias críticas, esos datos eran motivo suficiente para planificar su sustitución y monitorizar su evolución.

Habíamos empezado intentando recuperar un nodo después de un fallo de disco y acabamos obteniendo información para prevenir otro incidente. Esa capacidad de seguir investigando a partir de los datos que vamos encontrando me parece una aplicación muy interesante de los agentes al trabajo de operación de infraestructura.

## 7. ¿Dónde queda entonces el sysadmin?

Si nos fijamos en lo ocurrido durante la intervención, podemos identificar bastantes tareas que resulta útil delegar en un agente:

- Recopilar y relacionar información desde varios sistemas.
- Contrastar un backup de configuración con el estado actual del clúster.
- Preparar pequeñas operaciones sobre ficheros y bases de datos, con sus correspondientes comprobaciones.
- Investigar una nueva incidencia a partir de la salida de un comando.
- Documentar el resultado y las tareas que todavía quedan pendientes.

Pero también hemos visto que, en un mismo proceso, ha habido que descartar un plan inicial, replantear una operación que no funcionaba, recuperar el acceso SSH y decidir qué máquinas merecía la pena restaurar.

Para entender por qué la comprobación previa a `pvecm delnode` era importante, tenemos que saber cómo funciona un clúster de Proxmox. Para interpretar el estado de ZFS, tenemos que entender la diferencia entre un problema de importación, un estado degradado registrado anteriormente y un fallo físico actual. Y para resolver el problema de acceso por SSH, tenemos que entender de qué depende ese acceso.

Que un comando sea correcto desde el punto de vista de la sintaxis no significa que debamos ejecutarlo sobre un sistema en producción.

Mi forma de aprovechar estas herramientas pasa por comenzar con un diagnóstico de solo lectura, definir el objetivo, revisar el planteamiento y autorizar las operaciones que pueden tener impacto sobre el sistema. Antes de una operación irreversible, quiero que existan comprobaciones concretas que permitan detenerla si no se cumplen las condiciones previstas. Después de cada cambio, quiero conocer su resultado real.

También debemos acotar los accesos del agente y tener en cuenta qué información estamos compartiendo con el modelo que utilicemos. En una infraestructura hay ficheros que contienen claves, contraseñas y otros datos que no necesitamos enviar al modelo para comprobar que una configuración es correcta.

No se trata de trasladar al agente la responsabilidad de operar nuestros sistemas, sino de utilizarlo para llevar a cabo parte de un trabajo que seguimos dirigiendo nosotros.

## Conclusiones

Al terminar la intervención, el clúster volvía a tener sus tres nodos operativos, los almacenamientos estaban disponibles, las cargas de servicio recuperadas estaban en marcha y los jobs de backup volvían a estar operativos. Además, teníamos unos 317 GB de espacio recuperado y una serie de tareas de mantenimiento planificadas para el resto del clúster.

Pero me llevo algo más de esta recuperación.

Cuando llevas tiempo administrando sistemas, acumulas una serie de conocimientos sobre cómo funcionan las diferentes piezas de una infraestructura. Son precisamente esos conocimientos los que te permiten obtener más valor de herramientas como OpenCode. Si entiendes lo que estás haciendo, puedes plantearle problemas cada vez más complejos al agente, evaluar las soluciones que propone y corregir el rumbo cuando es necesario.

Podemos utilizar esta forma de trabajar para investigar incidencias, realizar auditorías de configuración, preparar migraciones o incluso construir y validar procedimientos que después llevemos a Ansible, Terraform o scripts. No necesitamos utilizar un agente para ejecutar todos los días una tarea que ya tenemos automatizada de forma determinista. Pero podemos aprovecharlo mucho durante el proceso de llegar a esa automatización.

En ningún momento durante esta recuperación ha dejado de ser importante disponer de buenos backups, comprender la configuración del clúster o conocer cómo funcionan Linux, SSH y ZFS.

**La IA no hace que esos conocimientos sean menos necesarios. Nos permite sacarles más partido.**

El agente trabaja para nosotros. Somos nosotros quienes debemos llevar las riendas de la intervención.
