# 7. Ejemplos Técnicos de Configuración

En este apartado se presentan ejemplos teóricos de referencia para ilustrar cómo se estructurarían los servicios, la base de datos y las restricciones de red en **Night Lounge**.

## 7.1. Ejemplo teórico de docker-compose.yml

```yaml
services:
  db-relacional:
    image: mariadb:11
    container_name: nightlounge_db
    restart: unless-stopped
    environment:
      MARIADB_ROOT_PASSWORD: cambiar_en_produccion
      MARIADB_DATABASE: nightlounge
    volumes:
      - db_data:/var/lib/mysql
    networks:
      backend_net:
        ipv4_address: 192.168.20.20

  app-comandas:
    image: nightlounge/comandas:latest
    container_name: nightlounge_comandas
    restart: unless-stopped
    depends_on:
      - db-relacional
    networks:
      - backend_net
      - proxy_net

  reverse-proxy:
    image: nginx:alpine
    container_name: nightlounge_proxy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    depends_on:
      - app-comandas
    networks:
      proxy_net:
        ipv4_address: 192.168.20.10

volumes:
  db_data:

networks:
  backend_net:
    driver: bridge
  proxy_net:
    driver: bridge
```

## 7.2. Esquema SQL base

```sql
CREATE TABLE salas (
    id_sala INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL,
    capacidad_max INT NOT NULL DEFAULT 12,
    estado ENUM('LIBRE', 'RESERVADA', 'OCUPADA', 'LIMPIEZA') NOT NULL DEFAULT 'LIBRE'
);

CREATE TABLE productos (
    id_producto INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    precio DECIMAL(6,2) NOT NULL,
    destino ENUM('BARRA', 'COCINA') NOT NULL,
    disponible BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE pedidos (
    id_pedido INT AUTO_INCREMENT PRIMARY KEY,
    id_sala INT NOT NULL,
    creado_en TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    estado ENUM('PENDIENTE', 'EN_PREPARACION', 'SERVIDO', 'CANCELADO') NOT NULL DEFAULT 'PENDIENTE',
    FOREIGN KEY (id_sala) REFERENCES salas(id_sala)
);

CREATE TABLE detalle_pedido (
    id_detalle INT AUTO_INCREMENT PRIMARY KEY,
    id_pedido INT NOT NULL,
    id_producto INT NOT NULL,
    cantidad INT NOT NULL CHECK (cantidad > 0),
    FOREIGN KEY (id_pedido) REFERENCES pedidos(id_pedido),
    FOREIGN KEY (id_producto) REFERENCES productos(id_producto)
);
```

## 7.3. Reglas teóricas de cortafuegos

```bash
iptables -A FORWARD -s 10.40.0.0/22 -d 192.168.10.0/24 -j DROP
iptables -A FORWARD -s 10.40.0.0/22 -d 192.168.20.20 -j DROP
iptables -A FORWARD -s 10.40.0.0/22 -d 192.168.20.10 -p tcp --dport 443 -j ACCEPT
iptables -A FORWARD -s 192.168.30.0/24 -d 192.168.10.0/24 -j DROP
```
