# 5. Conclusiones, retos, trabajo futuro y referencias

## 5.1 Conclusiones
- Es posible implementar un sistema de alerta temprana de riesgo hídrico completamente local (sin redes), cumpliendo la restricción técnica del reto, usando clasificación por variable y fusión ponderada de cuatro señales físicas de bajo costo.
- Separar cada variable en su propio sub-puntaje de riesgo discreto (en vez de un único índice continuo) facilita la depuración y la calibración incremental en Wokwi, aunque reduce ligeramente la granularidad frente a un modelo continuo.
- Anclar los umbrales climáticos (temperatura, humedad) a datos reales del IDEAM y la UNAL, en vez de valores arbitrarios, permite justificar el diseño con evidencia trazable ante el jurado.
- Documentar explícitamente la sustitución BME280 → DHT22 + BMP180, y el uso de un módulo LDR digital calibrado por hardware en vez de un umbral analógico en software, demuestra manejo transparente de las limitaciones y decisiones del entorno de desarrollo, sin comprometer la validez de la lógica de decisión.

## 5.2 Retos durante el desarrollo
- Adquisición física de un modulo de medición de radiación solar: Este sensor no se consiguio (principalmente por el precio), pero fue solucionado con la compra del LDR.
- El BME280 no está disponible como componente en Wokwi, lo que exigió sustituirlo por DHT22 + BMP180 sin alterar los umbrales de temperatura/humedad ya definidos.
- Definición de umbrales climáticos representativos sin datos propios de campo, resuelta usando referencias del IDEAM, la UPME y la UNAL.
- Diferenciar claramente qué constantes están basadas en literatura y cuáles son decisiones operativas del equipo
 (ver [página 3](03‐Configuracion‐Experimental‐y‐Calibracion)).

## 5.3 Trabajo futuro
- Corregir el manejo de fallos del HC-SR04 para que detecte de mejor manera el nivel del agua (ver [Autoevaluación](04‐Autoevaluacion)).
- Agregar filtrado (mediana o promedio) a las lecturas del HC-SR04 para mayor estabilidad en hardware físico.
- Calibrar `TEMP_RIESGO`, `HUM_ALERTA`, `HUM_CRITICA` y el trimmer del módulo LDR con datos reales de varios días de operación en el punto de despliegue.
- Guardar un registro histórico de los datos medidos mediante el uso de redes.

## 5.4 Referencias

[1] Infobae, "¿Cuál es la temperatura promedio en Bogotá?," Infobae Colombia, jul. 09, 2026. [En línea]. Disponible: https://www.infobae.com/colombia/2026/07/09/cual-es-la-temperatura-promedio-en-bogota/

[2] Oficina de Gestión Ambiental (OGA), Universidad Nacional de Colombia, sede Bogotá, "Humedad Relativa." [En línea]. Disponible: https://ogabogota.unal.edu.co/humedad-relativa/

[3] Energía Solar Colombia, "Tablas de radiación solar en Colombia," con datos base del Atlas de Radiación Solar UPME/IDEAM (2005) y series TerraClimate (1980–2020) de la UPME. [En línea]. Disponible: https://energiasolarcolombia.com/radiacion-solar/tablas-de-radiacion-solar-en-colombia/

[4] Instituto de Hidrología, Meteorología y Estudios Ambientales (IDEAM), "Hoja metodológica del Índice de Uso del Agua (IUA), versión 1.3," 2023. [En línea]. Disponible: https://bart.ideam.gov.co/indiecosistemas/ind/agua/hm/HM_IUA.pdf — usada como referencia metodológica para el enfoque de clasificación gradual del riesgo (ver [página 3](03‐Configuracion‐Experimental‐y‐Calibracion), sección 3.1.2).

[5] Caracol Radio, "Fenómeno del Niño: los municipios en Cundinamarca con mayor riesgo de desabastecimiento de agua," [En línea]. Disponible: https://caracol.com.co/2026/06/16/fenomeno-del-nino-los-municipios-en-cundinamarca-con-mayor-riesgo-de-desabastecimiento-de-agua/

[6] Enunciado Challenge #1, IoT 262, Universidad de La Sabana, 2026-2.