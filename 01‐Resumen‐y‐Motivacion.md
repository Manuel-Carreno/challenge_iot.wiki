# 1. Resumen general, motivación, justificación y estructura

## 1.1 Resumen
Este proyecto presenta el diseño, simulación y prototipado de un sistema IoT autónomo y de bajo costo para monitorear el riesgo de desabastecimiento hídrico en puntos de almacenamiento de agua (tanques, aljibes, reservorios comunitarios) en la región Sabana Centro de Cundinamarca. El sistema fusiona cuatro señales físicas — nivel de agua, temperatura, humedad relativa y presencia de luz (proxy de radiación solar) — en un puntaje de riesgo ponderado, y emite una alerta **in situ** (LED + buzzer + pantalla OLED) sin depender de ninguna red de comunicaciones, cumpliendo la restricción técnica #2 del reto.

## 1.2 Motivación
La confirmación del fenómeno de El Niño en 2026 y las alertas del IDEAM y la CAR sobre 20 municipios de Cundinamarca en riesgo extremo de desabastecimiento hídrico evidencian la necesidad de herramientas de monitoreo comunitario, económicas y desplegables rápidamente, que no dependan de infraestructura institucional ni de conectividad [1]–[3].

## 1.3 Justificación
Un sistema puramente local (sin redes) es apropiado para zonas rurales de la Sabana Centro donde la conectividad puede ser intermitente o inexistente, y donde la decisión de racionamiento debe tomarse en el sitio, en tiempo real, por parte de la comunidad o el operario del punto de almacenamiento. Adicionalmente, en lugar de un umbral binario ("hay agua" / "no hay agua"), el sistema clasifica el riesgo en tres niveles (normal, alerta, crítico), un enfoque conceptualmente similar al usado por el IDEAM en su Índice de Uso del Agua (IUA), que gradúa la presión sobre el recurso hídrico en varias categorías (bajo, moderado, alto, muy alto, crítico) en lugar de un simple sí/no [4]. Esto permite anticipar el problema antes de que se vuelva crítico.

## 1.4 Estructura de la documentación
Esta wiki está organizada en 7 páginas, siguiendo la estructura exigida por el enunciado del reto:

1. Resumen, motivación, justificación y estructura (esta página)
2. Solución propuesta: restricciones, arquitectura, criterios de diseño, UML, esquemático, estándares, modelo de negocio
3. Configuración experimental y calibración: de dónde sale cada valor numérico usado en el código
4. Autoevaluación del protocolo de pruebas
5. Conclusiones, retos, trabajo futuro y referencias
6. Anexos: código fuente completamente documentado
7. Uso de herramientas de IA (sección obligatoria)

---
**Referencias citadas en esta página:** ver [página 5 — Referencias](05-Conclusiones-y-Referencias).