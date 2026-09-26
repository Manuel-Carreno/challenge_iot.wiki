<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Actividad de Refuerzo 2.3 — Conectividad en IoT</h1>
<p><strong>Equipo 5</strong> · IoT · 2026-2 · Universidad de La Sabana
<strong>Docente:</strong> Andrés Felipe Beltrán Pulido</p>
<p>En esta página documentamos cómo diseñamos y validamos el componente de conectividad de
nuestro sistema de monitoreo de riesgo hídrico. A diferencia del prototipo del reto principal,
aquí sí usamos MQTT, un gateway y una plataforma IoT en la nube. La idea es pensar el sistema
ya no como un solo nodo, sino como una red de varios nodos de monitoreo repartidos en distintos
puntos críticos de la Sabana Centro, todos reportando a un mismo lugar.</p>
<h2>Índice</h2>
<ol>
<li><a href="https://claude.ai/chat/18eac082-6740-4be2-aba1-7d56ecd7471e#descripci%C3%B3n-del-dise%C3%B1o">Descripción del diseño</a></li>
<li><a href="https://claude.ai/chat/18eac082-6740-4be2-aba1-7d56ecd7471e#proceso-de-validaci%C3%B3n-en-cisco-packet-tracer">Proceso de validación en Cisco Packet Tracer</a></li>
<li><a href="https://claude.ai/chat/18eac082-6740-4be2-aba1-7d56ecd7471e#retos-que-tuvimos-y-c%C3%B3mo-los-resolvimos">Retos que tuvimos y cómo los resolvimos</a></li>
<li><a href="https://claude.ai/chat/18eac082-6740-4be2-aba1-7d56ecd7471e#referencias">Referencias</a></li>
</ol>
<hr>
<h2>Descripción del diseño</h2>
<h3>De dónde parte esto</h3>
<p>El sistema del Challenge mide nivel de agua, temperatura, humedad y radiación solar en un
punto de almacenamiento. Para esta actividad lo pensamos replicado: varios nodos iguales, cada
uno en un punto crítico distinto de la región, todos enviando su información a una plataforma
central en la nube. Esto nos obligó a pensar la parte de red que en el Challenge no tocamos,
porque ahí todo corría local, sin salir a internet.</p>
<h3>Qué tipo de red usamos</h3>
<p>Dividimos la conectividad en dos tramos:</p>
<ul>
<li><strong>De los nodos al gateway:</strong> Wi-Fi (WLAN). El ESP32 que ya usamos en el Challenge trae
Wi-Fi integrado, así que no tenía sentido meter una tecnología como LoRa (LPWAN) para un
escenario donde los nodos están relativamente cerca y dentro de la cobertura de la red local
que daría la alcaldía.</li>
<li><strong>Del gateway a la plataforma:</strong> por internet, a través de un SBC (pensamos en algo tipo
Raspberry Pi) que recibe los datos de los nodos y los reenvía hacia afuera.</li>
</ul>
<h3>Cómo queda armado el ecosistema completo</h3>

Componente | Qué hace | Cómo lo implementamos
-- | -- | --
3 nodos MCU (ESP32) | Miden nivel, temperatura, humedad y radiación solar | WLAN con SSID SabanaCentro
Access Point | Recibe la conexión Wi-Fi de los 3 nodos | Cableado al switch
SBC0 (Gateway) | Reúne los datos y corre el broker MQTT | App MQTT Broker (Cisco Networking Academy, v1.3), MQTT 3.1.1, IP 192.168.1.20
Switch local | Une AP, Gateway, Servidor y PC en una sola salida | —
Nube / Internet | Representa la salida hacia la plataforma | Cloud-PT
Server0 | Cliente MQTT, hace de publicador (junta los datos de los 3 nodos y los publica) | App MQTT Client v1.3
PC0 | Cliente MQTT, hace de suscriptor / dashboard (alcaldía o comunidad) | App MQTT Client v1.3


<p><strong>Topología completa, ya validada:</strong></p>
&lt;img width="700" alt="Topología completa validada en Packet Tracer" src="https://github.com/user-attachments/assets/834a2fe4-a713-4bbe-9eb8-08cebcecd0d9" /&gt;
<p><strong>Ping a los 3 nodos, sin pérdida de paquetes:</strong></p>
&lt;img width="350" alt="Ping exitoso a los 3 nodos" src="https://github.com/user-attachments/assets/7840817b-78dc-4429-9de0-1c7ceeed61e0" /&gt;
<p><strong>Panel del broker — clientes, suscripciones y log completo:</strong></p>
&lt;img width="700" alt="Panel del MQTT Broker con Clients, Subscriptions y Event Log" src="https://github.com/user-attachments/assets/25ae360e-cd6b-467d-9b59-45739f70b1eb" /&gt;
<p><strong>El mensaje llegando a PC0:</strong></p>
&lt;img width="600" alt="PC0 recibiendo el mensaje publicado vía MQTT" src="https://github.com/user-attachments/assets/d390266e-882f-48be-bd3a-0545129e44cd" /&gt;
<hr>
<h2>Retos que tuvimos y cómo los resolvimos</h2>
<p>Nos parece más honesto documentar esto tal como pasó, en vez de mostrar solo el resultado
final como si nos hubiera salido bien a la primera.</p>
<h3>1. Nos quedamos sin puertos</h3>
<p>Cuando intentamos conectar <code>SBC0</code> tanto al Access Point como a la nube, y después <code>Cloud0</code> a
varios dispositivos a la vez, Packet Tracer tiraba el error <em>"The cable cannot be connected to
that port"</em>. Resulta que el módulo de red que le instalamos al SBC (PT-IOT-NM-1CE) trae un
solo puerto Ethernet, y la nube por defecto también trae solo uno disponible.</p>
<p>Lo resolvimos metiendo un <strong>switch local (2960-24TT)</strong> entre el Access Point, el Gateway, el
Server y el PC, para que todos salieran por un único punto hacia la nube. De hecho termina
siendo un diseño más parecido a como se haría en la vida real, no solo un parche.</p>
<h3>2. No logramos cablear los sensores a los MCU</h3>
<p>Intentamos conectar los sensores (Water Sensor, Temperature Sensor, Humidity Sensor, Photo
Sensor) a los pines analógicos de los 3 MCU con "Custom Cable", pero nos seguía saliendo el
mismo error de puerto sin importar qué orden de clics usáramos, si el dispositivo estaba
prendido o apagado, o si probábamos con un MCU nuevo sin nada conectado antes.</p>
<p>No lo pudimos resolver dentro del simulador. Como esta actividad está enfocada en la
conectividad de red (WLAN, gateway, MQTT, plataforma) y no en la parte electrónica del nodo
—que ya validamos físicamente en el prototipo real del reto, con el HC-SR04, el BME280 y el
LDR conectados a un ESP32 de verdad— decidimos dejar los sensores solo representados en el
diagrama, sin forzar la conexión dentro de Packet Tracer.</p>
<h3>3. El MCU no avisa claramente si quedó conectado</h3>
<p>Al configurar el "IoT Server" del MCU con las credenciales del servidor, el botón simplemente
cambiaba de "Connect" a "Refresh", sin ningún mensaje que confirmara que sí había quedado
conectado.</p>
<p>Lo verificamos por otro lado: revisando la tabla de usuarios registrados en
<code>Server0 → Services → IoT</code>, y entrando al panel web del servidor
(<code>http://192.168.1.30/home.html</code>), donde, ya logueados con la cuenta registrada, los 3 nodos
aparecían listados con el indicador en verde.</p>
<h3>4. Pensamos que MQTT no se podía implementar de verdad</h3>
<p>Al principio dimos por hecho que el único mecanismo de IoT disponible en Packet Tracer era
ese servicio de registro genérico del MCU —sin tópicos ni mensajes reales, solo autenticación.</p>
<p>Buscando un poco más encontramos que el simulador sí soporta MQTT desde la versión 7.1, pero
hay que instalarlo aparte como aplicación (MQTT Broker y MQTT Client) en los dispositivos que
tienen escritorio. Una vez lo instalamos y lo configuramos como se explica arriba, terminamos
con una implementación de MQTT 3.1.1 real, con tópicos, publicaciones y suscripciones
funcionando de verdad — bastante más sólido que la idea conceptual que teníamos al principio.</p>
<h3>5. Las conexiones MQTT no sobreviven un reinicio</h3>
<p>Nos dimos cuenta de que si Packet Tracer se cierra o el computador se suspende, las sesiones
activas de MQTT (el Connect y el Subscribe) se pierden, aunque las aplicaciones sigan
instaladas y el archivo <code>.pkt</code> guarde bien toda la topología.</p>
<p>Entendimos que es un comportamiento normal del simulador (la sesión de una app no se guarda
igual que la configuración de red), así que lo tomamos como parte del procedimiento: antes de
grabar el video o hacer cualquier demo en vivo, hay que reconectar el broker, el publicador y
el suscriptor.</p>
<hr>
<h2>Referencias</h2>
<p>[1] Cisco, "What Is MQTT?" Cisco. [En línea]. Disponible:
https://www.cisco.com/site/us/en/learn/topics/networking/what-is-message-queuing-telemetry-transport-mqtt.html</p>
<p>[2] HiveMQ, "MQTT Client, MQTT Broker, and MQTT Server Connection Establishment Explained —
MQTT Essentials: Part 3," HiveMQ. [En línea]. Disponible:
https://www.hivemq.com/blog/mqtt-essentials-part-3-client-broker-connection-establishment/</p>
<p>[3] Packet Tracer Network, "MQTT protocol support in Cisco Packet Tracer." [En línea].
Disponible: https://www.packettracernetwork.com/internet-of-things/mqtt-protocol.html</p>
<p>[4] A. S., "How to set up an MQTT Broker and Clients in Cisco Packet Tracer," Medium, ene.
2021. [En línea]. Disponible:
https://anna-s.medium.com/how-to-set-up-an-mqtt-broker-and-clients-in-cisco-packet-tracer-4f63c9e3661b</p>
<hr>
<h2>Sobre el uso de IA</h2>
<p>El diseño de la red —qué tipo de red usar, cómo armar el ecosistema, las decisiones sobre
MQTT y la resolución de los problemas que fuimos encontrando— lo definimos nosotros como
equipo. Usamos Claude (Anthropic) como apoyo para resolver dudas técnicas puntuales de
configuración en Packet Tracer durante el proceso de prueba y error. La imagen del diagrama se
generó con ayuda de ChatGPT (OpenAI), a partir de una especificación bien detallada que
escribimos nosotros con el contenido exacto que debía aparecer. Todas las capturas de pantalla
y la evidencia de validación (ping, logs de MQTT, tablas del broker) son de pruebas reales que
hicimos en nuestra propia simulación.</p></body></html><!--EndFragment-->
</body>
</html># Actividad de Refuerzo 2.3 — Conectividad en IoT

**Equipo 5** · IoT · 2026-2 · Universidad de La Sabana
**Docente:** Andrés Felipe Beltrán Pulido

En esta página documentamos cómo diseñamos y validamos el componente de conectividad de 
nuestro sistema de monitoreo de riesgo hídrico. A diferencia del prototipo del reto principal, 
aquí sí usamos MQTT, un gateway y una plataforma IoT en la nube. La idea es pensar el sistema 
ya no como un solo nodo, sino como una red de varios nodos de monitoreo repartidos en distintos 
puntos críticos de la Sabana Centro, todos reportando a un mismo lugar.

## Índice

1. [[Descripción del diseño](https://claude.ai/chat/18eac082-6740-4be2-aba1-7d56ecd7471e#descripci%C3%B3n-del-dise%C3%B1o)](#descripción-del-diseño)
2. [[Proceso de validación en Cisco Packet Tracer](https://claude.ai/chat/18eac082-6740-4be2-aba1-7d56ecd7471e#proceso-de-validaci%C3%B3n-en-cisco-packet-tracer)](#proceso-de-validación-en-cisco-packet-tracer)
3. [[Retos que tuvimos y cómo los resolvimos](https://claude.ai/chat/18eac082-6740-4be2-aba1-7d56ecd7471e#retos-que-tuvimos-y-c%C3%B3mo-los-resolvimos)](#retos-que-tuvimos-y-cómo-los-resolvimos)
4. [[Referencias](https://claude.ai/chat/18eac082-6740-4be2-aba1-7d56ecd7471e#referencias)](#referencias)

---

## Descripción del diseño

### De dónde parte esto

El sistema del Challenge mide nivel de agua, temperatura, humedad y radiación solar en un 
punto de almacenamiento. Para esta actividad lo pensamos replicado: varios nodos iguales, cada 
uno en un punto crítico distinto de la región, todos enviando su información a una plataforma 
central en la nube. Esto nos obligó a pensar la parte de red que en el Challenge no tocamos, 
porque ahí todo corría local, sin salir a internet.

### Qué tipo de red usamos

Dividimos la conectividad en dos tramos:

- **De los nodos al gateway:** Wi-Fi (WLAN). El ESP32 que ya usamos en el Challenge trae 
  Wi-Fi integrado, así que no tenía sentido meter una tecnología como LoRa (LPWAN) para un 
  escenario donde los nodos están relativamente cerca y dentro de la cobertura de la red local 
  que daría la alcaldía.
- **Del gateway a la plataforma:** por internet, a través de un SBC (pensamos en algo tipo 
  Raspberry Pi) que recibe los datos de los nodos y los reenvía hacia afuera.

### Cómo queda armado el ecosistema completo

| Componente | Qué hace | Cómo lo implementamos |
|---|---|---|
| 3 nodos MCU (ESP32) | Miden nivel, temperatura, humedad y radiación solar | WLAN con SSID `SabanaCentro` |
| Access Point | Recibe la conexión Wi-Fi de los 3 nodos | Cableado al switch |
| SBC0 (Gateway) | Reúne los datos y corre el broker MQTT | App MQTT Broker (Cisco Networking Academy, v1.3), MQTT 3.1.1, IP `192.168.1.20` |
| Switch local | Une AP, Gateway, Servidor y PC en una sola salida | — |
| Nube / Internet | Representa la salida hacia la plataforma | Cloud-PT |
| Server0 | Cliente MQTT, hace de publicador (junta los datos de los 3 nodos y los publica) | App MQTT Client v1.3 |
| PC0 | Cliente MQTT, hace de suscriptor / dashboard (alcaldía o comunidad) | App MQTT Client v1.3 |

### Por qué MQTT

Escogimos MQTT porque es un protocolo liviano en cuanto a payload, algo que nos importa si 
pensamos en nodos que en algún momento van a depender de batería en campo. También porque el 
esquema publicador/suscriptor separa a los nodos del lado que consume los datos: el nodo no 
tiene que saber quién está mirando su información, solo publica.

Cómo lo montamos:

- **Publicador:** `Server0`, que junta lo que llega de los 3 nodos y lo publica por tópico.
- **Broker:** `SBC0`, con autenticación de usuario y contraseña.
- **Suscriptor:** `PC0`, que hace las veces del tablero de la alcaldía/comunidad.
- **Tópicos**, uno por punto de monitoreo y variable, por ejemplo:
  - `sabanacentro/tanque_chia/nivel`
  - `sabanacentro/tanque_cajica/nivel`
  - `sabanacentro/reservorio_zpq/temperatura`

### Diagrama del ecosistema

![Diagrama del ecosistema IoT](https://github.com/user-attachments/assets/f6054996-a51a-48dd-a5bf-c3f1e6f0899f)

*El contenido del diagrama (qué componentes van, qué rol cumple cada uno, los tópicos y el 
flujo de datos) lo definimos nosotros a partir de lo que ya teníamos validado en Packet 
Tracer. Para la parte visual usamos ChatGPT, dándole una especificación bien detallada de qué 
queríamos que apareciera exactamente.*

---

## Proceso de validación en Cisco Packet Tracer

### La topología

Armamos todo en modo Logical: los 3 MCU conectados por Wi-Fi al Access Point (SSID 
`SabanaCentro`), y este junto con el Gateway (SBC0), el Server y el PC conectados a un switch 
local que sale hacia una nube (representando internet).

**Direccionamiento** (todo en `192.168.1.0/24`):

| Dispositivo | IP |
|---|---|
| MCU0 — Nodo 1, Tanque Chía | 192.168.1.10 |
| MCU1 — Nodo 2, Tanque Cajicá | 192.168.1.11 |
| MCU2 — Nodo 3, Reservorio Zipaquirá | 192.168.1.12 |
| SBC0 — Gateway / Broker MQTT | 192.168.1.20 |
| Server0 — Cliente MQTT (publicador) | 192.168.1.30 |
| PC0 — Cliente MQTT (suscriptor) | 192.168.1.31 |

### Que la red conecte de verdad

Antes de meternos con MQTT, probamos que la red funcionara con `ping` desde distintos puntos 
hacia los 3 nodos. En los 4 casos dio 0% de pérdida, con tiempos entre 8 ms y 43 ms.

### MQTT funcionando de verdad, no solo en el papel

Al principio pensamos que lo único disponible en Packet Tracer para IoT era un servicio de 
registro genérico (el "IoT Server" que trae el MCU por defecto), sin tópicos reales ni nada 
que se pareciera a publish/subscribe. Investigando encontramos que el simulador sí trae MQTT 
de verdad, solo que hay que instalarlo como aplicación: **MQTT Broker** y **MQTT Client** 
(ambas de Cisco Networking Academy, v1.3), disponibles desde el "User Apps Manager" en la 
pestaña Desktop de los dispositivos que tienen sistema operativo (SBC, Server, PC — los MCU no, 
porque no traen escritorio).

Con eso instalado, hicimos esta secuencia:

1. `Server0` se conecta al broker en `192.168.1.20`. El Event Log confirma el protocolo 
   MQTT 3.1.1 y responde `CONNACK` con `returnCode: 0`.
2. `PC0` se conecta al broker y se suscribe a `sabanacentro/tanque_chia/nivel`. Confirma con 
   `SUBACK`, `returnCode: 0`.
3. `Server0` publica un mensaje de prueba a ese mismo tópico con el valor `76.68` (simulando 
   una lectura de nivel).
4. `PC0` recibe el mensaje en su bandeja de Messages — con esto queda demostrado el ciclo 
   completo: publica, pasa por el broker, y le llega al suscriptor.
5. Publicamos también a otros tópicos (`sabanacentro/tanque_cajica/nivel`, 
   `sabanacentro/reservorio_zpq/temperatura`, `sabanacentro/tanque_chia/riesgo`) para 
   comprobar que el broker enruta bien por tópico, y que `PC0` solo recibe lo que le 
   corresponde según lo que está suscrito.

**Lo que se ve en el panel del broker (SBC0):**

| Sección | Qué muestra |
|---|---|
| Clients | `Server0` y `PC0`, ambos conectados |
| Subscriptions | `sabanacentro/tanque_chia/nivel` → `PC0` |
| Event Log | Toda la secuencia: CONNECT, CONNACK, SUBSCRIBE, SUBACK, PUBLISH |

**Topología completa, ya validada:**

<img width="700" alt="Topología completa validada en Packet Tracer" src="https://github.com/user-attachments/assets/834a2fe4-a713-4bbe-9eb8-08cebcecd0d9" />

**Ping a los 3 nodos, sin pérdida de paquetes:**

<img width="350" alt="Ping exitoso a los 3 nodos" src="https://github.com/user-attachments/assets/7840817b-78dc-4429-9de0-1c7ceeed61e0" />

**Panel del broker — clientes, suscripciones y log completo:**

<img width="700" alt="Panel del MQTT Broker con Clients, Subscriptions y Event Log" src="https://github.com/user-attachments/assets/25ae360e-cd6b-467d-9b59-45739f70b1eb" />

**El mensaje llegando a PC0:**

<img width="600" alt="PC0 recibiendo el mensaje publicado vía MQTT" src="https://github.com/user-attachments/assets/d390266e-882f-48be-bd3a-0545129e44cd" />

---

## Retos que tuvimos y cómo los resolvimos

Nos parece más honesto documentar esto tal como pasó, en vez de mostrar solo el resultado 
final como si nos hubiera salido bien a la primera.

### 1. Nos quedamos sin puertos

Cuando intentamos conectar `SBC0` tanto al Access Point como a la nube, y después `Cloud0` a 
varios dispositivos a la vez, Packet Tracer tiraba el error *"The cable cannot be connected to 
that port"*. Resulta que el módulo de red que le instalamos al SBC (PT-IOT-NM-1CE) trae un 
solo puerto Ethernet, y la nube por defecto también trae solo uno disponible.

Lo resolvimos metiendo un **switch local (2960-24TT)** entre el Access Point, el Gateway, el 
Server y el PC, para que todos salieran por un único punto hacia la nube. De hecho termina 
siendo un diseño más parecido a como se haría en la vida real, no solo un parche.

### 2. No logramos cablear los sensores a los MCU

Intentamos conectar los sensores (Water Sensor, Temperature Sensor, Humidity Sensor, Photo 
Sensor) a los pines analógicos de los 3 MCU con "Custom Cable", pero nos seguía saliendo el 
mismo error de puerto sin importar qué orden de clics usáramos, si el dispositivo estaba 
prendido o apagado, o si probábamos con un MCU nuevo sin nada conectado antes.

No lo pudimos resolver dentro del simulador. Como esta actividad está enfocada en la 
conectividad de red (WLAN, gateway, MQTT, plataforma) y no en la parte electrónica del nodo 
—que ya validamos físicamente en el prototipo real del reto, con el HC-SR04, el BME280 y el 
LDR conectados a un ESP32 de verdad— decidimos dejar los sensores solo representados en el 
diagrama, sin forzar la conexión dentro de Packet Tracer.

### 3. El MCU no avisa claramente si quedó conectado

Al configurar el "IoT Server" del MCU con las credenciales del servidor, el botón simplemente 
cambiaba de "Connect" a "Refresh", sin ningún mensaje que confirmara que sí había quedado 
conectado.

Lo verificamos por otro lado: revisando la tabla de usuarios registrados en 
`Server0 → Services → IoT`, y entrando al panel web del servidor 
(`http://192.168.1.30/home.html`), donde, ya logueados con la cuenta registrada, los 3 nodos 
aparecían listados con el indicador en verde.

### 4. Pensamos que MQTT no se podía implementar de verdad

Al principio dimos por hecho que el único mecanismo de IoT disponible en Packet Tracer era 
ese servicio de registro genérico del MCU —sin tópicos ni mensajes reales, solo autenticación. 

Buscando un poco más encontramos que el simulador sí soporta MQTT desde la versión 7.1, pero 
hay que instalarlo aparte como aplicación (MQTT Broker y MQTT Client) en los dispositivos que 
tienen escritorio. Una vez lo instalamos y lo configuramos como se explica arriba, terminamos 
con una implementación de MQTT 3.1.1 real, con tópicos, publicaciones y suscripciones 
funcionando de verdad — bastante más sólido que la idea conceptual que teníamos al principio.

### 5. Las conexiones MQTT no sobreviven un reinicio

Nos dimos cuenta de que si Packet Tracer se cierra o el computador se suspende, las sesiones 
activas de MQTT (el Connect y el Subscribe) se pierden, aunque las aplicaciones sigan 
instaladas y el archivo `.pkt` guarde bien toda la topología.

Entendimos que es un comportamiento normal del simulador (la sesión de una app no se guarda 
igual que la configuración de red), así que lo tomamos como parte del procedimiento: antes de 
grabar el video o hacer cualquier demo en vivo, hay que reconectar el broker, el publicador y 
el suscriptor.

---

## Referencias

[1] Cisco, "What Is MQTT?" Cisco. [En línea]. Disponible: 
https://www.cisco.com/site/us/en/learn/topics/networking/what-is-message-queuing-telemetry-transport-mqtt.html

[2] HiveMQ, "MQTT Client, MQTT Broker, and MQTT Server Connection Establishment Explained — 
MQTT Essentials: Part 3," HiveMQ. [En línea]. Disponible: 
https://www.hivemq.com/blog/mqtt-essentials-part-3-client-broker-connection-establishment/

[3] Packet Tracer Network, "MQTT protocol support in Cisco Packet Tracer." [En línea]. 
Disponible: https://www.packettracernetwork.com/internet-of-things/mqtt-protocol.html

[4] A. S., "How to set up an MQTT Broker and Clients in Cisco Packet Tracer," Medium, ene. 
2021. [En línea]. Disponible: 
https://anna-s.medium.com/how-to-set-up-an-mqtt-broker-and-clients-in-cisco-packet-tracer-4f63c9e3661b

---

## Sobre el uso de IA

El diseño de la red —qué tipo de red usar, cómo armar el ecosistema, las decisiones sobre 
MQTT y la resolución de los problemas que fuimos encontrando— lo definimos nosotros como 
equipo. Usamos Claude (Anthropic) como apoyo para resolver dudas técnicas puntuales de 
configuración en Packet Tracer durante el proceso de prueba y error. La imagen del diagrama se 
generó con ayuda de ChatGPT (OpenAI), a partir de una especificación bien detallada que 
escribimos nosotros con el contenido exacto que debía aparecer. Todas las capturas de pantalla 
y la evidencia de validación (ping, logs de MQTT, tablas del broker) son de pruebas reales que 
hicimos en nuestra propia simulación.