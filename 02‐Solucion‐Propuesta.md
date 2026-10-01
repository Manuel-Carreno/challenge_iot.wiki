# 2. Solución propuesta

## 2.0 Nota sobre el hardware simulado: BME280 → DHT22 + BMP180

El diseño original contemplaba un **BME280** (temperatura + humedad + presión en un solo sensor). Sin embargo, **el BME280 no está disponible como componente en la librería de Wokwi**, por lo que en la simulación se sustituyó por la combinación de dos sensores equivalentes:

- **DHT22** (pin GPIO 15): temperatura + humedad relativa (reemplaza la función principal del BME280 para efectos del cálculo de riesgo).
- **BMP180** (I2C): temperatura + presión atmosférica. En el código, `bmp.readTemperature()` se calcula pero **no se usa** en la lógica de riesgo; la presión sí se reporta por Serial y OLED como dato informativo.

**Esta sustitución no cambia la lógica de fusión de señales**; solo cambia de dónde vienen las lecturas. El montaje físico final, tanto en Challenge #1 como en Challenge #2, usa el **BME280** real, que cumple con todas las funcionalidades necesarias.

## 2.1 Restricciones de diseño identificadas

| Tipo | Restricción |
|---|---|
| Técnica | No se puede usar dispositivos como la Raspberry Pi, por eso se usa la ESP32. |
| Técnica (Challenge #2) | La medición debe ejecutarse desde una ISR o un hilo distinto al hilo principal. Se implementó mediante dos tareas de FreeRTOS ejecutadas en los dos núcleos del ESP32 (`tareaMedicion` en el Core 1, `tareaRed` en el Core 0), sincronizadas mediante un mutex sobre la estructura de datos compartida. |
| Técnica (Challenge #2) | El tablero de control debe alojarse en un servidor web embebido dentro del microcontrolador, restringido a la WLAN del sitio, sin usar MQTT. Se implementó con `AsyncWebServer`, protegido con autenticación básica (usuario/clave), alcanzable únicamente por dispositivos conectados a la misma red Wi-Fi local. |
| Económica | Para la medición solar usualmente se usa un piranómetro, cuyo precio se salía del presupuesto del proyecto; se usó un LDR como proxy, y posteriormente (Challenge #2) un modelo matemático (Turc) para estimar la evapotranspiración sin necesitar ese sensor — ver [Mejoras respecto al Challenge #1](06-Mejoras-respecto-al-Challenge-1). |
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

El código implementado (ver [Anexos](07-Anexos)) evalúa **5 variables**: nivel de agua, temperatura, humedad relativa, luz, y evapotranspiración potencial (ET₀), cada una con su propio sub-puntaje de riesgo discreto y su propio peso.

| Variable | Sensor / cálculo | Peso | Sub-puntaje posible | Justificación del peso |
|---|---|---|---|---|
| Nivel de agua | HC-SR04 (mediana de 5 lecturas) | **0.40** | 0, 1, 2 | Mayor peso: representa la disponibilidad física directa del recurso. |
| Humedad relativa | BME280 | **0.20** | 0, 1, 2 | Humedad muy por debajo de lo normal es indicador fuerte de sequía atmosférica. |
| Evapotranspiración potencial (ET₀) | Calculada (modelo de Turc, a partir de temperatura y humedad) | **0.20** | 0, 1, 2 | Nueva variable en Challenge #2: captura la tasa de pérdida de agua, no solo su nivel actual — ver [Mejoras respecto al Challenge #1](06-Mejoras-respecto-al-Challenge-1). |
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

Ver el diagrama de conexión completo (`diagram.json`) en el proyecto de Wokwi (enlace en [Anexos](07-Anexos)).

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