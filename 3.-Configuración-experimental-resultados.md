# 3. Configuración Experimental, Resultados y Análisis
 
## 3.1 Montaje Experimental
 
**Estado actual del hardware:**
 
| Componente | Función | Estado |
|---|---|---|
| ESP32 | Microcontrolador principal | ✅ Funcionando |
| HC-SR04 | Medición de nivel/distancia de agua | ✅ Funcionando |
| BME280 | Temperatura, humedad, presión atmosférica | ✅ Funcionando |
| OLED (I2C) | Visualización en tiempo real | ✅ Funcionando |
| LDR | Radiación solar (proxy evaporación potencial) | ⏳ En integración |
| Buzzer | Alarma física in situ | ⏳ En integración |
 
_(Foto del montaje — pueden usar la que ya tienen del OLED mostrando Temp/Presión/Humedad/Distancia/Nivel)_
 
## 3.2 Condiciones de Prueba / Escenarios
 
| Estado | Umbral definido | Comportamiento esperado |
|---|---|---|
| Normal | _(ej. Nivel mayor a X cm)_ | OLED muestra datos en verde/normal, sin alarma |
| Crítico | _(ej. Nivel entre Y cm y X cm)_ | OLED alerta visual, buzzer intermitente |
| Riesgo | _(ej. Nivel menor o igual a Y cm)_ | OLED alerta máxima, buzzer continuo |
 
_(Ya tienen esta lógica funcionando para los 3 estados — documentar aquí los umbrales exactos usados y cómo entra la radiación solar/LDR en la decisión final una vez integrado)_
 
## 3.3 Resultados
 
_(Completar con datos reales de pruebas: tablas o gráficas de lecturas del sensor de nivel/BME en distintos escenarios simulados, tiempos de respuesta de la alarma, consumo energético medido, etc.)_
 
## 3.4 Análisis de Resultados
 
_(Completar: ¿la lógica de fusión detectó correctamente los 3 estados? ¿hubo falsos positivos/negativos? ¿qué tan sensible es el sistema a variaciones bruscas de temperatura vs. nivel de agua?)_