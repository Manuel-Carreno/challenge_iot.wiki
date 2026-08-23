# 3. Configuración experimental, resultados y análisis

## 3.1 De dónde sale cada valor del código (trazabilidad completa)

Esta sección responde, constante por constante, la pregunta que más va a hacer el jurado: **"¿por qué ese número y no otro?"**

> **Nota:** el montaje físico final y el código (`codigo_challenge.ino`) usan **BME280** para temperatura, humedad y presión. Los umbrales `TEMP_RIESGO`, `HUM_ALERTA` y `HUM_CRITICA` descritos abajo se calibraron sobre lecturas de este sensor.

---

### 3.1.1 `ALTURA_TANQUE_CM = 20.0`

**Origen:** medición física propia, no bibliográfica. Se mide con cinta métrica la altura interna del recipiente de la maqueta, desde el fondo hasta el punto donde queda montado el HC-SR04. Este valor debe actualizarse con la medida real del recipiente que se use en la demo.

**Cómo se valida:** variando la distancia física frente al HC-SR04 y confirmando que `nivelPorc` da ~100% cerca de distancia 0 y ~0% cerca de distancia = `ALTURA_TANQUE_CM`.

---

### 3.1.2 `NIVEL_NORMAL_MIN = 70.0` y `NIVEL_ALERTA_MIN = 30.0`

**Origen:** decisión de diseño del equipo, no un dato tomado directamente de una fuente bibliográfica de porcentaje de tanque (no existe como estadística pública — depende del tamaño y uso de cada tanque particular). Lo que sí está basado en literatura es el **enfoque de clasificar en varias categorías graduales** en vez de un único umbral binario: el IDEAM usa esa misma lógica en el Índice de Uso del Agua (IUA), que clasifica la presión sobre el recurso hídrico en categorías (Bajo, Moderado, Alto, Muy alto, Crítico) según rangos porcentuales de la relación oferta/demanda [4]. El equipo adoptó ese principio de "varios niveles de alerta graduales" aplicado al caso concreto de un tanque: 70% como umbral de "empieza a bajar de lo normal" y 30% como umbral de "crítico, se necesita acción inmediata".

---

### 3.1.3 `TEMP_RIESGO = 20.0 °C`

**Origen:** Infobae/IDEAM [1]. En Bogotá y la Sabana, en condiciones normales, la temperatura máxima diaria oscila entre 18 y 20 °C, con una temperatura promedio de 13.1 °C. Es decir, 20 °C representa el **techo superior del comportamiento normal** de la zona. Superar ese valor ya no es "un día normal", sino una anomalía real de calor respecto al patrón climático típico de la sabana — el tipo de anomalía asociada al fenómeno de El Niño que motiva este proyecto.

---

### 3.1.4 `HUM_ALERTA = 60.0 %` y `HUM_CRITICA = 50.0 %`

**Origen:** dos fuentes combinadas.

1. **OGA - Universidad Nacional, sede Bogotá** [2]: reporta que los meses más húmedos son abril, mayo, octubre y noviembre, y los más secos enero, febrero, julio y agosto — patrón bimodal de lluvias de toda la región.
2. Datos climáticos complementarios muestran que, incluso en el mes más seco del año, la humedad relativa media histórica de Bogotá/sabana **no baja de ~66-67%** (valor medio anual ~78%, mínimo mensual ~73-74% según IDEAM).

**Por qué 60% y 50%:** el equipo fijó `HUM_ALERTA` (60%) por debajo del mínimo histórico normal (~66-67%), dejando margen para que el sistema no dispare falsas alarmas por variación estacional normal ni por ruido propio del sensor. `HUM_CRITICA` (50%) se fijó aún más abajo, representando una condición de sequía severa fuera de cualquier comportamiento histórico normal de la zona.

---

### 3.1.5 `UMBRAL_LUZ = 2000` (lectura analógica del LDR)

A diferencia de la versión inicial evaluada para Wokwi, la implementación final lee el LDR de forma **analógica** (`analogRead(LDR_PIN)`, rango 0-4095), no digital. El umbral `UMBRAL_LUZ = 2000` está definido **en software**, no delegado al hardware del módulo: riesgoLuz = (luzAnalog < UMBRAL_LUZ) ? 1 : 0;


**Origen del criterio "poca luz = riesgo":** conceptualmente respaldado por energiasolarcolombia.com / UPME-IDEAM [3], que documentan que la Sabana Centro tiene radiación solar moderada-baja (~4.6-4.7 kWh/m²/día, de las más bajas del país). La ausencia sostenida de luz suficiente se interpreta como parte del riesgo: menor energía solar disponible correlaciona con menor evaporación potencial en ese momento.

**Cómo se calibró el valor 2000:** de forma empírica, tomando lecturas reales del `analogRead` en distintas condiciones de luz ambiente (ver tabla de resultados en 3.3, donde lecturas de 159 y 1712 —ambas por debajo de 2000— correspondieron a condiciones de poca luz en el espacio de prueba). El equipo recomienda validar este valor nuevamente el día de la sustentación según la iluminación real del salón.

---

### 3.1.6 Resumen de trazabilidad

| Constante | Valor | Tipo de origen | Fuente |
|---|---|---|---|
| `ALTURA_TANQUE_CM` | 20.0 | Medición física propia | Recipiente de la maqueta (a actualizar) |
| `NIVEL_NORMAL_MIN` / `NIVEL_ALERTA_MIN` | 70 / 30 | Decisión de diseño, enfoque inspirado en literatura | IUA - IDEAM [4] (enfoque metodológico, no cifra literal) |
| `TEMP_RIESGO` | 20.0 °C | Dato climático directo | IDEAM vía Infobae [1] |
| `HUM_ALERTA` / `HUM_CRITICA` | 60 / 50 % | Dato climático + margen de diseño | OGA-UNAL [2] + IDEAM (caracterización climática) |
| `UMBRAL_LUZ` | 2000 | Calibración empírica en software | UPME/IDEAM vía energiasolarcolombia.com [3] (criterio conceptual) + pruebas propias |
| Pesos (0.45/0.25/0.15/0.15) | — | Decisión de diseño del equipo | Criterio propio (ver [página 2](02‐Solucion‐Propuesta)) |
| Umbrales `scoreFinal` (1.2 / 0.5) | — | Decisión de diseño del equipo | Criterio propio sobre el rango teórico del score |

## 3.2 Protocolo de pruebas

1. **Caso 1 — Normal:** tanque casi lleno (`nivelPorc` > 70%), temperatura ≤ 20°C, humedad ≥ 60%, LDR ≥ 2000 (luz suficiente) → verificar LED verde, buzzer apagado.
2. **Caso 2 — Alerta:** nivel entre 30-70%, o alguna variable atmosférica en su rango de alerta → verificar LED amarillo, buzzer con pulso corto.
3. **Caso 3 — Crítico:** nivel < 30% combinado con al menos una señal atmosférica también en riesgo (p. ej. humedad < 50% o temperatura > 20°C) → verificar LED rojo, buzzer continuo.
4. Registrar en cada caso los valores impresos por el Monitor Serial (`Nivel`, `Temp`, `Humedad`, `Presion`, `Luz`, `Score riesgo`, `Estado`) como evidencia cuantitativa para el video demo y la wiki.

## 3.3 Resultados y análisis

| Caso | Nivel (%) | Temp (°C) | Humedad (%) | LDR | Score | Estado esperado | Estado obtenido |
|---|---|---|---|---|---|---|---|
| 1 - Alerta | 76.68 | 22.39 | 47.95 | 159 | 0.80 | Amarillo | ALERTA ✅ |
| 2 - Crítico | 0.00 | 22.40 | 47.96 | 1712 | 1.70 | Rojo+buzzer | CRITICO ✅ |

Por cuestiones ambientales del espacio de prueba (encerrado y medianamente oscuro) no se logró alcanzar los valores necesarios para mostrar el estado NORMAL en esta ronda; con condiciones de mayor luz y humedad ambiente ese estado sí se alcanza según la lógica del sistema.

<img width="352" height="483" alt="Captura de pantalla 2026-08-22 171654" src="https://github.com/user-attachments/assets/d48c3ce3-6cc6-47ea-9f56-0cf59199e363" />