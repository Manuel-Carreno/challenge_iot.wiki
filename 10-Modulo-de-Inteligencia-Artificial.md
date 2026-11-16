# 10. Módulo de Inteligencia Artificial

## 10.1 Objetivo y regla de diseño
El módulo apoya la toma de decisiones de las autoridades con cuatro salidas:

1. **Anomalía:** ¿la temperatura o la humedad actuales son inusuales para esta hora del día en este sitio?
2. **Predicción:** si el nivel baja de forma clara, ¿en cuántas horas llegará al umbral crítico del 30 %?
3. **Riesgo a 24 h:** BAJO, MEDIO o ALTO.
4. **Recomendación:** un texto corto y claro, redactado por Gemini, que dice qué hacer hoy.

> **Regla de diseño: el módulo de IA nunca dispara ni cancela una alerta.** Las alertas oficiales (estado, alarma física, reenvío inmediato a Ubidots y correos) son de la lógica de fusión del ESP32 y del gateway. La IA aporta contexto y tendencia.

Código: `ia_modulo.py` (ciclo principal) y `comun.py` (funciones estadísticas compartidas). Ver [Anexos 6.5.7](06‐Anexos).

## 10.2 Por qué un enfoque híbrido (estadística + LLM)
- Un modelo de lenguaje **no es confiable para calcular** y puede inventar cifras. Por eso **todos los números los calcula la estadística local**, que es predecible y verificable. **El modelo no decide ningún número:** los números del JSON final los pone el script.
- Gemini hace lo que la estadística no hace bien: convertir varios indicadores en una frase accionable para alguien que no es ingeniero.
- Cada respuesta del modelo pasa por **dos chequeos automáticos** (sección 10.6). Si no los pasa, o si falla la API, se usa una **plantilla fija** con los mismos números. Así siempre hay una recomendación coherente.

## 10.3 Datos de entrada
| Fuente | Uso |
|---|---|
| Recolección real (`origen = 'csv'`: el CSV del ESP32 importado a SQLite, o directamente el archivo con `--csv`) | **Línea base** por hora del día |
| Telemetría en vivo (`origen = 'mqtt'`) | **Lectura actual** y tasa de descenso del nivel |
| `eventos.md` (bitácora del equipo) | Intervalos que **se excluyen** del análisis, con 15 min de margen después del fin: llenados, descensos provocados, mantenimiento, sensor desconectado, etc. |

- La base SQLite se abre **en solo lectura** y nunca incluye filas `origen = 'prueba'`.
- Si la última lectura tiene más de **30 min**, la recomendación debe decir que los datos están desactualizados.

## 10.4 Parte estadística (`comun.py`)

### Línea base y anomalía (z robusto)
- Para cada **hora local (0–23)** se calcula la **mediana** y la **MAD escalada** (× 1,4826, comparable a una desviación estándar) de temperatura y humedad, solo con los datos reales de la recolección.
- Para la lectura actual: z = (valor − mediana de esa hora) / σ, con σ = max(MAD escalada, piso). Los pisos son 0,3 °C para la temperatura, 1,5 % para la humedad y 0,5 hPa para la presión. Evitan que una hora con muy poca variación marque anomalía por cualquier décima; son un criterio del equipo, del orden de la resolución práctica del BME280 en el montaje.
- Si esa hora del día tiene **menos de 20 lecturas** en la línea base, se compara contra la línea base **global** (todo el histórico).
- **Anomalía** si |z| > **3,5** en temperatura o en humedad, el umbral de Iglewicz y Hoaglin para valores atípicos con el z modificado [22].

### Tasa de descenso y horas a nivel crítico
1. Las lecturas en vivo (una cada 10 s) se reducen a **medianas por minuto**.
2. El nivel se **compensa por temperatura**. El firmware convierte el eco del HC-SR04 con 343 m/s fijos, pero la velocidad del sonido es 331,3 + 0,606·T m/s, así que si el aire se enfría el tanque "parece" bajar. La altura del tanque (40 cm) se deduce de las propias filas.
3. Se calcula la pendiente **Theil-Sen** de las **últimas 6 h**. Es robusta a lecturas atípicas, a diferencia de los mínimos cuadrados.
4. Hay **descenso claro** solo si se cumplen todas estas condiciones:
   - la pendiente es negativa y **todo su intervalo de confianza del 95 % está por debajo de 0**;
   - la caída en la ventana es **mayor que 2 veces el ruido** del sensor (MAD de los residuos);
   - hay **al menos 12 lecturas**;
   - si la ventana cubre **menos de 3 h**, la caída debe ser de **3 % o más** (por ejemplo, una extracción o una fuga). Así no se confunde ruido o efecto de la temperatura con un descenso.
5. Si hay descenso claro: horas a crítico = (nivel actual − 30 %) / |pendiente|. Si el nivel ya está en 30 % o menos, el resultado es 0. Si la proyección pasa de **168 h** (una semana), se devuelve `null`, porque está más lejos que todo lo observado.

### Riesgo a 24 h (regla fija y explicable; no la decide el modelo)
| Riesgo | Condición |
|---|---|
| **ALTO** | Nivel crítico en ≤ 24 h, o el ESP32 ya está en CRÍTICO |
| **MEDIO** | Nivel crítico en ≤ 72 h, o el ESP32 está en ALERTA, o hay anomalía de temperatura o humedad |
| **BAJO** | Ninguna de las anteriores |

### Análisis auxiliar: ET₀ diario
`et0_diario()` recalcula el ET₀ por día con la Tmax y la Tmin **del día completo** (el firmware usa una ventana corta) y con el día juliano real, por dos métodos: Turc (la misma fórmula del firmware) y Hargreaves-Samani (FAO-56, ec. 52). Sirve para contrastar el valor del dispositivo. Solo se calcula en días con al menos 80 % de cobertura de lecturas.

## 10.5 Parte generativa (Google Gemini)

| Parámetro | Valor |
|---|---|
| Librería | `google-genai` (SDK oficial de la Gemini API) |
| Modelo | `gemini-3.5-flash-lite` (variable `GEMINI_MODEL`) |
| Temperatura | **0,2**: respuestas consistentes, poco "creativas" |
| Salida | JSON (`response_mime_type = application/json`), máx. 300 tokens y **280 caracteres** |
| Clave | `GEMINI_API_KEY` en `/etc/gateway-hidrico.env` (permisos 600; nunca en el código) |
| Frecuencia | **Cada 15 min** (`IA_INTERVALO_MIN`). A mano con `--una-vez`, como en el video |

**Instrucción de sistema (prompt exacto):**
```
Eres un asistente para autoridades municipales de la Sabana Centro (Cundinamarca, Colombia)
durante el fenomeno de El Nino. Recibes SOLO numeros calculados por un sistema IoT que mide un
tanque de agua. Escribe una recomendacion operativa en espanol, de maximo 2 frases y 280 caracteres,
para alguien que no es ingeniero. Reglas: usa solo los numeros que te doy, sin inventar ni redondear
a otros valores; si 'horas_a_critico' es null, no menciones un plazo; no digas que activaste o
cancelaste alarmas; si 'datos_desactualizados' o 'sensor_en_falla' es true, la primera frase lo dice
y la accion es verificar el equipo; si 'tendencia' dice SIN descenso claro, no hables de tendencia a la
baja, descenso ni disminucion del nivel. La primera frase dice la situacion con a lo sumo dos cifras;
la segunda frase es UNA accion concreta que la autoridad puede hacer hoy (por ejemplo: programar
racionamiento por sectores, revisar fugas, verificar el sensor en sitio, mantener la vigilancia),
proporcional al riesgo_24h. Responde solo con JSON: {"recomendacion": "..."}
```

**Contenido del mensaje:** el JSON con los resultados de la estadística, preparado para que el modelo no lo malinterprete (`entrada_modelo()`):
- Si **no** hay descenso claro, **no se le pasa la pendiente** y en su lugar va `"tendencia": "SIN descenso claro del nivel (estable o datos insuficientes)"`. En las pruebas, el modelo leía una pendiente pequeña como "tendencia a la baja".
- Se agregan las conclusiones explícitas `datos_desactualizados` y `sensor_en_falla`.

## 10.6 Chequeos automáticos de la respuesta
| Chequeo | Qué revisa | Si falla |
|---|---|---|
| `chequear_numeros` | Que **cada cifra** del texto sea un dato de entrada (o ese dato redondeado a los decimales escritos), o los horizontes 24 y 72 h. Es estricto a propósito | Se descarta la respuesta y se usa la plantilla |
| `chequear_coherencia` | Lo que la frase **afirma**: que no hable de "bajada", "descenso" o "disminución" si la estadística dijo *sin descenso claro* (salvo frases negadas como "sin descenso"), y que avise si los datos tienen más de 30 min | Se descarta la respuesta y se usa la plantilla |

**Plantilla fija** (respaldo), por ejemplo: *"Riesgo BAJO en 24 h. Nivel 86.8 %, estado NORMAL. Sin descenso claro del nivel."*, con frases extra si hay plazo a crítico, anomalía, sensor en falla o datos viejos.

## 10.7 Salida y flujo

```mermaid
flowchart LR
  DB[("SQLite (solo lectura)<br/>csv = línea base · mqtt = en vivo")] --> EV["Excluir intervalos<br/>de eventos.md"]
  EV --> EST["comun.py<br/>z robusto · Theil-Sen · riesgo 24 h"]
  EST --> GEM["Gemini<br/>redacta la recomendación"]
  GEM --> CHK{"chequear_numeros y<br/>chequear_coherencia"}
  CHK -- "ok" --> OUT1["fuente = estadistica+llm"]
  CHK -- "rechazada / falla API / sin clave" --> OUT2["fuente = estadistica+plantilla"]
  OUT1 --> T["MQTT local (QoS 1, retenido)<br/>sabana/hidrico/nodo01/ia"]
  OUT2 --> T
  T --> G["gateway.py"] --> U["Ubidots nodo01-ctrl<br/>ia_horas_a_critico · ia_anomalia"]
  EST -.-> LOG[("ia_log.jsonl<br/>entrada, salida, chequeos")]
```

**Mensaje publicado en `sabana/hidrico/nodo01/ia`** (formato de `un_ciclo()`; valores de ejemplo coherentes con la demostración del 13 de noviembre):
```json
{
  "ts": "2026-11-13T18:15:12Z",
  "horas_a_critico": null,
  "anomalia": 0,
  "riesgo_24h": "BAJO",
  "recomendacion": "El nivel del tanque está en 86.8% con riesgo 24h bajo. Mantener la vigilancia en el suministro municipal.",
  "modelo": "gemini-3.5-flash-lite",
  "fuente": "estadistica+llm"
}
```
El gateway convierte `horas_a_critico: null` en **−1** (Ubidots solo acepta números) y guarda el texto, `riesgo_24h` y `fuente` en el *context* de `ia_horas_a_critico`, que es lo que muestra el widget "Recomendación de IA". Como el mensaje es **retenido**, si el gateway se reinicia recibe de inmediato la última recomendación.

**Trazabilidad:** cada ciclo se guarda en `ia_log.jsonl` con la entrada completa, la salida, el resultado del chequeo, el motivo si se usó la plantilla y la respuesta original del modelo. Es la evidencia para validar el módulo.

## 10.8 Por qué cada 15 minutos y no en cada lectura
- **El fenómeno es lento:** en un tanque real el nivel baja en horas o días, y la tasa se calcula sobre 6 h.
- **Cuota y costo de la API:** 96 consultas al día en vez de 8.640.
- **La alerta no depende de la IA** (regla de diseño, sección 10.1).
- **Consecuencia visible en el video:** después de la caída forzada de 86 % a 0 %, el tablero mostraba *Crítico* mientras la recomendación todavía era la del ciclo anterior. Es el comportamiento esperado. Como mejora futura, se propone una consulta extra cuando cambie el estado.

## 10.9 Validación
- Los chequeos `chequear_numeros` y `chequear_coherencia` se aplican en **cada** respuesta del modelo, y el resultado queda registrado en `ia_log.jsonl`.
- Prueba de "API caída" con `--sin-llm`: el módulo entrega la plantilla con los mismos números.
- Comparación manual del texto con el tablero (86.8 % en la recomendación frente a 86.8 % en "Nivel actual").
- Se puede validar sin la Raspberry, directamente desde el CSV real: `python ia_modulo.py --csv datos.csv --una-vez --imprimir --sin-llm`.
- **Limitación:** `horas_a_critico` no se validó con un descenso real y sostenido (ver [Autoevaluación](04‐Autoevaluacion)).

**Referencia:** [22] B. Iglewicz and D. C. Hoaglin, *How to Detect and Handle Outliers*, ASQC Quality Press, 1993.
