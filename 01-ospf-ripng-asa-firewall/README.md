# Lab 01: Enrutamiento Dinámico Dual-Stack, Firewalls ASA y Servicios de Red

Implementación de una infraestructura empresarial compuesta por tres redes LAN independientes interconectadas mediante un router central (`R-CENTRAL`) y protegidas por firewalls perimetrales **Cisco ASA 5506-X**[cite: 80, 82].

![Topología de Red](./topologia.png)

## Tecnologías Configuradas
* **Enrutamiento Dinámico IPv4/IPv6:** OSPFv2 (Área 0) entre el router central y los routers de borde (`Ra`, `Rb`, `Rc`), junto con RIPng para enrutamiento IPv6[cite: 85, 86].
* **Seguridad Perimetral (Cisco ASA):** Definición de zonas `inside` (`security-level 100`) y `outside` (`security-level 0`), rutas por defecto y **ACLs extendidas** para filtrar tráfico permitido (HTTP, DNS e ICMP)[cite: 86, 87, 89].
* **Servicios y Traducción:** NAT/PAT en frontera, resolución de nombres local mediante servidores DNS (`*.lab.local`) y servidores web HTTP[cite: 80, 88, 90].

## Archivos Incluidos
* `lab_ospf_ripng_asa.pkt`: Simulación lista para ejecutar en Cisco Packet Tracer.
* `informe_tecnico.pdf`: Esquema de direccionamiento, salidas CLI (`show ip ospf neighbor`, `show ipv6 route`, `show running-config` de ASA) y pruebas de conectividad[cite: 85, 86, 87].
