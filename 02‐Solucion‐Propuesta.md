# 2. Solución propuesta

## 2.0 Nota sobre el hardware simulado: BME280 → DHT22 + BMP180

El diseño original contemplaba un **BME280** (temperatura + humedad + presión en un solo sensor). Sin embargo, **el BME280 no está disponible como componente en la librería de Wokwi**, por lo que en la simulación se sustituyó por la combinación de dos sensores equivalentes:

- **DHT22** (pin GPIO 15): temperatura + humedad relativa (reemplaza la función principal del BME280 para efectos del cálculo de riesgo).
- **BMP180** (I2C): temperatura + presión atmosférica. En el código, `bmp.readTemperature()` se calcula pero **no se usa** en la lógica de riesgo; la presión sí se reporta por Serial y OLED como dato informativo.

**Esta sustitución no cambia la lógica de fusión de señales**; solo cambia de dónde vienen las lecturas. El montaje físico final, tanto en Challenge #1 como en Challenge #2, usa el **BME280** real, que cumple con todas las funcionalidades necesarias.

## 2.1 Restricciones de diseño identificadas

| Tipo | Restricción |
|---|---|
| Técnica (Challenge #1 y #2) | No se permitía usar dispositivos como la Raspberry Pi, por eso todo el procesamiento estaba en el ESP32. **En Challenge #3 esta restricción cambia:** el enunciado exige una Raspberry Pi como gateway IoT (ver fila siguiente). |
| Técnica (Challenge #3) | Se debe usar un microcontrolador como dispositivo IoT y una **Raspberry Pi como gateway**. Se usó un ESP32 DevKit (nodo01) y una **Raspberry Pi 5** con Raspberry Pi OS, que ejecuta Mosquitto 2.0.21 y el servicio `gateway.py`. |
| Técnica (Challenge #3) | Toda la comunicación ESP32 ↔ gateway y gateway ↔ plataforma IoT debe ser **MQTT**. ESP32 → Mosquitto local (puerto 1883, con usuario y clave) y gateway → Ubidots (MQTT sobre TLS, puerto 8883). |
| Técnica (Challenge #3) | Los datos deben **almacenarse localmente antes de enviarse a la nube**. Cada lectura se valida y se guarda en SQLite (`lecturas.db`) antes de reenviarse. Si no hay internet, queda marcada como pendiente (`enviado_nube = 0`). |
| Técnica (Challenge #3) | El sistema debe integrar un **módulo de IA** para predicción, anomalías o recomendación. Se combinó un análisis estadístico sobre la línea base real con Google Gemini (`gemini-3.5-flash-lite`) para redactar la recomendación (ver [página 10](10-Modulo-de-Inteligencia-Artificial)). |
| Económica (Challenge #3) | Se usó el **plan gratuito STEM de Ubidots**, que limita las variables por dispositivo (máx. 10) y el volumen de datos diario. Por eso se crearon dos dispositivos (`nodo01` y `nodo01-ctrl`) y el gateway envía una lectura cada 5 min (más un envío inmediato si cambia el estado o falla un sensor), en lugar de una cada 10 s. La IA se consulta cada 15 min para no gastar la cuota de la API. |
| Seguridad (Challenge #3) | El acceso a los tableros local y global debe estar restringido. Tablero local con autenticación básica. Mosquitto sin acceso anónimo, con usuarios y ACL por tópico. Ubidots con cuentas de usuario y token guardado solo en `/etc/gateway-hidrico.env` (permisos 600, fuera de Git). |
| Técnica (Challenge #2) | La medición debe ejecutarse desde una ISR o un hilo distinto al hilo principal. Se implementó mediante dos tareas de FreeRTOS ejecutadas en los dos núcleos del ESP32 (`tareaMedicion` en el Core 1, `tareaRed` en el Core 0), sincronizadas mediante un mutex sobre la estructura de datos compartida. |
| Técnica (Challenge #2) | El tablero de control debe alojarse en un servidor web embebido dentro del microcontrolador, restringido a la WLAN del sitio, sin usar MQTT. Se implementó con `AsyncWebServer`, protegido con autenticación básica (usuario/clave), alcanzable únicamente por dispositivos conectados a la misma red Wi-Fi local. |
| Económica | Para la medición solar usualmente se usa un piranómetro, cuyo precio se salía del presupuesto del proyecto; se usó un LDR como proxy, y posteriormente (Challenge #2) un modelo matemático (Turc) para estimar la evapotranspiración sin necesitar ese sensor — ver [Mejoras respecto al Challenge #1](08-Mejoras-respecto-al-Challenge-1). |
| Espacio | El sistema debe caber junto a un tanque o reservorio pequeño; la maqueta usa un recipiente reducido (`ALTURA_TANQUE_CM`), no el tanque real. |
| Escalabilidad | La lógica de fusión y los umbrales son constantes parametrizables, adaptables a tanques de distinto tamaño sin cambiar la lógica del código. |
| Disponibilidad de componentes | Únicamente para la simulación el BME280 no está disponible en Wokwi, entonces se sustituyó por DHT22 + BMP180 (ver 2.0), sin alterar la lógica de riesgo. Tampoco se cuenta con piranómetro ni anemómetro, lo cual condicionó directamente la elección del modelo de evapotranspiración (Turc, en vez de Penman-Monteith). |
| Temporal | Las variables medidas cambian en escalas de horas o días, no de milisegundos, por lo que el sistema se actualiza cada dos segundos tanto en el Serial como en el OLED y el tablero web. |
| Regulatoria/seguridad | Todo el montaje se mantuvo alejado del agua salvo en pruebas controladas puntuales; en la demo final se usa un contenedor pequeño. El acceso al tablero de control se protegió con autenticación para evitar accesos no autorizados dentro de la misma WLAN. |

## 2.2 Arquitectura propuesta

**Diagrama de bloques — Hardware**

```
┌─────────────┐
│  HC-SR04    │──┐
│ (nivel agua)│  │
└─────────────┘  │      ┌───────────────┐      ┌───────────────┐
┌─────────────┐  ├─────▶│               │─────▶│  OLED SSD1306 │
│  BME280     │──┤      │     ESP32     │      │ (visualización)│
│(temp/hum/   │  │      │  (procesa,    │      └───────────────┘
│  presión)   │  │      │  fusiona y    │      ┌───────────────┐
└─────────────┘  │      │  sirve web)   │─────▶│ LED rojo/     │
┌─────────────┐  │      │               │      │ amarillo/verde│
│  LDR        │──┘      │               │      └───────────────┘
│ (analógico) │         └───┬───────┬───┘
└─────────────┘             │       │
                             ▼       ▼
                    ┌───────────┐ ┌─────────────────┐
                    │  Buzzer   │ │  WLAN (Wi-Fi)    │
                    │(tone/notone)│ │ → Tablero web   │
                    └───────────┘ │  (dispositivos   │
                                   │  autorizados)    │
                                   └─────────────────┘
```

**Diagrama de bloques — Software (arquitectura de dos tareas, FreeRTOS)**

```
┌──────────────────────────────┐   ┌──────────────────────────────┐
│  tareaMedicion (Core 1)      │   │  tareaRed (Core 0)            │
│                               │   │                                │
│  Lectura BME280 (temp/hum/   │   │  Conexión y reconexión WiFi    │
│  presión) + HC-SR04 (mediana │   │  Servidor web (AsyncWebServer):│
│  de 5 lecturas) + LDR        │   │   GET  /api/estado             │
│  (analogRead)                │   │   GET  /api/historial          │
│      ↓                       │   │   POST /api/silenciar          │
│  Tracking Tmax/Tmin (ventana)│   │   GET  /  (dashboard HTML)     │
│      ↓                       │   │  Autenticación básica en cada  │
│  Cálculo Ra → Rs → ET0 (Turc)│   │  ruta                          │
│      ↓                       │   └───────────────┬───────────────┘
│  Clasificación por variable  │                    │
│  → riesgoNivel/Temp/Hum/     │                    │
│    Luz/ET0                   │                    │
│      ↓                       │                    │
│  scoreFinal (fusión ponderada)│                   │
│      ↓                       │                    │
│  Estado NORMAL/ALERTA/CRITICO│                    │
│      ↓                       │                    │
│  LEDs + buzzer + OLED + log  │                    │
│  Serial + guarda en historial│                    │
└──────────────┬────────────────┘                   │
               │                                     │
               └──────────► datosCompartidos ◄───────┘
                          (protegido por mutex)
```

## 2.3 Desarrollo teórico modular — Criterios de diseño

### 2.3.1 Variables de entrada y su rol

El código implementado (ver [Anexos](06‐Anexos)) evalúa **5 variables**: nivel de agua, temperatura, humedad relativa, luz, y evapotranspiración potencial (ET₀), cada una con su propio sub-puntaje de riesgo discreto y su propio peso.

| Variable | Sensor / cálculo | Peso | Sub-puntaje posible | Justificación del peso |
|---|---|---|---|---|
| Nivel de agua | HC-SR04 (mediana de 5 lecturas) | **0.40** | 0, 1, 2 | Mayor peso: representa la disponibilidad física directa del recurso. |
| Humedad relativa | BME280 | **0.20** | 0, 1, 2 | Humedad muy por debajo de lo normal es indicador fuerte de sequía atmosférica. |
| Evapotranspiración potencial (ET₀) | Calculada (modelo de Turc, a partir de temperatura y humedad) | **0.20** | 0, 1, 2 | Nueva variable en Challenge #2: captura la tasa de pérdida de agua, no solo su nivel actual — ver [Mejoras respecto al Challenge #1](08-Mejoras-respecto-al-Challenge-1). |
| Temperatura | BME280 | **0.10** | 0, 1 | Señal binaria (hay o no anomalía de calor). |
| Luz (analógica) | LDR | **0.10** | 0, 1 | Energía disponible para evaporar. |

**Nota de diseño:** al incorporar el ET₀ en Challenge #2, los pesos se redistribuyeron respecto a Challenge #1 (antes 0.45/0.25/0.15/0.15) para dar espacio a la nueva variable sin duplicar el peso conceptual de "evaporación" entre luz, temperatura y ET₀.

### 2.3.2 Reglas de clasificación por variable

```
riesgoNivel:
  nivelPorc < NIVEL_ALERTA_MIN (30%)         → 2 (crítico)
  nivelPorc < NIVEL_NORMAL_MIN (70%)         → 1 (alerta)
  en otro caso                               → 0 (normal)

riesgoTemp:
  temp > TEMP_RIESGO (20°C)                  → 1
  en otro caso                               → 0

riesgoHum:
  humedad < HUM_CRITICA (50%)                → 2 (crítico)
  humedad < HUM_ALERTA (60%)                 → 1 (alerta)
  en otro caso                               → 0

riesgoLuz:
  luzAnalog < UMBRAL_LUZ (2000)              → 1
  en otro caso                               → 0

riesgoET (nuevo en Challenge #2):
  et0Actual >= ET0_CRITICO (4.5 mm/día)      → 2 (crítico)
  et0Actual >= ET0_ALERTA (3.0 mm/día)       → 1 (alerta)
  en otro caso                               → 0
```

### 2.3.3 Fórmula de fusión (score final)

```
scoreFinal = riesgoNivel*0.40 + riesgoHum*0.20 + riesgoTemp*0.10 + riesgoLuz*0.10 + riesgoET*0.20
```

### 2.3.4 Umbrales de alerta final

| scoreFinal | Estado | LED | Buzzer |
|---|---|---|---|
| ≥ 1.2 | **CRÍTICO** | Rojo | `tone(BUZZER_PIN, 1000)` continuo (silenciable desde el tablero) |
| 0.5 – 1.19 | **ALERTA** | Amarillo | `tone(BUZZER_PIN, 800, 200)` pulso corto (silenciable desde el tablero) |
| < 0.5 | **NORMAL** | Verde | apagado (`noTone`) |

**¿De dónde salen 1.2 y 0.5?** El máximo teórico de `scoreFinal` con 5 variables es `2*0.40 + 2*0.20 + 1*0.10 + 1*0.10 + 2*0.20 = 1.80` (antes, sin ET₀, era 1.7). El umbral de 1.2 (~67% del máximo) sigue exigiendo que al menos el nivel o la humedad estén en su categoría más crítica junto con al menos otra señal en riesgo (temperatura, luz o ahora también ET₀). El umbral de 0.5 (~28% del máximo) marca la transición de "todo normal" a "al menos una señal relevante en alerta" — se mantuvo igual que en Challenge #1 porque conceptualmente representa lo mismo, con una variable de riesgo adicional posible.

## 2.4 Diagramas UML

**Diagrama de actividades — `tareaMedicion` (Core 1):**
```
[Inicio del ciclo, cada 2s]
  → Leer BME280 (temp, humedad, presión)
  → Leer HC-SR04 (mediana de 5 lecturas)
  → Calcular nivelPorc = f(ALTURA_TANQUE_CM, distancia)
  → Leer LDR (analogRead)
  → Actualizar Tmax/Tmin de la ventana actual
  → Calcular Ra → Rs → ET0 (modelo de Turc)
  → Clasificar riesgoNivel, riesgoTemp, riesgoHum, riesgoLuz, riesgoET
  → Calcular scoreFinal (suma ponderada)
  → ¿Alarma silenciada? → leer bandera compartida (mutex)
  → ¿Nuevo episodio de riesgo (antes NORMAL)? → reactivar alarma
  → Determinar estado (NORMAL/ALERTA/CRITICO) → LEDs + buzzer (si no silenciada)
  → Log Serial + actualizar OLED
  → Guardar datos en estructura compartida (mutex) + en historial circular
  → vTaskDelay(2000ms) → [repetir]
```

**Diagrama de actividades — `tareaRed` (Core 0):**
```
[Inicio]
  → Conectar WiFi
  → Registrar rutas del servidor: /, /api/estado, /api/historial, /api/silenciar (POST)
  → server.begin()
[Bucle continuo]
  → ¿WiFi desconectado? → reconectar
  → vTaskDelay(5000ms) → [repetir]
```

**Diagrama de clases/módulos software:**
```
+------------------------+       +----------------------------+
| LecturaNivel            |       | LecturaAmbiental           |
| - leerDistanciaCM()     |       | - bme.readTemperature()    |
|   (mediana de 5)         |      | - bme.readHumidity()       |
+-----------+-------------+       | - bme.readPressure()       |
            |                     | - analogRead(LDR_PIN)      |
            |                     +--------------+-------------+
            |                                    |
            v                                    v
       +-----------------------------------------------+
       |            CalculoET0 (nuevo Ch2)              |
       | - calcularRa(latitud, diaJuliano)               |
       | - calcularRs(Tmax, Tmin, Ra)                    |
       | - calcularET0Turc(Tmax, Tmin, humedad)          |
       +----------------------+--------------------------+
                               v
       +-----------------------------------------------+
       |            ClasificacionRiesgo                |
       | - riesgoNivel/Temp/Hum/Luz/ET (umbrales)       |
       | - scoreFinal (suma ponderada)                  |
       +----------------------+--------------------------+
                               v
       +-----------------------------------------------+
       |                ModuloAlertas                  |
       | - LED verde/amarillo/rojo, buzzer              |
       | - alarmaSilenciada (mutex) + rearme automático |
       | - display OLED + log Serial                    |
       +-----------------------------------------------+
                               |
                               v
       +-----------------------------------------------+
       |          ModuloRed / TableroControl (Ch2)      |
       | - AsyncWebServer (auth básica)                  |
       | - construirJSONActual() / construirJSONHistorial()|
       | - construirHTML() (dashboard)                   |
       +-----------------------------------------------+
```

## 2.5 Esquemático de hardware

| Componente | Pin ESP32 | Notas |
|---|---|---|
| BME280 SDA / SCL | GPIO 21 / GPIO 22 | I2C, `Wire.begin(SDA_PIN, SCL_PIN)` |
| SSD1306 OLED | GPIO 21 / GPIO 22 | Comparte bus I2C con el BME280 |
| HC-SR04 TRIG | GPIO 5 | |
| HC-SR04 ECHO | GPIO 18 | |
| LED rojo | GPIO 25 | |
| LED amarillo | GPIO 26 | |
| LED verde | GPIO 27 | |
| LDR | GPIO 34 | `analogRead`, rango 0–4095, umbral `UMBRAL_LUZ = 2000` en software |
| Buzzer activo | GPIO 14 | `tone()`/`noTone()` |
| WiFi | Interno (sin pin dedicado) | Módulo WiFi integrado del ESP32, usado por `tareaRed` |
| Raspberry Pi 5 (gateway) | Conexión inalámbrica a la misma WLAN | **Challenge #3.** No se cablea al ESP32: se comunican por Wi-Fi mediante MQTT. El ESP32 la encuentra por mDNS como `gateway-hidrico.local` (con una IP de respaldo) |

Ver el diagrama de conexión completo (`diagram.json`) en el proyecto de Wokwi (enlace en [Anexos](06‐Anexos)).

## 2.6 Estándares de diseño de ingeniería aplicados

- Comunicación I2C estándar (BME280 y OLED comparten bus, direcciones distintas).
- Manejo explícito de lecturas inválidas del HC-SR04 (`duracion == 0 → return -1`), con filtrado por mediana de 5 lecturas para reducir el efecto de lecturas erráticas puntuales del ultrasonido (mejora implementada en Challenge #2, identificada como trabajo futuro en Challenge #1).
- Sincronización de acceso a datos compartidos entre tareas mediante mutex (`SemaphoreHandle_t`), evitando condiciones de carrera entre `tareaMedicion` y `tareaRed`.
- Autenticación básica (usuario/clave) en cada endpoint del servidor web, como capa adicional de control de acceso dentro de la WLAN.
- Separación de responsabilidades en el código (lectura, cálculo de ET₀, clasificación, fusión, actuación, red) para facilitar mantenibilidad y pruebas.
- Uso de resistencias limitadoras de corriente en LEDs conforme a buenas prácticas de protección de componentes.
- Uso de un módulo LDR analógico (`analogRead`) con umbral calibrado en software (`UMBRAL_LUZ`), documentado de forma trazable en la [página 3](03‐Configuracion‐Experimental‐y‐Calibracion).
- Sustitución trazable y documentada de componentes por disponibilidad del entorno de simulación (BME280 → DHT22 + BMP180), sin alterar la lógica de decisión.

## 2.7 Modelo de negocio

- **Propuesta de valor:** monitoreo de riesgo hídrico de bajo costo, con alerta local garantizada incluso sin red, y un tablero de control remoto dentro del sitio para autoridades y comunidad — desplegable por juntas de acción comunal o pequeños productores agrícolas de la Sabana Centro.
- **Segmento de clientes:** juntas de acueducto veredal, pequeños distritos de riego, fincas, alcaldías municipales.
- **Canales:** venta directa/kits DIY, alianzas con la CAR o alcaldías municipales para despliegue comunitario.
- **Costos:** dominados por el hardware (ESP32 + sensores genéricos), replicable en volumen a bajo costo unitario; el tablero de control no añade costo de hardware adicional (se aloja en el mismo ESP32).
- **Escalabilidad:** el mismo firmware sirve para distintos tamaños de tanque recalibrando únicamente `ALTURA_TANQUE_CM`, y la latitud/día juliano son los únicos parámetros a ajustar por sitio de despliegue.

---

# Challenge #3: arquitectura IoT conectada

> Las secciones 2.1 a 2.7 describen el nodo ESP32, que se mantiene casi igual: misma lógica de fusión, mismos umbrales y misma alarma local. Las secciones 2.8 a 2.14 documentan lo que se agregó en Challenge #3: MQTT, el gateway, la base de datos local, la plataforma en la nube, el módulo de IA y el control remoto de la alarma.

## 2.8 Arquitectura general del ecosistema

**Diagrama de bloques: hardware y red**

```mermaid
flowchart LR
  subgraph SITIO["Punto de suministro (WLAN del sitio)"]
    S["Sensores<br/>HC-SR04 · BME280 · LDR"] --> E["ESP32 DevKit<br/>nodo01"]
    E --> A["Alarma in situ<br/>LEDs · buzzer · OLED"]
    E --> W["Tablero web local<br/>(AsyncWebServer + auth básica)"]
    E <-- "MQTT 1883<br/>usuario esp32" --> M["Mosquitto 2.0.21<br/>(Raspberry Pi 5)"]
    M <--> G["gateway.py<br/>(servicio systemd)"]
    G <--> DB[("SQLite<br/>lecturas.db")]
    IA["Módulo de IA<br/>ia_modulo.py + comun.py"] -- "solo lectura" --> DB
    IA -- "MQTT tópico ia" --> M
  end
  G <-- "MQTT/TLS 8883<br/>token" --> U["Ubidots (plan STEM)<br/>nodo01 · nodo01-ctrl"]
  IA <-- "HTTPS" --> GEM["Google Gemini API"]
  U --> C["Correos de alerta<br/>a las autoridades"]
  U --> T["Tablero global<br/>(navegador PC o celular)"]
```

**Diagrama de bloques: software, por capas**

| Capa | Dónde corre | Componentes | Responsabilidad |
|---|---|---|---|
| Percepción y actuación | ESP32 | `tareaMedicion` (core 1) | Lee los sensores, calcula ET₀, aplica la fusión, maneja LEDs, buzzer y OLED |
| Interfaz local | ESP32 | `tareaRed` (core 0) | Wi-Fi, NTP, tablero web local, API REST (`/api/estado`, `/api/historial`, `/api/silenciar`) |
| Comunicación | ESP32 | `tareaMQTT` (core 0) | Publica la telemetría cada 10 s, envía el estado online/offline y recibe el comando de silenciar |
| Broker | Raspberry Pi | Mosquitto | Autenticación y autorización (ACL) de los clientes MQTT |
| Procesamiento local | Raspberry Pi | `gateway.py` (hilo `MainThread`) | Valida el JSON, detecta huecos de `seq`, guarda en SQLite y calcula la tasa de descenso del nivel |
| Integración con la nube | Raspberry Pi | `gateway.py` (hilo `reenvio`) | Reenvía a Ubidots las filas pendientes, la IA y el relevo del comando de silenciar |
| Inteligencia | Raspberry Pi + API | `ia_modulo.py` + `comun.py` + Gemini | Línea base por hora, anomalías (z robusto), tasa Theil-Sen, horas a nivel crítico, riesgo a 24 h y recomendación en texto. **Nunca dispara ni cancela una alerta** |
| Presentación global | Nube | Ubidots | Dashboard, histórico, eventos de correo e interruptor de silenciar |

## 2.9 Protocolo MQTT: tópicos y contrato de datos

**Tópicos del broker local (Mosquitto en la Raspberry Pi)**

| Tópico | Publica | Se suscribe | QoS | Retenido | Contenido |
|---|---|---|---|---|---|
| `sabana/hidrico/nodo01/telemetria` | ESP32 (cada 10 s) | gateway | 0 | No | JSON de telemetría (ver abajo) |
| `sabana/hidrico/nodo01/estado_dispositivo` | ESP32 (`online`) y el broker (`offline`, como *Last Will*) | gateway | 0 | **Sí** | `online` / `offline` |
| `sabana/hidrico/nodo01/cmd/silenciar` | gateway | ESP32 | **1** | No | `{"silenciar": true}` |
| `sabana/hidrico/nodo01/ia` | módulo de IA (cada 15 min) | gateway | 1 | **Sí** | Resultado de la IA (ver [página 10](10-Modulo-de-Inteligencia-Artificial)) |

**Por qué estos QoS.** La telemetría usa QoS 0 porque llega una nueva cada 10 s: si se pierde una, la siguiente la reemplaza, y el gateway detecta la pérdida por el hueco en `seq`. El comando de silenciar y el resultado de la IA usan QoS 1 porque son mensajes únicos que no pueden perderse.

**Contrato JSON de la telemetría** (lo genera `publicarTelemetriaMQTT()` en el firmware y lo valida `validar()` en el gateway):

```json
{
  "seq": 380, "ts_dispositivo": 1794248254,
  "temp_c": 22.02, "hum_pct": 55.3, "pres_hpa": 752.4,
  "nivel_pct": 86.79, "dist_cm": 5.28, "luz_adc": 1830,
  "et0_mm_dia": 0.39, "puntaje": 0.1, "estado": 0,
  "alarma_silenciada": false, "fallo_hcsr04": false, "fallo_bme280": false,
  "rssi": -58
}
```
*(Los valores del ejemplo son ilustrativos.)*

| Campo | Tipo | Regla de validación en el gateway |
|---|---|---|
| `seq` | entero ≥ 0 | Obligatorio. Se usa para detectar mensajes perdidos o reinicios del ESP32 |
| `ts_dispositivo` | entero ≥ 0 (época UTC, de NTP) | `0` = el ESP32 todavía no tiene hora NTP |
| `estado` | 0 / 1 / 2 | 0 NORMAL, 1 ALERTA, 2 CRÍTICO |
| `temp_c`, `hum_pct`, `pres_hpa` | real o `null` | Rangos del BME280: −40…85 °C, 0…100 %, 300…1100 hPa |
| `nivel_pct`, `dist_cm` | real o `null` | 0…100 % y 0…400 cm (alcance del HC-SR04) |
| `luz_adc` | entero | 0…4095 (ADC de 12 bits) |
| `et0_mm_dia` | real o `null` | 0…20 mm/día |
| `alarma_silenciada`, `fallo_hcsr04`, `fallo_bme280` | booleanos | Deben ser `true`/`false` |
| `rssi` | entero | −120…0 dBm |

Si un sensor falla, el ESP32 **no inventa un valor**: envía `null` en sus campos y pone en `true` la bandera de fallo correspondiente. Un JSON que no cumpla el contrato se **rechaza y queda registrado en el log**, sin guardarse.

## 2.10 Gateway IoT (Raspberry Pi 5)

El gateway es el servicio `gateway.py` (Python 3 + `paho-mqtt` v2). Se ejecuta con systemd (`gateway.service`): arranca solo después de la red y de Mosquitto, y se reinicia solo si falla (`Restart=always`). Toda la configuración y las credenciales se leen de variables de entorno en `/etc/gateway-hidrico.env`, que no se sube a Git.

**Hilo principal (`MainThread`): recepción y procesamiento local**
1. Se suscribe a `telemetria`, `estado_dispositivo` e `ia`.
2. Valida cada JSON contra el contrato de la sección 2.9.
3. Revisa la secuencia (`revisar_seq`): un salto en `seq` se cuenta como mensajes perdidos, y un `seq` menor que el anterior indica un posible reinicio del ESP32.
4. Calcula la **tasa de cambio del nivel** (`tasa_nivel_pct_h`). Es la pendiente de la recta de mínimos cuadrados del nivel en los **últimos 30 min**, en % por hora. Exige al menos 5 lecturas que cubran al menos 5 min.
5. Guarda la fila en SQLite con la hora de recepción (`recibido_en`, UTC) y `enviado_nube = 0`.
6. Despierta al hilo de reenvío.

**Hilo `reenvio`: integración con Ubidots** (tiene su propia conexión SQLite y su propio cliente MQTT/TLS)
- Envía la lectura pendiente más reciente **cada `UBIDOTS_INTERVALO_S`** (300 s en operación y 60 s en las pruebas y el video). Además, **envía de inmediato** si cambió el `estado` o la condición de `fallo_sensor`.
- Cada valor lleva el **timestamp original** de la lectura, así que si hubo un corte de internet, el histórico de Ubidots queda en el orden correcto.
- Si no hay conexión, las filas siguen con `enviado_nube = 0` y se envían al volver. Las que tienen más de 24 h quedan solo en local, para no saturar el plan.
- Respeta el límite de envíos por segundo de Ubidots, con una pausa de 1,1 s entre publicaciones.
- Reenvía el resultado de la IA y hace el relevo del comando de silenciar (sección 2.12).

**Por qué el gateway calcula la tasa y no el ESP32.** El ESP32 solo conoce la lectura actual y un buffer de 20 muestras en RAM. El gateway tiene el histórico persistente, así que puede calcular una tendencia real (cuánto baja el nivel por hora), que es la señal clave para anticipar el desabastecimiento.

## 2.11 Base de datos local (SQLite)

Una sola tabla, `lecturas`, guarda tanto la telemetría en vivo (`origen = 'mqtt'`) como la recolección real importada desde el CSV del ESP32 (`origen = 'csv'`). También se puede usar `origen = 'prueba'` para separar las corridas de prueba.

| Columna | Uso |
|---|---|
| `id`, `origen`, `recibido_en` | Identificador, procedencia del dato y hora UTC de recepción |
| `hora_reconstruida` | 1 si la hora se reconstruyó al importar el CSV (fila sin NTP) |
| `ts_dispositivo`, `boot`, `uptime_s`, `seq` | Trazabilidad hacia el dispositivo |
| `temp_c` … `rssi` | Las mismas variables del contrato JSON |
| `tasa_nivel_pct_h` | Tasa de descenso calculada por el gateway |
| `enviado_nube` | 0 = pendiente, 1 = ya enviada a Ubidots |

- **Índices:** por `recibido_en` (consultas por tiempo de la IA y de la tasa), por `enviado_nube` (búsqueda de pendientes) y un **índice único `(boot, seq)` solo para `origen = 'csv'`**, que hace que importar el CSV dos veces no duplique filas.
- **Modo WAL:** permite que el hilo principal escriba mientras el hilo de reenvío y la IA leen, sin bloquearse.
- `importar_csv.py` carga el CSV de la recolección (separador `;` o `,`, con BOM de Excel) y reconstruye la hora de las filas sin NTP a partir de un ancla del mismo arranque: `hora = ts_ancla + (uptime_s − uptime_ancla)`. Al final imprime un informe de calidad.

## 2.12 Plataforma IoT en la nube (Ubidots) y control remoto de la alarma

**Dispositivos y variables** (el plan STEM permite máximo 10 variables por dispositivo, por eso son dos):

| Dispositivo | Variables |
|---|---|
| `nodo01` | `temperatura`, `humedad`, `presion`, `nivel`, `luz`, `et0`, `puntaje_riesgo`, `estado`, `tasa_nivel`, `fallo_sensor` |
| `nodo01-ctrl` | `ia_horas_a_critico` (con el texto de la recomendación, `riesgo_24h` y `fuente` en su *context*), `ia_anomalia`, `silenciar_alarma` |

**Dashboard "Monitoreo hídrico – nodo01":** Estado del tanque, Nivel actual, Horas a nivel crítico (IA), Recomendación de IA, Silenciar alarma, Fallo de sensor, Anomalía (IA), Valores actuales, Histórico del nivel (24 h) y Temperatura y humedad.

**Notificaciones por correo (eventos de Ubidots):** ALERTA (tanque en riesgo), CRÍTICO, Sale de CRÍTICO, Normalizado, FALLA DE SENSOR y Sensor recuperado.

**Evidencia:**

<img width="800" height="1600" alt="TanqueAlerta" src="https://github.com/user-attachments/assets/7ecc7d23-0d0f-4c5c-b3f3-71e734e5032f" />

<img width="774" height="1600" alt="TanqueCritico" src="https://github.com/user-attachments/assets/203e3e27-73fa-42c6-ad40-3dd65f6c90ac" />

<img width="813" height="1600" alt="CambioCritico" src="https://github.com/user-attachments/assets/6db028e9-7f46-4f73-82b2-e1926bec3deb" />

<img width="1170" height="1214" alt="TanqueNormal" src="https://github.com/user-attachments/assets/92c9cca1-24b2-4697-91ec-86827f649390" />

<img width="768" height="1600" alt="FallaSensor" src="https://github.com/user-attachments/assets/28deba2b-654d-410c-9c85-fdeb82ed9085" />

<img width="809" height="1600" alt="Sensor Recuperado" src="https://github.com/user-attachments/assets/6161ff7c-e53d-446f-902f-cfd536c8ed8b" />


**Acceso restringido:** el tablero solo es accesible con una cuenta de Ubidots autorizada. *[PENDIENTE, Camilo: indicar si se compartió por usuarios de la organización o por enlace con contraseña.]*

**Diagrama de secuencia: silenciar la alarma desde Ubidots**

```mermaid
sequenceDiagram
  actor Autoridad
  participant U as Ubidots (nodo01-ctrl)
  participant G as gateway.py (hilo reenvio)
  participant M as Mosquitto
  participant E as ESP32
  Autoridad->>U: Activa el interruptor silenciar_alarma (=1)
  U-->>G: /v1.6/devices/nodo01-ctrl/silenciar_alarma/lv → "1.0"
  G->>M: publica {"silenciar": true} en .../cmd/silenciar (QoS 1)
  M->>E: entrega el comando
  E->>E: callbackMQTT → alarmaSilenciada = true → noTone()
  G->>U: silenciar_alarma = 0 (el interruptor queda listo para otro uso)
  Note over E: Si empieza un episodio de riesgo nuevo<br/>(NORMAL→ALERTA/CRÍTICO o ALERTA→CRÍTICO)<br/>la alarma se reactiva sola
```

La alarma también se puede silenciar desde el tablero web local (`POST /api/silenciar`). Las dos vías modifican la misma bandera, protegida por mutex.

## 2.13 Diagramas UML del Challenge #3

**Diagrama de secuencia: una lectura, del sensor a la nube**

```mermaid
sequenceDiagram
  participant TM as tareaMedicion (core 1)
  participant DC as datosCompartidos (mutex)
  participant TQ as tareaMQTT (core 0)
  participant M as Mosquitto
  participant G as gateway.py
  participant DB as SQLite
  participant U as Ubidots
  loop cada 2 s
    TM->>TM: lee sensores, calcula ET₀, fusión y estado
    TM->>DC: escribe lectura (bajo mutex)
  end
  loop cada 10 s
    TQ->>DC: copia lectura (bajo mutex)
    TQ->>M: publish telemetria (JSON)
  end
  M->>G: on_message
  G->>G: validar() + revisar_seq()
  G->>DB: calcular_tasa() (últimos 30 min) + INSERT
  G->>G: despertar hilo reenvio
  alt pasaron 300 s o cambió estado/fallo
    G->>U: publish /v1.6/devices/nodo01 (con timestamp original)
    G->>DB: UPDATE enviado_nube = 1
  end
```

**Diagrama de componentes y clases principales del gateway**

```mermaid
classDiagram
  class gateway_py {
    +validar(d) (datos, motivo)
    +revisar_seq(seq)
    +pendiente_pct_h(puntos) float
    +calcular_tasa(db, ahora, nivel) float
    +guardar(db, d) float
    +on_connect() / on_message()
  }
  class ReenvioUbidots {
    -despertador: Event
    -conectado: Event
    -ia_pendiente: dict
    -ultimo_enviado: (epoch, estado, fallo)
    +iniciar()
    +despertar()
    +recibir_ia(datos)
    -_on_message() relevo silenciar
    -_enviar_ia()
    -_enviar_pendientes(db)
  }
  class importar_csv_py {
    +leer(ruta)
    +reconstruir(filas)
    +insertar(db, filas)
    +informe(...)
  }
  class lecturas {
    <<tabla SQLite>>
  }
  gateway_py --> ReenvioUbidots : crea si hay UBIDOTS_TOKEN
  gateway_py --> lecturas : INSERT
  ReenvioUbidots --> lecturas : SELECT/UPDATE pendientes
  importar_csv_py --> lecturas : INSERT OR IGNORE (origen csv)
```

**Diagrama de estados de la alarma física (firmware)**

```mermaid
stateDiagram-v2
  [*] --> Apagada
  Apagada --> Sonando: estado pasa a ALERTA o CRÍTICO
  Sonando --> Silenciada: botón web local o comando MQTT
  Silenciada --> Sonando: nuevo episodio (NORMAL→riesgo o ALERTA→CRÍTICO)
  Sonando --> Apagada: estado vuelve a NORMAL
  Silenciada --> Apagada: estado vuelve a NORMAL
```

## 2.14 Seguridad, estándares y modelo de negocio (actualización del Challenge #3)

**Seguridad aplicada**
- **Mosquitto:** `allow_anonymous false`, claves cifradas en `/etc/mosquitto/passwd` y una ACL de mínimo privilegio. El usuario `esp32` solo puede escribir en `telemetria` y `estado_dispositivo`, y solo puede leer `cmd/#`. El usuario `gateway` lee y escribe `sabana/hidrico/#`.
- **Ubidots:** conexión MQTT sobre **TLS (puerto 8883)** y token guardado en un archivo de entorno con permisos 600, fuera del repositorio.
- **Tablero local:** autenticación HTTP básica en todas las rutas, incluida la descarga del CSV. El borrado del CSV además exige `POST` con `?confirmar=si`.
- **Limitación reconocida:** el tramo ESP32 → Mosquitto va sin cifrar (puerto 1883), dentro de la WLAN del sitio. Ver [Autoevaluación](04‐Autoevaluacion).

**Estándares y especificaciones aplicados en Challenge #3**

| Estándar | Dónde se aplica |
|---|---|
| MQTT v3.1.1 (OASIS; ISO/IEC 20922) | Toda la comunicación ESP32 ↔ broker ↔ gateway ↔ Ubidots: QoS 0/1, mensajes retenidos y *Last Will* |
| TLS (IETF) | Canal gateway → Ubidots |
| JSON (RFC 8259) | Contrato de telemetría, comandos y resultado de la IA |
| ISO 8601 / tiempo UTC | `recibido_en` en SQLite; las horas se muestran en America/Bogota solo en los informes |
| NTP (RFC 5905) | Hora real del ESP32 para `ts_dispositivo` |
| mDNS (RFC 6762) | El ESP32 encuentra el broker como `gateway-hidrico.local` |
| HTTP Basic Authentication (RFC 7617) | Tablero web local |

**Modelo de negocio (actualización).** La propuesta de valor se amplía: ya no es solo una alarma local, sino un **servicio de monitoreo** para alcaldías, juntas de acueductos veredales y la CAR.
- **Hardware por punto:** nodo ESP32 de bajo costo. *[completar con el costo real de los componentes]*
- **Gateway:** una Raspberry Pi por sitio, que puede atender varios nodos (los tópicos ya están organizados por nodo: `sabana/hidrico/<nodo>/…`).
- **Nube e IA como suscripción:** el plan gratuito STEM de Ubidots sirve para el piloto. En un despliegue real se pasaría a un plan pago por número de dispositivos, más el consumo de la API de Gemini, que es bajo gracias a la consulta cada 15 min y al modelo *flash-lite*.
- **Ingresos posibles:** venta o instalación del kit, más una mensualidad por punto monitoreado que incluye el tablero global, las alertas por correo y las recomendaciones de la IA.
