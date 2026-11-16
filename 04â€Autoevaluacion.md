# 4. Autoevaluación del protocolo de pruebas

## 4.1 Autoevaluación heredada de Challenge #1 (con seguimiento)

- **Cobertura:** el protocolo original de Challenge #1 cubría los tres estados de alerta, pero no el fallo del HC-SR04. Se predijo por escrito que un timeout del sensor (`duracion == 0`) produciría un `nivelPorc` de 100% falso — **este comportamiento se confirmó experimentalmente en el banco de pruebas de Challenge #2** (ver [página 3, sección 3.7](03‐Configuracion‐Experimental‐y‐Calibracion)). Sigue siendo una limitación de seguridad pendiente de corregir.
- **Filtrado del HC-SR04:** en Challenge #1 se identificó la ausencia de filtrado como limitación y trabajo futuro. **Ya fue corregido en Challenge #2**: el firmware actual aplica una mediana de 5 lecturas por ciclo, reduciendo el efecto de lecturas erráticas puntuales (confirmado en la prueba de repetibilidad, sección 3.8).
- **Limitación reconocida (umbrales climáticos):** los umbrales de temperatura y humedad siguen basados en datos históricos de referencia (IDEAM, OGA-UNAL), no en mediciones propias de campo durante varios días.
- **Sustitución de sensor en simulación:** se mantiene la sustitución BME280 → DHT22+BMP180 únicamente en el entorno de simulación Wokwi; el montaje físico real usa BME280 desde Challenge #1.

## 4.2 Autoevaluación del banco de pruebas de Challenge #2

- **Cobertura de los 5 bloques mínimos exigidos:** el banco de pruebas cubrió calibración, emulación acelerada, validación de fusión/umbrales, notificación, robustez y repetibilidad — los 6 bloques identificados a partir del enunciado.
- **Limitación (higrómetro de referencia):** se usó un higrómetro digital comercial, no un instrumento certificado de laboratorio; el error reportado en calibración de humedad debe leerse con ese margen de incertidumbre adicional.
- **Limitación (consumo energético):** al no contar con multímetro ni medidor de energía físico, la sección 3.8 (consumo) se basó en una estimación teórica por datasheet, no en una medición directa.
- **Limitación (ventana de Tmax/Tmin sin RTC):** el tracking de temperatura máxima/mínima depende de una ventana de tiempo por software (`VENTANA_TMAX_TMIN_MS`), no de un ciclo calendario real, por ausencia de un módulo RTC. Durante las pruebas de emulación acelerada esta ventana se acortó deliberadamente (de 24h a 5 min), lo cual es válido metodológicamente pero debe leerse como una condición de prueba, no de operación normal.
- **Limitación (aislamiento del ET₀ como variable única de riesgo):** no se logró un escenario de prueba completamente limpio donde solo el ET₀ estuviera en riesgo y las demás variables en rango normal, porque humedad baja y ET₀ alto están intrínsecamente correlacionados en el modelo de Turc. Se documenta como una limitación conocida del diseño experimental, no como un fallo del sistema.
- **Hallazgo nuevo de robustez (BME280 desconectado):** el sistema no valida rangos físicos de las lecturas de sensores; ante una desconexión, se propagan al algoritmo de fusión valores físicamente imposibles (temperatura ~100°C, presión negativa) sin activar ningún estado de error. Se identifica como limitación de diseño relevante para trabajo futuro.
- **Repetibilidad parcial:** por restricciones de tiempo, la repetición de mediciones (Bloque 6) se limitó a una sola variable por sensor (HC-SR04 y BME280), con 5 repeticiones cada una, en vez de repetir sistemáticamente todas las variables del sistema.

## 4.3 Mejora futura del protocolo de pruebas

- Incorporar un módulo RTC para permitir pruebas de ET₀ bajo ciclos térmicos reales de 24 horas, sin necesidad de acortar la ventana artificialmente.
- Medir consumo energético con instrumentación real (multímetro o medidor USB de energía) en vez de estimación teórica.
- Diseñar un escenario de prueba que permita variar humedad y amplitud térmica de forma independiente, para aislar mejor el efecto del ET₀ en el score final.
- Agregar validación de rango físico en las lecturas de sensores (`isnan()`, límites físicos razonables) y activar un estado de error explícito ante lecturas inválidas, en vez de dejar que se propaguen al algoritmo de fusión.

## 4.4 Autoevaluación del banco de pruebas del Challenge #3

**Lo que se cubrió bien**
- Se validó la **cadena completa** de extremo a extremo, con evidencia independiente en cada eslabón (Monitor Serial, log del gateway, dashboard de Ubidots y bandeja de correo). No se probaron los componentes solo por separado.
- La línea base de la IA usa **datos reales del prototipo** (743 filas, unas 6,2 h repartidas en 4 días y franjas horarias distintas), no datos sintéticos. La importación se verificó con un informe de calidad y una prueba de idempotencia.
- Se probó el caso de **falla de sensor** de punta a punta (correos de falla y recuperación).

**Seguimiento de limitaciones anteriores**
- *Falso 100 % del HC-SR04 (Challenge #1 y #2):* **corregido en parte.** Ahora el ESP32 marca `fallo_hcsr04 = true` y envía `nivel_pct = null`, de modo que el gateway, Ubidots y la IA ya no reciben un dato falso. Pero **la fusión local del ESP32 sigue usando el nivel calculado con `distancia = −1`**: (40 − (−1)) / 40 → 102,5 %, que se recorta a 100 %. Para la alarma local, el tanque se ve "lleno" durante la falla.
- *BME280 desconectado:* **corregido en parte.** El ESP32 detecta `NaN` y envía `null` con `fallo_bme280 = true`. En la fusión local, las comparaciones con `NaN` dan falso, así que temperatura, humedad y ET₀ aportan riesgo 0 y el riesgo se **subestima** durante la falla.
- *Histórico no persistente (Challenge #2):* **corregido.** Ahora todo queda en SQLite en el gateway y en el CSV de la flash del ESP32.

**Limitaciones nuevas**
- **Caída forzada en la demostración.** La caída de 86 % a 0 % en segundos no es realista. Sirve para mostrar el cambio de estado, pero no valida la estimación de `horas_a_critico`, que necesita un descenso claro y sostenido (más de 3 h, o una caída de al menos 3 % si la ventana es más corta). Esa función de la IA **no quedó validada experimentalmente** con un descenso real.
- **Desfase de la IA.** La recomendación se actualiza cada 15 min, así que durante unos minutos puede no coincidir con el estado actual (se vio en el video). Es una decisión de diseño (costo y cuota de la API), pero debe aclararse a los usuarios.
- **Tasa sensible a lecturas atípicas.** Dos lecturas en 0 % llevaron la tasa a −45 %/h, y tardó varios minutos en normalizarse (sección 3.10.4).
- **Pruebas sin registrar.** El silenciado remoto desde Ubidots (P8), la seguridad del broker (P10) y la tolerancia a la caída de internet (P11) están implementados en el código, pero no quedaron registrados como evidencia en esta Wiki. P8 se demostrará en vivo en la sustentación.
- **Tramo local sin cifrar.** ESP32 → Mosquitto usa MQTT sin TLS (puerto 1883). Se protege con usuario, clave y ACL, pero dentro de la WLAN alguien podría ver el tráfico.
- **Credenciales en el firmware.** Las claves de Wi-Fi, del tablero local y de MQTT están escritas como `#define` en el `.ino`. En los anexos de esta Wiki se ocultaron (`********`).
- **Arranque frágil.** Si el BME280 o la OLED no responden al encender, `setup()` se queda en `while (1)`. El nodo no se conecta a MQTT ni reporta nada, aunque el resto del sistema sí sabe manejar una falla del BME280 en funcionamiento.
- **Escala.** Las pruebas se hicieron con un solo nodo. El esquema de tópicos permite más nodos, pero no se probó la carga del gateway ni los límites del plan STEM con varios.

## 4.5 Mejora futura del protocolo de pruebas (Challenge #3)
- Ejecutar una prueba de **descenso gradual real** (vaciar el tanque de maqueta de forma controlada durante más de 3 h) para validar `horas_a_critico` contra el tiempo real hasta el 30 %.
- Registrar con capturas las pruebas P8, P10 y P11, y medir la **latencia** de extremo a extremo (tiempo desde el cambio físico hasta el correo).
- Contar los mensajes perdidos (`estado_seq["perdidos"]`) durante una corrida larga para estimar la confiabilidad del enlace MQTT con QoS 0.
- En el firmware, excluir de la fusión local las variables con falla (o forzar ALERTA ante una falla) y reemplazar el `while (1)` del arranque por un modo degradado que siga publicando la falla.
- En el gateway, descartar lecturas atípicas antes de la regresión (por ejemplo, un cambio de nivel físicamente imposible en 10 s) o usar la misma regresión robusta Theil-Sen que ya usa el módulo de IA, para que `tasa_nivel` (Ubidots) y la tasa de la IA no puedan diferir tanto ante lecturas atípicas.
