# 4. RA1.4 - Establecimiento de Requisitos

## 4.1. Requisitos de Negocio (RN)
* **RN-01:** Optimizar la rotación y preparación de salas privadas reservables.
* **RN-02:** Incrementar la venta de consumiciones mediante canal digital en sala.
* **RN-03:** Garantizar el cumplimiento normativo de protección de datos (RGPD) en la Wi-Fi de clientes.

## 4.2. Requisitos Funcionales (RF)
* **RF-01:** El sistema Wi-Fi (*LoungePass*) debe redirigir a los clientes a un portal cautivo de bienvenida.
* **RF-02:** La aplicación web de comandas debe permitir la selección de productos y envío del pedido a cocina/barra.
* **RF-03:** El sistema de aforo debe registrar el estado en tiempo real (Libre, Ocupada, Limpieza) de cada estancia.
* **RF-04:** El panel multimedia debe permitir el control de volumen e iluminación por parte de los usuarios de la sala.

## 4.3. Requisitos No Funcionales (RNF)
* **RNF-01 (Seguridad):** Aislamiento de tráfico entre clientes (VLAN LoungePass) y sistemas administrativos/TPV.
* **RNF-02 (Rendimiento):** Tiempo de respuesta de la app de comandas inferior a 2 segundos en red local.
* **RNF-03 (Disponibilidad):** Estrategia de copias de seguridad automáticas diarias de la base de datos de pedidos y configuración de red.

## 4.4. Matriz de trazabilidad de requisitos con módulos de ASIR

La siguiente matriz relaciona cada requisito con los módulos del ciclo formativo de **ASIR** que respaldan su implantación técnica:

| ID Requisito | Descripción | Tipo | ASGBD | ASO | IAW | Serv. Red | Seguridad | Estado |
|---|---|---|:---:|:---:|:---:|:---:|:---:|---|
| RF-01 | Portal cautivo Wi-Fi (LoungePass) | Funcional | - | ✓ | - | ✓ | ✓ | Planificado |
| RF-02 | App web de comandas y pedidos | Funcional | ✓ | ✓ | ✓ | ✓ | - | Planificado |
| RF-03 | Control centralizado de aforo y salas | Funcional | ✓ | ✓ | ✓ | - | - | Planificado |
| RF-04 | Panel multimedia e IoT por estancia | Funcional | - | ✓ | ✓ | ✓ | - | Planificado |
| RNF-01 | Aislamiento de red y segmentación VLAN | No Funcional | - | - | - | ✓ | ✓ | Planificado |
| RNF-02 | Tiempo de respuesta app < 2s | No Funcional | ✓ | ✓ | ✓ | ✓ | - | Planificado |
| RNF-03 | Copias de seguridad automáticas | No Funcional | ✓ | ✓ | - | - | ✓ | Planificado |
| RN-01 | Gestión eficiente de reservables | Negocio | ✓ | - | ✓ | - | - | Planificado |
| RN-02 | Canal digital de comandas | Negocio | ✓ | - | ✓ | ✓ | - | Planificado |
| RN-03 | Cumplimiento RGPD en portal cautivo | Negocio | - | ✓ | - | ✓ | ✓ | Planificado |
