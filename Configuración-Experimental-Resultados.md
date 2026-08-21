<html>
<body>
<!--StartFragment--><html><head></head><body><h1>3. Configuración Experimental, Resultados y Análisis</h1>
<h2>3.1 Montaje Experimental</h2>
<p><strong>Estado actual del hardware:</strong></p>

Componente | Función | Estado
-- | -- | --
ESP32 | Microcontrolador principal | ✅ Funcionando
HC-SR04 | Medición de nivel/distancia de agua | ✅ Funcionando
BME280 | Temperatura, humedad, presión atmosférica | ✅ Funcionando
OLED (I2C) | Visualización en tiempo real | ✅ Funcionando
LDR | Radiación solar (proxy evaporación potencial) | ⏳ En integración
Buzzer | Alarma física in situ | ⏳ En integración


<p><em>(Ya tienen esta lógica funcionando para los 3 estados — documentar aquí los umbrales exactos usados y cómo entra la radiación solar/LDR en la decisión final una vez integrado)</em></p>
<h2>3.3 Resultados</h2>
<p><em>(Completar con datos reales de pruebas: tablas o gráficas de lecturas del sensor de nivel/BME en distintos escenarios simulados, tiempos de respuesta de la alarma, consumo energético medido, etc.)</em></p>
<h2>3.4 Análisis de Resultados</h2>
<p><em>(Completar: ¿la lógica de fusión detectó correctamente los 3 estados? ¿hubo falsos positivos/negativos? ¿qué tan sensible es el sistema a variaciones bruscas de temperatura vs. nivel de agua?)</em></p></body></html><!--EndFragment-->
</body>
</html>