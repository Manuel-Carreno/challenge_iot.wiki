# 7. Uso de herramientas de Inteligencia Artificial

## 7.1 IA consultada

Claude (Anthropic), a través de la interfaz de chat de claude.ai. En Challenge #1 se usó el modelo Sonnet; en Challenge #2 la conversación continuó en la misma interfaz de chat. En Challenge #3 se usó Claude (modelo Opus) en claude.ai. *[Completar si se usó otra IA, p. ej. para programar el gateway o el módulo de IA.]*

> **Aclaración.** Google Gemini **no** se usó como asistente para desarrollar el reto: es un **componente del sistema** (módulo de IA que genera las recomendaciones), documentado en la [página 10](10-Modulo-de-Inteligencia-Artificial).

## 7.2 Enlace o transcripción de la conversación

**Challenge #1:**
1. [Proyecto y Wiki](https://claude.ai/share/1bf3fd3f-a256-4caa-94f6-efc8b61bc24f)
2. [Componentes](https://claude.ai/share/817d3da5-1703-4f28-9c8f-3c8b062886c8)
3. [Código](https://claude.ai/share/29f353da-fa28-409a-b64d-0004c60d49c0)

**Challenge #2:**
* [Modelo ET0](https://claude.ai/share/78106754-55d1-4ec0-9706-260fb23663d1)
* [Guia durante el corte](https://claude.ai/share/defafba0-de65-4c45-bc75-11868824ebdb)
* [Guión](https://claude.ai/share/6ff5c3dd-3508-457d-bea3-104edf995089)

**Challenge #3:**
* [Guion del video, edición y actualización de la Wiki](PEGAR_ENLACE_COMPARTIDO_DE_ESTA_CONVERSACION)
* *[Agregar los enlaces de las conversaciones usadas para el firmware MQTT, el gateway y el módulo de IA, si las hubo]*

Instrucciones principales enviadas a la IA en Challenge #3 (resumen fiel de las solicitudes):
1. "Dame el guion de lo que debe decir cada uno de los tres integrantes en su video, siguiendo el recorrido que ya grabamos (prototipo en verde, publicación MQTT, Ubidots en verde, alarma, cambio de la recomendación de la IA y silenciar la alarma), y las indicaciones de edición."
2. Se compartió el video de ayer: "al inicio mostramos el serial monitor que también dice que está publicando por MQTT, no mostramos el prototipo y después mostramos el sistema de notificación de los estados en el correo."
3. "El cambio de la IA se hace cada cierto tiempo, porque no es realista que el tanque pase de 86 % a 0 % en un segundo; menciónalo como aclaración. Lo de silenciar se lo mostramos al profesor en la sustentación. Ajusta el guion y añade las indicaciones para Manuel (videos que debe hacer) y para Camilo (edición)."
4. "Ya tenemos una Wiki del corte 1 y del corte 2; debemos añadir o actualizar todo lo de este corte." Se compartieron el repositorio, el firmware, `gateway.py`, `importar_csv.py`, el esquema SQLite, la configuración de Mosquitto y del servicio, y un resumen del módulo de IA, de Ubidots y de la recolección de datos.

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

**En Challenge #3**, la IA se usó para:

1. **Guion del video:** reparto de la narración entre los tres integrantes, sincronizada con el recorrido ya grabado. La IA revisó el video cuadro por cuadro e identificó lo que faltaba mostrar (el prototipo físico) y una incoherencia visible (la recomendación de la IA no cambiaba con el estado CRÍTICO), que el equipo decidió explicar en el video.
2. **Indicaciones de grabación y edición** para cada integrante.
3. **Revisión del código del Challenge #3** (firmware, gateway e importador) para documentarlo, y detección de riesgos: credenciales escritas en el firmware, la contradicción "gateway en el PC o en la Raspberry", la fusión local que sigue usando el nivel falso ante una falla del HC-SR04 y el `while (1)` del arranque.
4. **Redacción de las secciones nuevas de la Wiki** (2.8–2.14, 3.10, 4.4–4.5, 5 y las páginas 9 y 10) y actualización de Home, de la página 1 y del README, a partir del código, los logs y los datos aportados por el equipo.
5. **Diagramas UML y de arquitectura** en Mermaid (bloques, secuencia, clases y estados) derivados del código real.

## 7.4 Validación de la respuesta por el equipo

**Challenge #3:**
- Cada afirmación técnica de las secciones nuevas se derivó del **código real** que corre en el ESP32 y en la Raspberry, no de suposiciones. El equipo debe revisar que la versión documentada sea la misma que se usa en la sustentación.
- Los resultados de la sección 3.10 se tomaron **del log y de los pantallazos reales** del video del 13 de noviembre y del informe de importación del 9 de noviembre. La IA no generó ningún resultado experimental.
- Los apartados que la IA no podía verificar (configuración de los correos en Ubidots y pruebas P8, P10 y P11) quedaron marcados como **PENDIENTE** para que el equipo los complete con sus propios datos.
- *[Completar: cómo verificó el equipo cada sección antes de entregar, p. ej. quién revisó qué página.]*

**Challenge #1 y #2:**

- El código **fue redactado de manera colaborativa con la IA**; se documentó tal como el equipo lo escribió y probó, tanto en Challenge #1 como en Challenge #2.
- El código de ET₀ fue cargado y ejecutado por el equipo en el prototipo físico real; los resultados del Monitor Serial y del tablero web fueron verificados manualmente por el equipo contra el cálculo esperado de la fórmula, no aceptados sin revisión.
- La fórmula y las unidades del modelo de Turc fueron verificadas mediante búsqueda web antes de implementarse, dado que existen variantes con distintas convenciones de unidades en la literatura.
- Cada constante de calibración citada con fuente bibliográfica (`TEMP_RIESGO`, `HUM_ALERTA`, `HUM_CRITICA`) fue contrastada por el equipo contra el contenido real de las fuentes citadas en la [página 5 — Referencias](05‐Conclusiones‐y‐Referencias).
- Se identificaron explícitamente qué constantes son decisiones de diseño del equipo sin respaldo bibliográfico directo (`NIVEL_NORMAL_MIN`, `NIVEL_ALERTA_MIN`, pesos de la fórmula, umbrales del `scoreFinal`, `ET0_ALERTA`, `ET0_CRITICO`), para no representar el proyecto con más rigor de calibración del que realmente tiene (ver [página 3](03‐Configuracion‐Experimental‐y‐Calibracion)).
- Los hallazgos de robustez (comportamiento ante fallo de sensores) fueron observados y reportados directamente por el equipo durante las pruebas físicas, no simulados ni asumidos por la IA.
- Antes de la sustentación, el equipo debe volver a correr el código actual en el prototipo físico y confirmar que los valores documentados en esta wiki coinciden con la versión final que se va a mostrar en el video.

## 7.5 Porcentaje de la Wiki redactado con ayuda de IA

Aproximadamente un 35% de la Wiki fue redactada con ayuda la IA, ya que en este nuevo Challenge se tenían que tomar y documentar varios resultados arrojados por el prototipo, acción que nosotros teníamos que hacer por nuestra cuenta por evidentes razones, el papel de la IA entro cuando debamos analizar dichos resultados para confirmar que las mediciones y valores que arrojaba nuestro prototipo estaban en lo cierto según lo planeado, también sirvió para el desarrollo, programación y despliegue del portal web proporcionándonos una gran guía para la realización de este requerimiento. Además nos apoyamos mucho en la herramienta para definir uno de los ítems que mas peso nos costo en el anterior corte que fue la inclusión de un modelo para la evaporación potencial, así que con la ayuda de la IA y su debida investigación encontramos el modelo mas ajustado bajo nuestra consideración que fuera mas preciso y usara la mayoría de los recursos que teníamos en el prototipo

**Challenge #3:** *[completar el porcentaje estimado]*. En este corte la IA se usó sobre todo para documentar (Wiki y guion) a partir del código, los logs y los datos producidos por el equipo. La implementación, la recolección de datos y las pruebas físicas fueron hechas por el equipo.
