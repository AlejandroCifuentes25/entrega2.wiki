# Entrega 2 

## 1. Topología y alcance

La implementación se realizó de manera individual. Según la relación n = k + 1, para un estudiante corresponden dos sistemas autónomos: AS1, que representa al cliente, y AS99, que proporciona los servicios DNS y WEB.

AS1 conserva las redes obligatorias 10.0.0.0/24 y 172.16.0.0/24, segmentadas mediante las VLAN 10 y 20. Un servidor DHCP ubicado en la VLAN 30 asigna las direcciones a los computadores mediante DHCP relay.

AS1 utiliza cuatro routers conectados en anillo, mientras que AS99 utiliza tres routers conectados en triángulo. La conexión entre ambos sistemas autónomos se establece mediante los routers de frontera R4 y R6.

Se utiliza OSPF dentro de cada AS y eBGP entre AS1 y AS99. Los servidores DNS y WEB están ubicados en redes diferentes dentro de AS99.

<img width="1160" height="438" alt="image" src="https://github.com/user-attachments/assets/314bd89f-cfe8-468e-b389-d0d379e2b265" />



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

## 3. Enrutamiento y conectividad interna

Se configuró OSPF, proceso 1 y área 0, dentro de cada sistema autónomo para distribuir las rutas entre sus routers.

| Sistema autónomo | Routers | Redes anunciadas por OSPF |
| --- | --- | --- |
| AS1 | R1, R2, R3 y R4 | Enlaces internos 10.1.0.0/30, 10.1.0.4/30, 10.1.0.8/30 y 10.1.0.12/30; redes LAN 10.0.0.0/24, 172.16.0.0/24 y 192.168.30.0/24 |
| AS99 | R5, R6 y R7 | Enlaces internos 10.99.0.0/30, 10.99.0.4/30 y 10.99.0.8/30; redes de servicios 192.0.2.0/24 y 198.51.100.0/24 |

Cada router anuncia las redes que tiene conectadas. El enlace entre R4 y R6 no participa en OSPF, por lo que ambos AS mantienen dominios de enrutamiento interno independientes.

Se eligió OSPF porque permite aprender las rutas dinámicamente y utilizar los caminos disponibles en el anillo de AS1 y el triángulo de AS99. Al tratarse de una entrega individual, no aplica la condición de combinar OSPF y RIP exigida para grupos de dos o más integrantes.

Las interfaces hacia las redes LAN se configuraron como pasivas: sus redes se anuncian, pero no se buscan vecinos OSPF entre los computadores y servidores.

### Validación de conectividad interna

Se enviaron paquetes ICMP mediante Simple PDU desde PC0 hacia PC1, R2, R4 y el servidor DHCP. Los cuatro resultados fueron Successful.

La comunicación entre PC0 y PC1 comprueba el enrutamiento entre las VLAN 10 y 20. Las pruebas hacia R2, R4 y el servidor DHCP comprueban el acceso a otros segmentos de AS1.

<img width="710" height="112" alt="image" src="https://github.com/user-attachments/assets/a3daf70b-c05d-42df-9e38-380b55ae3bd5" />

## 4. Interconexión entre AS1 y AS99

Se configuró eBGP entre los routers de frontera R4 y R6 mediante la red 203.0.113.0/30.

| Router | AS local | Dirección IP | Vecino eBGP | AS remoto |
| --- | --- | --- | --- | --- |
| R4 | 1 | 203.0.113.1 | 203.0.113.2 | 99 |
| R6 | 99 | 203.0.113.2 | 203.0.113.1 | 1 |

R4 anuncia las redes LAN de AS1 y sus cuatro enlaces internos /30. R6 anuncia las redes de los servidores DNS y WEB y sus tres enlaces internos /30. Los anuncios se configuran mediante sentencias network para los prefijos locales, permitiendo establecer rutas de ida y retorno.

### Distribución de rutas dentro de cada AS

Para que los routers internos conozcan las redes del otro sistema autónomo, se redistribuyen las rutas aprendidas por BGP hacia OSPF:

- En R4: redistribute bgp 1 subnets.
- En R6: redistribute bgp 99 subnets.

Así, los routers internos utilizan OSPF para alcanzar la frontera y las redes externas, mientras que R4 y R6 intercambian rutas mediante eBGP.

### Consideración de las limitaciones de iBGP

Se utiliza un único router de frontera por AS y se distribuyen las rutas externas mediante OSPF. Esta solución evita depender de una implementación completa de iBGP en Packet Tracer y permite proporcionar la conectividad solicitada entre el cliente y los servicios del AS99.

### Direccionamiento repetido entre clientes

Como la entrega es individual, únicamente existe un AS de cliente. Por ello, las redes 10.0.0.0/24 y 172.16.0.0/24 no se superponen con las de otro cliente y no se necesita NAT.

Si se añadiera otro cliente con las mismas redes, el enrutamiento ordinario no permitiría distinguir los destinos idénticos. Sería necesario utilizar un mecanismo como traducción a prefijos únicos o dominios de enrutamiento aislados, conservando las direcciones internas exigidas.

La comunicación entre distintos AS de clientes no se evalúa en esta implementación porque solo existe AS1.

### Validación

Se observó la sesión BGP entre R4 y R6 en estado Up y las adyacencias OSPF de R4 en estado FULL. La captura correspondiente se presenta en el apartado de evidencias.

Las pruebas de ping y acceso HTTP desde ambos computadores hacia el servidor WEB del AS99 comprueban la comunicación de ida y retorno entre los sistemas autónomos.

## 5. Configuración de servicios

### DHCP y DHCP relay

El servidor DHCP de AS1 utiliza la dirección fija 192.168.30.10/24 y la puerta de enlace 192.168.30.1. Se configuraron dos pools para asignar direcciones a los computadores:

| Pool | Rango de direcciones | Máscara | Gateway | DNS |
| --- | --- | --- | --- | --- |
| VLAN10 | 10.0.0.100 a 10.0.0.199 | 255.255.255.0 | 10.0.0.1 | 192.0.2.53 |
| VLAN20 | 172.16.0.100 a 172.16.0.199 | 255.255.255.0 | 172.16.0.1 | 192.0.2.53 |

Como los broadcasts DHCP no atraviesan los routers, se configuró ip helper-address 192.168.30.10 en las subinterfaces R1 G0/2.10 y R3 G0/2.20. Esto permite reenviar las solicitudes al servidor ubicado en la VLAN 30.

Se centralizó DHCP para administrar la asignación de ambas redes desde un único servidor. Las direcciones fijas de infraestructura quedan fuera de los rangos dinámicos.

Durante las pruebas, PC0 obtuvo 10.0.0.100/24 y PC1 obtuvo 172.16.0.100/24, con sus respectivos gateways y el DNS 192.0.2.53.

### DNS

El servidor DNS está ubicado en AS99 y tiene la siguiente configuración:

| Parámetro | Valor |
| --- | --- |
| Dirección IP | 192.0.2.53 |
| Máscara | 255.255.255.0 |
| Gateway | 192.0.2.1 |
| Servicio DNS | Activado |
| Registro tipo A | www.entrega.test |
| Dirección asociada | 198.51.100.80 |

Su dirección se entrega a los computadores mediante DHCP. El registro A permite resolver el nombre del servidor WEB sin que los usuarios deban introducir su dirección IP.

### Servidor WEB

El servidor WEB utiliza la dirección fija 198.51.100.80/24, gateway 198.51.100.1 y DNS 192.0.2.53. Se activó el servicio HTTP y se configuró una página de identificación de la entrega.

Desde ambos computadores se accede mediante:

http://www.entrega.test

Los servidores utilizan direcciones fijas para mantener estables el registro DNS y el acceso al servicio. DNS y WEB están en redes diferentes dentro de AS99, por lo que las pruebas también requieren enrutamiento interno en el proveedor.

Las capturas de asignación DHCP, resolución de nombres, ping y acceso HTTP se presentan en el siguiente apartado.

## 6. Evidencias de funcionamiento

### Asignación DHCP

PC0 obtuvo la dirección 10.0.0.100/24, gateway 10.0.0.1 y DNS 192.0.2.53 mediante DHCP.


<img width="1526" height="374" alt="image" src="https://github.com/user-attachments/assets/085bc902-8a8a-4da5-87ea-f41700941c23" />



PC1 obtuvo la dirección 172.16.0.100/24, gateway 172.16.0.1 y DNS 192.0.2.53 mediante DHCP.


<img width="1520" height="194" alt="image" src="https://github.com/user-attachments/assets/df79b61a-585d-4a87-b7b9-964cc0839a10" />


### Resolución DNS y conectividad con AS99

Se ejecutó ping www.entrega.test desde ambos computadores. El nombre se resolvió a 198.51.100.80, correspondiente al servidor WEB de AS99.

En PC0, el primer intento presentó un timeout y tres respuestas. Al repetir la prueba se recibieron cuatro respuestas sin pérdidas. En PC1 se recibieron cuatro respuestas sin pérdidas.

<img width="1530" height="479" alt="image" src="https://github.com/user-attachments/assets/558fed40-e4be-4f61-9d1c-06df0744ccf6" />

<img width="1535" height="389" alt="image" src="https://github.com/user-attachments/assets/058f3101-b436-473f-b532-7d7fb520142a" />






### Acceso HTTP por dominio

Se abrió http://www.entrega.test desde el navegador de Packet Tracer en ambos computadores. En los dos casos se visualizó la página del servidor WEB, comprobando el acceso HTTP mediante resolución de nombres.


<img width="1531" height="554" alt="image" src="https://github.com/user-attachments/assets/f27c0f9e-8cdf-4d50-811b-5598792dc31e" />


<img width="1530" height="586" alt="image" src="https://github.com/user-attachments/assets/b1024e2f-9540-4d14-8eee-af2ca817992b" />



### Estado del enrutamiento

En R4 se observó la sesión BGP con el vecino 203.0.113.2 en estado Up y las adyacencias OSPF con R2 y R3 en estado FULL.


<img width="692" height="137" alt="image" src="https://github.com/user-attachments/assets/d8709f00-74ed-4f82-965c-9851c0e7412a" />


