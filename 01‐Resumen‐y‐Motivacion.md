# 1. Resumen general, motivación, justificación y estructura

## 1.1 Resumen
Este proyecto presenta el diseño, la simulación y el prototipado de un sistema IoT de bajo costo para monitorear el riesgo de desabastecimiento hídrico en puntos de almacenamiento de agua (tanques, aljibes, reservorios comunitarios) de la región Sabana Centro de Cundinamarca.

El sistema fusiona cinco señales en un puntaje de riesgo ponderado: nivel de agua, temperatura, humedad relativa, presencia de luz (como proxy de la radiación solar) y evapotranspiración potencial (ET₀, estimada con el modelo de Turc). Con ese puntaje clasifica el estado del punto en **NORMAL, ALERTA o CRÍTICO**. El proyecto se construyó en tres etapas:

| Etapa | Qué se agregó |
|---|---|
| **Challenge #1** | Nodo ESP32 autónomo con alerta *in situ* (LED + buzzer + OLED), sin depender de ninguna red |
| **Challenge #2** | Evapotranspiración potencial (Turc), medición en un hilo separado (FreeRTOS) y tablero web embebido en el ESP32, con acceso restringido dentro de la WLAN del sitio |
| **Challenge #3** | Ecosistema IoT completo: el ESP32 publica por **MQTT** a un **Gateway en Raspberry Pi 5** (Mosquitto + SQLite), que procesa los datos (validación y tasa de descenso del nivel) y los reenvía por MQTT/TLS a **Ubidots** (tablero global con acceso restringido y notificaciones por correo). Un **módulo de IA** (estadística + Google Gemini) genera recomendaciones y estima las horas que faltan para llegar a nivel crítico. La alarma física se puede silenciar de forma remota desde Ubidots |

## 1.2 Motivación
La confirmación del fenómeno de El Niño en 2026 y las alertas del IDEAM y la CAR sobre 20 municipios de Cundinamarca en riesgo extremo de desabastecimiento hídrico muestran que se necesitan herramientas de monitoreo comunitario económicas y fáciles de desplegar, que complementen a las redes institucionales [1]–[3].

## 1.3 Justificación
- **Local primero.** La decisión de racionamiento muchas veces se toma en el sitio, y en zonas rurales la conectividad puede fallar. Por eso el nodo sigue alertando de forma autónoma (LED, buzzer, OLED y tablero web local) aunque se caiga internet. El gateway, además, guarda todo en SQLite y reenvía a la nube lo pendiente cuando vuelve la conexión.
- **Global cuando hay red.** Las autoridades necesitan ver varios puntos y recibir avisos desde cualquier lugar de Colombia. Ubidots ofrece el tablero global y las notificaciones por correo sin tener que mantener un servidor propio.
- **Riesgo graduado.** En lugar de un umbral binario ("hay agua" / "no hay agua"), el sistema clasifica el riesgo en tres niveles. El enfoque es conceptualmente similar al Índice de Uso del Agua (IUA) del IDEAM, que gradúa la presión sobre el recurso en varias categorías [4].
- **IA para decidir, no solo para medir.** El módulo de IA compara las lecturas con la línea base real recolectada por el prototipo, detecta anomalías, estima en cuánto tiempo se llegaría a nivel crítico y redacta una recomendación en lenguaje claro para las autoridades.

## 1.4 Estructura de la documentación
1. Resumen, motivación, justificación y estructura (esta página)
2. Solución propuesta: restricciones, arquitectura, criterios de diseño, UML, esquemático, estándares y modelo de negocio
3. Configuración experimental, banco de pruebas, resultados y análisis
4. Autoevaluación del protocolo de pruebas
5. Conclusiones, retos, trabajo futuro y referencias
6. Anexos: código fuente completamente documentado y video
7. Uso de herramientas de IA
8. Mejoras respecto al Challenge #1
9. Mejoras respecto al Challenge #2
10. Módulo de Inteligencia Artificial

---
**Referencias citadas en esta página:** ver [página 5: Referencias](05‐Conclusiones‐y‐Referencias).
