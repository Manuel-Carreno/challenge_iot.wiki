# 7. Uso de herramientas de Inteligencia Artificial

*(Sección obligatoria según el enunciado del reto.)*

## 7.1 IA consultada
Claude (Anthropic), modelo Sonnet, a través de la interfaz de chat de claude.ai.

## 7.2 Enlace o transcripción de la conversación
1. [Proyecto y Wiki](https://claude.ai/share/1bf3fd3f-a256-4caa-94f6-efc8b61bc24f)
2. [Componentes](https://claude.ai/share/817d3da5-1703-4f28-9c8f-3c8b062886c8)
3. [Código](https://claude.ai/share/29f353da-fa28-409a-b64d-0004c60d49c0)
## 7.3 ¿Para qué se usó la IA en este proyecto?

El código fuente del sistema (lectura de sensores, lógica de clasificación de riesgo por variable, fusión ponderada y actuación de LEDs/buzzer) fue **escrito y probado por el equipo de forma independiente en Wokwi**, sin intervención de la IA. La IA se usó únicamente como apoyo posterior, en las siguientes tareas:

1. **Redacción y estructuración de la wiki del proyecto** (páginas 1 a 7 de este documento), a partir del código ya funcional que el equipo compartió, y del enunciado oficial del reto (PDF) y la rúbrica de evaluación (Excel).
2. **Búsqueda y verificación de fuentes climáticas públicas** (IDEAM, OGA-Universidad Nacional, UPME/energiasolarcolombia.com, metodología del Índice de Uso del Agua del IDEAM) para justificar con evidencia trazable los umbrales de temperatura y humedad ya definidos por el equipo en el código.
3. **Detección de inconsistencias entre versiones del código y la documentación**, por ejemplo cuando el equipo compartió una nueva versión del `.ino` con umbrales o tipo de sensor distintos (LDR digital vs. analógico) a los de una versión anterior, y cuando los datos reales del Monitor Serial no cuadraban matemáticamente con los umbrales documentados.
4. **Redacción del README** de portada del repositorio.
5. Sugerencias sobre **cómo publicar la documentación** en un wiki de GitHub (estructura de páginas, nombres de archivo, enlaces internos) y **cómo compartir el video demo** cumpliendo el requisito de reproducción sin descarga.
6. Apoyo complementario para la redacción y el funcionamiento del código, solicitando explicaciones de cada uno de los cambios, como funcionaba para su mejor entendimiento
7. Explicación del proyecto, solución propuesta, listado de materiales necesarios 

## 7.4 Validación de la respuesta por el equipo

- El código **fue redactado de manera colaborativa con la IA**; se documentó tal como el equipo lo escribió y probó.
- Cada constante de calibración citada con una fuente bibliográfica (`TEMP_RIESGO`, `HUM_ALERTA`, `HUM_CRITICA`) fue contrastada por el equipo contra el contenido real de las fuentes citadas en la [página 5 — Referencias](05‐Conclusiones‐y‐Referencias).
- Se identificaron explícitamente qué constantes son decisiones de diseño del equipo sin respaldo bibliográfico directo (`NIVEL_NORMAL_MIN`, `NIVEL_ALERTA_MIN`, pesos de la fórmula, umbrales del `scoreFinal`), para no representar el proyecto con más rigor de calibración del que realmente tiene (ver [página 3, sección 3.1.6](03‐Configuracion‐Experimental‐y‐Calibracion)).
- Antes de la sustentación, el equipo debe volver a correr el código actual en Wokwi y confirmar que los umbrales documentados en esta wiki coinciden exactamente con la versión final del `.ino` que se va a mostrar en el video.