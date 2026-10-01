# 6. Mejoras respecto al Challenge #1

Esta sección documenta explícitamente cómo el equipo abordó y corrigió las deficiencias y la retroalimentación recibida en el Challenge #1.

## Resumen de cambios

| Cambio | Motivo |
|---|---|
| Cálculo de evapotranspiración potencial (ET₀) | Retroalimentación directa del docente: era una de las variables más importantes del reto y el prototipo no la medía ni la usaba |
| Servidor web embebido (tablero de control) | Requisito técnico nuevo de Challenge #2, no existía en Challenge #1 |
| Medición en hilo separado (FreeRTOS, doble núcleo) | Restricción técnica explícita de Challenge #2 (medición desde ISR o hilo distinto al principal) |
| Alarma silenciable desde el tablero, con rearme automático | Requisito del tablero de control (desactivación de alarmas físicas) |
| Prototipo integrado en carcasa | Requisito de entrega de Challenge #2 (no se acepta montaje suelto en protoboard como entrega final) |

La corrección más significativa, y en la que se centra el resto de esta sección, es la incorporación de la evapotranspiración potencial al sistema.

---

## Corrección principal: incorporación de la evapotranspiración potencial (ET₀)

### Qué señaló el docente

En Challenge #1, el prototipo medía nivel de agua, temperatura, humedad y luz, pero **no calculaba evapotranspiración potencial en ningún punto del firmware**, a pesar de que la pregunta guía del reto la identifica explícitamente como una de las variables meteorológicas críticas a monitorear. El docente recomendó investigar un modelo adecuado e incorporarlo, aprovechando en lo posible las variables que el sistema ya medía, en lugar de depender de sensores adicionales.

### Por qué es importante para el problema que se está resolviendo

El contexto del reto señala que la crisis hídrica de la Sabana Centro no se explica solo por la caída de las precipitaciones, sino también por **un incremento acelerado de la evaporación por radiación solar**. Un sistema que solo mide "cuánta agua hay ahora" pero no "qué tan rápido se está perdiendo" da una imagen incompleta del riesgo: un tanque con nivel aceptable puede estar en riesgo crítico si la tasa de evaporación es muy alta y sostenida, especialmente en un escenario de Fenómeno de El Niño. Por eso el ET₀ no es una variable decorativa: es la que conecta la medición puntual de nivel con la dinámica real de pérdida de agua en el tiempo.

### Investigación de modelos considerados

| Modelo | Variables requeridas | Ventaja | Por qué se descartó / aceptó |
|---|---|---|---|
| **Penman-Monteith (FAO 56)** | Temperatura, humedad, radiación solar medida, **velocidad del viento** | Método de referencia internacional, el más preciso | Descartado: requiere anemómetro, sensor no contemplado ni adquirido |
| **Hargreaves-Samani** | Solo temperatura (Tmax, Tmin) | Muy simple, no requiere sensores adicionales | Descartado como opción única: no usa ninguna otra variable ya medida (como la humedad), sin responder a la recomendación de aprovechar variables ya implementadas |
| **Turc (1961), con corrección de humedad de Xu & Singh (2000)** | Temperatura, radiación solar (puede estimarse), humedad relativa | Incorpora humedad relativa además de temperatura, sin requerir viento | **Seleccionado** |

Se eligió el modelo de Turc porque es el único de los tres que aprovecha una variable adicional ya medida por el prototipo (la humedad relativa del BME280), sin necesitar hardware nuevo, manteniendo una complejidad de implementación manejable en el tiempo disponible.

### La fórmula y cómo funciona
ET0 = 0.013 × (Tmedia / (Tmedia + 15)) × (Rs + 50) × K


donde:

- **Tmedia**: temperatura media diaria (°C), promedio entre Tmax y Tmin de la ventana de tiempo.
- **Rs**: radiación solar estimada (en cal/cm²/día, unidades originales del modelo de Turc).
- **K**: factor de corrección por humedad relativa. K = 1 si la humedad media es ≥ 50%; si es menor, `K = 1 + (50 − RH) / 70`, aumentando el ET₀ cuando el aire está más seco.

Como el prototipo no cuenta con piranómetro, **Rs se estima matemáticamente**, no se mide, en dos pasos estándar de la literatura agrometeorológica (FAO, Irrigation and Drainage Paper 56):

1. **Radiación extraterrestre (Ra):** se calcula a partir de la latitud del sitio (fija) y el día del año, con la ecuación astronómica estándar de la FAO — no depende de ningún sensor.
2. **Radiación solar estimada (Rs):** se obtiene de Ra y de la amplitud térmica diaria (Tmax − Tmin), bajo el principio de que mayor diferencia entre temperatura máxima y mínima corresponde a cielos más despejados y, por tanto, mayor radiación solar recibida. Es la misma lógica de estimación de radiación del modelo Hargreaves-Samani, reutilizando el mismo tracking de Tmax/Tmin.

### Cómo se integró al firmware

- Se agregó el tracking de temperatura máxima y mínima dentro de una ventana de tiempo (sin RTC disponible, la ventana se define por software — ver limitación en [Autoevaluación](04‐Autoevaluacion)).
- Se implementaron las funciones de cálculo de Ra, Rs y ET₀ como funciones puras, ejecutadas en cada ciclo de medición.
- El ET₀ se incorporó como una quinta variable de riesgo al algoritmo de fusión, con umbrales de alerta (3.0 mm/día) y crítico (4.5 mm/día), redistribuyendo los pesos para que represente un 20% de la decisión final (ver [Solución Propuesta](02‐Solucion‐Propuesta)).
- El valor se muestra en tiempo real en el OLED y en el tablero de control web, en mm/día.

### Validación

La incorporación del ET₀ se validó en el banco de pruebas del proyecto (ver [Configuración Experimental y Banco de Pruebas](03‐Configuracion‐Experimental‐y‐Calibracion)), donde se comprobó que el cálculo reproduce consistentemente lo esperado por la fórmula, que efectivamente incide en el estado final del sistema (casos documentados donde fue el factor que elevó el estado de ALERTA a CRITICO), y que bajo emulación acelerada el modelo sobreestima el ET₀ frente a lo esperable en un ciclo diario real — limitación conocida y documentada del método de prueba, no del modelo en condiciones normales.

### Limitaciones reconocidas

- La radiación solar no se mide directamente, se estima a partir de temperatura.
- Sin RTC, el tracking de Tmax/Tmin depende de una ventana de software, no de un ciclo calendario real de 24 horas.
- El modelo de Turc fue diseñado para climas húmedos a escala diaria; su comportamiento bajo cambios de temperatura muy rápidos y artificiales no refleja su comportamiento en campo.

---

## Otras mejoras del Challenge #2

### Tablero de control web embebido

Servidor web (`AsyncWebServer`) alojado directamente en el ESP32, sin infraestructura externa ni MQTT. Muestra el valor actual de cada variable (incluido el ET₀), un histórico reciente, y permite silenciar la alarma física desde la interfaz. Acceso protegido con autenticación (usuario/clave), alcanzable solo por dispositivos de la WLAN local.

### Medición en hilo separado

Migración de un `loop()` secuencial a dos tareas de FreeRTOS en los dos núcleos del ESP32: una dedicada a medición y cálculo del algoritmo de fusión (incluido el ET₀), otra al servidor web y la conexión WiFi, sincronizadas con un mutex. Cumple la restricción técnica de medición en hilo separado, y evita que la actividad de red afecte la frecuencia de muestreo.

### Prototipo integrado en carcasa

El prototipo se migró de un montaje en protoboard a una integración dentro de una caja, conforme al requisito de entrega de un producto terminado listo para instalar en campo, dejando atrás el montaje de pruebas suelto usado durante el desarrollo.