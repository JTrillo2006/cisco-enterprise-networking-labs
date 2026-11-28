# Lab 02: Segmentación con VLANs, Router-on-a-Stick y Gestión Centralizada (Syslog / NetFlow)

Diseño e implementación de una topología jerárquica empresarial segmentada en múltiples dominios de broadcast con monitoreo centralizado de eventos en un servidor de gestión[cite: 59, 60, 61].

![Topología de Red](./topologia.png)

## Tecnologías Configuradas
* **Segmentación Capa 2:** Creación de **VLAN 10, 20 y 30** para usuarios y **VLAN 99** dedicada a administración y servidores, interconectadas mediante enlaces troncales **IEEE 802.1Q**[cite: 60, 64].
* **Enrutamiento Inter-VLAN:** Configuración de subinterfaces (`Gi0/0.10`, `.20`, `.30`, `.99`) en un router Cisco 2911 aplicando **Router-on-a-Stick**[cite: 65].
* **Gestión y Monitoreo:** Centralización de logs de estado de interfaces en servidor **Syslog** (`192.168.99.2`) y exportación de estadísticas de tráfico con **NetFlow v9** (UDP 2055)[cite: 60, 66, 68].

## Archivos Incluidos
* `lab_vlans_syslog_netflow.pkt`: Archivo de simulación en Cisco Packet Tracer.
* `informe_tecnico.pdf`: Documentación completa con verificación de `show vlan brief`, `show interfaces trunk`, logs recibidos en Syslog y trazas ICMP[cite: 64, 68, 70].
