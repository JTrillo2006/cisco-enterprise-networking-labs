# Lab 03: Traducción de Direcciones en Redes WAN (NAT Estático y Dinámico)

Configuración de traducción de direcciones IPv4 privadas (RFC 1918) hacia un entorno WAN público mediante un router de borde Cisco 2811[cite: 96].

![Topología de Red](./topologia.png)

## Tecnologías Configuradas
* **NAT Estático:** Mapeo 1 a 1 (`192.168.1.30` ↔ `200.10.10.5`) para publicar un servidor interno hacia redes externas de forma predecible.
* **NAT Dinámico:** Creación de un pool de direcciones públicas (`POOL-WAN`) asociado mediante una **ACL estándar** para traducir dinámicamente el tráfico saliente de los hosts de la LAN.
* **Verificación y Diagnóstico:** Clasificación de interfaces `ip nat inside` / `ip nat outside` y validación de tabla de traducciones mediante `show ip nat translations` y `show ip nat statistics`.

## Archivos Incluidos
* `lab_nat_estatico_dinamico.pkt`: Topología funcional en Cisco Packet Tracer.
* `informe_tecnico.pdf`: Configuraciones completas de `R1` y `R2`, tabla de traducciones activas y análisis comparativo con y sin NAT.
