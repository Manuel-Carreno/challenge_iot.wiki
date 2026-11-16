# 3. Configuración experimental, banco de pruebas, resultados y análisis

## 3.1 De dónde sale cada valor del código (trazabilidad completa)

> **Nota:** el montaje físico final y el código (`codigo_challenge.ino`) usan **BME280** para temperatura, humedad y presión. Los umbrales `TEMP_RIESGO`, `HUM_ALERTA` y `HUM_CRITICA` se calibraron sobre lecturas de este sensor.

### 3.1.1 `ALTURA_TANQUE_CM = 20.0`
**Origen:** medición física propia con cinta métrica, desde el fondo del recipiente hasta el punto de montaje del HC-SR04.

### 3.1.2 `NIVEL_NORMAL_MIN = 70.0` y `NIVEL_ALERTA_MIN = 30.0`
**Origen:** decisión de diseño del equipo, inspirada en el enfoque de clasificación gradual por rangos del Índice de Uso del Agua (IUA) del IDEAM [4].

### 3.1.3 `TEMP_RIESGO = 20.0 °C`
**Origen:** Infobae/IDEAM [1] — 20°C representa el techo superior del comportamiento normal de temperatura máxima diaria en la Sabana.

### 3.1.4 `HUM_ALERTA = 60.0 %` y `HUM_CRITICA = 50.0 %`
**Origen:** OGA-UNAL [2] e IDEAM, fijados por debajo del mínimo histórico normal de la región (~66-67%).

### 3.1.5 `UMBRAL_LUZ = 2000` (lectura analógica del LDR)
**Origen:** calibración empírica sobre `analogRead` (0-4095), respaldada conceptualmente por datos de radiación solar de la zona [3].

### 3.1.6 Constantes nuevas de Challenge #2 (evapotranspiración potencial)

| Constante | Valor | Origen |
|---|---|---|
| `LATITUD_GRADOS` | 4.86 | Coordenada geográfica de Chía/Sabana Centro, fija porque el prototipo no se desplaza |
| `DIA_JULIANO` | Variable según fecha de prueba | Día del año (1–365), requerido por la ecuación de radiación extraterrestre (FAO 56, ec. 21) |
| `KRS` | 0.16 | Coeficiente de ajuste de radiación de Hargreaves para zonas de interior (no costeras), FAO 56 |
| `VENTANA_TMAX_TMIN_MS` | 86400000 (24h) en producción; acortada durante pruebas | Ventana de tiempo para trackear Tmax/Tmin sin depender de un módulo RTC no disponible |
| `ET0_ALERTA` | 3.0 mm/día | Punto de partida razonable para clima de sabana andina; sujeto a validación (ver 3.5) |
| `ET0_CRITICO` | 4.5 mm/día | Ídem |

### 3.1.7 Resumen de trazabilidad (pesos actualizados en Challenge #2)

| Constante | Valor | Tipo de origen | Fuente |
|---|---|---|---|
| `ALTURA_TANQUE_CM` | 20.0 | Medición física propia | Recipiente de la maqueta |
| `NIVEL_NORMAL_MIN` / `NIVEL_ALERTA_MIN` | 70 / 30 | Decisión de diseño, enfoque inspirado en literatura | IUA - IDEAM [4] |
| `TEMP_RIESGO` | 20.0 °C | Dato climático directo | IDEAM vía Infobae [1] |
| `HUM_ALERTA` / `HUM_CRITICA` | 60 / 50 % | Dato climático + margen de diseño | OGA-UNAL [2] + IDEAM |
| `UMBRAL_LUZ` | 2000 | Calibración empírica | UPME/IDEAM [3] + pruebas propias |
| `ET0_ALERTA` / `ET0_CRITICO` | 3.0 / 4.5 mm/día | Estimación propia, sujeta a validación | Ver 3.5 — banco de pruebas |
| Pesos (0.40/0.20/0.10/0.10/0.20) | — | Decisión de diseño del equipo | Redistribuidos en Ch2 para incluir ET₀ — ver [página 2](02‐Solucion‐Propuesta) |
| Umbrales `scoreFinal` (1.2 / 0.5) | — | Decisión de diseño del equipo | Sobre el rango teórico del score (máx. 1.80 en Ch2) |

---

## 3.2 Banco de pruebas — Challenge #2

A partir de la retroalimentación del docente y de los requisitos explícitos del enunciado de Challenge #2, se diseñó un banco de pruebas estructurado en 6 bloques: calibración, emulación acelerada, validación de fusión/umbrales, notificación, robustez y repetibilidad. Instrumentos de referencia utilizados: un termómetro/higrómetro digital comercial (temperatura y humedad simultáneas) y una cinta métrica (nivel).

### 3.3 Calibración de sensores contra referencia conocida

**Temperatura y humedad (BME280 vs. medidor de referencia):**

| Condición | Temp Prototipo | Temp Referencia | Error Temp | Humedad Prototipo | Humedad Referencia | Error Humedad |
|---|---|---|---|---|---|---|
| Ambiente (normal) | 23.7–23.8 °C | 23.6 °C | ~0.6% | 54–59% | 62% | -12% a -5% |
| Calor (secador de pelo) | 50 °C | 47 °C | +6.4% | 11% | 22% | -50% (11 pts. absolutos) |
| Frío (congelador) | 25 °C | 20 °C | +25% | 48% | 46% | +4.3% |

**Análisis:** el error de temperatura se mantiene bajo un dígito en condiciones normales y de calor moderado, pero crece bajo frío extremo (+25%), probablemente por diferencia en masa térmica y exposición entre el BME280 y la sonda de referencia. El error de humedad bajo calor (-50%) es mayor en términos relativos que absolutos (11 puntos); a valores de referencia bajos, un error absoluto pequeño se traduce en un error relativo grande.

**Nivel de agua (HC-SR04 vs. cinta métrica):**

| Distancia real (regla) | Nivel esperado (fórmula) | Nivel reportado | Diferencia |
|---|---|---|---|
| 5 cm | 75% | 70% | -5 pts |
| 10 cm | 50% | 47.09% | -2.91 pts |
| 15 cm | 25% | 26.51% | +1.51 pts |
| 20 cm (vacío) | 0% | 0% | — |

**Análisis:** diferencias consistentes con la precisión manual de la cinta métrica utilizada como referencia (margen típico de algunos milímetros, que a esta escala ya representa varios puntos porcentuales).

### 3.4 Emulación acelerada de condiciones reales

| Prueba | Condición forzada | Resultado |
|---|---|---|
| Nivel | Vaciado/llenado manual | Vacío: 6.88% — Lleno: 81.53% |
| Temperatura | Secador / aire frío | Máximo: 53.92 °C — Mínimo: 19.10 °C |
| Humedad | Aliento directo / ambiente seco | Máximo: 91.33% — Mínimo: 40% |
| Luz | LDR tapado / linterna directa | Tapado: 0 — Linterna: 2559 (umbral: 2000) |
| ET₀ | Amplitud térmica forzada + humedad baja | ET₀ ≈ 12 mm/día, con 50 °C y 14.34% de humedad |

**Hallazgo relevante (ET₀):** el valor obtenido (~12 mm/día) supera ampliamente el umbral crítico (4.5) y el rango realista regional (2-5 mm/día). Esto ocurre porque la prueba forzó ~30°C de amplitud térmica en minutos, algo que no ocurre en un ciclo diario real. El modelo de Turc, diseñado para variaciones diarias reales, sobreestima el ET₀ bajo emulación acelerada artificial — en condiciones reales (24h), el valor se mantendría en rango esperado.

### 3.5 Validación de la lógica de fusión y de los umbrales de alerta

| # | Estado | Nivel | Humedad | Temp | Luz | ET₀ | Score calculado | Estado mostrado |
|---|---|---|---|---|---|---|---|---|
| 1 | NORMAL | 83.45% | 86.03% | 22.95 °C | 657 | 3.87 mm/día | 0.40 | NORMAL ✔ |
| 2 | CRITICO | 0.00% | 48.06% | 19.74 °C | 701 | 0.62 mm/día | 1.30 | CRITICO ✔ |
| 3 | ALERTA | 48.4% | 34.18% | 29.99 °C | 0 | 1.95 mm/día | 1.00 | ALERTA ✔ |
| 4 | ALERTA | 85.0% | 43.05% | 25.46 °C | 69 | 3.04 mm/día | 0.80 | ALERTA ✔ |
| 5 | CRITICO | 61.5% | 17.28% | 41.40 °C | 73 | 8.62 mm/día | 1.40 | CRITICO ✔ |

**Análisis:** en los 5 casos, el score calculado manualmente coincide exactamente con el estado mostrado por el sistema. En el caso 5, retirando el ET₀ el score sería 1.00 (ALERTA); con el ET₀ sube a 1.40 (CRITICO) — evidencia directa de que la evapotranspiración incide en la decisión final. En el caso 4 se intentó aislar el ET₀ como único disparador, sin lograrlo del todo: la humedad baja (riesgo por sí sola) está correlacionada con un ET₀ alto por el factor de corrección K del modelo de Turc.

### 3.6 Pruebas de notificación

| Prueba | Resultado |
|---|---|
| Latencia LED | 1.92 s |
| Latencia buzzer (NORMAL → CRITICO) | 2.11 s |
| Actualización del valor actual en el tablero | 2.56 s |
| Actualización del histórico/gráfica | Confirmada (caídas/subidas abruptas visibles durante pruebas de robustez, ver 3.7) |
| Silenciar alarma desde el tablero | Confirmado — el buzzer se detiene al presionar el botón |
| Rearme automático | Confirmado — al iniciar un nuevo episodio de riesgo, el buzzer vuelve a sonar sin intervención manual |

### 3.7 Robustez y casos límite

**HC-SR04 desconectado:** el nivel pasó momentáneamente por 0% y se estabilizó de forma persistente en 100%. El pin ECHO desconectado hace que `pulseIn()` se agote por tiempo (`-1`), y `nivelCM = ALTURA_TANQUE_CM - (-1)` produce, tras el `constrain`, un 100% falso. **El sistema no distingue "tanque lleno" de "sensor averiado"** — este es exactamente el escenario que la autoevaluación de Challenge #1 ya había anticipado por escrito (ver [Autoevaluación](04‐Autoevaluacion)), ahora confirmado experimentalmente.

**BME280 desconectado:** aparecieron valores físicamente imposibles (temp ~100°C, humedad 100%, presión negativa, ET₀ ~20 mm/día), consecuencia de que la librería sigue devolviendo datos calculados sobre registros I2C inválidos. **El sistema no valida rangos físicos de las lecturas**, por lo que datos absurdos se propagan sin control al algoritmo de fusión.

**Pérdida/reconexión de WLAN:** la alarma física (LEDs, buzzer, OLED) continuó funcionando con normalidad al perder la red, confirmando la independencia de `tareaMedicion` frente a `tareaRed`. Reconexión automática en 4-5 segundos.

**Acceso con/sin credenciales:** acceso exitoso con credenciales correctas desde un dispositivo en la misma WLAN; rechazado y con reintento de login ante credenciales incorrectas.

**Independencia de hilos:** bajo carga del servidor web (múltiples solicitudes seguidas), las lecturas de sensores por Serial continuaron sin detenerse, con una variación menor en el tiempo de respuesta.

### 3.8 Repetibilidad, precisión y desempeño

**HC-SR04 (5 tomas, misma distancia):** 50.09, 50.35, 50.09, 51.29, 50.22 cm (promedio 50.41 cm). Cuatro de cinco lecturas dentro de ±0.3 cm; una lectura atípica (51.29 cm), consistente con la variabilidad conocida del ultrasonido ante reflexiones erráticas — justifica el filtro de mediana ya aplicado en el firmware.

**BME280 (5 tomas de temperatura):** 24.15, 24.16, 24.17, 24.14, 24.13 °C (rango de 0.04°C). El instrumento de referencia se mantuvo fijo en 24.1°C, probablemente por menor resolución o frecuencia de actualización. Error frente a referencia: ~0.2%.

**Consumo energético (estimación teórica, sin multímetro disponible):**

| Componente | Consumo típico |
|---|---|
| ESP32 (WiFi activo) | ~180 mA |
| BME280 | ~1 mA |
| HC-SR04 (promediado) | ~1-2 mA |
| OLED SSD1306 | ~20 mA |
| LED individual | ~10 mA |
| Buzzer activo | ~25 mA |

Consumo total estimado: ~213 mA (NORMAL), ~238 mA (CRITICO) — incremento de ~12% en episodios de alerta. A 5V: ~1.07W (NORMAL), ~1.19W (CRITICO). Con batería de referencia de 10,000 mAh, autonomía estimada ≈ 47 horas en operación normal.


### 3.9 Evidencias

Las siguientes imagenes muestran el proceso para llevar a cabo alguna de las pruebas presentadas anteriormente a una escala menor a comparación del video final y entregable pero sin comprometer la validez de los datos y comprometer el funcionamiento del prototipo, ademas de las imagenes adjuntadas mas adelante el video final sigue una metodologia parecida para mostrar los resultados de este segundo corte esto para demostrar de que las pruebas se hicieron de manera honesta y transparente asi mismo con la recoleccion de datos que es verdadera gracias al buen desarrollo de las pruebas

**USO DE UN SECADOR PARA GENERAR CALOR**

<img width="1400" height="600" alt="WhatsApp Image 2026-10-02 at 22 56 11" src="https://github.com/user-attachments/assets/694f7c2a-af44-44c7-b6b5-71629c92ca09" />

**USO DEL CONGELADOR PARA GENERAR FRIO**

<img width="1400" height="600" alt="WhatsApp Image 2026-10-02 at 22 56 12" src="https://github.com/user-attachments/assets/8a9bccf3-fb4b-4806-9b05-27133b331b90" />

**PRUEBA DE NIVEL DEL AGUA A BAJA ESCALA**

<img width="800" height="1200" alt="WhatsApp Image 2026-10-02 at 22 56 12 (1)" src="https://github.com/user-attachments/assets/00d2f699-2a74-4a3f-9b51-c2c33da88b73" />


**Aclaración** En el banco de pruebas se utilizo un diferente "tanque" de agua que en el mostrado en el demo de funcionamiento del prototipo del video final, esto no quiere decir que tanto las pruebas o el demo no son acordes con las mediciones ni con los datos recolectados ya que la lógica del prototipo usa la distancia para sacar el nivel del agua dependiendo del tanque gracias a porcentajes, solo se hizo un cambio correspondiente en una variable del código que trata sobre la distancia que hay desde el sensor hasta el final del tanque, solo con ese cambio la lógica del prototipo se desenvuelve exactamente igual para ambos casos.


---

## 4 Resultados iniciales (Challenge #1, simulación Wokwi)

Se conserva como evidencia histórica de la evolución del proyecto:

| Caso | Nivel (%) | Temp (°C) | Humedad (%) | LDR | Score | Estado esperado | Estado obtenido |
|---|---|---|---|---|---|---|---|
| 1 - Alerta | 76.68 | 22.39 | 47.95 | 159 | 0.80 | Amarillo | ALERTA ✅ |
| 2 - Crítico | 0.00 | 22.40 | 47.96 | 1712 | 1.70 | Rojo+buzzer | CRITICO ✅ |

<img width="352" height="483" alt="Captura de pantalla 2026-08-22 171654" src="https://github.com/user-attachments/assets/d48c3ce3-6cc6-47ea-9f56-0cf59199e363" />

---

## 3.10 Banco de pruebas del Challenge #3: ecosistema conectado

### 3.10.1 Configuración experimental

| Elemento | Configuración usada |
|---|---|
| Nodo | ESP32 DevKit con HC-SR04, BME280, LDR, OLED, LEDs y buzzer; tanque de maqueta de 40 cm (`ALTURA_TANQUE_CM = 40.0`) |
| Red | Hotspot Wi-Fi como "WLAN del sitio"; broker encontrado por mDNS (`gateway-hidrico.local`) |
| Gateway | Raspberry Pi 5 con Mosquitto 2.0.21 y `gateway.py` como servicio systemd; SQLite en modo WAL |
| Nube | Ubidots STEM, dispositivos `nodo01` y `nodo01-ctrl`. Intervalo de reenvío de **60 s en las pruebas y el video** (300 s en operación) |
| IA | `ia_modulo.py` con Gemini `gemini-3.5-flash-lite`; en operación cada 15 min, y ejecutado a mano con `--una-vez` durante la demostración |
| Periodos | Telemetría MQTT cada 10 s; medición local cada 2 s |

### 3.10.2 Recolección de datos reales (línea base para la IA)

Antes de conectar todo, el ESP32 registró sus lecturas en su memoria flash (`/datos.csv` en LittleFS, una fila cada 30 s) sin depender de Wi-Fi ni de la Raspberry. El CSV final se descargó desde el tablero local (`/api/datos.csv`) y se cargó a SQLite con `importar_csv.py`. Informe de importación del 9 de noviembre de 2026:

| Indicador | Resultado |
|---|---|
| Filas leídas | **743** |
| Con hora propia (NTP) / reconstruida / sin hora | 739 / 2 / 2 (las 2 sin hora se excluyen del análisis temporal) |
| Filas rechazadas por formato | **0** |
| Filas con falla de sensor (`fallo_hcsr04` o `fallo_bme280`) | **0** |
| Intervalo de registro | 30 s |
| Tramos recolectados | 1 nov, 3:46–5:38 p. m. · 5 nov, 10:23 a. m.–12:16 p. m. · 7 nov, 1:49–2:50 p. m. · 8 nov, 4:06–5:30 p. m. (≈ 6,2 h en total) |
| Prueba de idempotencia (segunda importación del mismo archivo) | **0 insertadas, 743 ya existentes**: no se duplicó ningún dato |

> *[Opcional: agregar aquí una gráfica o tabla de nivel, temperatura y humedad de la recolección (mín., máx., media por tramo) generada desde `datos_finales_recoleccion.xlsx`.]*

### 3.10.3 Pruebas funcionales y resultados

Las pruebas P1 a P7 se ejecutaron el **13 de noviembre de 2026** y quedaron registradas en el video de validación y en el log del gateway.

| # | Prueba | Procedimiento | Resultado esperado | Resultado obtenido | Evidencia |
|---|---|---|---|---|---|
| P1 | Publicación MQTT desde el ESP32 | Encender el nodo y observar el Monitor Serial | Publicación cada 10 s con el JSON completo | ✅ `MQTT publish OK: {"seq":…,"temp_c":22.02,…}`. Lecturas en estado NORMAL: 22.02 °C, nivel 86.79 %, ET₀ 0.39 mm/día, distancia 5.28 cm | Video (monitor serial) |
| P2 | Recepción, validación y guardado en SQLite | Observar el log del gateway | Una fila guardada por mensaje, con `seq` consecutivo | ✅ `Guardada seq=360…380 origen=mqtt`, una cada ~10 s, sin avisos de hueco de `seq` | Video (consola del gateway) |
| P3 | Cálculo de la tasa de descenso | Forzar una caída del nivel y observar `tasa` | Tasa negativa ante el descenso | ✅ Con la caída simulada (`nivel=0`, `estado=2` en seq 360–361) la tasa llegó a **−45.1 %/h**. Ver el análisis en 3.10.4 | Log del gateway |
| P4 | Reenvío a Ubidots (periódico y por evento) | Observar `[reenvio]` y el dashboard | Envío inmediato al cambiar el estado y luego uno cada intervalo | ✅ `Enviada a Ubidots la fila id=2333 … por cambio de estado/fallo` (13:14:34), y luego ids 2339, 2345 y 2351 a las 13:15:34, 13:16:34 y 13:17:35 (**cada 60 s**, el intervalo de prueba) | Log + dashboard |
| P5 | Cambio de estado en el tablero global | Provocar el estado CRÍTICO | El indicador "Estado del tanque" pasa a CRÍTICO (rojo) | ✅ Pasó de *Normal* (verde, nivel 86.8 %) a *Crítico* (rojo, nivel 0.0) | Video (Ubidots) |
| P6 | Notificaciones por correo | Revisar la bandeja de las autoridades | Un correo por cada cambio de estado o de falla | ✅ Llegaron: *ALERTA – Tanque nodo01 en riesgo*, *CRÍTICO – Tanque nodo01*, *Sale de CRÍTICO*, *Normalizado*, *FALLA DE SENSOR – nodo01* y *Sensor recuperado – nodo01* | Video (Gmail) |
| P7 | Módulo de IA | Ejecutar `ia_modulo.py --una-vez` y observar el gateway y Ubidots | Resultado recibido y reenviado a `nodo01-ctrl` | ✅ `Resultado de IA recibido (fuente=estadistica+llm)` y `IA reenviada a nodo01-ctrl: horas_a_critico=-1`. Recomendación en el tablero: *"El nivel del tanque está en 86.8 % con riesgo 24h bajo. Mantener la vigilancia en el suministro municipal."* | Log + dashboard |
| P8 | Silenciar la alarma desde Ubidots | Activar el interruptor `silenciar_alarma` con la alarma sonando | El buzzer se apaga, el serial muestra `Alarma silenciada: SI` y el interruptor vuelve a 0 | *[completar: se demostrará en vivo en la sustentación; agregar pantallazo del log `SILENCIAR: Ubidots=1.0 -> publicado…` si se captura antes]* | Sustentación |
| P9 | Falla de sensor | Desconectar el HC-SR04 o el BME280 | `null` en los campos afectados, `fallo_sensor = 1` en Ubidots y correo de falla | ✅ Correos de *FALLA DE SENSOR* y *Sensor recuperado* recibidos; widget "Fallo de sensor" en *Sensores OK* tras la recuperación | Gmail + dashboard |
| P10 | Seguridad del broker | Intentar conectar sin usuario, o con `esp32` a un tópico no permitido | Conexión rechazada / publicación descartada | *[completar si se probó: p. ej. `mosquitto_pub` sin credenciales → "not authorised"]* | — |
| P11 | Tolerancia a la caída de internet | Desconectar la Raspberry de internet unos minutos | Las filas quedan con `enviado_nube = 0` y se envían al volver, con su hora original | *[completar si se probó]* | — |

### 3.10.4 Análisis de resultados

- **Cadena completa validada.** Las pruebas P1–P7 y P9 muestran el flujo completo: sensor → ESP32 → MQTT → validación → SQLite → Ubidots → correo, más el resultado de la IA. Cada eslabón deja evidencia propia (serial, log del gateway, dashboard y bandeja de correo).
- **Reenvío por evento.** El primer envío después del cambio a CRÍTICO salió *en el mismo segundo* en que el gateway recibió la lectura (13:14:34), sin esperar el intervalo. Eso confirma que una autoridad se entera de un cambio de estado de inmediato aunque el reenvío periódico sea cada 5 min.
- **Sensibilidad de la tasa a lecturas atípicas (hallazgo).** Las dos lecturas en 0 % de la caída simulada hicieron que la regresión de 30 min diera −45 %/h. Después, aunque el nivel volvió a 86.8 %, la tasa fue bajando poco a poco (−43 → −36 → −27 → −12 %/h en unos 3 min), a medida que la ventana acumulaba lecturas normales. La pendiente por mínimos cuadrados es sensible a valores atípicos. En un tanque real el nivel no cae 86 puntos en 10 s, así que una lectura así debería tratarse como atípica. Se deja como mejora en la [Autoevaluación](04‐Autoevaluacion).
- **Desfase de la recomendación de la IA.** En el video, el tablero muestra *Crítico* mientras la recomendación todavía habla del 86.8 %. **Es el comportamiento esperado del diseño:** la IA se consulta cada 15 min (o a mano con `--una-vez`), no en cada lectura. La caída de 86 % a 0 % en segundos es una condición forzada para la demostración. En un tanque real el descenso es gradual (horas o días), así que la actualización cada 15 min es suficiente y evita gastar la cuota de la API. Los indicadores críticos (estado, alarma y correo) **no dependen de la IA** y reaccionan al instante.
- **`horas_a_critico = -1`.** El módulo de IA solo estima el plazo si hay un **descenso claro**: una pendiente Theil-Sen negativa con su intervalo de confianza del 95 % entero por debajo de 0, una caída mayor que el doble del ruido del sensor y al menos 12 lecturas. Con menos de 3 h de datos, además, la caída debe ser de 3 % o más. En la lectura en vivo de la demostración el nivel estaba estable en 86.8 %, así que devolvió `null`, que el gateway traduce a −1 para Ubidots. Es una salida conservadora: la IA prefiere no estimar antes que estimar mal.
