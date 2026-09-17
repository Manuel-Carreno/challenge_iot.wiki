# Actividad de Refuerzo 2.3 — Conectividad en IoT

**Equipo 5** · IoT · 2026-2 · Universidad de La Sabana
**Docente:** Andrés Felipe Beltrán Pulido — @afbeltranp

Esta página documenta el diseño y la validación del componente de conectividad para el 
sistema de monitoreo de riesgo hídrico. A diferencia del prototipo principal del reto, aquí 
sí se emplea MQTT, un gateway y una plataforma IoT en la nube, con el objetivo de practicar 
el diseño de un ecosistema de conectividad de extremo a extremo — imaginando el sistema 
replicado como una red de múltiples nodos de monitoreo distribuidos en distintos puntos 
críticos de la región Sabana Centro.

## Índice

1. [Descripción del diseño](#descripción-del-diseño)
2. [Proceso de validación en Cisco Packet Tracer](#proceso-de-validación-en-cisco-packet-tracer)
3. [Retos enfrentados y cómo se resolvieron](#retos-enfrentados-y-cómo-se-resolvieron)
4. [Referencias de apoyo](#referencias-de-apoyo)

---

## Descripción del diseño

### Contexto y relación con el reto

El sistema del Challenge (monitoreo de nivel de agua, temperatura, humedad y radiación solar 
en puntos críticos de Sabana Centro) se extiende aquí a una **red de sensores inalámbricos 
(WSN)**: imaginamos el nodo del Challenge replicado en varios puntos de monitoreo, todos 
reportando a una plataforma IoT centralizada en la nube.

### Tipo de red

Se definió una arquitectura híbrida en dos tramos:

- **Nodo → Gateway**: **WLAN (Wi-Fi)**, ya que el ESP32 del Challenge ya trae Wi-Fi integrado 
  y los nodos están dentro de la cobertura de la red local ofrecida por la autoridad de la 
  zona. No se justificaba una LPWAN (LoRa) dado el alcance reducido que exige el escenario.
- **Gateway → Plataforma IoT (nube)**: a través de un **SBC (Single Board Computer, tipo 
  Raspberry Pi)** que agrupa los nodos y reenvía sus datos a Internet.

### Ecosistema completo

| Componente | Rol | Implementación |
|---|---|---|
| 3 nodos MCU (ESP32) | Miden nivel, temperatura, humedad, radiación solar | WLAN, SSID `SabanaCentro` |
| Access Point | Concentra la WLAN de los 3 nodos | Cableado al switch local |
| SBC0 (Gateway) | Agrega los datos y aloja el **Broker MQTT** | App "MQTT Broker" (Cisco Networking Academy, v1.3), protocolo MQTT 3.1.1, IP `192.168.1.20` |
| Switch local | Concentra AP, Gateway, Servidor y PC | — |
| Nube / Internet | Representa la salida a la plataforma IoT | Cloud-PT |
| Server0 | Cliente MQTT — **Publicador** (agrega los datos de los 3 nodos y publica por tópico) | App "MQTT Client" v1.3 |
| PC0 | Cliente MQTT — **Suscriptor / Dashboard** (Alcaldía y comunidad) | App "MQTT Client" v1.3 |

### Protocolo MQTT

Se incorporó MQTT como protocolo de mensajería principal porque es liviano (poco payload, 
relevante si algún nodo depende de batería), maneja bien conexiones intermitentes, y el 
patrón publicador/suscriptor desacopla los nodos del dashboard: los nodos no necesitan saber 
quién consume sus datos.

- **Publicador**: `Server0`, agregando y publicando las variables de los 3 nodos.
- **Broker**: `SBC0`, con autenticación por usuario y contraseña.
- **Suscriptor**: `PC0`, representando el dashboard de la Alcaldía/comunidad.
- **Tópicos definidos por punto de monitoreo y variable**, por ejemplo:
  - `sabanacentro/tanque_chia/nivel`
  - `sabanacentro/tanque_cajica/nivel`
  - `sabanacentro/reservorio_zpq/temperatura`

### Diagrama del ecosistema

![Diagrama del ecosistema IoT](https://github.com/user-attachments/assets/f6054996-a51a-48dd-a5bf-c3f1e6f0899f)

*Nota: el contenido y la estructura del diagrama (componentes, roles, tópicos, flujo de datos) 
fueron definidos por el equipo a partir del diseño validado en Packet Tracer. La generación 
visual/estética de la imagen se apoyó en herramientas de IA (ChatGPT), a partir de una 
especificación detallada escrita por el equipo con el contenido exacto a representar.*

---

## Proceso de validación en Cisco Packet Tracer

### Topología implementada

Se armó la topología completa en modo Logical: 3 nodos MCU conectados por Wi-Fi a un Access 
Point (SSID `SabanaCentro`), el cual se conecta junto con el Gateway (SBC0), el Server y el 
PC a un switch local, que a su vez sale hacia una nube (representando Internet).

**Direccionamiento IP** (todos en la subred `192.168.1.0/24`):

| Dispositivo | IP |
|---|---|
| MCU0 (Nodo 1 — Tanque Chía) | 192.168.1.10 |
| MCU1 (Nodo 2 — Tanque Cajicá) | 192.168.1.11 |
| MCU2 (Nodo 3 — Reservorio Zipaquirá) | 192.168.1.12 |
| SBC0 (Gateway / Broker MQTT) | 192.168.1.20 |
| Server0 (Cliente MQTT — Publicador) | 192.168.1.30 |
| PC0 (Cliente MQTT — Suscriptor) | 192.168.1.31 |

### Validación de conectividad de red

Se verificó la conectividad extremo a extremo con `ping` desde distintos dispositivos hacia 
los 3 nodos, obteniendo 0% de pérdida de paquetes en todos los casos (4/4 paquetes recibidos, 
tiempos de respuesta entre 8 ms y 43 ms).

### Validación de MQTT (Broker, Publicador y Suscriptor reales)

A diferencia de una simulación conceptual, se implementó y validó MQTT de forma funcional 
dentro de Packet Tracer, usando las aplicaciones oficiales de Cisco Networking Academy:

- **MQTT Broker v1.3**, instalado en `SBC0` (vía Desktop → User Apps Manager), con 
  autenticación de usuario (`equipo5`).
- **MQTT Client v1.3**, instalado en `Server0` (rol publicador) y en `PC0` (rol suscriptor).

**Secuencia de validación:**

1. `Server0` se conectó al broker (`192.168.1.20`) — confirmado en el Event Log con el 
   protocolo MQTT 3.1.1 y respuesta `CONNACK` con `returnCode: 0` (conexión aceptada).
2. `PC0` se conectó al broker y se suscribió al tópico `sabanacentro/tanque_chia/nivel` — 
   confirmado con `SUBACK`, `returnCode: 0`.
3. `Server0` publicó un mensaje de prueba al tópico `sabanacentro/tanque_chia/nivel` con 
   payload `76.68` (simulando una lectura de nivel de agua).
4. El mensaje fue recibido correctamente por `PC0` en su bandeja de "Messages", confirmando 
   el ciclo completo **publish → broker → subscribe**.
5. Se repitió la publicación con distintos tópicos (`sabanacentro/tanque_cajica/nivel`, 
   `sabanacentro/reservorio_zpq/temperatura`, `sabanacentro/tanque_chia/riesgo`) para 
   demostrar que el broker enruta correctamente por tópico, y que el suscriptor solo recibe 
   los mensajes del tópico al que está suscrito (filtrado correcto).

**Evidencia — tabla del Broker (SBC0):**

| Sección | Contenido observado |
|---|---|
| Clients | `Server0`, `PC0` (ambos conectados) |
| Subscriptions | `sabanacentro/tanque_chia/nivel` → `PC0` |
| Event Log | Secuencia completa CONNECT/CONNACK/SUBSCRIBE/SUBACK/PUBLISH |

**Topología completa validada:**

<img width="1222" height="687" alt="Topología completa validada en Packet Tracer" src="https://github.com/user-attachments/assets/834a2fe4-a713-4bbe-9eb8-08cebcecd0d9" />

**Conectividad de red — ping exitoso a los 3 nodos (0% de pérdida):**

<img width="421" height="649" alt="Ping exitoso a los 3 nodos" src="https://github.com/user-attachments/assets/7840817b-78dc-4429-9de0-1c7ceeed61e0" />

**Panel del MQTT Broker (SBC0) — clientes conectados, suscripciones y log completo del protocolo:**

<img width="1852" height="950" alt="Panel del MQTT Broker con Clients, Subscriptions y Event Log" src="https://github.com/user-attachments/assets/25ae360e-cd6b-467d-9b59-45739f70b1eb" />

**MQTT Client de PC0 — mensaje recibido correctamente (publish → broker → subscribe funcionando):**

<img width="1102" height="946" alt="PC0 recibiendo el mensaje publicado vía MQTT" src="https://github.com/user-attachments/assets/d390266e-882f-48be-bd3a-0545129e44cd" />
