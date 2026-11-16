# Sistema IoT de Monitoreo de Riesgo Hídrico — Sabana Centro (Cundinamarca)

**IoT · 2026-2 · Challenge #1 · #2 · #3 · Universidad de La Sabana**

**Docente:** Andres Felipe Beltran Pulido @afbeltranp

Bienvenidos a la wiki del proyecto. Aquí documentamos el diseño, desarrollo, implementación y validación de un prototipo IoT de bajo costo que monitorea el nivel de agua, la temperatura, la humedad relativa, la presión atmosférica, la evapotranspiración potencial (ET₀) y la presencia de luz de un punto de almacenamiento hídrico, y que alerta a la comunidad y a las autoridades cuando el riesgo de desabastecimiento es alto.

En el **Challenge #3** el prototipo dejó de ser un sistema aislado y pasó a ser un **ecosistema IoT completo**:

```
ESP32 (nodo01) ──MQTT──▶ Mosquitto + Gateway (Raspberry Pi 5) ──MQTT/TLS──▶ Ubidots (tablero global)
   │  alarma física, OLED,        │  SQLite, validación, tasa de           │  dashboard, correos de alerta,
   │  tablero web local           │  descenso, módulo de IA (Gemini)       │  interruptor "Silenciar alarma"
   ◀────────── comando "silenciar" (MQTT, QoS 1) ◀────────────────────────┘
```

## Índice de páginas

1. [Resumen, motivación y justificación](01‐Resumen‐y‐Motivacion)
2. [Solución propuesta](02‐Solucion‐Propuesta): restricciones, arquitectura, criterios de diseño, UML, esquemático, estándares y modelo de negocio. **Arquitectura conectada del Challenge #3 en las secciones 2.8 a 2.14.**
3. [Configuración experimental, banco de pruebas, resultados y análisis](03‐Configuracion‐Experimental‐y‐Calibracion). **Pruebas del Challenge #3 en la sección 3.10.**
4. [Autoevaluación del protocolo de pruebas](04‐Autoevaluacion)
5. [Conclusiones, retos, trabajo futuro y referencias](05‐Conclusiones‐y‐Referencias)
6. [Anexos: código fuente documentado](06‐Anexos): firmware, gateway, base de datos, Mosquitto, módulo de IA y video
7. [Uso de herramientas de IA](07-Uso-de-IA)
8. [Mejoras respecto al Challenge #1](08-Mejoras-respecto-al-Challenge-1)
9. [Mejoras respecto al Challenge #2](09-Mejoras-respecto-al-Challenge-2) 🆕
10. [Módulo de Inteligencia Artificial](10-Modulo-de-Inteligencia-Artificial) 🆕
- [Actividad de refuerzo 2.3: Conectividad IoT](Actividad‐2.3‐Conectividad‐IoT)

## 🎥 Video del Challenge #3

[Video demostrativo y explicativo de la validación (Challenge #3)](PEGAR_ENLACE_DEL_VIDEO)

## Equipo

| Integrante | Rol | Contribuciones en Challenge #1 y #2 | Contribuciones en Challenge #3 |
|---|---|---|---|
| Manuel Carreño | Líder | Simulación del proyecto, montaje y servidor web/tablero de control | *[completar: p. ej. firmware MQTT del ESP32, montaje físico, tomas del prototipo para el video]* |
| Camilo Gutiérrez | Colaborador | Grabación y edición del video, compra de materiales y montaje | *[completar: p. ej. módulo de IA con Gemini, configuración de Ubidots y de los correos, edición del video]* |
| Daniel Sanabria | Colaborador | Documentación de la Wiki, evapotranspiración potencial (ET₀) y banco de pruebas | *[completar: p. ej. gateway en la Raspberry Pi (Mosquitto, SQLite, reenvío a Ubidots), recolección de datos reales, Wiki]* |
