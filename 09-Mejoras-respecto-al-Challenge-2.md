# 9. Mejoras respecto al Challenge #2

## Resumen de cambios

| Aspecto | Challenge #2 | Challenge #3 |
|---|---|---|
| Alcance de la notificación | Local: alarma física y tablero web dentro de la WLAN | Local **y global**: además, tablero en Ubidots accesible desde cualquier parte de Colombia y correos automáticos |
| Comunicación | HTTP local (sin MQTT, como exigía el reto) | **MQTT** ESP32 ↔ Mosquitto ↔ gateway, y MQTT/TLS gateway ↔ Ubidots |
| Gateway | No existía | **Raspberry Pi 5** con Mosquitto y `gateway.py` como servicio systemd |
| Almacenamiento | Buffer circular de 20 muestras en RAM (se perdía al reiniciar) | **SQLite** persistente en el gateway y **CSV en la flash** del ESP32 (LittleFS) para la recolección |
| Procesamiento | Fusión de riesgo en el ESP32 | Además: **validación** del JSON, detección de mensajes perdidos y **tasa de descenso del nivel** (%/h, regresión de 30 min) en el gateway |
| Inteligencia | No había | **Módulo de IA**: anomalías contra la línea base real, horas a nivel crítico y recomendación redactada por Gemini |
| Silenciar la alarma | Solo desde el tablero local | Tablero local **o** interruptor remoto en Ubidots (MQTT QoS 1). Se reactiva sola ante un episodio nuevo |
| Manejo de fallas de sensor | No se detectaban (falso 100 % del HC-SR04, valores imposibles del BME280) | Se detectan (`fallo_hcsr04`, `fallo_bme280`), se envía `null` en vez de un valor falso y hay un correo de falla y de recuperación |
| Hora de los datos | `millis()` | **NTP** (UTC) en el ESP32 y hora original de cada lectura conservada hasta Ubidots |
| Tareas del firmware | `tareaMedicion` (core 1) y `tareaRed` (core 0) | Además `tareaMQTT` y `tareaRegistro` (core 0). Todas las llamadas MQTT quedan en una sola tarea |
| Búsqueda del servidor | No aplicaba | mDNS (`gateway-hidrico.local`) con IP de respaldo |
| Tanque de maqueta | 20 cm | 40 cm (`ALTURA_TANQUE_CM = 40.0`) |
| Seguridad | Autenticación básica en el tablero local | Además: broker sin acceso anónimo y con ACL por usuario, TLS hacia Ubidots y token y claves del gateway fuera del código |

## Respuesta a limitaciones señaladas en el Challenge #2

- **"El sistema no valida rangos físicos de las lecturas."** El ESP32 marca las fallas de sensor, y el gateway rechaza cualquier valor fuera del rango físico del sensor (por ejemplo, temperatura fuera de −40…85 °C o presión fuera de 300…1100 hPa) antes de guardarlo. *Queda pendiente excluir las variables con falla de la fusión local; ver [Autoevaluación 4.4](04‐Autoevaluacion).*
- **"El histórico del tablero no es persistente."** Ahora todo queda en SQLite y además en el CSV de la flash del ESP32.
- **"Umbrales basados solo en referencias externas."** Se recolectaron **743 lecturas reales** del prototipo (unas 6,2 h en 4 días distintos), que la IA usa como línea base por hora del día.

## Cómo se integró cada mejora

1. **Firmware** (`firmware_challenge3.ino`): nueva `tareaMQTT` con `PubSubClient` + `ArduinoJson`, *Last Will* `offline` retenido, suscripción a `cmd/silenciar` con QoS 1, mDNS, NTP, `tareaRegistro` con LittleFS (ya desactivada con `REGISTRO_FLASH_ACTIVO 0` porque la recolección terminó el 9 de noviembre) y banderas de falla de sensor.
2. **Gateway** (`gateway.py`): validación, SQLite, tasa de descenso, reenvío a Ubidots (periódico, por evento y con reintento) y relevo de la IA y del comando de silenciar.
3. **Importador** (`importar_csv.py`): carga de la recolección real con reconstrucción de hora y sin duplicados.
4. **Infraestructura**: Mosquitto con usuarios y ACL, servicio systemd y archivo de entorno con permisos 600.
5. **Nube**: dispositivos, dashboard, eventos de correo e interruptor en Ubidots.
6. **IA** (`ia_modulo.py` y `comun.py`): ver [página 10](10-Modulo-de-Inteligencia-Artificial).

Todo el código está en [Anexos](06‐Anexos).
