# 1. RA1.1 - Caracterización del Reto

## 1.1. Título del reto
**Night Lounge:** Diseño e implementación teórica de la infraestructura tecnológica y servicios de red para un centro de ocio nocturno privado.

## 1.2. Contexto de la organización
Night Lounge es un concepto de ocio nocturno alternativo ubicado en Talavera de la Reina. El centro cuenta con zonas comunes e instalaciones divididas en salas privadas reservables para grupos de hasta 12 personas. Ofrece un ambiente relajado con hilo musical suave en zonas comunes, mientras que cada estancia dispone de independencia para gestión multimedia, control ambiental y servicio de pedidos en sala.

## 1.3. Descripción de la problemática
* **Gestión de aforo y reservables:** Necesidad de controlar en tiempo real la disponibilidad y preparación de estancias independientes.
* **Sistema de comandas en sala:** Ineficiencia del modelo tradicional de camareros en espacios cerrados; se requiere automatización mediante app web y base de datos local.
* **Control multimedia/IoT independiente:** Evitar interferencias sonoras y domóticas entre estancias privadas contiguas.
* **Acceso Wi-Fi seguro (LoungePass):** Gestión de red inalámbrica para clientes con portal de bienvenida, separada de los sistemas críticos.
* **Seguridad y aislamiento:** Coexistencia de tráfico público con datos sensibles del negocio (TPV, servidores internos y BD).

## 1.4. Objetivos del proyecto

### Objetivo general
Diseñar la infraestructura tecnológica integral y la arquitectura de servicios informáticos (redes, bases de datos y aplicaciones web) para dar soporte operativo a Night Lounge.

### Objetivos específicos
* Diseñar la topología de red segmentada en VLANs con portal cautivo Wi-Fi (*LoungePass*).
* Definir el esquema de servidores para la gestión de aforo, direccionamiento (DHCP/DNS) y base de datos relacional.
* Modelar el despliegue mediante contenedores de la plataforma de comandas y el panel de control multimedia/IoT.
* Establecer directivas de seguridad, cortafuegos y políticas de copias de seguridad.

## 1.5. Mapa de interesados (Stakeholders)

| ID | Interesado | Tipo | Rol / Relación con el proyecto | Necesidad principal |
|---|---|---|---|---|
| INT-01 | Clientes | Externo | Usuarios finales de las instalaciones, Wi-Fi y app | Conectividad fluida, privacidad y agilidad en pedidos |
| INT-02 | Personal de barra/cocina | Interno | Operadores de la app de comandas | Recepción clara e inmediata de pedidos en tiempo real |
| INT-03 | Administrador de Sistemas (IT) | Interno | Responsable del diseño y mantenimiento técnico | Seguridad de red, alta disponibilidad y facilidad de gestión |
| INT-04 | Gerencia / Propietario | Interno | Titular del negocio | Garantía de continuidad de negocio y control de aforo |
| INT-05 | Proveedores / Mantenimiento | Externo | Soporte de equipamiento técnico e insumos | Acceso seguro a redes de mantenimiento puntual |
