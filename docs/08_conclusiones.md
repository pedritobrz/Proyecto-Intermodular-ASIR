# 8. Conclusiones y Líneas Futuras

En esta sección final se sintetizan los resultados teóricos obtenidos durante el diseño de **Night Lounge** y se proponen mejoras continuas para futuras fases de evolución técnica.

## 8.1. Conclusiones finales
* **Diseño e Infraestructura:** Se ha validado teóricamente la viabilidad de una red segmentada en 4 VLANs (Admin, Servidores, IoT/Salas y LoungePass), garantizando la separación de tráfico crítico y la seguridad de la información.
* **Arquitectura de Servicios:** El uso de Docker permite empaquetar de forma ligera e independiente el proxy inverso Nginx, la base de datos relacional y las aplicaciones web de comandas y aforo.
* **Cumplimiento de ASIR:** La matriz de trazabilidad demuestra que el proyecto satisface plenamente los Resultados de Aprendizaje (RA1 y RA2), respaldándose en los módulos del ciclo (ASGBD, ASO, IAW, Servicios de Red e Internet, y Seguridad y Alta Disponibilidad).

## 8.2. Líneas futuras de trabajo
* **Integración de Pasarela de Pago:** Incorporación de pagos directos con tarjeta/bizum dentro de la propia app de comandas en sala.
* **Alta Disponibilidad (HA):** Configuración de un cluster de Docker Swarm o Kubernetes y duplicación de firewalls mediante CARP/VRRP para tolerancia a fallos.
* **Automatización con Ansible:** Automatización del despliegue y aprovisionamiento de nuevos hosts o salas mediante playbooks de Ansible.
