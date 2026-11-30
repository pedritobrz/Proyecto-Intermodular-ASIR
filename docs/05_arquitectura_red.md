# 5. Arquitectura de Red y Segmentación

En este documento se define la arquitectura de red teórica de **Night Lounge**, separando el tráfico por funciones mediante VLANs, estableciendo el plan de direccionamiento IPv4 y fijando las bases de seguridad y aislamiento.

## 5.1. Topología lógica por zonas
La red se divide en zonas lógicas controladas por un router/firewall central y switches gestionables con soporte 802.1Q:

* **Zona de Gestión y Administración (`VLAN 10`):** Equipos de administración, puestos de gestión del local y acceso de mantenimiento.
* **Zona de Servidores y Contenedores (`VLAN 20`):** Host de virtualización/Docker donde residen la app de comandas, base de datos, control de aforo y servicios de red internos (DNS/DHCP).
* **Zona Multimedia e IoT (`VLAN 30`):** Controladores de iluminación, audio y paneles de sala independientes para evitar cruces entre estancias.
* **Zona de Clientes / Wi-Fi LoungePass (`VLAN 40`):** Red inalámbrica de clientes con portal cautivo y aislamiento entre dispositivos.

## 5.2. Plan de direccionamiento IPv4

| VLAN ID | Nombre de Red | Subred IPv4 | Máscara | Gateway (Router) | Rango DHCP / Uso |
|---|---|---|---|---|---|
| **VLAN 10** | Admin | `192.168.10.0/24` | `255.255.255.0` | `192.168.10.1` | `.10` - `.50` (Gestión y TPV/admin) |
| **VLAN 20** | Servidores | `192.168.20.0/24` | `255.255.255.0` | `192.168.20.1` | IPs estáticas `.10` - `.40` (Docker, BD, DNS) |
| **VLAN 30** | IoT / Salas | `192.168.30.0/24` | `255.255.255.0` | `192.168.30.1` | `.50` - `.200` (Audio/iluminación por sala) |
| **VLAN 40** | LoungePass | `10.40.0.0/22` | `255.255.252.0` | `10.40.0.1` | `.10` - `.254` (Clientes Wi-Fi, hasta ~1.000 IPs) |

## 5.3. Servicios de red y portal cautivo LoungePass
* **DHCP y DNS:** Asignación automática de IP, máscara, puerta de enlace y servidor DNS local/reenviador según la VLAN.
* **Portal cautivo (*LoungePass*):** Intercepta el tráfico web inicial de los clientes en la `VLAN 40` antes de conceder salida a Internet y permite el acceso controlado a la web/app interna de comandas.

## 5.4. Directivas de seguridad y cortafuegos
* **Aislamiento de clientes (*Client Isolation*):** Los clientes conectados a *LoungePass* no pueden comunicarse entre sí ni escanear otros equipos de la red.
* **Restricción Inter-VLAN:** Denegación por defecto del tráfico desde `VLAN 40` (clientes) y `VLAN 30` (IoT) hacia `VLAN 10` (Administración) y `VLAN 20` (Servidores), permitiendo únicamente los puertos estrictamente necesarios hacia la aplicación web.
