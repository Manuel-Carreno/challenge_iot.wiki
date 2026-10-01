# 5. Conclusiones, retos, trabajo futuro y referencias

## 5.1 Conclusiones

- Es posible implementar un sistema de alerta temprana de riesgo hídrico con notificación local (LEDs, buzzer, OLED) y un tablero de control web embebido dentro de la misma WLAN del sitio, sin depender de infraestructura de red externa ni de MQTT, cumpliendo las restricciones técnicas de Challenge #2.
- Incorporar la evapotranspiración potencial (ET₀) mediante el modelo de Turc permitió aprovechar variables ya medidas (temperatura, humedad) sin requerir sensores adicionales (piranómetro, anemómetro), respondiendo directamente a la retroalimentación recibida en Challenge #1.
- Migrar la medición de un `loop()` secuencial a una arquitectura de dos tareas de FreeRTOS en los dos núcleos del ESP32 permitió cumplir el requisito técnico de medición en hilo separado, y además demostró en las pruebas de robustez que la actividad de red no interfiere con la frecuencia de muestreo de los sensores.
- El banco de pruebas confirmó experimentalmente una limitación que ya se había anticipado por escrito en la autoevaluación de Challenge #1 (el falso 100% del HC-SR04 ante fallo de sensor), y además reveló una nueva (el BME280 desconectado produce valores físicamente imposibles sin ser detectado) — ambos hallazgos quedan documentados como trabajo futuro concreto.
- Anclar los umbrales climáticos y el modelo de ET₀ a fuentes técnicas trazables (IDEAM, OGA-UNAL, FAO 56, Turc 1961) permite justificar el diseño con evidencia ante el jurado, en vez de constantes arbitrarias.

## 5.2 Retos durante el desarrollo

- Elegir un modelo de evapotranspiración que usara variables ya medidas por el prototipo, sin agregar sensores nuevos ni una complejidad de implementación inmanejable en el tiempo disponible — resuelto con el modelo de Turc, que incorpora humedad además de temperatura sin requerir viento.
- Migrar la arquitectura del firmware de un `loop()` simple a dos tareas de FreeRTOS sincronizadas por mutex, sin introducir condiciones de carrera sobre los datos compartidos con el servidor web.
- Conseguir un instrumento de referencia de humedad (higrómetro) para poder calibrar esa variable, que en Challenge #1 se había dejado como limitación por falta del instrumento.
- Diseñar pruebas de emulación acelerada que forzaran condiciones extremas en minutos en vez de horas, sin perder de vista que algunos resultados (como la sobreestimación del ET₀) son artefactos del método de prueba y no fallas del sistema.
- Coordinar el banco de pruebas entre los horarios disponibles del equipo y el acceso al prototipo físico, terminado en distintas sesiones.

## 5.3 Trabajo futuro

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