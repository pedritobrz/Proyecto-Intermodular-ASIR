# 3. RA1.3 - Definición del Alcance

## 3.1. Alcance funcional
* **Incluido:** Diseño del portal cautivo Wi-Fi (*LoungePass*), esquema del sistema de control de aforo, arquitectura del sistema web de comandas con BD relacional y diseño del control multimedia/IoT de sala.
* **Excluido:** Desarrollo de software de juegos externos, pasarelas de pago bancario en tiempo real con entidades financieras físicas y mantenimiento de hardware de terceros.

## 3.2. Alcance técnico y elección de plataforma
Para el diseño e implementación teórica del proyecto se selecciona **Docker (Contenedorización)** apoyado de especificaciones en **Linux (Debian/Ubuntu)**.
* **Justificación:** La contenedorización mediante Docker permite aislar el servidor web de comandas, la base de datos MySQL y los paneles multimedia en entornos ligeros, reproducibles y portables sin la sobrecarga de múltiples máquinas virtuales completas. Para la simulación de red se toman como referencia routers/firewalls tipo pfSense/OpenWrt.

## 3.3. Alcance temporal (Fases e Hitos)

| Fase | Hito / Entregable | Duración |
|---|---|---|
| Fase 1 | Caracterización y Análisis de Requisitos | Semanas 1-2 |
| Fase 2 | Diseño de Arquitectura de Red (VLANs, IPs, Wi-Fi) | Semanas 3-4 |
| Fase 3 | Definición de Servicios de Red e Infraestructura BD | Semanas 5-6 |
| Fase 4 | Especificación de Aplicaciones (Comandas, Aforo, Multimedia) | Semanas 7-8 |
| Fase 5 | Documentación Final y Matriz de Trazabilidad | Semana 9 |

## 3.4. Alcance de recursos
* **Personal:** 1 Administrador de Sistemas / Redes (Rol técnico integral ASIR).
* **Software:** Debian 12, Nginx, MySQL/PostgreSQL, Docker, MkDocs, GitHub Actions.
