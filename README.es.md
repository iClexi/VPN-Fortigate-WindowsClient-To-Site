<p align="right"><a href="README.md">English</a></p>

<h1 align="center">VPN IPsec IKEv2 de acceso remoto con FortiGate y FortiClient para Windows</h1>

[Video](https://youtu.be/2H8e8zFij4A) · [Informe técnico (PDF)](docs/technical-report.es.pdf) · [Configuraciones](scripts/)

> Las capturas corresponden a la prueba original. En esta edición se han ocultado los datos de identificación.

FortiClient en Windows Server se conecta al FortiGate por `port1`. El cliente recibe `10.25.84.10` del rango de la VPN y llega a PC-B en la LAN interna por `port3`.

## Índice

1. [Descripción general](#descripción-general)
2. [Objetivo del laboratorio](#objetivo-del-laboratorio)
3. [Topología de GNS3](#topología-de-gns3)
4. [Estructura del repositorio](#estructura-del-repositorio)
5. [Conceptos utilizados](#conceptos-utilizados)
6. [Direccionamiento IP](#direccionamiento-ip)
7. [Parámetros de la VPN](#parámetros-de-la-vpn)
8. [Configuración](#configuración)
9. [Funcionamiento técnico](#funcionamiento-técnico)
10. [Pruebas de funcionamiento](#pruebas-de-funcionamiento)
11. [Comandos de verificación](#comandos-de-verificación)
12. [Resultado esperado](#resultado-esperado)
13. [Resultado](#resultado)

## Descripción general

Este repositorio contiene la documentación, evidencias y scripts de apoyo para una **VPN IPSec IKEv2 Client-To-Site** implementada con FortiGate y FortiClient.

El cliente Windows Server está fuera de la red interna. Al establecer la VPN recibe una dirección virtual del grupo reservado para clientes remotos. El FortiGate enruta el tráfico entre ese grupo de direcciones y la LAN B.

```text
Cliente VPN: 10.25.84.10
LAN B:       192.168.45.0/24
PC-B:        192.168.45.10
```

## Objetivo del laboratorio

El objetivo de este laboratorio es configurar y demostrar el funcionamiento de una VPN Client-To-Site basada en IPSec IKEv2.

- Una topología en GNS3 con cliente remoto, ISP, FortiGate y LAN interna.
- Interfaces WAN, LAN y administración en el FortiGate.
- Rutas estáticas para permitir retorno hacia la red del cliente remoto.
- Objetos de direcciones para la LAN interna y el pool VPN.
- Un túnel IPSec IKEv2 de tipo dialup FortiClient.
- Políticas de firewall en ambos sentidos entre la VPN y la LAN B.
- Configuración de FortiClient con IKEv2, Mode Config y clave precompartida.
- Pruebas de conectividad mediante `ping`, `ipconfig`, `tracert` y `trace`.

## Topología de GNS3

```text
ClientesWindows --- SW-A --- ISP --- FortiGate-1 --- SW-B --- PC-B
```

![Topología general](images/01_topologia_gns3.png)

En esta topología, **ClientesWindows** representa el equipo remoto que ejecuta FortiClient. El router **ISP** simula la red intermedia entre el cliente y el FortiGate. El **FortiGate-1** recibe la VPN por la interfaz WAN `port1` y permite el acceso hacia la **LAN B** mediante la interfaz `port3`. La máquina **PC-B** representa el recurso interno que el cliente VPN debe alcanzar.

## Estructura del repositorio

| Carpeta | Contenido de la práctica |
| --- | --- |
| [`scripts/`](scripts/) | Configuración de los equipos de tránsito ISP, SW-A y SW-B. La configuración de FortiGate y FortiClient se documenta paso a paso en las capturas. |
| [`images/`](images/) | Topología y evidencias de la práctica. La guía enlaza 13 imágenes junto a los pasos que ilustran. |
| `docs/` | Informe técnico enlazado en la cabecera y traducción de la licencia. |

### Archivos por equipo

- **ISP** · [`ISP_config.txt`](scripts/ISP_config.txt)
- **SW-A** · [`SW-A_config.txt`](scripts/SW-A_config.txt)
- **SW-B** · [`SW-B_config.txt`](scripts/SW-B_config.txt)

## Conceptos utilizados

### VPN

Una VPN, o red privada virtual, permite que un equipo o red se comunique de forma segura a través de una red intermedia. En este laboratorio, la VPN protege la comunicación entre el cliente Windows y la LAN interna ubicada detrás del FortiGate.

### VPN Client-To-Site

Una VPN Client-To-Site conecta un cliente individual hacia una red privada. A diferencia de una VPN Site-to-Site, aquí no se conectan dos routers o dos sedes completas, sino un equipo remoto que necesita entrar a una red interna.

En este laboratorio, el cliente remoto es:

```text
Windows Server con FortiClient
```

Y la red protegida es:

```text
LAN B: 192.168.45.0/24
```

### IPSec

IPSec protege el tráfico IP mediante cifrado, autenticación e integridad. En este laboratorio, IPSec se encarga de proteger el tráfico que viaja entre el cliente VPN y el FortiGate.

### IKEv2

IKEv2 es el protocolo que negocia la seguridad del túnel. Define cómo se autentican los extremos, qué algoritmos se usan y cómo se crean las asociaciones de seguridad.

### Mode Config

Mode Config permite que el FortiGate asigne automáticamente una IP virtual al cliente VPN. Por eso el Windows Server recibe la dirección `10.25.84.10` al conectarse.

### Pool VPN separado de la LAN

El cliente VPN no tiene que usar una IP del mismo rango de PC-B. En este diseño, el cliente recibe una IP del pool `10.25.84.10-10.25.84.100`, mientras que PC-B está en `192.168.45.0/24`. El FortiGate enruta el tráfico entre ambos segmentos.

## Direccionamiento IP

| Dispositivo | Interfaz / Adaptador | Dirección IP | Función |
|---|---|---:|---|
| Windows Server | NIC de laboratorio | 20.25.45.10/24 | Cliente remoto antes de levantar la VPN |
| Windows Server | Adaptador FortiClient | 10.25.84.10/32 | IP virtual asignada por el FortiGate |
| ISP | Gi0/0 | 20.25.45.1/24 | Gateway de la LAN A / lado cliente |
| ISP | Gi0/1 | 20.25.8.45/30 | Enlace hacia FortiGate |
| FortiGate | port1 / WAN_HACIA_ISP | 20.25.8.46/30 | WAN que recibe la VPN |
| FortiGate | port2 / GUI | 192.168.68.250/22 | Administración / salida auxiliar |
| FortiGate | port3 / LAN_B_INTERNA | 192.168.45.1/24 | Gateway de la LAN B |
| PC-B | e0 | 192.168.45.10/24 | Equipo interno de la LAN B |

## Parámetros de la VPN

| Parámetro | Valor |
|---|---|
| Tipo de VPN | IPSec Client-To-Site |
| Cliente | FortiClient VPN |
| Equipo cliente | Windows Server |
| Gateway remoto | 20.25.8.46 |
| Interfaz WAN FortiGate | WAN_HACIA_ISP (port1) |
| Versión IKE | IKEv2 |
| Asignación de IP | Mode Config |
| Autenticación | Pre-Shared Key |
| EAP / Usuario | Deshabilitado |
| Pool VPN | 10.25.84.10 - 10.25.84.100 |
| Red interna permitida | 192.168.45.0/24 |
| Phase 1 | DES / SHA1 / DH14 |
| Phase 2 | DES / SHA1 / PFS desactivado |
| NAT Traversal | Habilitado |
| Políticas de firewall | C2S_TO_LANB y LANB_TO_C2S |
| NAT en políticas | Deshabilitado |

> Nota: DES/SHA1 se mantuvo por compatibilidad del laboratorio. En un entorno productivo se recomienda usar algoritmos modernos como AES y SHA-256.

## Configuración

Esta sección explica cómo se configuró el laboratorio y qué función cumple cada parte.

### Configuración de SW-A

SW-A conecta el cliente Windows con el ISP. Se configuró como switch de acceso para mantener el lado del cliente en una VLAN local.

```cisco
hostname SW-A
no ip domain-lookup

vlan 10
 name LAN_A_CLIENTE_VPN

interface gigabitEthernet0/1
 description Hacia Windows Server Cliente VPN
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 no shutdown

interface gigabitEthernet0/0
 description Hacia ISP Gi0/0
 switchport mode access
 switchport access vlan 10
 no shutdown
```

La interfaz `Gi0/1` conecta al Windows Server y la interfaz `Gi0/0` conecta al ISP.

### Configuración de SW-B

SW-B conecta el FortiGate con PC-B. Se configuró la VLAN 20 para la LAN interna.

```cisco
hostname SW-B
no ip domain-lookup

vlan 20
 name LAN_B_INTERNA

interface gigabitEthernet0/0
 description Hacia FortiGate port3 LAN
 switchport mode access
 switchport access vlan 20
 no shutdown

interface gigabitEthernet0/1
 description Hacia PC-B LAN interna
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 no shutdown
```

La interfaz `Gi0/0` conecta al FortiGate `port3` y la interfaz `Gi0/1` conecta a PC-B.

### Configuración del ISP

El ISP simula la red intermedia. No participa en la VPN; solamente enruta entre el cliente y la WAN del FortiGate.

```cisco
hostname ISP
no ip domain-lookup
ip routing

interface gigabitEthernet0/0
 description Hacia SW-A / Cliente VPN
 ip address 20.25.45.1 255.255.255.0
 no shutdown

interface gigabitEthernet0/1
 description Hacia FortiGate port1
 ip address 20.25.8.45 255.255.255.252
 no shutdown
```

### Configuración de interfaces en FortiGate

En la GUI del FortiGate se validaron las interfaces principales:

- `WAN_HACIA_ISP (port1)` con IP `20.25.8.46/30`.
- `LAN_B_INTERNA (port3)` con IP `192.168.45.1/24`.
- `GUI (port2)` con IP `192.168.68.250/22` para administración.

![Interfaces FortiGate](images/02_fortigate_interfaces.png)

### Configuración de rutas estáticas

Se configuraron dos rutas principales:

- Ruta por defecto hacia `192.168.68.1` por `GUI (port2)`.
- Ruta hacia `20.25.45.0/24` vía `20.25.8.45` por `WAN_HACIA_ISP (port1)`.

![Rutas estáticas FortiGate](images/03_fortigate_static_routes.png)

La ruta hacia `20.25.45.0/24` permite que el FortiGate responda al cliente Windows ubicado del lado del ISP.

### Configuración de objetos de direcciones

Se crearon objetos para identificar las redes usadas por las políticas:

- `C2S_RANGE`: pool de clientes VPN `10.25.84.10-10.25.84.100`.
- `LAN_B_INTERNA`: red interna `192.168.45.0/24`.

![Address objects](images/05_fortigate_addresses.png)

### Configuración del túnel VPN

El túnel `C2S_IKE` aparece en `VPN > VPN Tunnels` dentro del grupo Dialup FortiClient. Está asociado a la interfaz `WAN_HACIA_ISP (port1)` y muestra una conexión dialup activa cuando el FortiClient se conecta.

![VPN Tunnel](images/06_fortigate_vpn_tunnel.png)

### Configuración de políticas de firewall

Se configuraron dos políticas:

| Política | Origen | Destino | Función |
|---|---|---|---|
| C2S_TO_LANB | C2S_IKE / C2S_RANGE | port3 / LAN_B_INTERNA | Permite acceso del cliente VPN hacia LAN B |
| LANB_TO_C2S | port3 / LAN_B_INTERNA | C2S_IKE / C2S_RANGE | Permite respuesta y pruebas desde LAN B hacia el cliente VPN |

![Firewall policies](images/04_fortigate_firewall_policies.png)

Ambas políticas tienen `ACCEPT`, servicio `ALL`, horario `always` y NAT deshabilitado.

### Configuración de FortiClient

Antes de conectarse, FortiClient muestra la VPN `C2S_IKE` lista para iniciar la conexión.

![FortiClient antes de conectarse](images/07_forticlient_antes_de_conectar.png)

Al conectarse, FortiClient muestra estado `VPN Connected` y asigna la IP `10.25.84.10` al cliente.

![FortiClient conectado](images/08_forticlient_conectado.png)

## Funcionamiento técnico

El funcionamiento general de la VPN es el siguiente:

1. El Windows Server tiene conectividad inicial hacia el FortiGate por medio del ISP.
2. FortiClient inicia una VPN IPSec IKEv2 hacia `20.25.8.46`.
3. El FortiGate recibe la conexión en `WAN_HACIA_ISP (port1)`.
4. IKEv2 negocia la Phase 1 y Phase 2 del túnel.
5. Mode Config asigna al cliente la IP `10.25.84.10`.
6. La política `C2S_TO_LANB` permite que el cliente VPN acceda a `192.168.45.0/24`.
7. La política `LANB_TO_C2S` permite comunicación en sentido inverso desde PC-B hacia el cliente VPN.
8. El tráfico cruza protegido por IPSec entre FortiClient y FortiGate.

## Pruebas de funcionamiento

### Ping desde Windows hacia PC-B

![Ping Windows a PC-B](images/09_ping_windows_a_pc_b.png)

El ping hacia `192.168.45.10` responde con 0% de pérdida, validando acceso desde el cliente VPN hacia la LAN B.

### IPConfig en Windows

![IPConfig Windows](images/10_ipconfig_windows.png)

Se observa la IP VPN `10.25.84.10`, la IP de administración `192.168.68.249` y la IP del laboratorio `20.25.45.10`.

### Tracert desde Windows hacia PC-B

![Tracert Windows a PC-B](images/11_tracert_windows_a_pc_b.png)

El `tracert` hacia `192.168.45.10` muestra como primer salto al FortiGate `20.25.8.46` y luego el destino final.

### Ping desde PC-B hacia el cliente VPN

![Ping PC-B al cliente VPN](images/13_ping_pc_b_a_cliente_vpn.png)

PC-B logra hacer ping a `10.25.84.10`, confirmando comunicación en sentido inverso hacia el cliente VPN.

### Trace desde PC-B hacia el cliente VPN

![Trace PC-B al cliente VPN](images/14_trace_pc_b_a_cliente_vpn.png)

El trace muestra como primer salto al FortiGate `192.168.45.1` y luego la llegada a `10.25.84.10`. El mensaje `ICMP type:3, code:3, Destination port unreachable` es esperado en traceroute basado en UDP y confirma que el destino respondió.

## Comandos de verificación

En Windows Server:

```cmd
ipconfig
ping 192.168.45.10
tracert 192.168.45.10
```

En PC-B:

```text
ping 10.25.84.10
trace 10.25.84.10
```

En FortiGate GUI:

```text
Network > Interfaces
Network > Static Routes
Policy & Objects > Firewall Policy
Policy & Objects > Addresses
VPN > VPN Tunnels
```

## Resultado esperado

FortiClient debe mostrar el estado de la conexión y la dirección virtual de la sesión. La dirección que sigue corresponde al cliente de esta práctica.

```text
VPN Connected
```

```text
10.25.84.10
```

La conectividad debe comprobarse con respuestas exitosas desde Windows hacia PC-B y desde PC-B hacia el cliente VPN.

## Resultado

FortiClient mostró `VPN Connected` para el cliente con IP `10.25.84.10`. El túnel `C2S_IKE` del FortiGate estaba activo. Tanto el equipo Windows como PC-B respondieron a las pruebas.

### Seguir el recorrido desde Windows

Anota la dirección virtual que muestra FortiClient y comprueba qué interfaz elige Windows para la red de PC-B. Si el túnel está activo y no hay respuesta, usa la dirección virtual como origen al buscar la sesión en FortiGate. Si la solicitud llegó a PC-B, comprueba la ruta de regreso hacia el grupo de direcciones de clientes.

---

iClexi · [Licencia MIT](docs/LICENSE.es.md)
