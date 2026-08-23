# 2. Solución propuesta

## 2.0 Nota sobre el hardware simulado: BME280 → DHT22 + BMP180

El diseño original contemplaba un **BME280** (temperatura + humedad + presión en un solo sensor). Sin embargo, **el BME280 no está disponible como componente en la librería de Wokwi**, por lo que en la simulación se sustituyó por la combinación de dos sensores equivalentes:

- **DHT22** (pin GPIO 15): temperatura + humedad relativa (reemplaza la función principal del BME280 para efectos del cálculo de riesgo).
- **BMP180** (I2C): temperatura + presión atmosférica. En el código, `bmp.readTemperature()` se calcula pero **no se usa** en la lógica de riesgo (queda como dato calculado sin propósito activo); la presión sí se reporta por Serial y OLED como dato informativo, igual que en el diseño original.

**Esta sustitución no cambia la lógica de fusión de señales** (`riesgoTemp` y `riesgoHum` siguen usando los mismos umbrales — ver [página 3](03‐Configuracion‐Experimental‐y‐Calibracion)); solo cambia de dónde vienen las lecturas: la temperatura de riesgo (`tempDHT`) y la humedad vienen del DHT22, no del BME280. Se documenta como una decisión de diseño justificada por **restricción de disponibilidad de componentes en el entorno de simulación**, no como un cambio de criterio técnico. Igualmente a la hora del montaje físico si se hizo usa del BME280 que cumple con todas las funcionalidades especificas para cumplir con el objetivo de medir las variables correspondientes.

## 2.1 Restricciones de diseño identificadas

| Tipo | Restricción |
|---|---|
| Técnica | Como se menciona en el documento de requerimientos no se puede usar dispositivos como la Raspberry Pi, por eso decidimos usar la ESP32. |
| Económica | Como se debian usar componentes de bajo costo, para la parte de medición solar usualmente esta se mide con un piranometro, el cual tiene un precio que se salia del presupuesto del proyecto y por eso decidimos usar un ldr. |
| Espacio | El sistema debe caber junto a un tanque o reservorio pequeño; la maqueta usa un recipiente reducido (`ALTURA_TANQUE_CM`), no el tanque real. |
| Escalabilidad | La lógica de fusión y los umbrales son constantes parametrizables, adaptables a tanques de distinto tamaño sin cambiar la lógica del código. |
| Disponibilidad de componentes | Unicamente para la simulación el BME280 no está disponible en Wokwi, entonces se sustituyó por DHT22 + BMP180 (ver 2.0), sin alterar la lógica de riesgo. |
| Temporal | En terminos de tiempo de respuesta, nuestro proyecto no esta sujeto a problemas de tiempo real critico, dado que las variables que se miden cambian en escalas de horas o días, no de milisegundos. Por eso, se actualiza cada dos segundos tanto en el serial monitor como en la pantalla oled. |
| Regulatoria/seguridad | En terminos de seguridad, todo el montaje se mantuvo alejado del agua (excepto para una prueba que realizamos con el recipiente donde el HC-SR04 midio el nivel del agua, pero todo estuvo controlado), durante la presentacion final se hara uso de un contenedor pequeño solo para la demo final. |

## 2.2 Arquitectura propuesta

**Diagrama de bloques — Hardware**

```
┌─────────────┐
│  HC-SR04    │──┐
│ (nivel agua)│  │
└─────────────┘  │      ┌───────────────┐      ┌───────────────┐
┌─────────────┐  ├─────▶│               │─────▶│  OLED SSD1306 │
│  BME280     │──┤      │     ESP32     │      │ (visualización)│
│(temp/hum/   │  │      │  (procesa y   │      └───────────────┘
│  presión)   │  │      │  fusiona las  │      ┌───────────────┐
└─────────────┘  │      │   señales)    │─────▶│ LED rojo/     │
┌─────────────┐  │      │               │      │ amarillo/verde│
│  LDR        │──┘      │               │      └───────────────┘
│ (analógico) │         └───────┬───────┘
└─────────────┘                 │
                                 ▼
                          ┌───────────────┐
                          │ Buzzer activo │
                          │ (tone/noTone) │
                          └───────────────┘
```

**Diagrama de bloques — Software (pipeline real implementado)**

```
Lectura DHT22 (temp, humedad) + BMP180 (presión)
      +
Lectura HC-SR04 (una sola lectura por ciclo, sin filtrado)
      +
Lectura LDR digital (digitalRead: HIGH = hay luz, LOW = poca luz)
      ↓
Cálculo nivel_% = (ALTURA_TANQUE_CM - distancia) / ALTURA_TANQUE_CM * 100
      ↓
Clasificación por variable → riesgoNivel (0,1,2) · riesgoTemp (0,1) ·
                              riesgoHum (0,1,2) · riesgoLuz (0,1)
      ↓
Fusión ponderada → scoreFinal = Σ (riesgo_i * peso_i)
      ↓
Clasificación final: NORMAL / ALERTA / CRITICO
      ↓
Actuación: LEDs + buzzer (tone) + OLED + log Serial
```

## 2.3 Desarrollo teórico modular — Criterios de diseño

### 2.3.1 Variables de entrada y su rol

El código implementado (ver [Anexos](06‐Anexos)) evalúa **4 variables** en lugar de fusionarlas en un solo índice de evaporación: nivel de agua, temperatura, humedad relativa y luz (LDR digital), cada una con su propio sub-puntaje de riesgo discreto y su propio peso.

| Variable | Sensor (simulación Wokwi) | Peso | Sub-puntaje posible | Justificación del peso |
|---|---|---|---|---|
| Nivel de agua | HC-SR04 | **0.45** | 0, 1, 2 | Es la variable con mayor peso porque representa la disponibilidad física directa del recurso — es el dato "más real" del sistema. |
| Humedad relativa | BME180| **0.25** | 0, 1, 2 | Segunda en peso: una humedad muy por debajo de lo normal en la sabana es un indicador fuerte de sequía atmosférica sostenida. |
| Temperatura | BME180| **0.15** | 0, 1 | Peso menor porque es una señal binaria (hay o no hay anomalía de calor), no gradual. |
| Luz (digital) | LDR + módulo comparador | **0.15** | 0, 1 | Mismo peso que temperatura: ambas son señales de "energía disponible para evaporar", complementarias entre sí. |

**Nota de diseño:** esta implementación **no calcula un índice de evaporación combinando temperatura y radiación en un solo número**; en su lugar, temperatura y luz se evalúan como riesgos binarios independientes (`riesgoTemp`, `riesgoLuz`) y se suman ponderados directamente.

### 2.3.2 Reglas de clasificación por variable 

```
riesgoNivel:
  nivelPorc < NIVEL_ALERTA_MIN (30%)         → 2 (crítico)
  nivelPorc < NIVEL_NORMAL_MIN (70%)         → 1 (alerta)
  en otro caso                               → 0 (normal)

riesgoTemp:
  tempDHT > TEMP_RIESGO (20°C)               → 1
  en otro caso                               → 0

riesgoHum:
  humedad < HUM_CRITICA (40%)                → 2 (crítico)
  humedad < HUM_ALERTA (50%)                 → 1 (alerta)
  en otro caso                               → 0

riesgoLuz:
  luzDetectada == LOW  (poca luz detectada)  → 1
  luzDetectada == HIGH (luz suficiente)      → 0
```

### 2.3.3 Fórmula de fusión (score final)

```
scoreFinal = riesgoNivel*0.45 + riesgoHum*0.25 + riesgoTemp*0.15 + riesgoLuz*0.15
```

### 2.3.4 Umbrales de alerta final

| scoreFinal | Estado | LED | Buzzer |
|---|---|---|---|
| ≥ 1.2 | **CRÍTICO** | Rojo | `tone(BUZZER_PIN, 1000)` continuo |
| 0.5 – 1.19 | **ALERTA** | Amarillo | `tone(BUZZER_PIN, 800, 200)` pulso corto |
| < 0.5 | **NORMAL** | Verde | apagado (`noTone`) |

**¿De dónde salen 1.2 y 0.5?** Son puntos de corte definidos por el equipo sobre el rango teórico de `scoreFinal`. El máximo posible del score es `2*0.45 + 2*0.25 + 1*0.15 + 1*0.15 = 1.7` (nivel y humedad en su peor caso, temperatura y luz también en riesgo). El umbral de 1.2 (≈71% del máximo) exige que al menos el nivel **o** la humedad estén en su categoría más crítica junto con al menos una señal atmosférica adicional, para evitar falsas alarmas por una sola variable puntualmente alta. El umbral de 0.5 marca la transición de "todo normal" a "al menos una señal relevante está en alerta".

## 2.4 Diagramas UML

**Diagrama de actividades del software (flujo real del `loop()`):**
```
[Inicio del ciclo]
  → Leer BMP180 (temp, presión) + DHT22 (temp, humedad)
  → Leer HC-SR04 (una lectura, sin filtrado)
  → Calcular nivelPorc = f(ALTURA_TANQUE_CM, distancia)
  → Leer LDR digital (digitalRead)
  → Clasificar riesgoNivel, riesgoTemp, riesgoHum, riesgoLuz
  → Calcular scoreFinal (suma ponderada)
  → apagarLeds()
  → ¿scoreFinal ≥ 1.2? --Sí--> LED rojo + tone(1000) continuo
                        --No--> ¿scoreFinal ≥ 0.5? --Sí--> LED amarillo + tone(800,200)
                                                     --No--> LED verde + noTone()
  → Imprimir log por Serial
  → Actualizar OLED
  → delay(2000) → [repetir]
```

**Diagrama de clases/módulos software:**
```
+------------------------+       +----------------------------+
| LecturaNivel            |       | LecturaAmbiental           |
| - leerDistanciaCM()     |       | - dht.readTemperature()    |
|   (lectura única HC-SR04)|      | - dht.readHumidity()       |
+-----------+-------------+       | - bmp.readPressure()       |
            |                     | - digitalRead(LDR_PIN)     |
            |                     +--------------+-------------+
            |                                    |
            v                                    v
       +-----------------------------------------------+
       |            ClasificacionRiesgo                |
       | - riesgoNivel / riesgoTemp / riesgoHum /       |
       |   riesgoLuz (umbrales por variable)            |
       | - scoreFinal (suma ponderada)                  |
       +----------------------+--------------------------+
                               v
       +-----------------------------------------------+
       |                ModuloAlertas                  |
       | - apagarLeds()                                 |
       | - LED verde/amarillo/rojo                      |
       | - tone()/noTone() (buzzer)                     |
       | - display OLED + log Serial                    |
       +-----------------------------------------------+
```

## 2.5 Esquemático de hardware

Pines usados en el código real del equipo:

| Componente | Pin ESP32 | Notas |
|---|---|---|
| BME280 SDA / SCL | GPIO 21 / GPIO 22 | I2C, `Wire.begin(SDA_PIN, SCL_PIN)` |
| SSD1306 OLED | GPIO 21 / GPIO 22 |  |
| HC-SR04 TRIG | GPIO 5 | |
| HC-SR04 ECHO | GPIO 18 | |
| LED rojo | GPIO 25 | |
| LED amarillo | GPIO 26 | |
| LED verde | GPIO 27 | |
| LDR | GPIO 34 | `digitalRead`, `pinMode(LDR_PIN, INPUT)`. El umbral de sensibilidad a la luz se calibra en el trimmer físico del módulo, no en el código. |
| Buzzer activo | GPIO 14 | `tone()`/`noTone()` |

Ver el diagrama de conexión completo (`diagram.json`) en el proyecto de Wokwi (enlace en [Anexos](06‐Anexos)).

## 2.6 Estándares de diseño de ingeniería aplicados
- Comunicación I2C estándar (BMP180 y OLED comparten bus, direcciones distintas).
- Manejo explícito de lecturas inválidas del HC-SR04 (`duracion == 0 → return -1`), evitando que un fallo de sensor produzca un `nivelPorc` erróneo silencioso (ver limitación relacionada en [Autoevaluación](04‐Autoevaluacion)).
- Separación de responsabilidades en el código (lectura, clasificación, fusión, actuación) para facilitar mantenibilidad y pruebas.
- Uso de resistencias limitadoras de corriente en LEDs conforme a buenas prácticas de protección de componentes.
- Sustitución trazable y documentada de componentes por disponibilidad del entorno de simulación (BME280 → DHT22 + BMP180), sin alterar la lógica de decisión.
- Uso de un módulo LDR digital con calibración por hardware (trimmer), delegando la sensibilidad a la luz al propio módulo en vez de manejar un umbral analógico por software.

## 2.7 Modelo de negocio 
- **Propuesta de valor:** monitoreo de riesgo hídrico de bajo costo, sin dependencia de conectividad, desplegable por juntas de acción comunal o pequeños productores agrícolas de la Sabana Centro.
- **Segmento de clientes:** juntas de acueducto veredal, pequeños distritos de riego, fincas.
- **Canales:** venta directa/kits DIY, alianzas con la CAR o alcaldías municipales para despliegue comunitario.
- **Costos:** dominados por el hardware (ESP32 + sensores genéricos), replicable en volumen a bajo costo unitario.
- **Escalabilidad:** el mismo firmware sirve para distintos tamaños de tanque recalibrando únicamente `ALTURA_TANQUE_CM`.