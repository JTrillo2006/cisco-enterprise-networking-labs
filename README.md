# Cisco Enterprise Networking & Security Labs

Repositorio de laboratorios prácticos de arquitectura, enrutamiento y seguridad de redes implementados en **Cisco Packet Tracer**. Cada carpeta incluye el archivo fuente `.pkt`, el diagrama de topología y el informe técnico con tablas de direccionamiento, configuraciones CLI y pruebas de verificación.

## Contenido del Repositorio

| Carpeta | Escenario Implementado | Protocolos y Tecnologías Clave |
| :--- | :--- | :--- |
| [`01-ospf-ripng-asa-firewall`](./01-ospf-ripng-asa-firewall) | Interconexión multisucursal Dual-Stack con seguridad perimetral y servicios de red | **OSPFv2**, **RIPng (IPv6)**, **Cisco ASA 5506-X**, **ACLs**, **NAT/PAT**, DNS, HTTP |
| [`02-vlans-router-on-a-stick-syslog`](./02-vlans-router-on-a-stick-syslog) | Segmentación de red corporativa y monitoreo centralizado de eventos | **VLANs**, **802.1Q Trunking**, **Router-on-a-Stick**, **Syslog**, **NetFlow v9**, ICMP |
| [`03-wan-nat-estatico-dinamico`](./03-wan-nat-estatico-dinamico) | Traducción de direcciones IPv4 en frontera WAN hacia redes públicas | **Static NAT**, **Dynamic NAT (Pools)**, **ACLs**, Enrutamiento Estático |

## Herramientas Utilizadas
* **Simulación:** Cisco Packet Tracer (Routers Cisco 2911/2811, Switches Catalyst 2960, Firewalls ASA 5506-X)
* **Diagnóstico y Verificación:** Cisco IOS CLI (`show ip route`, `show ip ospf neighbor`, `show ip nat translations`, `show vlan brief`, `traceroute`)
