# 6. Servicios, Base de Datos y Contenedores Docker

En este documento se describe el diseño teórico de la capa de aplicaciones y servicios de **Night Lounge**, estructurado mediante contenedores Docker sobre un host Linux en la zona de servidores (`VLAN 20`).

## 6.1. Arquitectura de contenedores Docker
La separación por contenedores permite aislar cada servicio, facilitar el mantenimiento y reiniciar componentes concretos sin afectar al resto de la plataforma:

| Contenedor / Servicio | Función principal | Red / VLAN asociada | Persistencia (Volúmenes) |
|---|---|---|---|
| **reverse-proxy (Nginx)** | Punto de entrada web, enrutamiento interno y terminación TLS/HTTP | VLAN 20 (`192.168.20.10`) | Certificados y configuración |
| **app-comandas** | Interfaz web para pedidos en sala y panel de cocina/barra | VLAN 20 (red interna Docker) | Logs y archivos estáticos |
| **app-aforo** | Control de ocupación, reservas y estado de salas (Libre/Ocupada/Limpieza) | VLAN 20 (red interna Docker) | Configuración de salas |
| **panel-iot-salas** | Control independiente de audio e iluminación por estancia | VLAN 20 -> VLAN 30 | Perfiles de escena por sala |
| **db-relacional (MariaDB/PostgreSQL)** | Almacenamiento centralizado de pedidos, carta, reservas y estados | VLAN 20 (`192.168.20.20`) | Volumen dedicado a datos BD |
| **dns-dhcp-auth** | Resolución interna, asignación de IPs y soporte de autenticación Wi-Fi | VLAN 20 (`192.168.20.30`) | Zonas DNS y concesiones DHCP |

## 6.2. Modelo de base de datos (Esquema lógico)
La base de datos relacional centraliza la operativa para mantener coherencia entre salas, pedidos y disponibilidad:

* **Salas (`salas`):** Identificador de sala, capacidad máxima (hasta 12 personas), estado actual (`LIBRE`, `RESERVADA`, `OCUPADA`, `LIMPIEZA`) y parámetros de audio/iluminación por defecto.
* **Productos / Carta (`productos`):** Identificador, nombre, categoría, precio, disponibilidad y destino de preparación (`BARRA` o `COCINA`).
* **Pedidos y líneas de pedido (`pedidos`, `detalle_pedido`):** Vinculación con la sala/mesa, marca de tiempo, estado del pedido (`PENDIENTE`, `EN_PREPARACION`, `SERVIDO`, `CANCELADO`) y cantidades.
* **Sesiones / Reservas (`reservas`):** Tramo horario, grupo asignado y control de tiempo de estancia.

## 6.3. Flujo de funcionamiento de los servicios
1. **Acceso y portal cautivo (*LoungePass*):** El cliente se conecta a la Wi-Fi (`VLAN 40`), es redirigido al portal cautivo y, una vez validado, puede acceder a la web interna de pedidos de su sala.
2. **Pedido en sala:** Desde el navegador en su sala, el cliente envía una comanda que llega vía proxy inverso a `app-comandas`, registra el pedido en la base de datos y lo muestra en tiempo real en barra o cocina.
3. **Aforo y preparación de sala:** El personal actualiza el estado de la sala desde `app-aforo` (por ejemplo, al finalizar un turno pasa a `LIMPIEZA` y tras el aviso a `LIBRE`).
4. **Multimedia e IoT por sala:** Los ajustes de volumen e iluminación se envían únicamente a los dispositivos asignados a esa sala en la `VLAN 30`, evitando cruces con otras estancias.

## 6.4. Copias de seguridad y continuidad
* **Respaldos de base de datos:** Volcado lógico programado diario (por ejemplo, en horas de cierre) y copia en volumen/almacenamiento externo designado.
* **Respaldos de configuración:** Copia periódica de archivos `docker-compose.yml`, configuraciones de proxy y reglas de red.
* **Recuperación ante fallos:** Política de reinicio automático de contenedores (`restart: unless-stopped`) y restauración rápida desde respaldo en caso de corrupción de datos.
