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