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

<img width="700" alt="Topología completa validada en Packet Tracer" src="https://github.com/user-attachments/assets/834a2fe4-a713-4bbe-9eb8-08cebcecd0d9" />

**Conectividad de red — ping exitoso a los 3 nodos (0% de pérdida):**

<img width="350" alt="Ping exitoso a los 3 nodos" src="https://github.com/user-attachments/assets/7840817b-78dc-4429-9de0-1c7ceeed61e0" />

**Panel del MQTT Broker (SBC0) — clientes conectados, suscripciones y log completo del protocolo:**

<img width="700" alt="Panel del MQTT Broker con Clients, Subscriptions y Event Log" src="https://github.com/user-attachments/assets/25ae360e-cd6b-467d-9b59-45739f70b1eb" />

**MQTT Client de PC0 — mensaje recibido correctamente (publish → broker → subscribe funcionando):**

<img width="600" alt="PC0 recibiendo el mensaje publicado vía MQTT" src="https://github.com/user-attachments/assets/d390266e-882f-48be-bd3a-0545129e44cd" />

---

## Retos enfrentados y cómo se resolvieron

Durante el diseño y la validación se presentaron varios retos técnicos reales, que se 
documentan aquí de forma transparente, como parte del proceso de aprendizaje.

### 1. Puertos insuficientes en dispositivos de red

**Problema:** al intentar conectar `SBC0` tanto al Access Point como a la nube, y luego 
`Cloud0` a múltiples dispositivos, aparecía el error *"The cable cannot be connected to that 
port"* — los módulos de red instalados (PT-IOT-NM-1CE) solo traían un puerto Ethernet, y la 
nube (Cloud-PT) por defecto solo trae un puerto Ethernet disponible.

**Solución:** se rediseñó la topología intercalando un **switch local (2960-24TT)** entre el 
Access Point, el Gateway (SBC0), el Server y el PC, de forma que todos comparten una sola 
salida hacia la nube a través del switch — una solución más realista y escalable que forzar 
múltiples puertos directos en cada dispositivo.

### 2. Conexión de sensores individuales a los pines del MCU

**Problema:** se intentó conectar los sensores (Water Sensor, Temperature Sensor, Humidity 
Sensor, Photo Sensor) a los pines analógicos (A0-A3) de los 3 MCU mediante "Custom Cable", 
pero Packet Tracer arrojó consistentemente el error *"The cable cannot be connected to that 
port"*, probado con distintos órdenes de clic, con los dispositivos encendidos y apagados, y 
con MCU nuevos sin historial de conexiones previas.

**Resolución:** no se logró resolver dentro del simulador — se documenta como una limitación 
encontrada. Dado que el enfoque de esta actividad es la **conectividad de red** (WLAN, 
gateway, MQTT, plataforma), y no la electrónica interna del nodo (ya validada físicamente en 
el prototipo real del reto principal, con HC-SR04, BME280 y LDR conectados a un ESP32 real), 
se optó por representar los sensores visualmente en el diagrama sin cablearlos individualmente 
dentro del simulador.

### 3. Autenticación MQTT sin retroalimentación visual inmediata

**Problema:** al configurar el "IoT Server" nativo del MCU con las credenciales del servidor, 
el botón cambiaba de "Connect" a "Refresh" sin mostrar ningún mensaje explícito de éxito, 
generando incertidumbre sobre si la conexión realmente se había establecido.

**Resolución:** se verificó cruzando dos fuentes independientes: (1) la tabla de usuarios 
registrados en `Server0 → Services → IoT`, y (2) el panel web del servidor 
(`http://192.168.1.30/home.html`, sección "Devices"), donde, tras iniciar sesión con la cuenta 
registrada, los 3 nodos aparecieron listados con un indicador verde de conexión activa.

### 4. Implementación de MQTT real (no solo conceptual)

**Problema:** inicialmente se asumió que el "servicio IoT" configurado en los MCU (con 
usuario/contraseña vía "Remote Server") era la única forma de simular MQTT en Packet Tracer — 
un mecanismo de registro/autenticación propietario, sin tópicos inspeccionables ni mensajes 
publish/subscribe reales.

**Resolución:** se investigó y confirmó que Packet Tracer sí soporta MQTT de forma nativa 
desde la versión 7.1, a través de aplicaciones oficiales instalables vía el "User Apps 
Manager" en dispositivos con escritorio (SBC, Server, PC): **MQTT Broker** y **MQTT Client** 
(Cisco Networking Academy, v1.3). Se instaló el Broker en el Gateway (`SBC0`) y el Client en 
`Server0` (publicador) y `PC0` (suscriptor), logrando una implementación MQTT 3.1.1 real y 
validada, con tópicos definidos, mensajes publicados y recibidos correctamente — muy superior 
a la primera aproximación conceptual.

### 5. Persistencia de sesiones tras reinicios de la simulación

**Problema:** al reiniciarse Packet Tracer (por ejemplo, tras suspender el computador), las 
sesiones activas de conexión MQTT (Connect/Subscribe) se perdían, aunque las aplicaciones 
seguían instaladas y el archivo `.pkt` guardado conservaba toda la topología y configuración.

**Resolución:** se identificó que esto es un comportamiento esperado del simulador (las 
sesiones de aplicación no se serializan igual que la configuración de red), por lo que se 
documenta como parte del procedimiento de demostración: antes de grabar el video o hacer una 
demo en vivo, es necesario reconectar el Broker, el Publicador y el Suscriptor.

---

## Referencias de apoyo

[1] Cisco, "What Is MQTT?" Cisco, [En línea]. Disponible: 
https://www.cisco.com/site/us/en/learn/topics/networking/what-is-message-queuing-telemetry-transport-mqtt.html

[2] HiveMQ, "MQTT Client, MQTT Broker, and MQTT Server Connection Establishment Explained — 
MQTT Essentials: Part 3," HiveMQ, [En línea]. Disponible: 
https://www.hivemq.com/blog/mqtt-essentials-part-3-client-broker-connection-establishment/

[3] Packet Tracer Network, "MQTT protocol support in Cisco Packet Tracer," [En línea]. 
Disponible: https://www.packettracernetwork.com/internet-of-things/mqtt-protocol.html

[4] A. S., "How to set up an MQTT Broker and Clients in Cisco Packet Tracer," Medium, ene. 
2021. [En línea]. Disponible: 
https://anna-s.medium.com/how-to-set-up-an-mqtt-broker-and-clients-in-cisco-packet-tracer-4f63c9e3661b

---

## Notas sobre el uso de herramientas de IA

El diseño conceptual de la red (tipo de red, arquitectura del ecosistema, decisiones sobre 
MQTT y troubleshooting) fue guiado y decidido por el equipo, con apoyo de Claude (Anthropic) 
para resolver dudas técnicas de configuración en Cisco Packet Tracer durante el proceso 
iterativo de prueba y error. La imagen del diagrama del ecosistema se generó con ayuda de 
ChatGPT (OpenAI), a partir de una especificación detallada del contenido exacto escrita por 
el equipo. Todas las capturas de pantalla y evidencia de validación (ping, logs de MQTT, 
tablas del broker) corresponden a pruebas reales ejecutadas por el equipo en su propia 
simulación de Packet Tracer.
