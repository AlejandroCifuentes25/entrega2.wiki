# Entrega 2 

## 1. Topología y alcance

La implementación se realizó de manera individual. Según la relación n = k + 1, para un estudiante corresponden dos sistemas autónomos: AS1, que representa al cliente, y AS99, que proporciona los servicios DNS y WEB.

AS1 conserva las redes obligatorias 10.0.0.0/24 y 172.16.0.0/24, segmentadas mediante las VLAN 10 y 20. Un servidor DHCP ubicado en la VLAN 30 asigna las direcciones a los computadores mediante DHCP relay.

AS1 utiliza cuatro routers conectados en anillo, mientras que AS99 utiliza tres routers conectados en triángulo. La conexión entre ambos sistemas autónomos se establece mediante los routers de frontera R4 y R6.

Se utiliza OSPF dentro de cada AS y eBGP entre AS1 y AS99. Los servidores DNS y WEB están ubicados en redes diferentes dentro de AS99.

<img width="1190" height="415" alt="image" src="https://github.com/user-attachments/assets/b1ad2e56-ae27-4fc7-90b1-5f021d897103" />



