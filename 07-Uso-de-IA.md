# 7. Uso de herramientas de Inteligencia Artificial

## 7.1 IA consultada

Claude (Anthropic), a través de la interfaz de chat de claude.ai. En Challenge #1 se usó el modelo Sonnet; en Challenge #2 la conversación continuó en la misma interfaz de chat.

## 7.2 Enlace o transcripción de la conversación

**Challenge #1:**
1. [Proyecto y Wiki](https://claude.ai/share/1bf3fd3f-a256-4caa-94f6-efc8b61bc24f)
2. [Componentes](https://claude.ai/share/817d3da5-1703-4f28-9c8f-3c8b062886c8)
3. [Código](https://claude.ai/share/29f353da-fa28-409a-b64d-0004c60d49c0)

**Challenge #2:**
* 4. [Modelo ET0](https://claude.ai/share/78106754-55d1-4ec0-9706-260fb23663d1)
* 5. [Guia durante el corte](https://claude.ai/share/defafba0-de65-4c45-bc75-11868824ebdb)
* 6. [Guión](https://claude.ai/share/6ff5c3dd-3508-457d-bea3-104edf995089)

## 7.3 ¿Para qué se usó la IA en este proyecto?

**En Challenge #1**, el código fuente (lectura de sensores, clasificación de riesgo por variable, fusión ponderada y actuación de LEDs/buzzer) fue escrito y probado por el equipo de forma independiente en Wokwi, sin intervención de la IA. La IA se usó como apoyo posterior, en:

1. Redacción y estructuración de la wiki del proyecto, a partir del código ya funcional y del enunciado oficial del reto y la rúbrica de evaluación.
2. Búsqueda y verificación de fuentes climáticas públicas (IDEAM, OGA-Universidad Nacional, UPME/energiasolarcolombia.com, metodología del Índice de Uso del Agua del IDEAM) para justificar con evidencia trazable los umbrales ya definidos por el equipo.
3. Detección de inconsistencias entre versiones del código y la documentación.
4. Redacción del README de portada del repositorio.
5. Sugerencias sobre cómo publicar la documentación en la Wiki de GitHub y cómo compartir el video demo.
6. Apoyo complementario para entender el funcionamiento del código y explicar cada cambio.
7. Explicación del proyecto, la solución propuesta y el listado de materiales necesarios.

**En Challenge #2**, la IA se usó adicionalmente para:

1. **Investigación y selección del modelo de evapotranspiración potencial (ET₀):** comparación entre Hargreaves-Samani, Penman-Monteith y Turc, con verificación por búsqueda web de la fórmula y las unidades correctas del modelo de Turc antes de implementarlo.
2. **Implementación del cálculo de ET₀ en el firmware** (radiación extraterrestre, radiación solar estimada, tracking de Tmax/Tmin) y su integración al algoritmo de fusión existente, reutilizando sensores ya implementados, sin agregar hardware nuevo.
3. **Revisión del enunciado y la rúbrica de Challenge #2** (PDF y Excel) para identificar qué requisitos eran nuevos frente a Challenge #1, incluyendo las restricciones técnicas del tablero de control y de la arquitectura de hilos.
4. **Diseño del banco de pruebas de 6 bloques** (calibración, emulación acelerada, validación de umbrales, notificación, robustez, repetibilidad), con instrucciones paso a paso para ejecutar cada prueba con instrumentos caseros.
5. **Verificación matemática de los resultados del banco de pruebas:** cálculo manual del `scoreFinal` esperado para cada captura del tablero, contrastado contra el valor real mostrado por el sistema.
6. **Identificación de hallazgos de robustez** (comportamiento del sistema ante desconexión del HC-SR04 y del BME280) a partir de las observaciones reportadas por el equipo durante las pruebas físicas.
7. **Lectura, actualización y corrección de las páginas existentes de la Wiki** (Home, 2, 3, 4, 5), preservando el contenido válido de Challenge #1, señalando explícitamente qué se corrigió, y detectando inconsistencias internas entre páginas (por ejemplo, un umbral de humedad que no coincidía entre dos páginas).
8. Explicaciones conceptuales solicitadas por el equipo (qué es un higrómetro, cómo funciona el modelo de Turc, diferencias entre arquitecturas de hilos) para facilitar la comprensión antes de aplicar los cambios.

## 7.4 Validación de la respuesta por el equipo

- El código **fue redactado de manera colaborativa con la IA**; se documentó tal como el equipo lo escribió y probó, tanto en Challenge #1 como en Challenge #2.
- El código de ET₀ fue cargado y ejecutado por el equipo en el prototipo físico real; los resultados del Monitor Serial y del tablero web fueron verificados manualmente por el equipo contra el cálculo esperado de la fórmula, no aceptados sin revisión.
- La fórmula y las unidades del modelo de Turc fueron verificadas mediante búsqueda web antes de implementarse, dado que existen variantes con distintas convenciones de unidades en la literatura.
- Cada constante de calibración citada con fuente bibliográfica (`TEMP_RIESGO`, `HUM_ALERTA`, `HUM_CRITICA`) fue contrastada por el equipo contra el contenido real de las fuentes citadas en la [página 5 — Referencias](05‐Conclusiones‐y‐Referencias).
- Se identificaron explícitamente qué constantes son decisiones de diseño del equipo sin respaldo bibliográfico directo (`NIVEL_NORMAL_MIN`, `NIVEL_ALERTA_MIN`, pesos de la fórmula, umbrales del `scoreFinal`, `ET0_ALERTA`, `ET0_CRITICO`), para no representar el proyecto con más rigor de calibración del que realmente tiene (ver [página 3](03‐Configuracion‐Experimental‐y‐Calibracion)).
- Los hallazgos de robustez (comportamiento ante fallo de sensores) fueron observados y reportados directamente por el equipo durante las pruebas físicas, no simulados ni asumidos por la IA.
- Antes de la sustentación, el equipo debe volver a correr el código actual en el prototipo físico y confirmar que los valores documentados en esta wiki coinciden con la versión final que se va a mostrar en el video.

## 7.5 Porcentaje de la Wiki redactado con ayuda de IA

Aproximadamente un 45% de la Wiki fue redactada con ayuda la IA, ya que en este nuevo Challenge se tenían que tomar y documentar varios resultados arrojados por el prototipo, acción que nosotros teníamos que hacer por nuestra cuenta por evidentes razones, el papel de la IA entro cuando debamos analizar dichos resultados para confirmar que las mediciones y valores que arrojaba nuestro prototipo estaban en lo cierto según lo planeado, también sirvió para el desarrollo, programación y despliegue del portal web proporcionándonos una gran guía para la realización de este requerimiento. Además nos apoyamos mucho en la herramienta para definir uno de los ítems que mas peso nos costo en el anterior corte que fue la inclusión de un modelo para la evaporación potencial, así que con la ayuda de la IA y su debida investigación encontramos el modelo mas ajustado bajo nuestra consideración que fuera mas preciso y usara la mayoría de los recursos que teníamos en el prototipo