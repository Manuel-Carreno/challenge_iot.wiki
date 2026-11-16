# 5. Conclusiones, retos, trabajo futuro y referencias

## 5.1 Conclusiones

### Challenge #3
- Se integró un ecosistema IoT completo que cumple la cadena exigida: adquisición en el ESP32 → MQTT → gateway en Raspberry Pi → almacenamiento y procesamiento local en SQLite → MQTT/TLS → plataforma en la nube (Ubidots) → notificación a las autoridades. Cada eslabón quedó evidenciado en el banco de pruebas (sección 3.10).
- La arquitectura es **local primero**: la alarma física, la OLED y el tablero local funcionan sin internet, y el gateway guarda todo en SQLite y reenvía lo pendiente al reconectarse, con la hora original. Esto es coherente con el contexto rural del reto, donde la conectividad no está garantizada.
- Separar la **alerta inmediata** (fusión en el ESP32, reenvío por evento y correos de Ubidots) de la **recomendación de la IA** (cada 15 min) permite reaccionar en segundos sin gastar la cuota de la API. La IA aporta contexto y tendencia, no reemplaza la alarma.
- Usar los **datos reales recolectados por el propio prototipo** como línea base de la IA (743 lecturas) hace que la detección de anomalías compare contra el comportamiento real del sitio, no contra valores supuestos.
- El diseño del módulo de IA prioriza la **confiabilidad**: si Gemini falla o "inventa" cifras, se usa una plantilla con los números calculados por la estadística, y `horas_a_critico` solo se estima cuando hay evidencia suficiente de descenso.
- Las decisiones de diseño respondieron a restricciones reales y no solo técnicas: dos dispositivos en Ubidots y envío cada 5 min por los límites del plan gratuito STEM, ACL de mínimo privilegio en Mosquitto y credenciales fuera del código del gateway.

### Challenge #1 y #2

- Es posible implementar un sistema de alerta temprana de riesgo hídrico con notificación local (LEDs, buzzer, OLED) y un tablero de control web embebido dentro de la misma WLAN del sitio, sin depender de infraestructura de red externa ni de MQTT, cumpliendo las restricciones técnicas de Challenge #2.
- Incorporar la evapotranspiración potencial (ET₀) mediante el modelo de Turc permitió aprovechar variables ya medidas (temperatura, humedad) sin requerir sensores adicionales (piranómetro, anemómetro), respondiendo directamente a la retroalimentación recibida en Challenge #1.
- Migrar la medición de un `loop()` secuencial a una arquitectura de dos tareas de FreeRTOS en los dos núcleos del ESP32 permitió cumplir el requisito técnico de medición en hilo separado, y además demostró en las pruebas de robustez que la actividad de red no interfiere con la frecuencia de muestreo de los sensores.
- El banco de pruebas confirmó experimentalmente una limitación que ya se había anticipado por escrito en la autoevaluación de Challenge #1 (el falso 100% del HC-SR04 ante fallo de sensor), y además reveló una nueva (el BME280 desconectado produce valores físicamente imposibles sin ser detectado) — ambos hallazgos quedan documentados como trabajo futuro concreto.
- Anclar los umbrales climáticos y el modelo de ET₀ a fuentes técnicas trazables (IDEAM, OGA-UNAL, FAO 56, Turc 1961) permite justificar el diseño con evidencia ante el jurado, en vez de constantes arbitrarias.

## 5.2 Retos durante el desarrollo

### Challenge #3
- **IP cambiante del broker.** El hotspot asignaba una IP distinta a la Raspberry en cada conexión. Se resolvió con mDNS (`gateway-hidrico.local`) y una IP de respaldo, resolviendo la dirección en cada reconexión.
- **Límites del plan STEM de Ubidots.** Máximo 10 variables por dispositivo y un volumen diario limitado. Se resolvió con dos dispositivos (`nodo01` y `nodo01-ctrl`) y un reenvío cada 5 min más envíos inmediatos por evento.
- **Concurrencia en dos dispositivos.** En el ESP32, las tareas de medición, red, MQTT y registro comparten datos con mutex, y todas las llamadas a `PubSubClient` quedan en una sola tarea. En el gateway, dos hilos con conexiones SQLite separadas y la base en modo WAL.
- **Hora de los datos.** Las filas sin NTP del CSV se reconstruyeron a partir de un ancla del mismo arranque, y cada envío a Ubidots lleva la hora original de la lectura.
- **Datos de Excel.** El CSV pasó por Excel (separador `;`, BOM y posible coma decimal). El importador detecta y corrige estos casos.
- **Evitar que la IA invente cifras.** Se agregaron dos chequeos automáticos a la respuesta de Gemini: que cada cifra exista en los datos (`chequear_numeros`) y que no afirme un descenso que la estadística no detectó (`chequear_coherencia`). Si alguno falla, se usa una plantilla de respaldo.

### Challenge #1 y #2

- Elegir un modelo de evapotranspiración que usara variables ya medidas por el prototipo, sin agregar sensores nuevos ni una complejidad de implementación inmanejable en el tiempo disponible — resuelto con el modelo de Turc, que incorpora humedad además de temperatura sin requerir viento.
- Migrar la arquitectura del firmware de un `loop()` simple a dos tareas de FreeRTOS sincronizadas por mutex, sin introducir condiciones de carrera sobre los datos compartidos con el servidor web.
- Conseguir un instrumento de referencia de humedad (higrómetro) para poder calibrar esa variable, que en Challenge #1 se había dejado como limitación por falta del instrumento.
- Diseñar pruebas de emulación acelerada que forzaran condiciones extremas en minutos en vez de horas, sin perder de vista que algunos resultados (como la sobreestimación del ET₀) son artefactos del método de prueba y no fallas del sistema.
- Coordinar el banco de pruebas entre los horarios disponibles del equipo y el acceso al prototipo físico, terminado en distintas sesiones.

## 5.3 Trabajo futuro

### Challenge #3
- Cifrar también el tramo ESP32 → Mosquitto (MQTT sobre TLS en el puerto 8883) y sacar las credenciales del `.ino` a un `secrets.h` excluido de Git.
- Excluir de la fusión local las variables con falla de sensor y reemplazar el `while (1)` del arranque por un modo degradado (ver [Autoevaluación](04‐Autoevaluacion)).
- Filtrar lecturas atípicas antes de calcular la tasa de descenso, o usar una regresión robusta.
- Validar `horas_a_critico` con un descenso gradual real de varias horas y ampliar la línea base con recolecciones de 24 h y en distintas épocas del año.
- Soportar varios nodos por gateway y migrar a un plan de Ubidots (o a una plataforma propia) que permita el despliegue en varios municipios.
- Disparar una consulta extra a la IA cuando cambie el estado, además de la periódica de 15 min, para reducir el desfase observado en la demostración.

### Challenge #1 y #2

- Corregir el manejo de fallos del HC-SR04 y del BME280 para que activen un estado de error explícito ante lecturas fuera de rango físico, en vez de propagar valores inválidos al algoritmo de fusión (ver [Autoevaluación](04‐Autoevaluacion)).
- Incorporar un módulo RTC para trackear Tmax/Tmin sobre ciclos reales de 24 horas, sin depender de una ventana de software.
- Medir el consumo energético real con instrumentación adecuada y validar la autonomía estimada.
- Calibrar `ET0_ALERTA` y `ET0_CRITICO` con datos de referencia externos (por ejemplo, un calculador de ET₀ del IDEAM) en vez de un punto de partida estimado.
- Evaluar la migración a un modelo de evapotranspiración más completo (Penman-Monteith) si en el futuro se dispone de un anemómetro.
- Guardar un registro histórico persistente de los datos medidos (actualmente el histórico del tablero es un buffer circular de tamaño fijo, no persistente entre reinicios).

## 5.4 Referencias

[1] Infobae, "¿Cuál es la temperatura promedio en Bogotá?," Infobae Colombia, jul. 09, 2026. [En línea]. Disponible: https://www.infobae.com/colombia/2026/07/09/cual-es-la-temperatura-promedio-en-bogota/

[2] Oficina de Gestión Ambiental (OGA), Universidad Nacional de Colombia, sede Bogotá, "Humedad Relativa." [En línea]. Disponible: https://ogabogota.unal.edu.co/humedad-relativa/

[3] Energía Solar Colombia, "Tablas de radiación solar en Colombia," con datos base del Atlas de Radiación Solar UPME/IDEAM (2005) y series TerraClimate (1980–2020) de la UPME. [En línea]. Disponible: https://energiasolarcolombia.com/radiacion-solar/tablas-de-radiacion-solar-en-colombia/

[4] Instituto de Hidrología, Meteorología y Estudios Ambientales (IDEAM), "Hoja metodológica del Índice de Uso del Agua (IUA), versión 1.3," 2023. [En línea]. Disponible: https://bart.ideam.gov.co/indiecosistemas/ind/agua/hm/HM_IUA.pdf

[5] Caracol Radio, "Fenómeno del Niño: los municipios en Cundinamarca con mayor riesgo de desabastecimiento de agua." [En línea]. Disponible: https://caracol.com.co/2026/06/16/fenomeno-del-nino-los-municipios-en-cundinamarca-con-mayor-riesgo-de-desabastecimiento-de-agua/

[6] Enunciado Challenge #1, IoT 262, Universidad de La Sabana, 2026-2.

[7] Enunciado Challenge #2, IoT 262, Universidad de La Sabana, 2026-2.

[8] G. H. Hargreaves and Z. A. Samani, "Reference Crop Evapotranspiration from Temperature," Applied Engineering in Agriculture, vol. 1, no. 2, pp. 96–99, 1985.

[9] R. G. Allen, L. S. Pereira, D. Raes, and M. Smith, "Crop Evapotranspiration: Guidelines for Computing Crop Water Requirements," FAO Irrigation and Drainage Paper 56, FAO, Rome, 1998.

[10] L. Turc, "Evaluation des besoins en eau d'irrigation, évapotranspiration potentielle," Annales Agronomiques, vol. 12, pp. 13–49, 1961.

[11] C.-Y. Xu and V. P. Singh, "Evaluation and generalization of radiation-based methods for calculating evaporation," Hydrological Processes, vol. 14, no. 2, pp. 339–349, 2000.

[12] OASIS, "MQTT Version 3.1.1," OASIS Standard, 2014. [En línea]. Disponible: https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/mqtt-v3.1.1.html

[13] Eclipse Foundation, "Eclipse Mosquitto: mosquitto.conf man page." [En línea]. Disponible: https://mosquitto.org/man/mosquitto-conf-5.html

[14] Eclipse Foundation, "Eclipse Paho MQTT Python Client (paho-mqtt)." [En línea]. Disponible: https://pypi.org/project/paho-mqtt/

[15] Ubidots, "Ubidots Developer Documentation: MQTT API." [En línea]. Disponible: https://docs.ubidots.com/

[16] Google, "Gemini API documentation." [En línea]. Disponible: https://ai.google.dev/gemini-api/docs

[17] SQLite, "Write-Ahead Logging." [En línea]. Disponible: https://www.sqlite.org/wal.html

[18] S. Cheshire and M. Krochmal, "Multicast DNS," RFC 6762, IETF, 2013. [En línea]. Disponible: https://www.rfc-editor.org/rfc/rfc6762

[19] T. Bray, Ed., "The JavaScript Object Notation (JSON) Data Interchange Format," RFC 8259, IETF, 2017. [En línea]. Disponible: https://www.rfc-editor.org/rfc/rfc8259

[20] N. O'Leary, "PubSubClient: A client library for MQTT messaging (Arduino)." [En línea]. Disponible: https://github.com/knolleary/pubsubclient

[21] Enunciado Challenge #3, IoT 262, Universidad de La Sabana, 2026-2.

[22] B. Iglewicz and D. C. Hoaglin, *How to Detect and Handle Outliers*, ASQC Quality Press, Milwaukee, 1993.

[23] P. K. Sen, "Estimates of the regression coefficient based on Kendall's tau," Journal of the American Statistical Association, vol. 63, no. 324, pp. 1379–1389, 1968.
