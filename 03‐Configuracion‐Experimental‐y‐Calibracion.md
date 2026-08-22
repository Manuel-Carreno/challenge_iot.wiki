# 3. Configuración experimental, resultados y análisis

## 3.1 De dónde sale cada valor del código (trazabilidad completa)

Esta sección responde, constante por constante, la pregunta que más va a hacer el jurado: **"¿por qué ese número y no otro?"**

> **Nota:** en la simulación de Wokwi, las lecturas de temperatura y humedad provienen del **DHT22** (no del BME280, no disponible en el simulador — ver [página 2, sección 2.0](02‐Solucion‐Propuesta)). Los umbrales `TEMP_RIESGO`, `HUM_ALERTA` y `HUM_CRITICA` descritos abajo aplican sobre las lecturas del DHT22, ya que corresponden a la misma variable física (temperatura y humedad relativa del aire) y a las mismas fuentes bibliográficas.

---

### 3.1.1 `ALTURA_TANQUE_CM = 20.0`

**Origen:** medición física propia, no bibliográfica. Se mide con cinta métrica la altura interna del recipiente de la maqueta, desde el fondo hasta el punto donde queda montado el HC-SR04. Este valor **debe actualizarse** con la medida real del recipiente que usen en la demo — el `20.0` actual es un valor de ejemplo para un recipiente pequeño de mesa.

**Cómo se valida en Wokwi:** simulando el HC-SR04 con distintas distancias configuradas en el editor del componente y confirmando que `nivelPorc` da 100% cerca de distancia 0 y 0% cerca de distancia = `ALTURA_TANQUE_CM`.

---

### 3.1.2 `NIVEL_NORMAL_MIN = 70.0` y `NIVEL_ALERTA_MIN = 30.0`

**Origen:** decisión de diseño del equipo, **no** un dato tomado directamente de una fuente bibliográfica de porcentaje de tanque (esto no existe como estadística pública — depende del tamaño y uso de cada tanque particular). Lo que sí está basado en literatura es el **enfoque de clasificar en varias categorías graduales** en vez de un único umbral binario: el IDEAM usa esa misma lógica en el Índice de Uso del Agua (IUA), que clasifica la presión sobre el recurso hídrico en categorías (Bajo, Moderado, Alto, Muy alto, Crítico) según rangos porcentuales de la relación oferta/demanda [4]. El equipo adoptó ese mismo principio de "varios niveles de alerta graduales" y lo aplicó al caso concreto de un tanque: 70% como umbral de "empieza a bajar de lo normal" y 30% como umbral de "crítico, se necesita acción inmediata".

---

### 3.1.3 `TEMP_RIESGO = 20.0 °C`

**Origen:** Infobae/IDEAM [1]. El pronóstico del clima citando al IDEAM indica que en Bogotá y la Sabana, en condiciones normales, **la temperatura máxima diaria oscila entre 18 y 20 °C**, con una temperatura promedio de 13.1 °C. Es decir, 20 °C representa el **techo superior del comportamiento normal** de la zona. Por eso se define `TEMP_RIESGO = 20.0`: superar ese valor ya no es "un día normal", sino una anomalía real de calor respecto al patrón climático típico de la sabana — justamente el tipo de anomalía asociada al fenómeno de El Niño que motiva este proyecto.

**Cita textual de la fuente (parafraseada):** el IDEAM reporta que, durante el día, la temperatura máxima en Bogotá oscila típicamente entre 18 y 20 grados centígrados, mientras que en las noches baja entre 8 y 10 grados [1].

---

### 3.1.4 `HUM_ALERTA = 50.0 %` y `HUM_CRITICA = 40.0 %`

**Origen:** dos fuentes combinadas.
1. **OGA - Universidad Nacional, sede Bogotá** [2]: la Oficina de Gestión Ambiental monitorea humedad relativa en el campus (representativo de la sabana) y reporta que los meses más húmedos son abril, mayo, octubre y noviembre, mientras que los más secos son enero, febrero, julio y agosto — el mismo patrón bimodal de lluvias de toda la región.
2. Datos climáticos complementarios de la zona muestran que, incluso en el **mes más seco del año**, la humedad relativa media histórica de Bogotá/sabana **no baja de ~66-67%** (valor medio anual ~78%, mínimo mensual ~73-74% según IDEAM; ~66.7% según registros de clima histórico de agosto).

**Por qué 50% y 40%:** el equipo fijó `HUM_ALERTA` (50%) **muy por debajo** del mínimo histórico normal (~66-67%), dejando un margen amplio de seguridad para que el sistema no dispare falsas alarmas por variación estacional normal ni por ruido propio del sensor DHT22 simulado. `HUM_CRITICA` (40%) se fijó aún más abajo, representando una condición de sequía severa muy por fuera de cualquier comportamiento histórico normal de la zona — un escenario inequívocamente anómalo.

---

### 3.1.5 Umbral de luz — calibración por hardware, no por software

A diferencia de las demás variables, la detección de luz **no usa un umbral numérico en el código**. El módulo LDR se lee de forma **digital** (`digitalRead(LDR_PIN)`), no analógica: el propio módulo LDR incorpora un potenciómetro/trimmer que compara internamente la resistencia del fotosensor contra un valor de referencia, y entrega directamente `HIGH` (hay suficiente luz) o `LOW` (poca luz) al ESP32.

```
riesgoLuz = (luzDetectada == LOW) ? 1 : 0;

```


**Origen del criterio "poca luz = riesgo":** conceptualmente respaldado por energiasolarcolombia.com / UPME-IDEAM [3], que documentan que la Sabana Centro tiene radiación solar moderada-baja (~4.6-4.7 kWh/m²/día, de las más bajas del país). Esto justifica **por qué** la ausencia sostenida de luz suficiente se interpreta como parte del riesgo (menor energía solar disponible = menor evaporación en ese momento, pero también correlaciona con condiciones de baja visibilidad/nubosidad prolongada que el equipo asoció como señal complementaria de riesgo atmosférico).

**Cómo se calibra en la práctica:**
1. En Wokwi: el módulo LDR digital trae un control deslizante/trimmer virtual; se ajusta girándolo mientras se varía la luz ambiente simulada, hasta que el LED indicador del propio módulo cambie de estado en el punto de luz deseado.
2. En la maqueta física: se ajusta el trimmer físico del módulo comparador con un destornillador pequeño, tapando y destapando el sensor, hasta que el HIGH/LOW cambie en el punto de luz deseado.
3. **Esta calibración no queda en el código** (`sistema_riesgo_hidrico.ino`), sino en el hardware del módulo — es importante aclararlo así en la sustentación si preguntan "¿dónde está el umbral del LDR en el código?".

---

### 3.1.6 Resumen de trazabilidad

| Constante | Valor | Tipo de origen | Fuente |
|---|---|---|---|
| `ALTURA_TANQUE_CM` | 20.0 | Medición física propia | Recipiente de la maqueta (a actualizar) |
| `NIVEL_NORMAL_MIN` / `NIVEL_ALERTA_MIN` | 70 / 30 | Decisión de diseño, enfoque inspirado en literatura | IUA - IDEAM [4] (enfoque metodológico, no cifra literal) |
| `TEMP_RIESGO` | 20.0 °C | Dato climático directo | IDEAM vía Infobae [1] |
| `HUM_ALERTA` / `HUM_CRITICA` | 50 / 40 % | Dato climático + margen amplio de diseño | OGA-UNAL [2] + IDEAM (caracterización climática) |
| Umbral de luz | — (calibración por hardware) | Dato climático como referencia conceptual + calibración física en el módulo | UPME/IDEAM vía energiasolarcolombia.com [3] |
| Pesos (0.45/0.25/0.15/0.15) | — | Decisión de diseño del equipo | Criterio propio (ver [página 2](02‐Solucion‐Propuesta)) |
| Umbrales `scoreFinal` (1.2 / 0.5) | — | Decisión de diseño del equipo | Criterio propio sobre el rango teórico del score |

## 3.2 Protocolo de pruebas en Wokwi

1. **Caso 1 — Normal:** tanque casi lleno (`nivelPorc` > 70%), temperatura ≤ 20°C, humedad ≥ 50%, LDR en `HIGH` (luz suficiente) → verificar LED verde, buzzer apagado.
2. **Caso 2 — Alerta:** nivel entre 30-70%, o alguna variable atmosférica en su rango de alerta → verificar LED amarillo, buzzer con pulso corto.
3. **Caso 3 — Crítico:** nivel < 30% combinado con al menos una señal atmosférica también en riesgo (p. ej. humedad < 40% o temperatura > 20°C) → verificar LED rojo, buzzer continuo.
4. Registrar en cada caso los valores impresos por el Monitor Serial (`Nivel`, `Temp`, `Humedad`, `Presion`, `Score riesgo`, `Estado`) como evidencia cuantitativa para el video demo y la wiki.

## 3.3 Resultados y análisis (plantilla a completar por el equipo)

| Caso | Nivel (%) | Temp (°C) | Humedad (%) | LDR | Score | Estado esperado | Estado obtenido |
|---|---|---|---|---|---|---|---|
| 1 - Alerta | 76.68 | 22.39 | 47.95 | 159 | 0.80 | Amarillo | ALERTA ✅ |
| 2 - Crítico | 0.00 | 22.40 | 47.96 | 1712 | 1.70 | Rojo+buzzer | CRITICO ✅ |


Por cuestiones ambientales donde nos encontrábamos, un espacio encerrado y medianamente oscuro no se logro alcanzar los valores acordes para mostrar el estado NORMAL, pero con condiciones climáticas que comprenden mucha luz y buena Humedad en el ambiente este estado será alcanzado.

<img width="352" height="483" alt="Captura de pantalla 2026-08-22 171654" src="https://github.com/user-attachments/assets/d48c3ce3-6cc6-47ea-9f56-0cf59199e363" />

