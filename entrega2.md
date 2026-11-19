# Entrega 2 

## 1. Topología y alcance

La implementación se realizó de manera individual. Según la relación n = k + 1, para un estudiante corresponden dos sistemas autónomos: AS1, que representa al cliente, y AS99, que proporciona los servicios DNS y WEB.

AS1 conserva las redes obligatorias 10.0.0.0/24 y 172.16.0.0/24, segmentadas mediante las VLAN 10 y 20. Un servidor DHCP ubicado en la VLAN 30 asigna las direcciones a los computadores mediante DHCP relay.

AS1 utiliza cuatro routers conectados en anillo, mientras que AS99 utiliza tres routers conectados en triángulo. La conexión entre ambos sistemas autónomos se establece mediante los routers de frontera R4 y R6.

Se utiliza OSPF dentro de cada AS y eBGP entre AS1 y AS99. Los servidores DNS y WEB están ubicados en redes diferentes dentro de AS99.

<img width="1190" height="415" alt="image" src="https://github.com/user-attachments/assets/b1ad2e56-ae27-4fc7-90b1-5f021d897103" />


## 2. Direccionamiento IP y VLAN

Se conservaron las redes de usuarios indicadas en el enunciado. Las redes LAN utilizan máscara /24 (255.255.255.0) y los enlaces entre routers utilizan /30 (255.255.255.252), que proporciona dos direcciones utilizables por enlace.

### Redes LAN

| Segmento | Red | VLAN | Gateway |
| --- | --- | --- | --- |
| Usuarios de PC0 | 10.0.0.0/24 | 10 | 10.0.0.1 |
| Usuarios de PC1 | 172.16.0.0/24 | 20 | 172.16.0.1 |
| Servidor DHCP | 192.168.30.0/24 | 30 | 192.168.30.1 |
| Servidor DNS | 192.0.2.0/24 | No aplica | 192.0.2.1 |
| Servidor WEB | 198.51.100.0/24 | No aplica | 198.51.100.1 |

La VLAN 30 separa el servidor DHCP de los usuarios. Los servidores y las interfaces de administración utilizan direcciones fijas, fuera de los rangos dinámicos de los computadores.

| Equipo | Dirección IP | Gateway |
| --- | --- | --- |
| PC0 | DHCP: 10.0.0.100/24 en la prueba | 10.0.0.1 |
| PC1 | DHCP: 172.16.0.100/24 en la prueba | 172.16.0.1 |
| DHCP-AS1 | 192.168.30.10/24 | 192.168.30.1 |
| DNS-AS99 | 192.0.2.53/24 | 192.0.2.1 |
| WEB-AS99 | 198.51.100.80/24 | 198.51.100.1 |
| SW1 | 10.0.0.2/24 | 10.0.0.1 |
| SW2 | 192.168.30.2/24 | 192.168.30.1 |

### Enlaces entre routers

| Enlace | Red | Interfaz y dirección del primer extremo | Interfaz y dirección del segundo extremo |
| --- | --- | --- | --- |
| R1–R2 | 10.1.0.0/30 | R1 G0/0: 10.1.0.1 | R2 G0/0: 10.1.0.2 |
| R1–R3 | 10.1.0.4/30 | R1 G0/1: 10.1.0.5 | R3 G0/0: 10.1.0.6 |
| R2–R4 | 10.1.0.8/30 | R2 G0/1: 10.1.0.9 | R4 G0/0: 10.1.0.10 |
| R3–R4 | 10.1.0.12/30 | R3 G0/1: 10.1.0.13 | R4 G0/1: 10.1.0.14 |
| R4–R6 | 203.0.113.0/30 | R4 G0/2: 203.0.113.1 | R6 G0/0: 203.0.113.2 |
| R6–R5 | 10.99.0.0/30 | R6 G0/1: 10.99.0.1 | R5 G0/0: 10.99.0.2 |
| R6–R7 | 10.99.0.4/30 | R6 G0/2: 10.99.0.5 | R7 G0/0: 10.99.0.6 |
| R5–R7 | 10.99.0.8/30 | R5 G0/1: 10.99.0.9 | R7 G0/1: 10.99.0.10 |

### Configuración de las VLAN

| Switch | Puerto | Conexión | Modo y VLAN |
| --- | --- | --- | --- |
| SW1 | Fa0/1 | R1 G0/2 | Trunk: VLAN 10 |
| SW1 | Fa0/2 | PC0 | Access: VLAN 10 |
| SW2 | Fa0/1 | R3 G0/2 | Trunk: VLAN 20 y 30 |
| SW2 | Fa0/2 | PC1 | Access: VLAN 20 |
| SW2 | Fa0/3 | DHCP-AS1 | Access: VLAN 30 |

Las puertas de enlace se configuraron en las subinterfaces R1 G0/2.10, R3 G0/2.20 y R3 G0/2.30 mediante encapsulación dot1Q. Esto permite transportar las VLAN por los enlaces troncales y enrutar el tráfico entre sus redes.
