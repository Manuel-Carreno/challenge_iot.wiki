# 6. Anexos

## 6.1 Código fuente completo (probado en Wokwi)

```cpp
#include <Wire.h>
#include <Adafruit_BMP085.h>
#include <DHT.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>


#define TRIG_PIN     5
#define ECHO_PIN     18
#define DHT_PIN      15
#define SDA_PIN      21
#define SCL_PIN      22
#define LDR_PIN      34   
#define LED_ROJO     25
#define LED_AMARILLO 26
#define LED_VERDE    27
#define BUZZER_PIN   14

#define DHTTYPE DHT22
#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64

DHT dht(DHT_PIN, DHTTYPE);
Adafruit_BMP085 bmp;
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);


const float ALTURA_TANQUE_CM = 20.0; 


const float NIVEL_NORMAL_MIN   = 70.0;  
const float NIVEL_ALERTA_MIN   = 30.0;

const float TEMP_RIESGO        = 20.0; 

const float HUM_ALERTA         = 50.0;  
const float HUM_CRITICA        = 40.0;

void setup() {
  Serial.begin(115200);
  Wire.begin(SDA_PIN, SCL_PIN);

  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  pinMode(LDR_PIN, INPUT);
  pinMode(LED_ROJO, OUTPUT);
  pinMode(LED_AMARILLO, OUTPUT);
  pinMode(LED_VERDE, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT);

  dht.begin();

  if (!bmp.begin()) {
    Serial.println("Error: BMP180 no detectado");
    while (1);
  }
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println("Error: OLED no detectado");
    while (1);
  }
  display.clearDisplay();
  display.display();
}

float leerDistanciaCM() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);
  long duracion = pulseIn(ECHO_PIN, HIGH, 30000);
  if (duracion == 0) return -1;
  return duracion * 0.0343 / 2;
}


void apagarLeds() {
  digitalWrite(LED_ROJO, LOW);
  digitalWrite(LED_AMARILLO, LOW);
  digitalWrite(LED_VERDE, LOW);
}

void loop() {
  float tempBMP = bmp.readTemperature();
  float presion = bmp.readPressure() / 100.0F;
  float humedad = dht.readHumidity();
  float tempDHT = dht.readTemperature();

  float distancia = leerDistanciaCM();
  float nivelCM = ALTURA_TANQUE_CM - distancia;
  float nivelPorc = (nivelCM / ALTURA_TANQUE_CM) * 100.0;
  nivelPorc = constrain(nivelPorc, 0, 100);

  int luzDetectada = digitalRead(LDR_PIN); 
  int riesgoNivel = 0;
  if (nivelPorc < NIVEL_ALERTA_MIN) riesgoNivel = 2;
  else if (nivelPorc < NIVEL_NORMAL_MIN) riesgoNivel = 1;

  int riesgoTemp = (tempDHT > TEMP_RIESGO) ? 1 : 0;

  int riesgoHum = 0;
  if (humedad < HUM_CRITICA) riesgoHum = 2;
  else if (humedad < HUM_ALERTA) riesgoHum = 1;

  int riesgoLuz = (luzDetectada == LOW) ? 1 : 0; 


  float pesoNivel = 0.45;
  float pesoHum   = 0.25;
  float pesoTemp  = 0.15;
  float pesoLuz   = 0.15;

  float scoreFinal = (riesgoNivel * pesoNivel) +
                      (riesgoHum   * pesoHum) +
                      (riesgoTemp  * pesoTemp) +
                      (riesgoLuz   * pesoLuz);

  
  String estado;
  apagarLeds();
  if (scoreFinal >= 1.2) {
    estado = "CRITICO";
    digitalWrite(LED_ROJO, HIGH);
    tone(BUZZER_PIN, 1000); 
  } else if (scoreFinal >= 0.5) {
    estado = "ALERTA";
    digitalWrite(LED_AMARILLO, HIGH);
    // beep intermitente
    tone(BUZZER_PIN, 800, 200);
  } else {
    estado = "NORMAL";
    digitalWrite(LED_VERDE, HIGH);
    noTone(BUZZER_PIN);
  }

 
  Serial.println("----------------------");
  Serial.print("Nivel: "); Serial.print(nivelPorc); Serial.println(" %");
  Serial.print("Temp: "); Serial.print(tempDHT); Serial.println(" C");
  Serial.print("Humedad: "); Serial.print(humedad); Serial.println(" %");
  Serial.print("Presion: "); Serial.print(presion); Serial.println(" hPa");
  Serial.print("Score riesgo: "); Serial.println(scoreFinal);
  Serial.print("Estado: "); Serial.println(estado);


  display.clearDisplay();
  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);
  display.setCursor(0, 0);
  display.print("Nivel: "); display.print(nivelPorc); display.println(" %");
  display.print("Temp: "); display.print(tempDHT); display.println(" C");
  display.print("Hum: "); display.print(humedad); display.println(" %");
  display.setTextSize(2);
  display.setCursor(0, 40);
  display.println(estado);
  display.display();

  delay(2000);
}
```

## Código Challenge 2
```
  #include <Wire.h>
  #include <math.h>
  #include <Adafruit_BME280.h>
  #include <Adafruit_GFX.h>
  #include <Adafruit_SSD1306.h>

  #include <WiFi.h>
  #include <ESPAsyncWebServer.h>

  #include <freertos/FreeRTOS.h>
  #include <freertos/semphr.h>

  // ============================================================
  // WIFI / SERVIDOR
  // ============================================================

  const char* ssid       = "<SSID_DEL_SITIO>";
  const char* password   = "********";
  const char* authUser   = "********";
  const char* authPass   = "********";

  AsyncWebServer server(80);

  // ============================================================
  // PINES
  // ============================================================

  #define SDA_PIN 21
  #define SCL_PIN 22

  #define TRIG_PIN 5
  #define ECHO_PIN 18

  #define LED_ROJO 25
  #define LED_AMARILLO 26
  #define LED_VERDE 27

  #define LDR_PIN 34
  #define BUZZER_PIN 14

  #define SCREEN_WIDTH 128
  #define SCREEN_HEIGHT 64

  // ============================================================
  // SENSORES
  // ============================================================

  Adafruit_BME280 bme;

  Adafruit_SSD1306 display(
    SCREEN_WIDTH,
    SCREEN_HEIGHT,
    &Wire,
    -1
  );

  // ============================================================
  // CONFIGURACIÓN
  // ============================================================

  const float ALTURA_TANQUE_CM = 38.0;

  const float NIVEL_NORMAL_MIN = 70.0;
  const float NIVEL_ALERTA_MIN = 30.0;

  const float TEMP_RIESGO = 20.0;

  const float HUM_ALERTA = 60.0;
  const float HUM_CRITICA = 50.0;

  const int UMBRAL_LUZ = 2000;

  const float LATITUD_GRADOS = 4.86;
  const int DIA_JULIANO = 268;

  const float KRS = 0.16;

  const unsigned long VENTANA_TMAX_TMIN_MS = 300000UL;

  const float ET0_ALERTA = 3.0;
  const float ET0_CRITICO = 4.5;

  float tMaxHoy = -1000.0;
  float tMinHoy = 1000.0;

  unsigned long inicioVentana = 0;

  // ============================================================
  // DATOS COMPARTIDOS
  // ============================================================

  struct DatosSensor {

    float temp = 0;
    float presion = 0;
    float humedad = 0;
    float nivelPorc = 0;
    float et0Actual = 0;

    int luzAnalog = 0;

    String estado = "NORMAL";

    // NUEVO: bandera compartida para silenciar el buzzer desde el tablero
    bool alarmaSilenciada = false;
  };

  DatosSensor datosCompartidos;

  SemaphoreHandle_t datosMutex;

  // NUEVO: guarda el estado del ciclo anterior para detectar cuándo empieza
  // un episodio de riesgo NUEVO (y así reactivar el sonido automáticamente)
  String estadoAnterior = "NORMAL";

  // ============================================================
  // HISTÓRICO
  // ============================================================

  #define HIST_TAM 20

  struct Muestra {

    unsigned long t;

    float nivelPorc;
    float temp;
    float humedad;

    String estado;
  };

  Muestra historial[HIST_TAM];

  int histIndice = 0;

  bool histLleno = false;

  // ============================================================
  // PROTOTIPOS
  // ============================================================

  void tareaMedicion(void *parametro);
  void tareaRed(void *parametro);

  float leerDistanciaCruda();
  float leerDistanciaCM();

  void apagarLeds();

  float calcularRa(float latitudGrados, int diaJuliano);
  float calcularRs(float tMax, float tMin, float Ra);
  float calcularET0Turc(
    float tMax,
    float tMin,
    float humedadPromedio
  );

  String construirJSONActual();
  String construirJSONHistorial();

  String construirHTML();

  // ============================================================
  // SETUP
  // ============================================================

  void setup() {

    Serial.begin(115200);

    Wire.begin(SDA_PIN, SCL_PIN);

    pinMode(TRIG_PIN, OUTPUT);
    pinMode(ECHO_PIN, INPUT);

    pinMode(LED_ROJO, OUTPUT);
    pinMode(LED_AMARILLO, OUTPUT);
    pinMode(LED_VERDE, OUTPUT);

    pinMode(BUZZER_PIN, OUTPUT);

    if (!bme.begin(0x76)) {
      Serial.println("BME280 no encontrado");
      while (1);
    }

    if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
      Serial.println("OLED no encontrado");
      while (1);
    }

    display.clearDisplay();
    display.display();

    inicioVentana = millis();

    datosMutex = xSemaphoreCreateMutex();

    Serial.println("Sensores listos");

    xTaskCreatePinnedToCore(
      tareaMedicion, "Medicion", 4096, NULL, 1, NULL, 1
    );

    xTaskCreatePinnedToCore(
      tareaRed, "Red", 8192, NULL, 1, NULL, 0
    );
  }

  // ============================================================
  // LOOP
  // ============================================================

  void loop() {
    vTaskDelay(pdMS_TO_TICKS(1000));
  }

  // ============================================================
  // TAREA DE MEDICIÓN
  // ============================================================

  void tareaMedicion(void *parametro) {

    for (;;) {

      float temp = bme.readTemperature();
      float presion = bme.readPressure() / 100.0F;
      float humedad = bme.readHumidity();
      float distancia = leerDistanciaCM();

      float nivelCM = ALTURA_TANQUE_CM - distancia;
      float nivelPorc = (nivelCM / ALTURA_TANQUE_CM) * 100.0;
      nivelPorc = constrain(nivelPorc, 0, 100);

      int luzAnalog = analogRead(LDR_PIN);

      if (millis() - inicioVentana >= VENTANA_TMAX_TMIN_MS) {
        tMaxHoy = temp;
        tMinHoy = temp;
        inicioVentana = millis();
      } else {
        if (temp > tMaxHoy) tMaxHoy = temp;
        if (temp < tMinHoy) tMinHoy = temp;
      }

      float et0Actual = calcularET0Turc(tMaxHoy, tMinHoy, humedad);

      int riesgoNivel = 0;
      if (nivelPorc < NIVEL_ALERTA_MIN) riesgoNivel = 2;
      else if (nivelPorc < NIVEL_NORMAL_MIN) riesgoNivel = 1;

      int riesgoTemp = (temp > TEMP_RIESGO) ? 1 : 0;

      int riesgoHum = 0;
      if (humedad < HUM_CRITICA) riesgoHum = 2;
      else if (humedad < HUM_ALERTA) riesgoHum = 1;

      int riesgoLuz = (luzAnalog < UMBRAL_LUZ) ? 1 : 0;

      int riesgoET = 0;
      if (et0Actual >= ET0_CRITICO) riesgoET = 2;
      else if (et0Actual >= ET0_ALERTA) riesgoET = 1;

      float pesoNivel = 0.40, pesoHum = 0.20, pesoTemp = 0.10, pesoLuz = 0.10, pesoET = 0.20;

      float scoreFinal =
        (riesgoNivel * pesoNivel) + (riesgoHum * pesoHum) +
        (riesgoTemp * pesoTemp) + (riesgoLuz * pesoLuz) +
        (riesgoET * pesoET);

      String estado;
      apagarLeds();

      // NUEVO: leemos (bajo mutex) si el usuario silenció la alarma desde el tablero
      bool silenciada = false;
      if (xSemaphoreTake(datosMutex, portMAX_DELAY) == pdTRUE) {
        silenciada = datosCompartidos.alarmaSilenciada;
        xSemaphoreGive(datosMutex);
      }

      if (scoreFinal >= 1.2) {
        estado = "CRITICO";
        digitalWrite(LED_ROJO, HIGH);
      } else if (scoreFinal >= 0.5) {
        estado = "ALERTA";
        digitalWrite(LED_AMARILLO, HIGH);
      } else {
        estado = "NORMAL";
        digitalWrite(LED_VERDE, HIGH);
      }

      // NUEVO: si empieza un episodio de riesgo nuevo (antes NORMAL, ahora no),
      // reactivamos el sonido automáticamente para el nuevo evento
          if ((estado != "NORMAL" && estadoAnterior == "NORMAL") ||
          (estado == "CRITICO" && estadoAnterior == "ALERTA")) {
        silenciada = false;
        if (xSemaphoreTake(datosMutex, portMAX_DELAY) == pdTRUE) {
          datosCompartidos.alarmaSilenciada = false;
          xSemaphoreGive(datosMutex);
        }
      }
      estadoAnterior = estado;

      // NUEVO: el buzzer solo suena si hay riesgo Y no está silenciada
      if (estado == "CRITICO" && !silenciada) {
        tone(BUZZER_PIN, 1000);
      } else if (estado == "ALERTA" && !silenciada) {
        tone(BUZZER_PIN, 800, 200);
      } else {
        noTone(BUZZER_PIN);
      }

      Serial.print("Temp: "); Serial.print(temp); Serial.println(" °C");
      Serial.print("Nivel: "); Serial.print(nivelPorc); Serial.println(" %");
      Serial.print("ET0: "); Serial.print(et0Actual); Serial.println(" mm/dia");
      Serial.print("Estado: "); Serial.println(estado);
      Serial.print("Alarma silenciada: "); Serial.println(silenciada ? "SI" : "NO");
      Serial.println("----------------------");

      display.clearDisplay();
      display.setTextSize(1);
      display.setTextColor(SSD1306_WHITE);
      display.setCursor(0, 0);
      display.print("Temp: "); display.print(temp); display.println(" C");
      display.print("Hum: "); display.print(humedad); display.println(" %");
      display.print("Nivel: "); display.print(nivelPorc); display.println(" %");
      display.print("ET0: "); display.print(et0Actual); display.println(" mm/d");
      display.setTextSize(2);
      display.setCursor(0, 40);
      display.println(estado);
      display.display();

      if (xSemaphoreTake(datosMutex, portMAX_DELAY) == pdTRUE) {
        datosCompartidos.temp = temp;
        datosCompartidos.presion = presion;
        datosCompartidos.humedad = humedad;
        datosCompartidos.nivelPorc = nivelPorc;
        datosCompartidos.et0Actual = et0Actual;
        datosCompartidos.luzAnalog = luzAnalog;
        datosCompartidos.estado = estado;

        historial[histIndice] = { millis(), nivelPorc, temp, humedad, estado };
        histIndice = (histIndice + 1) % HIST_TAM;
        if (histIndice == 0) histLleno = true;

        xSemaphoreGive(datosMutex);
      }

      vTaskDelay(pdMS_TO_TICKS(2000));
    }
  }

  // ============================================================
  // TAREA DE RED
  // ============================================================

  void tareaRed(void *parametro) {

    WiFi.begin(ssid, password);
    Serial.print("Conectando a WiFi");
    while (WiFi.status() != WL_CONNECTED) {
      vTaskDelay(pdMS_TO_TICKS(500));
      Serial.print(".");
    }
    Serial.println();
    Serial.print("Conectado. IP: ");
    Serial.println(WiFi.localIP());

    server.on("/api/estado", HTTP_GET, [](AsyncWebServerRequest *request) {
      if (!request->authenticate(authUser, authPass)) {
        return request->requestAuthentication();
      }
      request->send(200, "application/json", construirJSONActual());
    });

    server.on("/api/historial", HTTP_GET, [](AsyncWebServerRequest *request) {
      if (!request->authenticate(authUser, authPass)) {
        return request->requestAuthentication();
      }
      request->send(200, "application/json", construirJSONHistorial());
    });

    // NUEVO: endpoint para silenciar la alarma desde el tablero
    server.on("/api/silenciar", HTTP_POST, [](AsyncWebServerRequest *request) {
      if (!request->authenticate(authUser, authPass)) {
        return request->requestAuthentication();
      }
      if (xSemaphoreTake(datosMutex, portMAX_DELAY) == pdTRUE) {
        datosCompartidos.alarmaSilenciada = true;
        xSemaphoreGive(datosMutex);
      }
      request->send(200, "application/json", "{\"ok\":true}");
    });

    server.on("/", HTTP_GET, [](AsyncWebServerRequest *request) {
      if (!request->authenticate(authUser, authPass)) {
        return request->requestAuthentication();
      }
      request->send(200, "text/html", construirHTML());
    });

    server.begin();
    Serial.println("Servidor web iniciado");

    for (;;) {
      if (WiFi.status() != WL_CONNECTED) {
        Serial.println("WiFi perdido, reconectando...");
        WiFi.disconnect();
        WiFi.begin(ssid, password);
      }
      vTaskDelay(pdMS_TO_TICKS(5000));
    }
  }

  // ============================================================
  // HTML DEL DASHBOARD
  // ============================================================

  String construirHTML() {

    String html = R"rawliteral(
  <!DOCTYPE html>
  <html lang="es">
  <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Monitoreo Ambiental</title>
  <style>
  * { box-sizing: border-box; }
  body { margin: 0; font-family: Arial, Helvetica, sans-serif; background: #f1f5f9; color: #1e293b; }
  .header { background: #0f172a; color: white; padding: 25px; text-align: center; }
  .header h1 { margin: 0; font-size: 28px; }
  .header p { margin-top: 8px; color: #94a3b8; }
  .container { max-width: 1200px; margin: auto; padding: 25px; }
  .estado { padding: 25px; border-radius: 15px; color: white; text-align: center; margin-bottom: 15px; background: #16a34a; transition: 0.3s; }
  .estado h2 { margin: 0; font-size: 28px; }

  /* NUEVO: estilos del botón de silenciar */
  .silenciar-container { text-align: center; margin-bottom: 25px; }
  #btnSilenciar {
      background: #1e293b; color: white; border: none; padding: 12px 24px;
      border-radius: 10px; font-size: 15px; cursor: pointer; transition: 0.2s;
  }
  #btnSilenciar:disabled { background: #cbd5e1; color: #64748b; cursor: not-allowed; }
  #btnSilenciar:not(:disabled):hover { background: #334155; }

  .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 18px; }
  .card { background: white; border-radius: 15px; padding: 22px; box-shadow: 0 4px 12px rgba(0,0,0,0.08); }
  .card-title { color: #64748b; font-size: 15px; margin-bottom: 10px; }
  .valor { font-size: 30px; font-weight: bold; }
  .icon { font-size: 30px; margin-bottom: 10px; }
  .nivel-container { margin-top: 12px; background: #e2e8f0; height: 18px; border-radius: 20px; overflow: hidden; }
  .nivel-bar { height: 100%; width: 0%; background: #2563eb; transition: width 0.5s; }
  .historial { background: white; margin-top: 25px; padding: 25px; border-radius: 15px; box-shadow: 0 4px 12px rgba(0,0,0,0.08); }
  .historial h2 { margin-top: 0; }
  canvas { width: 100% !important; height: 300px !important; }
  .footer { text-align: center; color: #64748b; padding: 25px; font-size: 14px; }
  .actualizado { text-align: right; color: #64748b; font-size: 13px; margin-top: 10px; }
  @media(max-width:600px) { .header h1 { font-size: 22px; } .container { padding: 15px; } .valor { font-size: 25px; } }
  </style>
  </head>
  <body>

  <div class="header">
      <h1>🌱 Monitoreo Ambiental</h1>
      <p>Sistema de monitoreo basado en ESP32</p>
  </div>

  <div class="container">

      <div id="estadoBox" class="estado">
          <h2>ESTADO: <span id="estado">CARGANDO...</span></h2>
      </div>

      <!-- NUEVO: botón para silenciar la alarma -->
      <div class="silenciar-container">
          <button id="btnSilenciar" onclick="silenciarAlarma()">🔇 Silenciar Alarma</button>
      </div>

      <div class="grid">
          <div class="card">
              <div class="icon">🌡️</div>
              <div class="card-title">Temperatura</div>
              <div class="valor"><span id="temp">--</span> °C</div>
          </div>
          <div class="card">
              <div class="icon">💧</div>
              <div class="card-title">Humedad</div>
              <div class="valor"><span id="humedad">--</span> %</div>
          </div>
          <div class="card">
              <div class="icon">🌊</div>
              <div class="card-title">Nivel del tanque</div>
              <div class="valor"><span id="nivel">--</span> %</div>
              <div class="nivel-container"><div id="nivelBar" class="nivel-bar"></div></div>
          </div>
          <div class="card">
              <div class="icon">☀️</div>
              <div class="card-title">Luz</div>
              <div class="valor"><span id="luz">--</span></div>
          </div>
          <div class="card">
              <div class="icon">💨</div>
              <div class="card-title">Presión atmosférica</div>
              <div class="valor"><span id="presion">--</span> hPa</div>
          </div>
          <div class="card">
              <div class="icon">🌱</div>
              <div class="card-title">Evapotranspiración ET0</div>
              <div class="valor"><span id="et0">--</span> mm/día</div>
          </div>
      </div>

      <div class="historial">
          <h2>📈 Histórico</h2>
          <canvas id="grafica"></canvas>
          <div class="actualizado">Última actualización: <span id="hora">--</span></div>
      </div>

  </div>

  <div class="footer">ESP32 • Sistema de monitoreo ambiental</div>

  <script>

  // NUEVO: guarda si el estado actual necesita alarma, para habilitar/deshabilitar el botón
  let estadoActual = 'NORMAL';

  // NUEVO: función que llama al endpoint /api/silenciar
  async function silenciarAlarma() {
      try {
          const boton = document.getElementById('btnSilenciar');
          boton.disabled = true;
          boton.innerText = 'Silenciando...';

          await fetch('/api/silenciar', { method: 'POST' });

          boton.innerText = '🔇 Alarma silenciada';
      } catch (error) {
          console.log('Error silenciando alarma:', error);
          document.getElementById('btnSilenciar').innerText = '🔇 Silenciar Alarma';
          document.getElementById('btnSilenciar').disabled = false;
      }
  }

  async function actualizarDatos() {
      try {
          const respuesta = await fetch('/api/estado');
          const datos = await respuesta.json();

          document.getElementById('temp').innerText = datos.temp.toFixed(2);
          document.getElementById('humedad').innerText = datos.humedad.toFixed(2);
          document.getElementById('nivel').innerText = datos.nivelPorc.toFixed(1);
          document.getElementById('luz').innerText = datos.luz;
          document.getElementById('presion').innerText = datos.presion.toFixed(1);
          document.getElementById('et0').innerText = datos.et0.toFixed(2);
          document.getElementById('estado').innerText = datos.estado;

          document.getElementById('nivelBar').style.width = datos.nivelPorc + '%';

          const caja = document.getElementById('estadoBox');
          if (datos.estado === 'CRITICO') {
              caja.style.background = '#dc2626';
          } else if (datos.estado === 'ALERTA') {
              caja.style.background = '#f59e0b';
          } else {
              caja.style.background = '#16a34a';
          }

          // NUEVO: lógica del botón de silenciar según el estado y la bandera del ESP32
          const boton = document.getElementById('btnSilenciar');
          estadoActual = datos.estado;

          if (datos.estado === 'NORMAL') {
              boton.disabled = true;
              boton.innerText = '🔇 Silenciar Alarma';
          } else if (datos.alarmaSilenciada) {
              boton.disabled = true;
              boton.innerText = '🔇 Alarma silenciada';
          } else {
              boton.disabled = false;
              boton.innerText = '🔇 Silenciar Alarma';
          }

          const ahora = new Date();
          document.getElementById('hora').innerText = ahora.toLocaleTimeString();

      } catch (error) {
          console.log('Error obteniendo datos:', error);
      }
  }

  async function actualizarGrafica() {
      try {
          const respuesta = await fetch('/api/historial');
          const datos = await respuesta.json();

          const canvas = document.getElementById('grafica');
          const ctx = canvas.getContext('2d');

          ctx.clearRect(0, 0, canvas.width, canvas.height);

          if (datos.length < 2) return;

          const ancho = canvas.width;
          const alto = canvas.height;

          ctx.beginPath();
          ctx.strokeStyle = '#2563eb';
          ctx.lineWidth = 3;

          datos.forEach((dato, i) => {
              const x = (i / (datos.length - 1)) * ancho;
              const y = alto - (dato.nivelPorc / 100) * alto;
              if (i === 0) ctx.moveTo(x, y);
              else ctx.lineTo(x, y);
          });

          ctx.stroke();

          let minTemp = datos[0].temp;
          let maxTemp = datos[0].temp;

          datos.forEach(dato => {
              if (dato.temp < minTemp) minTemp = dato.temp;
              if (dato.temp > maxTemp) maxTemp = dato.temp;
          });

          if (maxTemp === minTemp) maxTemp += 1;

          ctx.beginPath();
          ctx.strokeStyle = '#f97316';
          ctx.lineWidth = 2;

          datos.forEach((dato, i) => {
              const x = (i / (datos.length - 1)) * ancho;
              const y = alto - ((dato.temp - minTemp) / (maxTemp - minTemp)) * alto;
              if (i === 0) ctx.moveTo(x, y);
              else ctx.lineTo(x, y);
          });

          ctx.stroke();

      } catch (error) {
          console.log('Error en gráfica:', error);
      }
  }

  actualizarDatos();
  actualizarGrafica();

  setInterval(actualizarDatos, 2000);
  setInterval(actualizarGrafica, 4000);

  </script>

  </body>
  </html>
  )rawliteral";

    return html;
  }

  // ============================================================
  // JSON ACTUAL
  // ============================================================

  String construirJSONActual() {

    String json;

    if (xSemaphoreTake(datosMutex, portMAX_DELAY) == pdTRUE) {

      json = "{";
      json += "\"temp\":" + String(datosCompartidos.temp, 2) + ",";
      json += "\"presion\":" + String(datosCompartidos.presion, 2) + ",";
      json += "\"humedad\":" + String(datosCompartidos.humedad, 2) + ",";
      json += "\"nivelPorc\":" + String(datosCompartidos.nivelPorc, 2) + ",";
      json += "\"et0\":" + String(datosCompartidos.et0Actual, 2) + ",";
      json += "\"luz\":" + String(datosCompartidos.luzAnalog) + ",";
      json += "\"estado\":\"" + datosCompartidos.estado + "\",";
      // NUEVO: exponemos el estado de silencio al frontend
      json += "\"alarmaSilenciada\":" + String(datosCompartidos.alarmaSilenciada ? "true" : "false");
      json += "}";

      xSemaphoreGive(datosMutex);
    }

    return json;
  }

  // ============================================================
  // JSON HISTORIAL
  // ============================================================

  String construirJSONHistorial() {

    String json = "[";

    if (xSemaphoreTake(datosMutex, portMAX_DELAY) == pdTRUE) {

      int total = histLleno ? HIST_TAM : histIndice;
      int inicio = histLleno ? histIndice : 0;

      for (int i = 0; i < total; i++) {
        int idx = (inicio + i) % HIST_TAM;
        Muestra &m = historial[idx];

        json += "{";
        json += "\"t\":" + String(m.t) + ",";
        json += "\"nivelPorc\":" + String(m.nivelPorc, 2) + ",";
        json += "\"temp\":" + String(m.temp, 2) + ",";
        json += "\"humedad\":" + String(m.humedad, 2) + ",";
        json += "\"estado\":\"" + m.estado + "\"";
        json += "}";

        if (i < total - 1) json += ",";
      }

      xSemaphoreGive(datosMutex);
    }

    json += "]";
    return json;
  }

  // ============================================================
  // ULTRASÓNICO
  // ============================================================

  float leerDistanciaCruda() {
    digitalWrite(TRIG_PIN, LOW);
    delayMicroseconds(2);
    digitalWrite(TRIG_PIN, HIGH);
    delayMicroseconds(10);
    digitalWrite(TRIG_PIN, LOW);
    long duracion = pulseIn(ECHO_PIN, HIGH, 30000);
    if (duracion == 0) return -1;
    return duracion * 0.0343 / 2;
  }

  float leerDistanciaCM() {
    const int N = 5;
    float lecturas[N];
    int validas = 0;

    for (int i = 0; i < N; i++) {
      float d = leerDistanciaCruda();
      if (d > 0) {
        lecturas[validas] = d;
        validas++;
      }
      delay(30);
    }

    if (validas == 0) return -1;

    for (int i = 0; i < validas - 1; i++) {
      for (int j = 0; j < validas - i - 1; j++) {
        if (lecturas[j] > lecturas[j + 1]) {
          float tmp = lecturas[j];
          lecturas[j] = lecturas[j + 1];
          lecturas[j + 1] = tmp;
        }
      }
    }

    return lecturas[validas / 2];
  }

  void apagarLeds() {
    digitalWrite(LED_ROJO, LOW);
    digitalWrite(LED_AMARILLO, LOW);
    digitalWrite(LED_VERDE, LOW);
  }

  float calcularRa(float latitudGrados, int diaJuliano) {
    float phi = latitudGrados * PI / 180.0;
    const float Gsc = 0.0820;

    float dr = 1.0 + 0.033 * cos(2.0 * PI * diaJuliano / 365.0);
    float delta = 0.409 * sin(2.0 * PI * diaJuliano / 365.0 - 1.39);
    float ws = acos(-tan(phi) * tan(delta));

    return (24.0 * 60.0 / PI) * Gsc * dr *
          (ws * sin(phi) * sin(delta) + cos(phi) * cos(delta) * sin(ws));
  }

  float calcularRs(float tMax, float tMin, float Ra) {
    float amplitud = tMax - tMin;
    if (amplitud < 0) amplitud = 0;
    return KRS * sqrt(amplitud) * Ra;
  }

  float calcularET0Turc(float tMax, float tMin, float humedadPromedio) {
    float Ra = calcularRa(LATITUD_GRADOS, DIA_JULIANO);
    float Rs = calcularRs(tMax, tMin, Ra);
    float tMedia = (tMax + tMin) / 2.0;

    float K = 1.0;
    if (humedadPromedio < 50.0) {
      K = 1.0 + (50.0 - humedadPromedio) / 70.0;
    }

    float et0 = 0.013 * (tMedia / (tMedia + 15.0)) * (23.8846 * Rs + 50.0) * K;
    if (et0 < 0) et0 = 0;
    return et0;
  }
```




## 6.2 Proyecto Wokwi
[Simulación Wokwi](https://wokwi.com/projects/472298863408540673)

## 6.3 Fotos del circuito físico
<img width="1600" alt="WhatsApp Image 2026-08-22 at 15 55 47" src="https://github.com/user-attachments/assets/12bb2859-397d-4d97-bb64-55cce1f5ee48" />
<img width="1600" height="500" alt="CRITICO" src="https://github.com/user-attachments/assets/8a56abe0-ba91-4d53-90b7-793d7b081424" />



## 6.4 Videos demostrativos
**Challenge #3:** [Video de validación del Challenge #3](PEGAR_ENLACE_DEL_VIDEO)

**Challenges anteriores:**
[Video 1](https://drive.google.com/file/d/1P2EVXW7vv0kwAGzXGNZH_OP_AUegjNyq/view?usp=sharing&t=2.583)
[Video 2](https://drive.google.com/file/d/1lkiqnkszwCIkU-OEZxHKXko38EKrM1s0/view?usp=sharing)

---

## 6.5 Código del Challenge #3

Los archivos también están en la carpeta [`challenge3/`](https://github.com/Manuel-Carreno/challenge_iot/tree/main/challenge3) del repositorio. **Las credenciales se ocultaron con `********`.** Las reales están solo en los equipos del equipo: en el `.ino` local y en `/etc/gateway-hidrico.env` y `/etc/mosquitto/passwd` de la Raspberry.

| Archivo | Dónde corre | Qué hace |
|---|---|---|
| `firmware_challenge3.ino` | ESP32 | Medición, fusión, alarma, tablero local, MQTT y registro CSV |
| `gateway.py` | Raspberry Pi 5 | Recepción MQTT, validación, SQLite, tasa de descenso, reenvío a Ubidots y relevo de la IA y del comando de silenciar |
| `importar_csv.py` | Raspberry Pi 5 | Carga la recolección real (CSV) a SQLite |
| `esquema_sqlite.sql` | Raspberry Pi 5 | Tabla `lecturas` e índices |
| `mosquitto_gateway.conf`, `mosquitto_acl.txt` | Raspberry Pi 5 | Configuración del broker y permisos por usuario |
| `gateway.service`, `gateway.env.example` | Raspberry Pi 5 | Servicio systemd y plantilla de configuración |
| `ia_modulo.py` | Raspberry Pi 5 | Ciclo de la IA cada 15 min: estadística → Gemini → chequeos → publicación MQTT |
| `comun.py` | Raspberry Pi / portátil | Funciones compartidas: carga del CSV/SQLite, línea base, z robusto, Theil-Sen, ET₀ diario y riesgo a 24 h |

### 6.5.1 Firmware del ESP32 (`firmware_challenge3.ino`)

**Librerías:** `Adafruit_BME280`, `Adafruit_SSD1306`/`GFX`, `ESPAsyncWebServer`, `PubSubClient`, `ArduinoJson`, `ESPmDNS`, `LittleFS`, `Preferences`.

**Tareas FreeRTOS:**

| Tarea | Core | Periodo | Función |
|---|---|---|---|
| `tareaMedicion` | 1 | 2 s | Sensores → ET₀ → fusión → estado → LEDs, buzzer, OLED → `datosCompartidos` |
| `tareaRed` | 0 | 5 s (vigilancia) | Wi-Fi, NTP, servidor web y API REST |
| `tareaMQTT` | 0 | 10 s (publicación) | Conexión al broker (mDNS + LWT), publicación de la telemetría y recepción del comando de silenciar |
| `tareaRegistro` | 0 | 30 s | Fila CSV en la flash (desactivada con `REGISTRO_FLASH_ACTIVO 0`) |

```cpp
#include <Wire.h>
  #include <math.h>
  #include <Adafruit_BME280.h>
  #include <Adafruit_GFX.h>
  #include <Adafruit_SSD1306.h>

  #include <WiFi.h>
  #include <ESPAsyncWebServer.h>

// MQTT
#include <WiFiClient.h>
#include <PubSubClient.h>
#include <ArduinoJson.h>
#include <ESPmDNS.h>          // NUEVO: buscar la Raspberry Pi por nombre

// ============================================================
// CREDENCIALES: escribe aqui los valores reales ANTES de compilar.
// No subas este archivo a GitHub con las claves puestas.
// ============================================================
#define WIFI_SSID           "<SSID_DEL_SITIO>"
#define WIFI_PASS           "********"
#define WEB_USER            "********"
#define WEB_PASS            "********"
#define MQTT_USUARIO_ESP32  "esp32"
#define MQTT_CLAVE_ESP32    "********"

  // NUEVO (registro en flash): sistema de archivos, contador de reinicios y hora
  #include <LittleFS.h>
  #include <Preferences.h>
  #include <time.h>

  #include <freertos/FreeRTOS.h>
  #include <freertos/semphr.h>

  // ============================================================
  // WIFI / SERVIDOR
  // ============================================================

  // Las credenciales vienen de los #define de arriba (en la Wiki van ocultas con ********).
  const char* ssid       = WIFI_SSID;
  const char* password   = WIFI_PASS;
  const char* authUser   = WEB_USER;
  const char* authPass   = WEB_PASS;

  // NUEVO: el broker es el Mosquitto de la Raspberry Pi. Se busca por su
  // nombre en la red (mDNS: gateway-hidrico.local) en cada reconexion, asi
  // que funciona aunque el hotspot le cambie la IP. Si no aparece, se usa
  // la IP de respaldo.
  const char* MQTT_HOSTNAME = "gateway-hidrico";            // sin ".local"
  const IPAddress MQTT_IP_RESPALDO(10, 226, 141, 58);       // ultima IP conocida
  const uint16_t MQTT_PORT = 1883;
  const char* MQTT_USER = MQTT_USUARIO_ESP32;
  const char* MQTT_PASS = MQTT_CLAVE_ESP32;

  const char* MQTT_TOPIC_TELEMETRIA = "sabana/hidrico/nodo01/telemetria";
  const char* MQTT_TOPIC_ESTADO = "sabana/hidrico/nodo01/estado_dispositivo";
  const char* MQTT_TOPIC_COMANDO = "sabana/hidrico/nodo01/cmd/silenciar";
  const unsigned long MQTT_INTERVALO_MS = 10000UL;

  AsyncWebServer server(80);

  WiFiClient mqttWifiClient;
  PubSubClient mqttClient(mqttWifiClient);
  uint32_t secuenciaMQTT = 0;
  unsigned long ultimaPublicacionMQTT = 0;

  // ============================================================
  // PINES
  // ============================================================

  #define SDA_PIN 21
  #define SCL_PIN 22

  #define TRIG_PIN 5
  #define ECHO_PIN 18

  #define LED_ROJO 25
  #define LED_AMARILLO 26
  #define LED_VERDE 27

  #define LDR_PIN 34
  #define BUZZER_PIN 14

  #define SCREEN_WIDTH 128
  #define SCREEN_HEIGHT 64

  // ============================================================
  // SENSORES
  // ============================================================

  Adafruit_BME280 bme;

  Adafruit_SSD1306 display(
    SCREEN_WIDTH,
    SCREEN_HEIGHT,
    &Wire,
    -1
  );

  // ============================================================
  // CONFIGURACIÓN
  // ============================================================

  const float ALTURA_TANQUE_CM = 40.0;

  const float NIVEL_NORMAL_MIN = 70.0;
  const float NIVEL_ALERTA_MIN = 30.0;

  const float TEMP_RIESGO = 20.0;

  const float HUM_ALERTA = 60.0;
  const float HUM_CRITICA = 50.0;

  const int UMBRAL_LUZ = 2000;

  const float LATITUD_GRADOS = 4.86;
  const int DIA_JULIANO = 268;

  const float KRS = 0.16;

  const unsigned long VENTANA_TMAX_TMIN_MS = 30000UL;

  const float ET0_ALERTA = 3.0;
  const float ET0_CRITICO = 4.5;

  float tMaxHoy = -1000.0;
  float tMinHoy = 1000.0;

  unsigned long inicioVentana = 0;

  // ============================================================
  // DATOS COMPARTIDOS
  // ============================================================

  struct DatosSensor {

    float temp = 0;
    float presion = 0;
    float humedad = 0;
    float nivelPorc = 0;
    float et0Actual = 0;

    int luzAnalog = 0;

    // NUEVO (registro): datos que el registro en flash necesita
    float distCm = 0;
    float puntaje = 0;
    bool falloHcsr04 = false;
    bool falloBme280 = false;

    String estado = "NORMAL";

    // NUEVO: bandera compartida para silenciar el buzzer desde el tablero
    bool alarmaSilenciada = false;
  };

  DatosSensor datosCompartidos;

  SemaphoreHandle_t datosMutex;

  // NUEVO: guarda el estado del ciclo anterior para detectar cuándo empieza
  // un episodio de riesgo NUEVO (y así reactivar el sonido automáticamente)
  String estadoAnterior = "NORMAL";

  // ============================================================
  // HISTÓRICO
  // ============================================================

  #define HIST_TAM 20

  struct Muestra {

    unsigned long t;

    float nivelPorc;
    float temp;
    float humedad;

    String estado;
  };

  Muestra historial[HIST_TAM];

  int histIndice = 0;

  bool histLleno = false;

  // ============================================================
  // REGISTRO EN FLASH (NUEVO)
  // El ESP32 guarda una fila en un archivo CSV cada cierto tiempo,
  // sin depender del WiFi ni de la Raspberry Pi.
  // ============================================================

  // NUEVO: la recoleccion real termino (CSV final descargado el 9 nov).
  // 0 = no se guardan filas nuevas en la flash; 1 = se vuelve a guardar.
  // El archivo /datos.csv NO se borra y se sigue pudiendo descargar.
  #define REGISTRO_FLASH_ACTIVO 0

  // Intervalo del registro: 30000UL = 30 s (valor usado en la recoleccion real).
  const unsigned long INTERVALO_REGISTRO_MS = 30000UL;

  const char* ARCHIVO_DATOS = "/datos.csv";

  // Tope de seguridad para no llenar la particion (si se alcanza, deja de guardar)
  const size_t MAX_BYTES_ARCHIVO = 1000000;

  const char* ENCABEZADO_CSV =
    "ts_dispositivo,uptime_s,boot,seq,temp_c,hum_pct,pres_hpa,nivel_pct,dist_cm,"
    "luz_adc,et0_mm_dia,puntaje,estado,alarma_silenciada,fallo_hcsr04,fallo_bme280";

  bool archivoListo = false;
  uint32_t bootNumero = 0;
  SemaphoreHandle_t archivoMutex;

  // ============================================================
  // PROTOTIPOS
  // ============================================================

  void tareaMedicion(void *parametro);
  void tareaRed(void *parametro);
  void tareaRegistro(void *parametro);
  void tareaMQTT(void *parametro);
  void callbackMQTT(char* topic, byte* payload, unsigned int length);
  bool publicarTelemetriaMQTT(const DatosSensor &d);
  IPAddress resolverBroker();

  String campoFloat(float valor, int decimales, bool valido);
  int codigoEstado(const String &estado);
  bool registrarFila(const DatosSensor &d, uint32_t seq);
  void reiniciarArchivoDatos();

  float leerDistanciaCruda();
  float leerDistanciaCM();

  void apagarLeds();

  float calcularRa(float latitudGrados, int diaJuliano);
  float calcularRs(float tMax, float tMin, float Ra);
  float calcularET0Turc(
    float tMax,
    float tMin,
    float humedadPromedio
  );

  String construirJSONActual();
  String construirJSONHistorial();

  String construirHTML();

  // ============================================================
  // SETUP
  // ============================================================

  void setup() {

    Serial.begin(115200);

    Wire.begin(SDA_PIN, SCL_PIN);

    pinMode(TRIG_PIN, OUTPUT);
    pinMode(ECHO_PIN, INPUT);

    pinMode(LED_ROJO, OUTPUT);
    pinMode(LED_AMARILLO, OUTPUT);
    pinMode(LED_VERDE, OUTPUT);

    pinMode(BUZZER_PIN, OUTPUT);

    if (!bme.begin(0x76)) {
      Serial.println("BME280 no encontrado");
      while (1);
    }

    if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
      Serial.println("OLED no encontrado");
      while (1);
    }

    display.clearDisplay();
    display.display();

    inicioVentana = millis();

    datosMutex = xSemaphoreCreateMutex();
    archivoMutex = xSemaphoreCreateMutex();

    // NUEVO: cuenta cuantas veces ha arrancado el dispositivo (memoria no volatil)
    Preferences prefs;
    prefs.begin("registro", false);
    bootNumero = prefs.getUInt("boot", 0) + 1;
    prefs.putUInt("boot", bootNumero);
    prefs.end();

    // NUEVO: monta el sistema de archivos (lo formatea solo si esta vacio o daniado)
    if (LittleFS.begin(true)) {
      archivoListo = true;
      if (!LittleFS.exists(ARCHIVO_DATOS)) {
        reiniciarArchivoDatos();
      }
      Serial.print("Registro listo. Boot #");
      Serial.println(bootNumero);
    } else {
      Serial.println("ERROR: LittleFS no pudo montarse, no se guardaran datos");
    }

    Serial.println("Sensores listos");

    xTaskCreatePinnedToCore(
      tareaMedicion, "Medicion", 4096, NULL, 1, NULL, 1
    );

    xTaskCreatePinnedToCore(
      tareaRed, "Red", 8192, NULL, 1, NULL, 0
    );

    // Tarea que guarda una fila cada INTERVALO_REGISTRO_MS (solo si esta activa)
  #if REGISTRO_FLASH_ACTIVO
    xTaskCreatePinnedToCore(
      tareaRegistro, "Registro", 6144, NULL, 1, NULL, 0
    );
  #else
    Serial.println("Registro en flash DESACTIVADO (recoleccion terminada)");
  #endif

    // NUEVO: MQTT corre en una tarea independiente en el core 0.
    xTaskCreatePinnedToCore(
      tareaMQTT, "MQTT", 8192, NULL, 1, NULL, 0
    );
  }

  // ============================================================
  // LOOP
  // ============================================================

  void loop() {
    vTaskDelay(pdMS_TO_TICKS(1000));
  }

  // ============================================================
  // TAREA DE MEDICIÓN
  // ============================================================

  void tareaMedicion(void *parametro) {

    for (;;) {

      float temp = bme.readTemperature();
      float presion = bme.readPressure() / 100.0F;
      float humedad = bme.readHumidity();
      float distancia = leerDistanciaCM();

      // NUEVO: un sensor en falla no debe confundirse con una lectura valida
      bool falloHcsr04 = (distancia < 0);
      bool falloBme280 = isnan(temp) || isnan(humedad) || isnan(presion);

      float nivelCM = ALTURA_TANQUE_CM - distancia;
      float nivelPorc = (nivelCM / ALTURA_TANQUE_CM) * 100.0;
      nivelPorc = constrain(nivelPorc, 0, 100);

      int luzAnalog = analogRead(LDR_PIN);

      if (millis() - inicioVentana >= VENTANA_TMAX_TMIN_MS) {
        tMaxHoy = temp;
        tMinHoy = temp;
        inicioVentana = millis();
      } else {
        if (temp > tMaxHoy) tMaxHoy = temp;
        if (temp < tMinHoy) tMinHoy = temp;
      }

      float et0Actual = calcularET0Turc(tMaxHoy, tMinHoy, humedad);

      int riesgoNivel = 0;
      if (nivelPorc < NIVEL_ALERTA_MIN) riesgoNivel = 2;
      else if (nivelPorc < NIVEL_NORMAL_MIN) riesgoNivel = 1;

      int riesgoTemp = (temp > TEMP_RIESGO) ? 1 : 0;

      int riesgoHum = 0;
      if (humedad < HUM_CRITICA) riesgoHum = 2;
      else if (humedad < HUM_ALERTA) riesgoHum = 1;

      int riesgoLuz = (luzAnalog < UMBRAL_LUZ) ? 1 : 0;

      int riesgoET = 0;
      if (et0Actual >= ET0_CRITICO) riesgoET = 2;
      else if (et0Actual >= ET0_ALERTA) riesgoET = 1;

      float pesoNivel = 0.40, pesoHum = 0.20, pesoTemp = 0.10, pesoLuz = 0.10, pesoET = 0.20;

      float scoreFinal =
        (riesgoNivel * pesoNivel) + (riesgoHum * pesoHum) +
        (riesgoTemp * pesoTemp) + (riesgoLuz * pesoLuz) +
        (riesgoET * pesoET);

      String estado;
      apagarLeds();

      // NUEVO: leemos (bajo mutex) si el usuario silenció la alarma desde el tablero
      bool silenciada = false;
      if (xSemaphoreTake(datosMutex, portMAX_DELAY) == pdTRUE) {
        silenciada = datosCompartidos.alarmaSilenciada;
        xSemaphoreGive(datosMutex);
      }

      if (scoreFinal >= 1.2) {
        estado = "CRITICO";
        digitalWrite(LED_ROJO, HIGH);
      } else if (scoreFinal >= 0.5) {
        estado = "ALERTA";
        digitalWrite(LED_AMARILLO, HIGH);
      } else {
        estado = "NORMAL";
        digitalWrite(LED_VERDE, HIGH);
      }

      // NUEVO: si empieza un episodio de riesgo nuevo (antes NORMAL, ahora no),
      // reactivamos el sonido automáticamente para el nuevo evento
          if ((estado != "NORMAL" && estadoAnterior == "NORMAL") ||
          (estado == "CRITICO" && estadoAnterior == "ALERTA")) {
        silenciada = false;
        if (xSemaphoreTake(datosMutex, portMAX_DELAY) == pdTRUE) {
          datosCompartidos.alarmaSilenciada = false;
          xSemaphoreGive(datosMutex);
        }
      }
      estadoAnterior = estado;

      // NUEVO: el buzzer solo suena si hay riesgo Y no está silenciada
      if (estado == "CRITICO" && !silenciada) {
        tone(BUZZER_PIN, 1000);
      } else if (estado == "ALERTA" && !silenciada) {
        tone(BUZZER_PIN, 800, 200);
      } else {
        noTone(BUZZER_PIN);
      }

      Serial.print("Temp: "); Serial.print(temp); Serial.println(" °C");
      Serial.print("Nivel: "); Serial.print(nivelPorc); Serial.println(" %");
      Serial.print("ET0: "); Serial.print(et0Actual); Serial.println(" mm/dia");
      Serial.print("Estado: "); Serial.println(estado);
      Serial.print("Distancia: "); Serial.print(distancia); Serial.println(" cm"); 
      Serial.print("Alarma silenciada: "); Serial.println(silenciada ? "SI" : "NO");
      Serial.println("----------------------");

      display.clearDisplay();
      display.setTextSize(1);
      display.setTextColor(SSD1306_WHITE);
      display.setCursor(0, 0);
      display.print("Temp: "); display.print(temp); display.println(" C");
      display.print("Hum: "); display.print(humedad); display.println(" %");
      display.print("Nivel: "); display.print(nivelPorc); display.println(" %");
      display.print("ET0: "); display.print(et0Actual); display.println(" mm/d");
      display.setTextSize(2);
      display.setCursor(0, 40);
      display.println(estado);
      display.display();

      if (xSemaphoreTake(datosMutex, portMAX_DELAY) == pdTRUE) {
        datosCompartidos.temp = temp;
        datosCompartidos.presion = presion;
        datosCompartidos.humedad = humedad;
        datosCompartidos.nivelPorc = nivelPorc;
        datosCompartidos.et0Actual = et0Actual;
        datosCompartidos.luzAnalog = luzAnalog;
        datosCompartidos.estado = estado;

        // NUEVO: datos para el registro en flash
        datosCompartidos.distCm = distancia;
        datosCompartidos.puntaje = scoreFinal;
        datosCompartidos.falloHcsr04 = falloHcsr04;
        datosCompartidos.falloBme280 = falloBme280;

        historial[histIndice] = { millis(), nivelPorc, temp, humedad, estado };
        histIndice = (histIndice + 1) % HIST_TAM;
        if (histIndice == 0) histLleno = true;

        xSemaphoreGive(datosMutex);
      }

      vTaskDelay(pdMS_TO_TICKS(2000));
    }
  }

  // ============================================================
  // TAREA DE RED
  // ============================================================

  void tareaRed(void *parametro) {

    WiFi.begin(ssid, password);
    Serial.print("Conectando a WiFi");
    int intentos = 0;
    while (WiFi.status() != WL_CONNECTED) {
      vTaskDelay(pdMS_TO_TICKS(500));
      Serial.print(".");
      // NUEVO: si la red aparece mas tarde (p. ej. hotspot que se enciende despues),
      // volvemos a intentar cada ~10 s en lugar de depender de un unico WiFi.begin
      intentos++;
      if (intentos % 20 == 0) {
        WiFi.disconnect();
        WiFi.begin(ssid, password);
      }
    }
    Serial.println();
    Serial.print("Conectado. IP: ");
    Serial.println(WiFi.localIP());

    // NUEVO: hora real por NTP (UTC). Se mantiene sincronizada mientras haya WiFi.
    configTime(0, 0, "pool.ntp.org", "time.google.com");

    server.on("/api/estado", HTTP_GET, [](AsyncWebServerRequest *request) {
      if (!request->authenticate(authUser, authPass)) {
        return request->requestAuthentication();
      }
      request->send(200, "application/json", construirJSONActual());
    });

    server.on("/api/historial", HTTP_GET, [](AsyncWebServerRequest *request) {
      if (!request->authenticate(authUser, authPass)) {
        return request->requestAuthentication();
      }
      request->send(200, "application/json", construirJSONHistorial());
    });

    // NUEVO: endpoint para silenciar la alarma desde el tablero
    server.on("/api/silenciar", HTTP_POST, [](AsyncWebServerRequest *request) {
      if (!request->authenticate(authUser, authPass)) {
        return request->requestAuthentication();
      }
      if (xSemaphoreTake(datosMutex, portMAX_DELAY) == pdTRUE) {
        datosCompartidos.alarmaSilenciada = true;
        xSemaphoreGive(datosMutex);
      }
      request->send(200, "application/json", "{\"ok\":true}");
    });

    // NUEVO: descarga del archivo de datos guardados en flash
    server.on("/api/datos.csv", HTTP_GET, [](AsyncWebServerRequest *request) {
      if (!request->authenticate(authUser, authPass)) {
        return request->requestAuthentication();
      }
      if (!archivoListo || !LittleFS.exists(ARCHIVO_DATOS)) {
        request->send(404, "text/plain", "Sin datos");
        return;
      }
      request->send(LittleFS, ARCHIVO_DATOS, "text/csv", true);
    });

    // NUEVO: borra el archivo (solo POST y con ?confirmar=si, para evitar accidentes)
    server.on("/api/datos/borrar", HTTP_POST, [](AsyncWebServerRequest *request) {
      if (!request->authenticate(authUser, authPass)) {
        return request->requestAuthentication();
      }
      if (!archivoListo) {
        request->send(500, "text/plain", "Sin sistema de archivos");
        return;
      }
      if (!request->hasParam("confirmar") ||
          request->getParam("confirmar")->value() != "si") {
        request->send(400, "text/plain", "Falta ?confirmar=si");
        return;
      }
      reiniciarArchivoDatos();
      request->send(200, "application/json", "{\"ok\":true}");
    });

    server.on("/", HTTP_GET, [](AsyncWebServerRequest *request) {
      if (!request->authenticate(authUser, authPass)) {
        return request->requestAuthentication();
      }
      request->send(200, "text/html", construirHTML());
    });

    server.begin();
    Serial.println("Servidor web iniciado");

    for (;;) {
      if (WiFi.status() != WL_CONNECTED) {
        Serial.println("WiFi perdido, reconectando...");
        WiFi.disconnect();
        WiFi.begin(ssid, password);
      }
      vTaskDelay(pdMS_TO_TICKS(5000));
    }
  }

  // ============================================================
  // HTML DEL DASHBOARD
  // ============================================================

  String construirHTML() {

    String html = R"rawliteral(
  <!DOCTYPE html>
  <html lang="es">
  <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Monitoreo Ambiental</title>
  <style>
  * { box-sizing: border-box; }
  body { margin: 0; font-family: Arial, Helvetica, sans-serif; background: #f1f5f9; color: #1e293b; }
  .header { background: #0f172a; color: white; padding: 25px; text-align: center; }
  .header h1 { margin: 0; font-size: 28px; }
  .header p { margin-top: 8px; color: #94a3b8; }
  .container { max-width: 1200px; margin: auto; padding: 25px; }
  .estado { padding: 25px; border-radius: 15px; color: white; text-align: center; margin-bottom: 15px; background: #16a34a; transition: 0.3s; }
  .estado h2 { margin: 0; font-size: 28px; }

  /* NUEVO: estilos del botón de silenciar */
  .silenciar-container { text-align: center; margin-bottom: 25px; }
  #btnSilenciar {
      background: #1e293b; color: white; border: none; padding: 12px 24px;
      border-radius: 10px; font-size: 15px; cursor: pointer; transition: 0.2s;
  }
  #btnSilenciar:disabled { background: #cbd5e1; color: #64748b; cursor: not-allowed; }
  #btnSilenciar:not(:disabled):hover { background: #334155; }

  .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 18px; }
  .card { background: white; border-radius: 15px; padding: 22px; box-shadow: 0 4px 12px rgba(0,0,0,0.08); }
  .card-title { color: #64748b; font-size: 15px; margin-bottom: 10px; }
  .valor { font-size: 30px; font-weight: bold; }
  .icon { font-size: 30px; margin-bottom: 10px; }
  .nivel-container { margin-top: 12px; background: #e2e8f0; height: 18px; border-radius: 20px; overflow: hidden; }
  .nivel-bar { height: 100%; width: 0%; background: #2563eb; transition: width 0.5s; }
  .historial { background: white; margin-top: 25px; padding: 25px; border-radius: 15px; box-shadow: 0 4px 12px rgba(0,0,0,0.08); }
  .historial h2 { margin-top: 0; }
  canvas { width: 100% !important; height: 300px !important; }
  .footer { text-align: center; color: #64748b; padding: 25px; font-size: 14px; }
  .actualizado { text-align: right; color: #64748b; font-size: 13px; margin-top: 10px; }
  @media(max-width:600px) { .header h1 { font-size: 22px; } .container { padding: 15px; } .valor { font-size: 25px; } }
  </style>
  </head>
  <body>

  <div class="header">
      <h1>🌱 Monitoreo Ambiental</h1>
      <p>Sistema de monitoreo basado en ESP32</p>
  </div>

  <div class="container">

      <div id="estadoBox" class="estado">
          <h2>ESTADO: <span id="estado">CARGANDO...</span></h2>
      </div>

      <!-- NUEVO: botón para silenciar la alarma -->
      <div class="silenciar-container">
          <button id="btnSilenciar" onclick="silenciarAlarma()">🔇 Silenciar Alarma</button>
      </div>

      <div class="grid">
          <div class="card">
              <div class="icon">🌡️</div>
              <div class="card-title">Temperatura</div>
              <div class="valor"><span id="temp">--</span> °C</div>
          </div>
          <div class="card">
              <div class="icon">💧</div>
              <div class="card-title">Humedad</div>
              <div class="valor"><span id="humedad">--</span> %</div>
          </div>
          <div class="card">
              <div class="icon">🌊</div>
              <div class="card-title">Nivel del tanque</div>
              <div class="valor"><span id="nivel">--</span> %</div>
              <div class="nivel-container"><div id="nivelBar" class="nivel-bar"></div></div>
          </div>
          <div class="card">
              <div class="icon">☀️</div>
              <div class="card-title">Luz</div>
              <div class="valor"><span id="luz">--</span></div>
          </div>
          <div class="card">
              <div class="icon">💨</div>
              <div class="card-title">Presión atmosférica</div>
              <div class="valor"><span id="presion">--</span> hPa</div>
          </div>
          <div class="card">
              <div class="icon">🌱</div>
              <div class="card-title">Evapotranspiración ET0</div>
              <div class="valor"><span id="et0">--</span> mm/día</div>
          </div>
      </div>

      <div class="historial">
          <h2>📈 Histórico</h2>
          <canvas id="grafica"></canvas>
          <div class="actualizado">Última actualización: <span id="hora">--</span></div>
      </div>

  </div>

  <div class="footer">ESP32 • Sistema de monitoreo ambiental</div>

  <script>

  // NUEVO: guarda si el estado actual necesita alarma, para habilitar/deshabilitar el botón
  let estadoActual = 'NORMAL';

  // NUEVO: función que llama al endpoint /api/silenciar
  async function silenciarAlarma() {
      try {
          const boton = document.getElementById('btnSilenciar');
          boton.disabled = true;
          boton.innerText = 'Silenciando...';

          await fetch('/api/silenciar', { method: 'POST' });

          boton.innerText = '🔇 Alarma silenciada';
      } catch (error) {
          console.log('Error silenciando alarma:', error);
          document.getElementById('btnSilenciar').innerText = '🔇 Silenciar Alarma';
          document.getElementById('btnSilenciar').disabled = false;
      }
  }

  async function actualizarDatos() {
      try {
          const respuesta = await fetch('/api/estado');
          const datos = await respuesta.json();

          document.getElementById('temp').innerText = datos.temp.toFixed(2);
          document.getElementById('humedad').innerText = datos.humedad.toFixed(2);
          document.getElementById('nivel').innerText = datos.nivelPorc.toFixed(1);
          document.getElementById('luz').innerText = datos.luz;
          document.getElementById('presion').innerText = datos.presion.toFixed(1);
          document.getElementById('et0').innerText = datos.et0.toFixed(2);
          document.getElementById('estado').innerText = datos.estado;

          document.getElementById('nivelBar').style.width = datos.nivelPorc + '%';

          const caja = document.getElementById('estadoBox');
          if (datos.estado === 'CRITICO') {
              caja.style.background = '#dc2626';
          } else if (datos.estado === 'ALERTA') {
              caja.style.background = '#f59e0b';
          } else {
              caja.style.background = '#16a34a';
          }

          // NUEVO: lógica del botón de silenciar según el estado y la bandera del ESP32
          const boton = document.getElementById('btnSilenciar');
          estadoActual = datos.estado;

          if (datos.estado === 'NORMAL') {
              boton.disabled = true;
              boton.innerText = '🔇 Silenciar Alarma';
          } else if (datos.alarmaSilenciada) {
              boton.disabled = true;
              boton.innerText = '🔇 Alarma silenciada';
          } else {
              boton.disabled = false;
              boton.innerText = '🔇 Silenciar Alarma';
          }

          const ahora = new Date();
          document.getElementById('hora').innerText = ahora.toLocaleTimeString();

      } catch (error) {
          console.log('Error obteniendo datos:', error);
      }
  }

  async function actualizarGrafica() {
      try {
          const respuesta = await fetch('/api/historial');
          const datos = await respuesta.json();

          const canvas = document.getElementById('grafica');
          const ctx = canvas.getContext('2d');

          ctx.clearRect(0, 0, canvas.width, canvas.height);

          if (datos.length < 2) return;

          const ancho = canvas.width;
          const alto = canvas.height;

          ctx.beginPath();
          ctx.strokeStyle = '#2563eb';
          ctx.lineWidth = 3;

          datos.forEach((dato, i) => {
              const x = (i / (datos.length - 1)) * ancho;
              const y = alto - (dato.nivelPorc / 100) * alto;
              if (i === 0) ctx.moveTo(x, y);
              else ctx.lineTo(x, y);
          });

          ctx.stroke();

          let minTemp = datos[0].temp;
          let maxTemp = datos[0].temp;

          datos.forEach(dato => {
              if (dato.temp < minTemp) minTemp = dato.temp;
              if (dato.temp > maxTemp) maxTemp = dato.temp;
          });

          if (maxTemp === minTemp) maxTemp += 1;

          ctx.beginPath();
          ctx.strokeStyle = '#f97316';
          ctx.lineWidth = 2;

          datos.forEach((dato, i) => {
              const x = (i / (datos.length - 1)) * ancho;
              const y = alto - ((dato.temp - minTemp) / (maxTemp - minTemp)) * alto;
              if (i === 0) ctx.moveTo(x, y);
              else ctx.lineTo(x, y);
          });

          ctx.stroke();

      } catch (error) {
          console.log('Error en gráfica:', error);
      }
  }

  actualizarDatos();
  actualizarGrafica();

  setInterval(actualizarDatos, 2000);
  setInterval(actualizarGrafica, 4000);

  </script>

  </body>
  </html>
  )rawliteral";

    return html;
  }

  // ============================================================
  // JSON ACTUAL
  // ============================================================

  String construirJSONActual() {

    String json;

    if (xSemaphoreTake(datosMutex, portMAX_DELAY) == pdTRUE) {

      json = "{";
      json += "\"temp\":" + String(datosCompartidos.temp, 2) + ",";
      json += "\"presion\":" + String(datosCompartidos.presion, 2) + ",";
      json += "\"humedad\":" + String(datosCompartidos.humedad, 2) + ",";
      json += "\"nivelPorc\":" + String(datosCompartidos.nivelPorc, 2) + ",";
      json += "\"et0\":" + String(datosCompartidos.et0Actual, 2) + ",";
      json += "\"luz\":" + String(datosCompartidos.luzAnalog) + ",";
      json += "\"estado\":\"" + datosCompartidos.estado + "\",";
      // NUEVO: exponemos el estado de silencio al frontend
      json += "\"alarmaSilenciada\":" + String(datosCompartidos.alarmaSilenciada ? "true" : "false");
      json += "}";

      xSemaphoreGive(datosMutex);
    }

    return json;
  }

  // ============================================================
  // JSON HISTORIAL
  // ============================================================

  String construirJSONHistorial() {

    String json = "[";

    if (xSemaphoreTake(datosMutex, portMAX_DELAY) == pdTRUE) {

      int total = histLleno ? HIST_TAM : histIndice;
      int inicio = histLleno ? histIndice : 0;

      for (int i = 0; i < total; i++) {
        int idx = (inicio + i) % HIST_TAM;
        Muestra &m = historial[idx];

        json += "{";
        json += "\"t\":" + String(m.t) + ",";
        json += "\"nivelPorc\":" + String(m.nivelPorc, 2) + ",";
        json += "\"temp\":" + String(m.temp, 2) + ",";
        json += "\"humedad\":" + String(m.humedad, 2) + ",";
        json += "\"estado\":\"" + m.estado + "\"";
        json += "}";

        if (i < total - 1) json += ",";
      }

      xSemaphoreGive(datosMutex);
    }

    json += "]";
    return json;
  }

  // ============================================================
  // ULTRASÓNICO
  // ============================================================

  float leerDistanciaCruda() {
    digitalWrite(TRIG_PIN, LOW);
    delayMicroseconds(2);
    digitalWrite(TRIG_PIN, HIGH);
    delayMicroseconds(10);
    digitalWrite(TRIG_PIN, LOW);
    long duracion = pulseIn(ECHO_PIN, HIGH, 30000);
    if (duracion == 0) return -1;
    return duracion * 0.0343 / 2;
  }

  float leerDistanciaCM() {
    const int N = 5;
    float lecturas[N];
    int validas = 0;

    for (int i = 0; i < N; i++) {
      float d = leerDistanciaCruda();
      if (d > 0) {
        lecturas[validas] = d;
        validas++;
      }
      delay(30);
    }

    if (validas == 0) return -1;

    for (int i = 0; i < validas - 1; i++) {
      for (int j = 0; j < validas - i - 1; j++) {
        if (lecturas[j] > lecturas[j + 1]) {
          float tmp = lecturas[j];
          lecturas[j] = lecturas[j + 1];
          lecturas[j + 1] = tmp;
        }
      }
    }

    return lecturas[validas / 2];
  }

  void apagarLeds() {
    digitalWrite(LED_ROJO, LOW);
    digitalWrite(LED_AMARILLO, LOW);
    digitalWrite(LED_VERDE, LOW);
  }

  float calcularRa(float latitudGrados, int diaJuliano) {
    float phi = latitudGrados * PI / 180.0;
    const float Gsc = 0.0820;

    float dr = 1.0 + 0.033 * cos(2.0 * PI * diaJuliano / 365.0);
    float delta = 0.409 * sin(2.0 * PI * diaJuliano / 365.0 - 1.39);
    float ws = acos(-tan(phi) * tan(delta));

    return (24.0 * 60.0 / PI) * Gsc * dr *
          (ws * sin(phi) * sin(delta) + cos(phi) * cos(delta) * sin(ws));
  }

  float calcularRs(float tMax, float tMin, float Ra) {
    float amplitud = tMax - tMin;
    if (amplitud < 0) amplitud = 0;
    return KRS * sqrt(amplitud) * Ra;
  }

  float calcularET0Turc(float tMax, float tMin, float humedadPromedio) {
    float Ra = calcularRa(LATITUD_GRADOS, DIA_JULIANO);
    float Rs = calcularRs(tMax, tMin, Ra);
    float tMedia = (tMax + tMin) / 2.0;

    float K = 1.0;
    if (humedadPromedio < 50.0) {
      K = 1.0 + (50.0 - humedadPromedio) / 70.0;
    }

    float et0 = 0.013 * (tMedia / (tMedia + 15.0)) * (23.8846 * Rs + 50.0) * K;
    if (et0 < 0) et0 = 0;
    return et0;
  }

  // ============================================================
  // REGISTRO EN FLASH (NUEVO)
  // ============================================================

  // Devuelve el numero como texto, o vacio si el dato no es valido
  String campoFloat(float valor, int decimales, bool valido) {
    if (!valido || isnan(valor)) return "";
    return String(valor, decimales);
  }

  // Mismos codigos que el contrato del equipo: 0 NORMAL, 1 ALERTA, 2 CRITICO
  int codigoEstado(const String &estado) {
    if (estado == "CRITICO") return 2;
    if (estado == "ALERTA") return 1;
    return 0;
  }

  // Crea el archivo desde cero, solo con el encabezado
  void reiniciarArchivoDatos() {
    if (xSemaphoreTake(archivoMutex, portMAX_DELAY) == pdTRUE) {
      LittleFS.remove(ARCHIVO_DATOS);
      File f = LittleFS.open(ARCHIVO_DATOS, FILE_WRITE);
      if (f) {
        f.println(ENCABEZADO_CSV);
        f.close();
      }
      xSemaphoreGive(archivoMutex);
    }
  }

  // Agrega una fila al archivo. Devuelve false si no pudo guardarla.
  bool registrarFila(const DatosSensor &d, uint32_t seq) {

    time_t ahora = time(nullptr);
    unsigned long ts = (ahora > 1700000000UL) ? (unsigned long)ahora : 0;  // 0 = sin hora NTP todavia

    bool bmeOk = !d.falloBme280;
    bool hcOk = !d.falloHcsr04;

    String fila;
    fila.reserve(128);
    fila += String(ts) + ",";
    fila += String(millis() / 1000UL) + ",";
    fila += String(bootNumero) + ",";
    fila += String(seq) + ",";
    fila += campoFloat(d.temp, 2, bmeOk) + ",";
    fila += campoFloat(d.humedad, 2, bmeOk) + ",";
    fila += campoFloat(d.presion, 2, bmeOk) + ",";
    fila += campoFloat(d.nivelPorc, 2, hcOk) + ",";
    fila += campoFloat(d.distCm, 2, hcOk) + ",";
    fila += String(d.luzAnalog) + ",";
    fila += campoFloat(d.et0Actual, 2, bmeOk) + ",";
    fila += campoFloat(d.puntaje, 2, true) + ",";
    fila += String(codigoEstado(d.estado)) + ",";
    fila += String(d.alarmaSilenciada ? 1 : 0) + ",";
    fila += String(d.falloHcsr04 ? 1 : 0) + ",";
    fila += String(d.falloBme280 ? 1 : 0);

    bool guardada = false;

    if (xSemaphoreTake(archivoMutex, portMAX_DELAY) == pdTRUE) {
      File f = LittleFS.open(ARCHIVO_DATOS, FILE_APPEND);
      if (f) {
        if (f.size() < MAX_BYTES_ARCHIVO) {
          f.println(fila);
          guardada = true;
        } else {
          Serial.println("Registro: archivo lleno, no se guarda la fila");
        }
        f.close();
      } else {
        Serial.println("Registro: no se pudo abrir el archivo");
      }
      xSemaphoreGive(archivoMutex);
    }

    return guardada;
  }

  // Tarea que, cada INTERVALO_REGISTRO_MS, copia la ultima medicion y la guarda
  void tareaRegistro(void *parametro) {

    if (!archivoListo) {
      Serial.println("Registro desactivado: no hay sistema de archivos");
      vTaskDelete(NULL);
    }

    // Da tiempo a que tareaMedicion complete su primera lectura
    vTaskDelay(pdMS_TO_TICKS(5000));

    uint32_t seq = 0;

    for (;;) {

      DatosSensor copia;

      if (xSemaphoreTake(datosMutex, portMAX_DELAY) == pdTRUE) {
        copia = datosCompartidos;
        xSemaphoreGive(datosMutex);
      }

      if (registrarFila(copia, seq)) {
        Serial.print("Registro: fila ");
        Serial.print(seq);
        Serial.println(" guardada");
      }
      seq++;

      vTaskDelay(pdMS_TO_TICKS(INTERVALO_REGISTRO_MS));
    }
  }

// ============================================================
// MQTT: PUBLICACION DE TELEMETRIA Y RECEPCION DE COMANDOS
// Todas las operaciones de PubSubClient se ejecutan solo aqui.
// ============================================================

void callbackMQTT(char* topic, byte* payload, unsigned int length) {

  if (String(topic) != MQTT_TOPIC_COMANDO) return;

  StaticJsonDocument<128> doc;
  DeserializationError error = deserializeJson(doc, payload, length);

  if (error) {
    Serial.print("MQTT: JSON de comando invalido: ");
    Serial.println(error.c_str());
    return;
  }

  bool silenciar = doc["silenciar"] | false;

  if (silenciar) {
    if (xSemaphoreTake(datosMutex, pdMS_TO_TICKS(100)) == pdTRUE) {
      datosCompartidos.alarmaSilenciada = true;
      xSemaphoreGive(datosMutex);
      Serial.println("MQTT: alarma silenciada por comando remoto");
    }
  }
}

bool publicarTelemetriaMQTT(const DatosSensor &d) {

  StaticJsonDocument<512> doc;

  time_t ahora = time(nullptr);
  uint32_t timestamp = (ahora > 1700000000UL) ? (uint32_t)ahora : 0;

  doc["seq"] = secuenciaMQTT;
  doc["ts_dispositivo"] = timestamp;

  // Si un sensor falla, se envia null y se conserva la bandera de fallo.
  if (d.falloBme280 || isnan(d.temp)) doc["temp_c"] = nullptr;
  else doc["temp_c"] = d.temp;

  if (d.falloBme280 || isnan(d.humedad)) doc["hum_pct"] = nullptr;
  else doc["hum_pct"] = d.humedad;

  if (d.falloBme280 || isnan(d.presion)) doc["pres_hpa"] = nullptr;
  else doc["pres_hpa"] = d.presion;

  if (d.falloHcsr04 || isnan(d.nivelPorc)) doc["nivel_pct"] = nullptr;
  else doc["nivel_pct"] = d.nivelPorc;

  if (d.falloHcsr04 || isnan(d.distCm)) doc["dist_cm"] = nullptr;
  else doc["dist_cm"] = d.distCm;

  doc["luz_adc"] = d.luzAnalog;

  if (d.falloBme280 || isnan(d.et0Actual)) doc["et0_mm_dia"] = nullptr;
  else doc["et0_mm_dia"] = d.et0Actual;

  doc["puntaje"] = d.puntaje;
  doc["estado"] = codigoEstado(d.estado);
  doc["alarma_silenciada"] = d.alarmaSilenciada;
  doc["fallo_hcsr04"] = d.falloHcsr04;
  doc["fallo_bme280"] = d.falloBme280;
  doc["rssi"] = WiFi.RSSI();

  char payload[512];
  size_t longitud = serializeJson(doc, payload, sizeof(payload));

  if (longitud == 0 || longitud >= sizeof(payload)) {
    Serial.println("MQTT: no se pudo serializar el JSON");
    return false;
  }

  bool publicado = mqttClient.publish(
    MQTT_TOPIC_TELEMETRIA,
    payload,
    false
  );

  if (publicado) {
    Serial.print("MQTT publish OK: ");
    Serial.println(payload);
    secuenciaMQTT++;
  } else {
    Serial.println("MQTT: fallo al publicar telemetria");
  }

  return publicado;
}

// NUEVO: busca la IP de la Raspberry Pi por su nombre (mDNS).
// Si no la encuentra en 3 s, devuelve la IP de respaldo.
IPAddress resolverBroker() {

  static bool mdnsIniciado = false;
  if (!mdnsIniciado) {
    mdnsIniciado = MDNS.begin("nodo01");   // nombre del ESP32 en la red
  }

  IPAddress ip = MDNS.queryHost(MQTT_HOSTNAME, 3000);

  if (ip == IPAddress(0, 0, 0, 0)) {
    Serial.print("mDNS: no encontre ");
    Serial.print(MQTT_HOSTNAME);
    Serial.print(".local; uso la IP de respaldo ");
    Serial.println(MQTT_IP_RESPALDO);
    return MQTT_IP_RESPALDO;
  }

  Serial.print("mDNS: ");
  Serial.print(MQTT_HOSTNAME);
  Serial.print(".local esta en ");
  Serial.println(ip);
  return ip;
}

void tareaMQTT(void *parametro) {

  mqttClient.setCallback(callbackMQTT);
  mqttClient.setBufferSize(512);
  mqttClient.setKeepAlive(30);
  mqttClient.setSocketTimeout(5);

  String clientId = "ESP32-HIDRICO-" + String((uint32_t)(ESP.getEfuseMac() & 0xFFFFFFFF), HEX);

  for (;;) {

    // Espera a que tareaRed conecte el ESP32 al Wi-Fi.
    if (WiFi.status() != WL_CONNECTED) {
      if (mqttClient.connected()) mqttClient.disconnect();
      vTaskDelay(pdMS_TO_TICKS(2000));
      continue;
    }

    // Reconexion MQTT sin bloquear las tareas de medicion y registro.
    if (!mqttClient.connected()) {
      // NUEVO: se resuelve la IP en cada intento, por si el hotspot la cambio
      IPAddress ipBroker = resolverBroker();
      mqttClient.setServer(ipBroker, MQTT_PORT);

      Serial.print("MQTT: conectando al broker ");
      Serial.println(ipBroker);

      bool conectado;
      if (strlen(MQTT_USER) > 0) {
        conectado = mqttClient.connect(
          clientId.c_str(),
          MQTT_USER,
          MQTT_PASS,
          MQTT_TOPIC_ESTADO,
          0,
          true,
          "offline"
        );
      } else {
        conectado = mqttClient.connect(
          clientId.c_str(),
          MQTT_TOPIC_ESTADO,
          0,
          true,
          "offline"
        );
      }

      if (conectado) {
        Serial.println("MQTT conectado");
        mqttClient.publish(MQTT_TOPIC_ESTADO, "online", true);
        mqttClient.subscribe(MQTT_TOPIC_COMANDO, 1);
        ultimaPublicacionMQTT = millis();
      } else {
        Serial.print("MQTT: error de conexion, estado=");
        Serial.println(mqttClient.state());
        vTaskDelay(pdMS_TO_TICKS(5000));
        continue;
      }
    }

    // Mantiene viva la conexion y procesa comandos entrantes.
    mqttClient.loop();

    if (millis() - ultimaPublicacionMQTT >= MQTT_INTERVALO_MS) {
      DatosSensor copia;
      bool copiaValida = false;

      if (xSemaphoreTake(datosMutex, pdMS_TO_TICKS(100)) == pdTRUE) {
        copia = datosCompartidos;
        xSemaphoreGive(datosMutex);
        copiaValida = true;
      }

      if (copiaValida) {
        publicarTelemetriaMQTT(copia);
      }
      ultimaPublicacionMQTT = millis();
    }

    vTaskDelay(pdMS_TO_TICKS(20));
  }
}
```

### 6.5.2 Gateway (`gateway.py`)
Ejecución: `python -u gateway.py` (lo hace el servicio systemd). Requiere `paho-mqtt` 2.x.

```python
#!/usr/bin/env python3
"""
gateway.py (v2) - Gateway Raspberry Pi 5 del sistema de riesgo hidrico.

Flujo:  ESP32 --MQTT local--> gateway.py --> SQLite --> Ubidots (MQTT)
1. Recibe la telemetria del ESP32, la valida y la guarda en SQLite.
2. Calcula tasa_nivel_pct_h: pendiente (recta de minimos cuadrados) del nivel
   en los ultimos 30 minutos, en % por hora.
3. Reenvia a Ubidots (dispositivo nodo01) una lectura cada UBIDOTS_INTERVALO_S
   segundos, y de inmediato si cambian 'estado' o 'fallo_sensor'. Cada envio
   lleva la hora original de la lectura. Si no hay internet, las filas quedan
   con enviado_nube = 0 y se envian al volver.
4. Releva el comando de silenciar: Ubidots (nodo01-ctrl/silenciar_alarma = 1)
   -> topic local cmd/silenciar -> ESP32, y regresa la variable a 0.
5. Reenvia el resultado de la IA (topic local 'ia') a nodo01-ctrl.

Toda la configuracion y las credenciales vienen de variables de entorno.
Si falta UBIDOTS_TOKEN, el Gateway funciona solo en modo local (pasos 1 y 2).
"""
import json
import logging
import os
import sqlite3
import sys
import threading
import time
from datetime import datetime, timedelta, timezone
from logging.handlers import RotatingFileHandler

import paho.mqtt.client as mqtt

# ---------------- Configuracion (variables de entorno) ----------------
BASE = os.path.dirname(os.path.abspath(__file__))
MQTT_HOST = os.getenv("MQTT_HOST", "localhost")
MQTT_PUERTO = int(os.getenv("MQTT_PUERTO", "1883"))
MQTT_USUARIO = os.getenv("MQTT_USUARIO", "gateway")
MQTT_CLAVE = os.getenv("MQTT_CLAVE")
DB_PATH = os.getenv("DB_PATH", os.path.join(BASE, "lecturas.db"))
ORIGEN = os.getenv("GATEWAY_ORIGEN", "mqtt")          # 'mqtt' o 'prueba'
LOG_PATH = os.getenv("GATEWAY_LOG", os.path.join(BASE, "gateway.log"))

UBIDOTS_TOKEN = os.getenv("UBIDOTS_TOKEN", "")
UBIDOTS_HOST = os.getenv("UBIDOTS_HOST", "industrial.api.ubidots.com")
UBIDOTS_TLS = os.getenv("UBIDOTS_TLS", "1") == "1"
UBIDOTS_PUERTO = int(os.getenv("UBIDOTS_PUERTO", "8883" if UBIDOTS_TLS else "1883"))
UBIDOTS_CA = os.getenv("UBIDOTS_CA") or None        # ruta a un .pem, opcional
UBIDOTS_DISP = os.getenv("UBIDOTS_DISPOSITIVO", "nodo01")
UBIDOTS_DISP_CTRL = os.getenv("UBIDOTS_DISPOSITIVO_CTRL", "nodo01-ctrl")
UBIDOTS_INTERVALO_S = int(os.getenv("UBIDOTS_INTERVALO_S", "300"))
UBIDOTS_PAUSA_S = float(os.getenv("UBIDOTS_PAUSA_S", "1.1"))   # limite de envios por segundo
UBIDOTS_MAX_ANTIGUEDAD_H = float(os.getenv("UBIDOTS_MAX_ANTIGUEDAD_H", "24"))

VENTANA_TASA_MIN = 30      # ventana de la regresion del nivel
TASA_MIN_PUNTOS = 5        # minimo de lecturas para calcular la pendiente
TASA_MIN_SPAN_MIN = 5      # minimo de minutos cubiertos por la ventana

TOPIC_BASE = "sabana/hidrico/nodo01"
TOPIC_TELEMETRIA = TOPIC_BASE + "/telemetria"
TOPIC_ESTADO = TOPIC_BASE + "/estado_dispositivo"
TOPIC_CMD_SILENCIAR = TOPIC_BASE + "/cmd/silenciar"
TOPIC_IA = TOPIC_BASE + "/ia"

# ---------------- Contrato comun (secciones 4 y 6) ----------------
ESQUEMA = """
CREATE TABLE IF NOT EXISTS lecturas (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  origen TEXT NOT NULL DEFAULT 'mqtt',
  recibido_en TEXT,
  hora_reconstruida INTEGER NOT NULL DEFAULT 0,
  ts_dispositivo INTEGER,
  boot INTEGER, uptime_s INTEGER,
  seq INTEGER,
  temp_c REAL, hum_pct REAL, pres_hpa REAL,
  nivel_pct REAL, dist_cm REAL, luz_adc INTEGER, et0_mm_dia REAL,
  puntaje REAL, estado INTEGER, alarma_silenciada INTEGER,
  fallo_hcsr04 INTEGER, fallo_bme280 INTEGER, rssi INTEGER,
  tasa_nivel_pct_h REAL,
  enviado_nube INTEGER NOT NULL DEFAULT 0
);
CREATE INDEX IF NOT EXISTS idx_lecturas_recibido ON lecturas(recibido_en);
CREATE INDEX IF NOT EXISTS idx_lecturas_pend ON lecturas(enviado_nube);
CREATE UNIQUE INDEX IF NOT EXISTS idx_csv_unico ON lecturas(boot, seq) WHERE origen = 'csv';
"""

CAMPOS = ["seq", "ts_dispositivo", "temp_c", "hum_pct", "pres_hpa",
          "nivel_pct", "dist_cm", "luz_adc", "et0_mm_dia", "puntaje",
          "estado", "alarma_silenciada", "fallo_hcsr04", "fallo_bme280", "rssi"]
BOOLEANOS = ["alarma_silenciada", "fallo_hcsr04", "fallo_bme280"]

# Rangos fisicamente posibles (minimo, maximo). None = sin limite.
RANGOS = {
    "temp_c": (-40, 85),        # rango del BME280
    "hum_pct": (0, 100),
    "pres_hpa": (300, 1100),    # rango del BME280
    "nivel_pct": (0, 100),
    "dist_cm": (0, 400),        # alcance del HC-SR04
    "luz_adc": (0, 4095),       # ADC de 12 bits del ESP32
    "et0_mm_dia": (0, 20),
    "puntaje": (0, None),
    "rssi": (-120, 0),
}

# ---------------- Log ----------------
log = logging.getLogger("gateway")
log.setLevel(logging.INFO)
_fmt = logging.Formatter("%(asctime)s %(levelname)s [%(threadName)s] %(message)s")
for _h in (logging.StreamHandler(sys.stdout),
           RotatingFileHandler(LOG_PATH, maxBytes=1_000_000, backupCount=3)):
    _h.setFormatter(_fmt)
    log.addHandler(_h)

estado_seq = {"ultimo": None, "perdidos": 0}


# ---------------- Utilidades de tiempo ----------------
def iso_utc(dt):
    return dt.isoformat(timespec="seconds").replace("+00:00", "Z")


def iso_a_epoch(texto):
    return datetime.fromisoformat(texto.replace("Z", "+00:00")).timestamp()


# ---------------- Validacion ----------------
def es_numero(v):
    return isinstance(v, (int, float)) and not isinstance(v, bool)


def es_entero(v):
    return isinstance(v, int) and not isinstance(v, bool)


def validar(d):
    """Devuelve (datos_validos, None) o (None, motivo_del_rechazo)."""
    if not isinstance(d, dict):
        return None, "el JSON no es un objeto"
    faltan = [c for c in CAMPOS if c not in d]
    if faltan:
        return None, f"faltan campos: {faltan}"
    for c in ("seq", "ts_dispositivo", "estado"):
        if not es_entero(d[c]):
            return None, f"{c} debe ser entero, llego {d[c]!r}"
    if d["seq"] < 0 or d["ts_dispositivo"] < 0:
        return None, "seq o ts_dispositivo negativos"
    if d["estado"] not in (0, 1, 2):
        return None, f"estado invalido: {d['estado']}"
    for c in BOOLEANOS:
        if not isinstance(d[c], bool):
            return None, f"{c} debe ser true/false, llego {d[c]!r}"
    for c, (minimo, maximo) in RANGOS.items():
        v = d[c]
        if v is None:
            continue
        if not es_numero(v):
            return None, f"{c} no es numero: {v!r}"
        if (minimo is not None and v < minimo) or (maximo is not None and v > maximo):
            return None, f"{c} fuera de rango: {v}"
    return d, None


def revisar_seq(seq):
    ultimo = estado_seq["ultimo"]
    if ultimo is not None:
        if seq > ultimo + 1:
            hueco = seq - ultimo - 1
            estado_seq["perdidos"] += hueco
            log.warning("Hueco de seq: %d -> %d (%d perdidos; total %d)",
                        ultimo, seq, hueco, estado_seq["perdidos"])
        elif seq <= ultimo:
            log.warning("seq bajo de %d a %d: posible reinicio del ESP32", ultimo, seq)
    estado_seq["ultimo"] = seq


# ---------------- Procesamiento: tasa de descenso del nivel ----------------
def pendiente_pct_h(puntos):
    """puntos: lista de (epoch_s, nivel_pct). Pendiente de la recta de minimos
    cuadrados en % por hora, o None si no hay datos suficientes."""
    if len(puntos) < TASA_MIN_PUNTOS:
        return None
    puntos = sorted(puntos)
    t0 = puntos[0][0]
    xs = [(t - t0) / 3600.0 for t, _ in puntos]
    ys = [n for _, n in puntos]
    if xs[-1] - xs[0] < TASA_MIN_SPAN_MIN / 60.0:
        return None
    mx = sum(xs) / len(xs)
    my = sum(ys) / len(ys)
    sxx = sum((x - mx) ** 2 for x in xs)
    if sxx == 0:
        return None
    sxy = sum((x - mx) * (y - my) for x, y in zip(xs, ys))
    return round(sxy / sxx, 3)


def calcular_tasa(db, ahora, nivel):
    corte = iso_utc(ahora - timedelta(minutes=VENTANA_TASA_MIN))
    filas = db.execute(
        "SELECT recibido_en, nivel_pct FROM lecturas "
        "WHERE origen = ? AND recibido_en >= ? AND nivel_pct IS NOT NULL",
        (ORIGEN, corte)).fetchall()
    puntos = [(iso_a_epoch(r), n) for r, n in filas]
    if nivel is not None:
        puntos.append((ahora.timestamp(), nivel))
    return pendiente_pct_h(puntos)


# ---------------- SQLite ----------------
def abrir_db():
    db = sqlite3.connect(DB_PATH, timeout=10)
    db.execute("PRAGMA journal_mode=WAL")
    db.executescript(ESQUEMA)
    db.commit()
    return db


def guardar(db, d):
    def b(v):
        return None if v is None else int(v)
    ahora = datetime.now(timezone.utc).replace(microsecond=0)
    tasa = calcular_tasa(db, ahora, d["nivel_pct"])
    with db:
        db.execute(
            """INSERT INTO lecturas (origen, recibido_en, ts_dispositivo, seq,
                 temp_c, hum_pct, pres_hpa, nivel_pct, dist_cm, luz_adc, et0_mm_dia,
                 puntaje, estado, alarma_silenciada, fallo_hcsr04, fallo_bme280, rssi,
                 tasa_nivel_pct_h)
               VALUES (?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?)""",
            (ORIGEN, iso_utc(ahora), d["ts_dispositivo"], d["seq"],
             d["temp_c"], d["hum_pct"], d["pres_hpa"], d["nivel_pct"], d["dist_cm"],
             b(d["luz_adc"]), d["et0_mm_dia"], d["puntaje"], d["estado"],
             b(d["alarma_silenciada"]), b(d["fallo_hcsr04"]), b(d["fallo_bme280"]),
             b(d["rssi"]), tasa))
    return tasa


# ---------------- Reenvio a Ubidots ----------------
class ReenvioUbidots:
    """Cliente MQTT hacia Ubidots, en su propio hilo, con su propia conexion SQLite."""

    def __init__(self, cliente_local):
        self.local = cliente_local
        self.despertador = threading.Event()
        self.conectado = threading.Event()
        self.lock = threading.Lock()
        self.ia_pendiente = None
        self.ultimo_enviado = None      # (epoch, estado, fallo_sensor)
        self.topic_datos = f"/v1.6/devices/{UBIDOTS_DISP}"
        self.topic_ctrl = f"/v1.6/devices/{UBIDOTS_DISP_CTRL}"
        self.topic_silenciar = f"/v1.6/devices/{UBIDOTS_DISP_CTRL}/silenciar_alarma/lv"

        self.c = mqtt.Client(callback_api_version=mqtt.CallbackAPIVersion.VERSION2,
                             client_id=f"gateway-hidrico-{UBIDOTS_DISP}")
        self.c.username_pw_set(UBIDOTS_TOKEN, "")
        if UBIDOTS_TLS:
            self.c.tls_set(ca_certs=UBIDOTS_CA)
        self.c.on_connect = self._on_connect
        self.c.on_disconnect = self._on_disconnect
        self.c.on_message = self._on_message
        self.c.reconnect_delay_set(min_delay=1, max_delay=60)

    def iniciar(self):
        log.info("Ubidots: %s:%d (TLS=%s), dispositivos %s y %s, intervalo %d s",
                 UBIDOTS_HOST, UBIDOTS_PUERTO, UBIDOTS_TLS, UBIDOTS_DISP,
                 UBIDOTS_DISP_CTRL, UBIDOTS_INTERVALO_S)
        self.c.connect_async(UBIDOTS_HOST, UBIDOTS_PUERTO, keepalive=60)
        self.c.loop_start()
        threading.Thread(target=self._bucle, name="reenvio", daemon=True).start()

    # --- callbacks ---
    def _on_connect(self, c, userdata, flags, reason_code, properties):
        if reason_code.is_failure:
            log.error("Ubidots rechazo la conexion: %s (revisa el token)", reason_code)
            return
        log.info("Conectado a Ubidots")
        self.conectado.set()
        c.subscribe(self.topic_silenciar, qos=1)
        self.despertador.set()

    def _on_disconnect(self, c, userdata, flags, reason_code, properties):
        self.conectado.clear()
        log.warning("Desconectado de Ubidots (%s); las lecturas quedan pendientes", reason_code)

    def _on_message(self, c, userdata, msg):
        try:
            if msg.topic != self.topic_silenciar:
                return
            texto = msg.payload.decode("utf-8", errors="replace").strip()
            try:
                valor = float(texto)
            except ValueError:
                log.warning("Valor de silenciar_alarma no numerico: %r", texto)
                return
            if valor < 0.5:
                return
            info = self.local.publish(TOPIC_CMD_SILENCIAR,
                                      json.dumps({"silenciar": True}), qos=1)
            log.info("SILENCIAR: Ubidots=%s -> publicado en %s (rc=%s)",
                     texto, TOPIC_CMD_SILENCIAR, info.rc)
            # Regresar el interruptor a 0 para el siguiente uso
            c.publish(self.topic_ctrl, json.dumps({"silenciar_alarma": 0}), qos=1)
        except Exception:
            log.exception("Error en el relevo de silenciar")

    # --- interfaz para el hilo principal ---
    def despertar(self):
        self.despertador.set()

    def recibir_ia(self, datos):
        with self.lock:
            self.ia_pendiente = datos
        self.despertador.set()

    # --- envio ---
    def _publicar(self, topic, carga):
        if not self.conectado.is_set():
            return False
        info = self.c.publish(topic, json.dumps(carga), qos=1)
        if info.rc != mqtt.MQTT_ERR_SUCCESS:
            return False
        try:
            info.wait_for_publish(timeout=10)
        except (RuntimeError, ValueError):
            return False
        return info.is_published()

    def _bucle(self):
        db = sqlite3.connect(DB_PATH, timeout=10)
        while True:
            self.despertador.wait(timeout=30)
            self.despertador.clear()
            try:
                self._enviar_ia()
                self._enviar_pendientes(db)
            except Exception:
                log.exception("Error en el ciclo de reenvio; se reintenta")

    def _enviar_ia(self):
        with self.lock:
            datos = self.ia_pendiente
        if datos is None or not self.conectado.is_set():
            return
        horas = datos.get("horas_a_critico")
        horas = -1 if not es_numero(horas) else horas     # contrato v3: null -> -1
        carga = {
            "ia_horas_a_critico": {
                "value": horas,
                "context": {
                    "texto": str(datos.get("recomendacion", ""))[:500],
                    "riesgo_24h": str(datos.get("riesgo_24h", "")),
                    "fuente": str(datos.get("fuente", "")),
                },
            },
            "ia_anomalia": {"value": 1 if datos.get("anomalia") else 0},
        }
        if self._publicar(self.topic_ctrl, carga):
            with self.lock:
                if self.ia_pendiente is datos:
                    self.ia_pendiente = None
            log.info("IA reenviada a %s: horas_a_critico=%s", UBIDOTS_DISP_CTRL, horas)
            time.sleep(UBIDOTS_PAUSA_S)

    def _carga_lectura(self, f, epoch, fallo):
        (_id, _rec, temp, hum, pres, nivel, luz, et0, puntaje, estado, tasa, _fh, _fb) = f
        ts = int(epoch * 1000)            # Ubidots usa milisegundos
        valores = {
            "temperatura": temp, "humedad": hum, "presion": pres, "nivel": nivel,
            "luz": luz, "et0": et0, "puntaje_riesgo": puntaje, "estado": estado,
            "tasa_nivel": tasa, "fallo_sensor": fallo,
        }
        return {k: {"value": v, "timestamp": ts} for k, v in valores.items() if v is not None}

    def _enviar_pendientes(self, db):
        if not self.conectado.is_set():
            return
        filas = db.execute(
            """SELECT id, recibido_en, temp_c, hum_pct, pres_hpa, nivel_pct, luz_adc,
                      et0_mm_dia, puntaje, estado, tasa_nivel_pct_h, fallo_hcsr04, fallo_bme280
               FROM lecturas
               WHERE enviado_nube = 0 AND origen != 'csv'
               ORDER BY id LIMIT 2000""").fetchall()
        if not filas:
            return
        limite = time.time() - UBIDOTS_MAX_ANTIGUEDAD_H * 3600
        procesado_hasta, enviados, viejas = None, 0, 0
        for f in filas:
            fid, recibido, estado = f[0], f[1], f[9]
            epoch = iso_a_epoch(recibido)
            fallo = 1 if (f[11] or f[12]) else 0
            if epoch < limite:
                viejas += 1
                procesado_hasta = fid
                continue
            u = self.ultimo_enviado
            cambio = u is not None and (estado != u[1] or fallo != u[2])
            toca = u is None or (epoch - u[0]) >= UBIDOTS_INTERVALO_S - 5 or cambio
            if toca:
                if not self._publicar(self.topic_datos, self._carga_lectura(f, epoch, fallo)):
                    log.warning("Fallo el envio a Ubidots; se reintenta en el siguiente ciclo")
                    break
                self.ultimo_enviado = (epoch, estado, fallo)
                enviados += 1
                log.info("Enviada a Ubidots la fila id=%d (%s)%s", fid, recibido,
                         " por cambio de estado/fallo" if cambio else "")
                time.sleep(UBIDOTS_PAUSA_S)
            procesado_hasta = fid
        if procesado_hasta is not None:
            with db:
                db.execute("UPDATE lecturas SET enviado_nube = 1 "
                           "WHERE enviado_nube = 0 AND origen != 'csv' AND id <= ?",
                           (procesado_hasta,))
        if viejas:
            log.warning("%d filas pendientes de mas de %.0f h no se enviaron (solo locales)",
                        viejas, UBIDOTS_MAX_ANTIGUEDAD_H)


# ---------------- Callbacks MQTT locales (API version 2 de paho-mqtt) ----------------
def on_connect(cliente, userdata, flags, reason_code, properties):
    if reason_code.is_failure:
        log.error("Conexion al broker local rechazada: %s", reason_code)
        return
    log.info("Conectado a %s:%d como '%s'", MQTT_HOST, MQTT_PUERTO, MQTT_USUARIO)
    cliente.subscribe([(TOPIC_TELEMETRIA, 0), (TOPIC_ESTADO, 0), (TOPIC_IA, 1)])


def on_disconnect(cliente, userdata, flags, reason_code, properties):
    log.warning("Desconectado del broker local (%s); reintentando...", reason_code)


def on_message(cliente, userdata, msg):
    try:
        texto = msg.payload.decode("utf-8", errors="replace")
        reenvio = userdata.get("reenvio")
        if msg.topic == TOPIC_ESTADO:
            log.info("Estado del ESP32: %s", texto)
            return
        if msg.topic == TOPIC_IA:
            try:
                datos = json.loads(texto)
            except json.JSONDecodeError as e:
                log.warning("JSON de IA malformado (%s): %.200s", e, texto)
                return
            if not isinstance(datos, dict):
                log.warning("JSON de IA no es un objeto: %.200s", texto)
                return
            log.info("Resultado de IA recibido (fuente=%s)", datos.get("fuente"))
            if reenvio:
                reenvio.recibir_ia(datos)
            return
        if msg.topic != TOPIC_TELEMETRIA:
            return
        try:
            datos = json.loads(texto)
        except json.JSONDecodeError as e:
            log.warning("JSON malformado (%s): %.200s", e, texto)
            return
        d, error = validar(datos)
        if error:
            log.warning("Lectura rechazada: %s | %.200s", error, texto)
            return
        revisar_seq(d["seq"])
        tasa = guardar(userdata["db"], d)
        log.info("Guardada seq=%d origen=%s nivel=%s tasa=%s %%/h temp=%s estado=%d",
                 d["seq"], ORIGEN, d["nivel_pct"], tasa, d["temp_c"], d["estado"])
        if reenvio:
            reenvio.despertar()
    except Exception:
        log.exception("Error inesperado procesando el mensaje; el servicio sigue")


def main():
    if not MQTT_CLAVE:
        log.error("Falta la variable de entorno MQTT_CLAVE")
        sys.exit(1)
    if ORIGEN not in ("mqtt", "prueba"):
        log.error("GATEWAY_ORIGEN debe ser 'mqtt' o 'prueba', llego %r", ORIGEN)
        sys.exit(1)

    db = abrir_db()
    log.info("Base: %s | origen de lo que llegue por MQTT: %s", DB_PATH, ORIGEN)

    cliente = mqtt.Client(callback_api_version=mqtt.CallbackAPIVersion.VERSION2,
                          client_id="gateway-hidrico")
    cliente.username_pw_set(MQTT_USUARIO, MQTT_CLAVE)
    cliente.on_connect = on_connect
    cliente.on_disconnect = on_disconnect
    cliente.on_message = on_message
    cliente.reconnect_delay_set(min_delay=1, max_delay=30)

    reenvio = None
    if UBIDOTS_TOKEN:
        reenvio = ReenvioUbidots(cliente)
    else:
        log.warning("Sin UBIDOTS_TOKEN: modo solo local (no se reenvia a la nube)")
    cliente.user_data_set({"db": db, "reenvio": reenvio})

    cliente.connect_async(MQTT_HOST, MQTT_PUERTO, keepalive=30)
    if reenvio:
        reenvio.iniciar()
    try:
        cliente.loop_forever(retry_first_connection=True)
    except KeyboardInterrupt:
        log.info("Detenido por el usuario. Mensajes perdidos detectados: %d",
                 estado_seq["perdidos"])
    finally:
        db.close()


if __name__ == "__main__":
    main()
```

### 6.5.3 Importador de la recolección (`importar_csv.py`)
Uso: `python importar_csv.py datosf.csv --db lecturas.db`

```python
#!/usr/bin/env python3
"""
importar_csv.py - Carga el CSV de la recoleccion real (Fase 1) a SQLite.
- Acepta separador ';' o ','. Campo vacio -> NULL.
- Reconstruye la hora de las filas con ts_dispositivo = 0 usando el ancla
  de su mismo boot: hora = ts_ancla + (uptime_s - uptime_ancla).
- Idempotente: INSERT OR IGNORE sobre el indice unico (boot, seq) de origen 'csv'.
- Imprime un informe de calidad de los datos.
Uso: python importar_csv.py datos_AAAA-MM-DD.csv [--db lecturas.db]
"""
import argparse
import csv
import os
import sqlite3
import statistics
import sys
from collections import defaultdict
from datetime import datetime, timezone
from zoneinfo import ZoneInfo

BASE = os.path.dirname(os.path.abspath(__file__))
TZ_LOCAL = ZoneInfo("America/Bogota")
HUECO_MIN_S = 600   # huecos de mas de 10 minutos

ENTEROS = ["ts_dispositivo", "uptime_s", "boot", "seq", "luz_adc", "estado"]
BOOLEANOS = ["alarma_silenciada", "fallo_hcsr04", "fallo_bme280"]
REALES = ["temp_c", "hum_pct", "pres_hpa", "nivel_pct", "dist_cm", "et0_mm_dia", "puntaje"]
COLUMNAS = ENTEROS + REALES + BOOLEANOS

# Mismo esquema que gateway.py (contrato comun, seccion 6)
ESQUEMA = """
CREATE TABLE IF NOT EXISTS lecturas (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  origen TEXT NOT NULL DEFAULT 'mqtt',
  recibido_en TEXT,
  hora_reconstruida INTEGER NOT NULL DEFAULT 0,
  ts_dispositivo INTEGER,
  boot INTEGER, uptime_s INTEGER,
  seq INTEGER,
  temp_c REAL, hum_pct REAL, pres_hpa REAL,
  nivel_pct REAL, dist_cm REAL, luz_adc INTEGER, et0_mm_dia REAL,
  puntaje REAL, estado INTEGER, alarma_silenciada INTEGER,
  fallo_hcsr04 INTEGER, fallo_bme280 INTEGER, rssi INTEGER,
  tasa_nivel_pct_h REAL,
  enviado_nube INTEGER NOT NULL DEFAULT 0
);
CREATE INDEX IF NOT EXISTS idx_lecturas_recibido ON lecturas(recibido_en);
CREATE INDEX IF NOT EXISTS idx_lecturas_pend ON lecturas(enviado_nube);
CREATE UNIQUE INDEX IF NOT EXISTS idx_csv_unico ON lecturas(boot, seq) WHERE origen = 'csv';
"""


def a_entero(t):
    t = (t or "").strip()
    return None if t == "" else int(float(t))


def a_real(t, sep):
    t = (t or "").strip()
    if t == "":
        return None
    if sep == ";":
        t = t.replace(",", ".")   # por si viene coma decimal
    return float(t)


def a_bool(t):
    t = (t or "").strip().lower()
    if t == "":
        return None
    if t in ("1", "true", "si", "yes"):
        return 1
    if t in ("0", "false", "no"):
        return 0
    raise ValueError(f"booleano invalido: {t!r}")


def convertir(r, sep):
    d = {c: a_entero(r[c]) for c in ENTEROS}
    d.update({c: a_real(r[c], sep) for c in REALES})
    d.update({c: a_bool(r[c]) for c in BOOLEANOS})
    for c in ("boot", "seq", "uptime_s"):
        if d[c] is None:
            raise ValueError(f"{c} vacio")
    if d["ts_dispositivo"] is None:
        d["ts_dispositivo"] = 0
    return d


def leer(ruta):
    with open(ruta, newline="", encoding="utf-8-sig") as f:
        primera = f.readline()
        sep = ";" if primera.count(";") > primera.count(",") else ","
        f.seek(0)
        lector = csv.DictReader(f, delimiter=sep)
        encabezado = [c.strip() for c in (lector.fieldnames or [])]
        lector.fieldnames = encabezado
        faltan = [c for c in COLUMNAS if c not in encabezado]
        if faltan:
            sys.exit(f"ERROR: faltan columnas {faltan}. Encabezado leido: {encabezado}")
        filas, rechazadas = [], []
        for n, r in enumerate(lector, start=2):
            try:
                filas.append(convertir(r, sep))
            except (ValueError, TypeError, KeyError) as e:
                rechazadas.append((n, str(e)))
    return sep, filas, rechazadas


def reconstruir(filas):
    """Agrega a cada fila '_epoch' (hora UTC en segundos o None) y '_rec' (0/1)."""
    por_boot = defaultdict(list)
    for f in filas:
        por_boot[f["boot"]].append(f)
    anclas = {}
    for boot, lista in por_boot.items():
        lista.sort(key=lambda f: f["seq"])
        ancla = next((f for f in lista if f["ts_dispositivo"] > 0), None)
        anclas[boot] = ancla
        for f in lista:
            if f["ts_dispositivo"] > 0:
                f["_epoch"], f["_rec"] = f["ts_dispositivo"], 0
            elif ancla is not None:
                f["_epoch"] = ancla["ts_dispositivo"] + (f["uptime_s"] - ancla["uptime_s"])
                f["_rec"] = 1
            else:
                f["_epoch"], f["_rec"] = None, 0
    return por_boot, anclas


def iso_utc(epoch):
    return datetime.fromtimestamp(epoch, timezone.utc).isoformat(timespec="seconds").replace("+00:00", "Z")


def local(epoch):
    return datetime.fromtimestamp(epoch, TZ_LOCAL).strftime("%Y-%m-%d %H:%M")


def insertar(db, filas):
    cur = db.cursor()
    insertadas = 0
    with db:
        for f in filas:
            cur.execute(
                """INSERT OR IGNORE INTO lecturas
                   (origen, recibido_en, hora_reconstruida, ts_dispositivo, boot, uptime_s, seq,
                    temp_c, hum_pct, pres_hpa, nivel_pct, dist_cm, luz_adc, et0_mm_dia,
                    puntaje, estado, alarma_silenciada, fallo_hcsr04, fallo_bme280,
                    rssi, enviado_nube)
                   VALUES ('csv',?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,NULL,1)""",
                (iso_utc(f["_epoch"]) if f["_epoch"] is not None else None, f["_rec"],
                 f["ts_dispositivo"], f["boot"], f["uptime_s"], f["seq"],
                 f["temp_c"], f["hum_pct"], f["pres_hpa"], f["nivel_pct"], f["dist_cm"],
                 f["luz_adc"], f["et0_mm_dia"], f["puntaje"], f["estado"],
                 f["alarma_silenciada"], f["fallo_hcsr04"], f["fallo_bme280"]))
            insertadas += cur.rowcount
    return insertadas


def informe(ruta, sep, filas, rechazadas, por_boot, anclas, insertadas, total_csv_db):
    p = print
    p("=" * 64)
    p(f"INFORME DE IMPORTACION: {os.path.basename(ruta)}")
    p("=" * 64)
    p(f"Separador detectado:        '{sep}'")
    p(f"Filas de datos leidas:      {len(filas) + len(rechazadas)}")
    p(f"Filas rechazadas (danadas): {len(rechazadas)}")
    for n, e in rechazadas[:10]:
        p(f"   linea {n}: {e}")
    p(f"Filas insertadas ahora:     {insertadas}")
    p(f"Filas ya existentes (no duplicadas): {len(filas) - insertadas}")
    p(f"Total filas 'csv' en la base:        {total_csv_db}")

    con_hora = [f for f in filas if f["_epoch"] is not None]
    p("")
    p(f"Con hora propia (NTP):      {sum(1 for f in filas if f['_epoch'] is not None and f['_rec'] == 0)}")
    p(f"Con hora reconstruida:      {sum(f['_rec'] for f in filas)}")
    p(f"Sin hora (no usar en analisis temporal): {len(filas) - len(con_hora)}")
    if con_hora:
        ep = sorted(f["_epoch"] for f in con_hora)
        p(f"Primera hora: {local(ep[0])} (Colombia) / {iso_utc(ep[0])}")
        p(f"Ultima hora:  {local(ep[-1])} (Colombia) / {iso_utc(ep[-1])}")
        p(f"Duracion cubierta: {(ep[-1] - ep[0]) / 3600:.1f} h")

    p("")
    p(f"Arranques (boot): {len(por_boot)}")
    for boot in sorted(por_boot):
        lista = por_boot[boot]
        seqs = [f["seq"] for f in lista]
        faltan_seq = (max(seqs) - min(seqs) + 1) - len(set(seqs))
        eps = [f["_epoch"] for f in lista if f["_epoch"] is not None]
        rango = f"{local(min(eps))} -> {local(max(eps))}" if eps else "SIN HORA"
        difs = [b - a for a, b in zip(eps, eps[1:]) if b > a]
        intervalo = f"{statistics.median(difs):.0f} s" if difs else "-"
        p(f"  boot {boot}: {len(lista)} filas, seq {min(seqs)}-{max(seqs)} "
          f"(faltan {faltan_seq}), ancla: {'si' if anclas[boot] else 'NO'}, "
          f"intervalo mediano {intervalo}, {rango}")

    p("")
    ordenadas = sorted(con_hora, key=lambda f: f["_epoch"])
    huecos = [(a, b) for a, b in zip(ordenadas, ordenadas[1:])
              if b["_epoch"] - a["_epoch"] > HUECO_MIN_S]
    p(f"Huecos de mas de {HUECO_MIN_S // 60} min: {len(huecos)}")
    for a, b in huecos[:20]:
        dur = (b["_epoch"] - a["_epoch"]) / 60
        p(f"  {local(a['_epoch'])} -> {local(b['_epoch'])}  ({dur:.0f} min) "
          f"boot {a['boot']}->{b['boot']}")
    if len(huecos) > 20:
        p(f"  ... y {len(huecos) - 20} mas")

    p("")
    p(f"Filas con fallo_hcsr04 = 1: {sum(1 for f in filas if f['fallo_hcsr04'] == 1)}")
    p(f"Filas con fallo_bme280 = 1: {sum(1 for f in filas if f['fallo_bme280'] == 1)}")
    p(f"Filas con nivel vacio:      {sum(1 for f in filas if f['nivel_pct'] is None)}")
    p(f"Filas con temperatura vacia: {sum(1 for f in filas if f['temp_c'] is None)}")
    p("=" * 64)


def main():
    ap = argparse.ArgumentParser(description="Importa el CSV de la recoleccion a SQLite")
    ap.add_argument("csv")
    ap.add_argument("--db", default=os.getenv("DB_PATH", os.path.join(BASE, "lecturas.db")))
    a = ap.parse_args()

    sep, filas, rechazadas = leer(a.csv)
    por_boot, anclas = reconstruir(filas)
    db = sqlite3.connect(a.db)
    db.execute("PRAGMA journal_mode=WAL")
    db.executescript(ESQUEMA)
    insertadas = insertar(db, filas)
    total = db.execute("SELECT COUNT(*) FROM lecturas WHERE origen='csv'").fetchone()[0]
    db.close()
    informe(a.csv, sep, filas, rechazadas, por_boot, anclas, insertadas, total)


if __name__ == "__main__":
    main()
```

### 6.5.4 Esquema de la base de datos (`esquema_sqlite.sql`)

```sql
-- Esquema de lecturas.db (tomado de gateway.py; igual en importar_csv.py)
CREATE TABLE IF NOT EXISTS lecturas (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  origen TEXT NOT NULL DEFAULT 'mqtt',
  recibido_en TEXT,
  hora_reconstruida INTEGER NOT NULL DEFAULT 0,
  ts_dispositivo INTEGER,
  boot INTEGER, uptime_s INTEGER,
  seq INTEGER,
  temp_c REAL, hum_pct REAL, pres_hpa REAL,
  nivel_pct REAL, dist_cm REAL, luz_adc INTEGER, et0_mm_dia REAL,
  puntaje REAL, estado INTEGER, alarma_silenciada INTEGER,
  fallo_hcsr04 INTEGER, fallo_bme280 INTEGER, rssi INTEGER,
  tasa_nivel_pct_h REAL,
  enviado_nube INTEGER NOT NULL DEFAULT 0
);
CREATE INDEX IF NOT EXISTS idx_lecturas_recibido ON lecturas(recibido_en);
CREATE INDEX IF NOT EXISTS idx_lecturas_pend ON lecturas(enviado_nube);
CREATE UNIQUE INDEX IF NOT EXISTS idx_csv_unico ON lecturas(boot, seq) WHERE origen = 'csv';
```

### 6.5.5 Mosquitto (`/etc/mosquitto/conf.d/gateway.conf` y `/etc/mosquitto/acl`)

```conf
# /etc/mosquitto/conf.d/gateway.conf  (Raspberry Pi 5, Mosquitto 2.0.21)
# El archivo principal /etc/mosquitto/mosquitto.conf es el que trae Raspberry Pi OS
# y no se modifico; esta configuracion se agrega desde conf.d.
listener 1883
allow_anonymous false
password_file /etc/mosquitto/passwd
acl_file /etc/mosquitto/acl
```

```conf
# /etc/mosquitto/acl  (permisos por usuario; las claves estan en /etc/mosquitto/passwd, cifradas)
user esp32
topic write sabana/hidrico/nodo01/telemetria
topic write sabana/hidrico/nodo01/estado_dispositivo
topic read sabana/hidrico/nodo01/cmd/#

user gateway
topic readwrite sabana/hidrico/#
```

Creación de los usuarios (las claves quedan cifradas en `/etc/mosquitto/passwd`):
```bash
sudo mosquitto_passwd -c /etc/mosquitto/passwd esp32
sudo mosquitto_passwd /etc/mosquitto/passwd gateway
sudo systemctl restart mosquitto
```

### 6.5.6 Servicio systemd y configuración (`gateway.service`, `gateway.env.example`)

```ini
[Unit]
Description=Gateway hidrico (ESP32 -> MQTT -> SQLite -> Ubidots)
After=network-online.target mosquitto.service
Wants=network-online.target mosquitto.service

[Service]
Type=simple
User=danielsanabria
WorkingDirectory=/home/danielsanabria/gateway-hidrico
EnvironmentFile=/etc/gateway-hidrico.env
ExecStart=/home/danielsanabria/gateway-hidrico/.venv/bin/python -u gateway.py
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
# Copiar a /etc/gateway-hidrico.env y llenar con los valores reales.
# Permisos: sudo chown <usuario>:<usuario> /etc/gateway-hidrico.env
#           sudo chmod 600 /etc/gateway-hidrico.env
# Este archivo de ejemplo SI va en Git; el real NUNCA.

# --- Broker local (Mosquitto) ---
MQTT_USUARIO=gateway
MQTT_CLAVE=<clave-del-usuario-gateway>

# --- Base de datos y origen ---
DB_PATH=/home/<usuario>/gateway-hidrico/lecturas.db
# 'prueba' durante las pruebas; 'mqtt' para datos reales del prototipo
GATEWAY_ORIGEN=prueba

# --- Ubidots (verificar en la documentacion oficial) ---
UBIDOTS_TOKEN=<token-de-ubidots>
UBIDOTS_HOST=industrial.api.ubidots.com
UBIDOTS_TLS=1
UBIDOTS_PUERTO=8883
# UBIDOTS_CA=/home/<usuario>/gateway-hidrico/ubidots.pem   (solo si TLS falla por certificado)
UBIDOTS_DISPOSITIVO=nodo01
UBIDOTS_DISPOSITIVO_CTRL=nodo01-ctrl
# 300 = cada 5 min (plan STEM). Para pruebas cortas: 60
UBIDOTS_INTERVALO_S=300

# --- Modulo de IA (lo llena Camilo) ---
EVENTOS_MD=/home/<usuario>/gateway-hidrico/eventos.md
GEMINI_API_KEY=<clave-de-gemini>
GEMINI_MODEL=<modelo-vigente>
```

Puesta en marcha:
```bash
sudo cp gateway.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now gateway
journalctl -u gateway -f     # ver el log en vivo (lo que aparece en el video)
```

### 6.5.7 Módulo de IA (`ia_modulo.py`, `comun.py`)
Descripción completa en la [página 10](10-Modulo-de-Inteligencia-Artificial). Requiere `pandas`, `numpy`, `scipy`, `paho-mqtt` y `google-genai`.

Uso:
```bash
python ia_modulo.py --una-vez --imprimir            # un ciclo: muestra el JSON y no publica
python ia_modulo.py --una-vez --imprimir --sin-llm  # prueba de "API caída" (solo plantilla)
python ia_modulo.py                                 # servicio: un ciclo cada IA_INTERVALO_MIN (15)
```

**`ia_modulo.py`**
```python
"""
ia_modulo.py - Paso 8 de la guia de Camilo: modulo de IA que corre en la Raspberry Pi.

Que hace en cada ciclo (por defecto cada 15 minutos):
  1. Abre la base SQLite del Gateway en SOLO LECTURA y toma las lecturas reales
     (origen 'csv' y 'mqtt'; nunca 'prueba'), sin los intervalos de eventos.md.
  2. Estadistica local, predecible y verificable (comun.py):
       - linea de base por hora del dia (mediana y MAD) de temperatura y humedad,
         y anomalia si la lectura actual se aleja mas de 3.5 desviaciones robustas;
       - tasa de descenso del nivel (Theil-Sen, ultimas 6 h) y horas hasta el 30 %,
         solo si el descenso es claro (fuera del ruido del HC-SR04);
       - riesgo a 24 h con una regla fija (BAJO / MEDIO / ALTO).
  3. Le pasa SOLO esos numeros al modelo generativo (Gemini) y le pide una
     recomendacion corta en espanol, en JSON. El modelo no decide ningun numero:
     los numeros del JSON final los pone este script.
  4. Chequeo automatico: si la recomendacion menciona una cifra que no esta en los
     datos de entrada, se descarta y se usa la plantilla fija.
  5. Si la API falla, no hay clave o no hay internet, usa la plantilla fija.
  6. Publica en sabana/hidrico/nodo01/ia (QoS 1, retenido) con el formato del contrato,
     y guarda cada ciclo en ia_log.jsonl para la validacion.

Regla de diseno: este modulo NUNCA dispara ni cancela una alerta. Las alertas son de la
logica de fusion del ESP32.

Configuracion (variables de entorno; en la Pi van en /etc/gateway-hidrico.env, permisos 600):
  DB_PATH            ruta a la base SQLite del Gateway
  EVENTOS_MD         ruta a eventos.md (opcional pero recomendado)
  GEMINI_API_KEY     clave de la API (NUNCA en el codigo ni en el repositorio)
  GEMINI_MODEL       nombre del modelo; confirmar el vigente y su cuota gratuita en ai.google.dev
  MQTT_HOST, MQTT_PUERTO, MQTT_USUARIO, MQTT_CLAVE   broker local Mosquitto (usuario 'gateway')
  IA_INTERVALO_MIN   minutos entre ciclos (por defecto 15)
  IA_LOG             ruta del registro jsonl (por defecto ia_log.jsonl)

Uso:
  python ia_modulo.py --csv datos_2026-11-05.csv --eventos eventos.md --una-vez --imprimir --sin-llm
                                                    # portatil, sin base: directo del CSV real
  python ia_modulo.py --csv datos_finales_recoleccion.xlsx --una-vez --imprimir
                                                    # en la Pi: historia del archivo + lecturas en vivo de SQLite
  python ia_modulo.py --una-vez --imprimir          # un ciclo, muestra el JSON, no publica
  python ia_modulo.py --una-vez --imprimir --sin-llm  # igual, solo plantilla (sin API)
  python ia_modulo.py                               # servicio: un ciclo cada IA_INTERVALO_MIN
"""

from __future__ import annotations

import argparse
import json
import os
import re
import sys
import time
from datetime import datetime, timezone
from pathlib import Path

import pandas as pd

import comun

TOPIC_IA = "sabana/hidrico/nodo01/ia"
ESTADOS = {0: "NORMAL", 1: "ALERTA", 2: "CRITICO"}
MAX_CARACTERES = 280
EDAD_MAX_MIN = 30  # si la ultima lectura es mas vieja, se dice en la recomendacion


# ---------------------------------------------------------------------------
# Configuracion
# ---------------------------------------------------------------------------
def cargar_env(ruta: str | None):
    """Lee un archivo KEY=valor sin depender de python-dotenv. No pisa variables ya definidas."""
    if not ruta or not Path(ruta).exists():
        return
    for linea in Path(ruta).read_text(encoding="utf-8-sig").splitlines():  # utf-8-sig: tolera el BOM del Bloc de notas
        linea = linea.strip()
        if not linea or linea.startswith("#") or "=" not in linea:
            continue
        k, v = linea.split("=", 1)
        os.environ.setdefault(k.strip(), v.strip().strip('"').strip("'"))


def _entero(x) -> int:
    """0 si el campo viene vacio o nulo; nunca rompe el ciclo por un dato faltante."""
    try:
        return 0 if x is None or pd.isna(x) else int(x)
    except (TypeError, ValueError):
        return 0


# ---------------------------------------------------------------------------
# 1 y 2. Datos y estadistica
# ---------------------------------------------------------------------------
def calcular(db_path: str | None, eventos_md: str | None, csvs: list[str] | None = None) -> dict:
    # 'mqtt' siempre, salvo IA_ORIGEN_VIVO=prueba en la sesion 1 (se lee aqui, despues de cargar el .env)
    ORIGEN_VIVO = os.environ.get("IA_ORIGEN_VIVO", "mqtt")
    partes = []
    if csvs:
        # Historia real de la recoleccion (CSV o el consolidado .xlsx). Sirve sola en el portatil, o junto
        # con la base de la Pi: asi no hace falta importar el archivo a SQLite para que la IA lo use.
        hist = comun.cargar_csv(csvs).dropna(subset=["t_utc"]).copy()
        hist["origen"] = "csv"
        partes.append(hist)
    if db_path:
        # IA_ORIGEN_VIVO=prueba solo en la sesion 1: las lecturas del simulador hacen de "lectura en vivo".
        # La linea de base sigue saliendo SOLO de las filas reales (csv).
        vivo = comun.cargar_sqlite(db_path, origenes=("csv", "mqtt", ORIGEN_VIVO))
        if csvs:
            vivo = vivo[vivo["origen"] != "csv"]  # la historia ya viene del archivo: sin duplicar
        partes.append(vivo)
    df = pd.concat(partes, ignore_index=True, sort=False) if partes else pd.DataFrame()
    if not df.empty:
        df = df.sort_values("t_utc").reset_index(drop=True)
        if csvs:
            df.attrs = dict(partes[0].attrs)
    if df.empty:
        raise RuntimeError("La base no tiene lecturas reales (origen csv o mqtt).")
    eventos = comun.leer_eventos(eventos_md) if eventos_md else []
    d = comun.datos_para_analisis(df, eventos)

    # Linea de base: con la semana de recoleccion (origen csv). Si aun no hay csv, con todo lo real.
    historico = d[d["origen"] == "csv"] if (d["origen"] == "csv").any() else d
    base_t = comun.linea_base_por_hora(historico, "temp_c")
    base_h = comun.linea_base_por_hora(historico, "hum_pct")

    # Lectura "actual": la MQTT en vivo mas reciente; si aun no hay en vivo, la ultima del CSV
    # (en ese caso la edad sale grande y la recomendacion dice que los datos estan desactualizados)
    vivas = df[df["origen"] == ORIGEN_VIVO]
    ultima = (vivas if not vivas.empty else df).iloc[-1]
    ahora = pd.Timestamp.now(tz="UTC")
    edad_min = max((ahora - ultima["t_utc"]).total_seconds() / 60, 0.0)
    hora_local = int(ultima["t_local"].hour)

    z_t, base_usada_t = comun.z_con_respaldo(ultima.get("temp_c"), hora_local, base_t, historico, "temp_c")
    z_h, base_usada_h = comun.z_con_respaldo(ultima.get("hum_pct"), hora_local, base_h, historico, "hum_pct")
    anomalia = int(comun.es_anomalia(z_t) or comun.es_anomalia(z_h))

    # Tasa de nivel: lecturas de 10 s se reducen a medianas por minuto antes de Theil-Sen
    fuente_nivel = d[d["origen"] == ORIGEN_VIVO] if not vivas.empty else d
    # Medianas por minuto (lecturas de 10 s) de nivel, distancia y temperatura: la tasa usa las tres
    # para compensar el efecto de la temperatura sobre la velocidad del sonido (comun.nivel_compensado)
    cols = [c for c in ["nivel_pct", "dist_cm", "temp_c"] if c in fuente_nivel]
    nivel = (fuente_nivel.dropna(subset=["nivel_pct"]).set_index("t_utc")[cols]
             .apply(pd.to_numeric, errors="coerce").resample("1min").median()
             .dropna(subset=["nivel_pct"]).reset_index())
    tasa = comun.tasa_nivel(nivel, ventana_h=6.0)

    estado = None if pd.isna(ultima.get("estado")) else int(ultima["estado"])
    riesgo = comun.riesgo_24h(tasa.horas_a_critico, estado, anomalia)

    def r(x, n=1):
        return None if x is None or pd.isna(x) else round(float(x), n)

    return {
        "lectura": {
            "hora_local": ultima["t_local"].strftime("%Y-%m-%d %H:%M"),
            "edad_min": r(edad_min, 0),
            "origen": ultima.get("origen"),
            "temp_c": r(ultima.get("temp_c")), "hum_pct": r(ultima.get("hum_pct")),
            "pres_hpa": r(ultima.get("pres_hpa")), "nivel_pct": r(ultima.get("nivel_pct")),
            "estado": ESTADOS.get(estado, "DESCONOCIDO"),
            "fallo_hcsr04": _entero(ultima.get("fallo_hcsr04")),
            "fallo_bme280": _entero(ultima.get("fallo_bme280")),
        },
        "linea_base_hora": {
            "hora": hora_local,
            "temp_mediana_c": r(base_t.loc[hora_local, "mediana"]) if hora_local in base_t.index else None,
            "hum_mediana_pct": r(base_h.loc[hora_local, "mediana"]) if hora_local in base_h.index else None,
            "z_temp": r(z_t, 2), "z_hum": r(z_h, 2),
            "base_usada": base_usada_t,  # 'hora' (misma hora del dia) o 'global' (sin datos de esa hora)
            "lecturas_historicas": int(len(historico)),
        },
        "nivel": {
            "tasa_pct_h": r(tasa.tasa_pct_h, 3), "ruido_pct": r(tasa.ruido_pct, 2),
            "descenso_claro": tasa.descenso_claro, "motivo": tasa.motivo,
            "horas_a_critico": r(tasa.horas_a_critico, 1), "umbral_critico_pct": comun.NIVEL_CRITICO_PCT,
        },
        "anomalia": anomalia,
        "riesgo_24h": riesgo,
    }


# ---------------------------------------------------------------------------
# 3 y 5. Recomendacion: plantilla fija y modelo generativo
# ---------------------------------------------------------------------------
def plantilla(c: dict) -> str:
    l, n = c["lectura"], c["nivel"]
    partes = [f"Riesgo {c['riesgo_24h']} en 24 h. Nivel {l['nivel_pct']} %, estado {l['estado']}."]
    if n["horas_a_critico"] is not None:
        partes.append(f"Al ritmo actual llegaria al {n['umbral_critico_pct']:.0f} % en unas {n['horas_a_critico']} h: "
                      "programar racionamiento y verificar fugas.")
    else:
        partes.append("Sin descenso claro del nivel.")
    if c["anomalia"]:
        partes.append("Temperatura o humedad fuera de lo habitual para esta hora: vigilar evaporacion.")
    if l["fallo_hcsr04"] or l["fallo_bme280"]:
        partes.append("Hay un sensor en falla: revisar el equipo en sitio.")
    if l["edad_min"] is not None and l["edad_min"] > EDAD_MAX_MIN:
        partes.append(f"Ultima lectura de hace {l['edad_min']:.0f} min: datos desactualizados.")
    return " ".join(partes)[:MAX_CARACTERES]


INSTRUCCION_SISTEMA = (
    "Eres un asistente para autoridades municipales de la Sabana Centro (Cundinamarca, Colombia) "
    "durante el fenomeno de El Nino. Recibes SOLO numeros calculados por un sistema IoT que mide un "
    "tanque de agua. Escribe una recomendacion operativa en espanol, de maximo 2 frases y 280 caracteres, "
    "para alguien que no es ingeniero. Reglas: usa solo los numeros que te doy, sin inventar ni redondear "
    "a otros valores; si 'horas_a_critico' es null, no menciones un plazo; no digas que activaste o "
    "cancelaste alarmas; si 'datos_desactualizados' o 'sensor_en_falla' es true, la primera frase lo dice "
    "y la accion es verificar el equipo; si 'tendencia' dice SIN descenso claro, no hables de tendencia a la "
    "baja, descenso ni disminucion del nivel. "
    "La primera frase dice la situacion con a lo sumo dos cifras; la segunda frase es UNA accion concreta "
    "que la autoridad puede hacer hoy (por ejemplo: programar racionamiento por sectores, revisar fugas, "
    "verificar el sensor en sitio, mantener la vigilancia), proporcional al riesgo_24h. "
    'Responde solo con JSON: {"recomendacion": "..."}'
)


def entrada_modelo(c: dict) -> dict:
    """Lo que ve el modelo: los mismos datos, pero con conclusiones explicitas en vez de numeros
    ambiguos. Sin descenso claro, la pendiente no se le pasa (la leia como 'tendencia a la baja')."""
    m = json.loads(json.dumps(c))
    n, l = m["nivel"], m["lectura"]
    if not n.get("descenso_claro"):
        n["tasa_pct_h"] = None
        n["ruido_pct"] = None
        n["tendencia"] = "SIN descenso claro del nivel (estable o datos insuficientes)"
    else:
        n["tendencia"] = "descenso claro del nivel"
    l["datos_desactualizados"] = bool(l.get("edad_min") is not None and l["edad_min"] > EDAD_MAX_MIN)
    l["sensor_en_falla"] = bool(l.get("fallo_hcsr04") or l.get("fallo_bme280"))
    return m


def llamar_llm(c: dict, modelo: str, clave: str) -> str:
    """Llama a Gemini con el SDK google-genai. Confirmar en ai.google.dev/gemini-api/docs:
    el nombre del modelo vigente, la cuota gratuita y la forma de pedir salida JSON."""
    from google import genai  # pip install google-genai

    cliente = genai.Client(api_key=clave)
    respuesta = cliente.models.generate_content(
        model=modelo,
        contents=json.dumps(entrada_modelo(c), ensure_ascii=False),
        config={
            "system_instruction": INSTRUCCION_SISTEMA,
            "response_mime_type": "application/json",
            "temperature": 0.2,
            "max_output_tokens": 300,
        },
    )
    texto = (respuesta.text or "").strip()
    datos = json.loads(texto)
    reco = str(datos["recomendacion"]).strip()
    if not reco:
        raise ValueError("recomendacion vacia")
    return reco[:MAX_CARACTERES]


_NUM = re.compile(r"-?\d+(?:[.,]\d+)?")


def numeros_permitidos(c: dict) -> list[float]:
    vals = [24.0, 72.0]  # horizontes de la regla de riesgo_24h
    def recorrer(x):
        if isinstance(x, dict):
            for v in x.values():
                recorrer(v)
        elif isinstance(x, (int, float)) and not isinstance(x, bool):
            vals.append(float(x))
            vals.append(abs(float(x)))  # "descenso de 2.5 %/h" para una tasa de -2.5 es correcto
    recorrer(c)
    return vals


def _coincide(texto_num: str, v: float, p: float) -> bool:
    """Igual al dato, o el dato redondeado a los decimales que escribio el modelo (15.2 -> '15')."""
    decimales = len(texto_num.replace(",", ".").split(".")[1]) if ("." in texto_num or "," in texto_num) else 0
    return abs(v - round(p, decimales)) < 1e-9 or abs(v - p) < 1e-9


_HABLA_DE_BAJADA = re.compile(r"(tendencia a la baja|tendencia descendente|est[aá] bajando|bajando|en descenso|"
                              r"descenso de|disminuy|disminuci[oó]n del nivel|ca[ií]da del nivel)", re.I)
_DICE_DESACTUALIZADO = re.compile(r"(desactualizad|antig|no se han recibido|sin datos recientes|"
                                  r"[uú]ltima lectura|hace \d+|no est[aá] reportando|sin reportar)", re.I)


def chequear_coherencia(texto: str, c: dict) -> tuple[bool, list[str]]:
    """Revisa lo que la frase AFIRMA, no solo sus cifras: que no invente una bajada cuando la
    estadistica dijo 'sin descenso claro' y que avise cuando los datos estan viejos."""
    problemas = []
    if not c["nivel"].get("descenso_claro"):
        sin_negar = _HABLA_DE_BAJADA.sub(lambda mt: "" if re.search(r"\b(sin|no hay|ni)\s*$",
                                         texto[:mt.start()], re.I) else mt.group(0), texto)
        if _HABLA_DE_BAJADA.search(sin_negar):
            problemas.append("habla de bajada del nivel pero la estadistica dijo 'sin descenso claro'")
    edad = c["lectura"].get("edad_min")
    if edad is not None and edad > EDAD_MAX_MIN and not _DICE_DESACTUALIZADO.search(texto):
        problemas.append(f"no avisa que la ultima lectura tiene {edad:.0f} min")
    return (len(problemas) == 0, problemas)


def chequear_numeros(texto: str, c: dict) -> tuple[bool, list[str]]:
    """True si toda cifra del texto es un dato de entrada (o ese dato redondeado). Estricto a proposito:
    con tolerancias amplias, un 2.5 inventado pasaria por parecerse a otro numero."""
    permitidos = numeros_permitidos(c)
    malos = []
    for m in _NUM.findall(texto):
        v = float(m.replace(",", "."))
        if not any(_coincide(m, v, p) for p in permitidos):
            malos.append(m)
    return (len(malos) == 0, malos)


# ---------------------------------------------------------------------------
# 6. Publicacion MQTT
# ---------------------------------------------------------------------------
def publicar(payload: dict):
    import paho.mqtt.client as mqtt  # pip install paho-mqtt

    host = os.environ.get("MQTT_HOST", "localhost")
    puerto = int(os.environ.get("MQTT_PUERTO", "1883"))
    try:  # paho-mqtt 2.x
        cli = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2, client_id="ia_modulo")
    except AttributeError:  # paho-mqtt 1.x
        cli = mqtt.Client(client_id="ia_modulo")
    if os.environ.get("MQTT_USUARIO"):
        cli.username_pw_set(os.environ["MQTT_USUARIO"], os.environ.get("MQTT_CLAVE", ""))
    cli.connect(host, puerto, keepalive=30)
    cli.loop_start()
    info = cli.publish(TOPIC_IA, json.dumps(payload, ensure_ascii=False), qos=1, retain=True)
    info.wait_for_publish(timeout=10)
    cli.loop_stop()
    cli.disconnect()
    if not info.is_published():
        raise RuntimeError("el broker no confirmo la publicacion (QoS 1)")


# ---------------------------------------------------------------------------
# Ciclo
# ---------------------------------------------------------------------------
def un_ciclo(args) -> dict:
    db = os.environ.get("DB_PATH") or args.db
    if not db and not args.csv:
        raise SystemExit("Falta DB_PATH (variable de entorno), --db o --csv")
    c = calcular(db, os.environ.get("EVENTOS_MD") or args.eventos, args.csv)

    modelo = os.environ.get("GEMINI_MODEL", "")
    clave = os.environ.get("GEMINI_API_KEY", "")
    fuente, motivo, chequeo = "estadistica+plantilla", None, None
    reco = plantilla(c)
    if args.sin_llm:
        motivo = "modo --sin-llm"
    elif not clave or not modelo:
        motivo = "falta GEMINI_API_KEY o GEMINI_MODEL"
    else:
        try:
            candidata = llamar_llm(c, modelo, clave)
            ok_num, malos = chequear_numeros(candidata, c)
            ok_coh, problemas = chequear_coherencia(candidata, c)
            chequeo = "ok" if (ok_num and ok_coh) else "; ".join(
                ([f"cifras no presentes en los datos: {malos}"] if not ok_num else []) + problemas)
            if ok_num and ok_coh:
                reco, fuente = candidata, "estadistica+llm"
            else:
                motivo = f"respuesta del modelo rechazada ({chequeo}): se usa la plantilla"
            registro_candidata = candidata
        except Exception as e:  # sin internet, cuota agotada, JSON invalido, etc.
            motivo = f"fallo la API: {type(e).__name__}: {e}"[:200]

    salida = {
        "ts": datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
        "horas_a_critico": c["nivel"]["horas_a_critico"],
        "anomalia": c["anomalia"],
        "riesgo_24h": c["riesgo_24h"],
        "recomendacion": reco,
        "modelo": modelo if fuente == "estadistica+llm" else "plantilla",
        "fuente": fuente,
    }
    registro = {"entrada": c, "salida": salida, "chequeo_numeros": chequeo, "motivo_plantilla": motivo,
                "respuesta_modelo": locals().get("registro_candidata")}
    with open(os.environ.get("IA_LOG", args.log), "a", encoding="utf-8") as f:
        f.write(json.dumps(registro, ensure_ascii=False) + "\n")

    if args.imprimir:
        print(json.dumps(registro, ensure_ascii=False, indent=2))
    else:
        publicar(salida)
        print(f"[{salida['ts']}] publicado en {TOPIC_IA}: riesgo {salida['riesgo_24h']}, fuente {fuente}"
              + (f" ({motivo})" if motivo else ""))
    return salida


def main():
    ap = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    ap.add_argument("--env", default=os.environ.get("IA_ENV", "/etc/gateway-hidrico.env"))
    ap.add_argument("--db", default=None, help="ruta a la base (si no esta DB_PATH)")
    ap.add_argument("--csv", nargs="+", default=None,
                    help="usar directamente uno o varios CSV del ESP32 en vez de la base (prueba en el portatil)")
    ap.add_argument("--eventos", default=None, help="ruta a eventos.md (si no esta EVENTOS_MD)")
    ap.add_argument("--log", default="ia_log.jsonl")
    ap.add_argument("--una-vez", action="store_true")
    ap.add_argument("--imprimir", action="store_true", help="muestra el resultado y NO publica por MQTT")
    ap.add_argument("--sin-llm", action="store_true", help="fuerza la plantilla (prueba de 'API caida')")
    a = ap.parse_args()
    cargar_env(a.env)

    if a.una_vez:
        un_ciclo(a)
        return
    minutos = float(os.environ.get("IA_INTERVALO_MIN", "15"))
    while True:
        try:
            un_ciclo(a)
        except Exception as e:  # el servicio no se cae por un ciclo malo
            print(f"Error en el ciclo: {type(e).__name__}: {e}", file=sys.stderr)
        time.sleep(minutos * 60)


if __name__ == "__main__":
    main()
```

**`comun.py`**
```python
"""
comun.py - Funciones compartidas por los scripts de Camilo (Challenge #3).

Todo lo que se calcula aqui sale de mediciones reales del ESP32 (CSV de la
recoleccion o tabla `lecturas` de SQLite). Ninguna funcion genera datos.

Contrato comun que se respeta (version 2, 30 oct 2026):
  - Seccion 5: encabezado exacto del CSV, campos vacios = dato invalido,
    identidad de fila = (boot, seq), reconstruccion de hora con el ancla de uptime.
  - Seccion 6: columnas de la tabla `lecturas` y columna `origen`.
  - Seccion 8: los intervalos de eventos.md se excluyen del analisis.
"""

from __future__ import annotations

import math
import re
from dataclasses import dataclass
from pathlib import Path

import numpy as np
import pandas as pd

# ---------------------------------------------------------------------------
# Constantes del prototipo (salen de monitoreo_registro.ino; si el .ino cambia,
# se cambian aqui)
# ---------------------------------------------------------------------------
ENCABEZADO_CSV = [
    "ts_dispositivo", "uptime_s", "boot", "seq", "temp_c", "hum_pct", "pres_hpa",
    "nivel_pct", "dist_cm", "luz_adc", "et0_mm_dia", "puntaje", "estado",
    "alarma_silenciada", "fallo_hcsr04", "fallo_bme280",
]
NIVEL_CRITICO_PCT = 30.0          # NIVEL_ALERTA_MIN del .ino: por debajo, riesgoNivel = 2
LATITUD_GRADOS = 4.86             # LATITUD_GRADOS del .ino (cambiar si el prototipo esta en otro punto)
KRS = 0.16                        # KRS del .ino (FAO-56, ec. 50, zona interior)
ZONA_LOCAL = "America/Bogota"     # la linea de base se hace por hora LOCAL del dia
INTERVALO_REGISTRO_S = 300        # valor del contrato (5 min); el real se mide con intervalo_registro()

COLUMNAS_NUM = [
    "temp_c", "hum_pct", "pres_hpa", "nivel_pct", "dist_cm", "luz_adc",
    "et0_mm_dia", "puntaje",
]


# ---------------------------------------------------------------------------
# 1. Carga del CSV de la recoleccion y reconstruccion de la hora
# ---------------------------------------------------------------------------
def cargar_csv(rutas: list[str | Path]) -> pd.DataFrame:
    """Lee uno o varios CSV del ESP32 (o el consolidado .xlsx), quita duplicados por (boot, seq) y
    reconstruye la hora real de cada fila.

    Columnas que agrega:
      t_utc      : pandas Timestamp en UTC (NaT si el boot no tuvo ninguna hora NTP)
      hora_reconstruida : 1 si la hora salio del ancla de uptime, 0 si vino de NTP
      t_local    : la misma hora en America/Bogota
    """
    partes = []
    for r in rutas:
        if str(r).lower().endswith((".xlsx", ".xls")):
            # Consolidado en Excel (primera hoja). Requiere: py -m pip install openpyxl
            df = pd.read_excel(r, sheet_name=0, dtype=str).fillna("")
        else:
            # El ESP32 / Excel puede guardar con ',' o con ';': se detecta por el encabezado
            with open(r, encoding="utf-8-sig") as f:
                encabezado = f.readline()
            sep = ";" if encabezado.count(";") > encabezado.count(",") else ","
            df = pd.read_csv(r, dtype=str, keep_default_na=False, sep=sep, encoding="utf-8-sig")
        df.columns = [str(c).strip() for c in df.columns]
        df = df.apply(lambda col: col.str.strip())
        faltan = [c for c in ENCABEZADO_CSV if c not in df.columns]
        if faltan:
            raise ValueError(f"{r}: faltan columnas del contrato: {faltan}")
        partes.append(df[ENCABEZADO_CSV])
    df = pd.concat(partes, ignore_index=True)

    # Campo vacio = dato invalido (contrato, seccion 5). Se vuelve NaN, nunca 0.
    df = df.replace("", np.nan)
    df = df.dropna(how="all")  # filas totalmente vacias (p. ej. ';;;;;' por un corte al escribir)
    for c in ["ts_dispositivo", "uptime_s", "boot", "seq", "estado",
              "alarma_silenciada", "fallo_hcsr04", "fallo_bme280"]:
        df[c] = pd.to_numeric(df[c], errors="coerce").astype("Int64")
    for c in COLUMNAS_NUM:
        df[c] = pd.to_numeric(df[c], errors="coerce")

    # Los CSV diarios se solapan (cada dia trae todo el archivo): (boot, seq) es la identidad.
    df = df.drop_duplicates(subset=["boot", "seq"], keep="last")
    df = df.sort_values(["boot", "seq"]).reset_index(drop=True)

    df = reconstruir_hora(df)
    df.attrs["intervalo_s"] = intervalo_registro(df)
    return df


def intervalo_registro(df: pd.DataFrame) -> float:
    """Paso real entre filas (mediana dentro de cada boot). El contrato dice 300 s, pero el
    archivo manda: si el ESP32 registro cada 30 s, todo calculo de cobertura usa 30 s."""
    pasos = []
    for _, g in df.dropna(subset=["t_utc"]).groupby("boot"):
        d = g["t_utc"].sort_values().diff().dt.total_seconds().dropna()
        pasos.extend(d[d > 0].tolist())
    return float(np.median(pasos)) if pasos else float(INTERVALO_REGISTRO_S)


def reconstruir_hora(df: pd.DataFrame) -> pd.DataFrame:
    """Contrato, seccion 5: dentro de un mismo boot, la primera fila con
    ts_dispositivo > 0 es el ancla; hora = ts_ancla + (uptime_s - uptime_ancla)."""
    df = df.copy()
    ts = pd.Series(np.nan, index=df.index, dtype="float64")
    recon = pd.Series(0, index=df.index, dtype="int64")
    for boot, g in df.groupby("boot", sort=False):
        con_hora = g[g["ts_dispositivo"].fillna(0) > 0]
        if con_hora.empty:
            continue  # boot sin ninguna hora: sus filas quedan sin hora (no se usan en analisis temporales)
        ancla = con_hora.iloc[0]
        ts_ancla = float(ancla["ts_dispositivo"])
        up_ancla = float(ancla["uptime_s"])
        for i, fila in g.iterrows():
            if pd.notna(fila["ts_dispositivo"]) and fila["ts_dispositivo"] > 0:
                ts.at[i] = float(fila["ts_dispositivo"])
            elif pd.notna(fila["uptime_s"]):
                ts.at[i] = ts_ancla + (float(fila["uptime_s"]) - up_ancla)
                recon.at[i] = 1
    df["t_utc"] = pd.to_datetime(ts, unit="s", utc=True)
    df["hora_reconstruida"] = recon
    df["t_local"] = df["t_utc"].dt.tz_convert(ZONA_LOCAL)
    return df


# ---------------------------------------------------------------------------
# 2. Carga desde SQLite (tabla `lecturas` del contrato, seccion 6)
# ---------------------------------------------------------------------------
def cargar_sqlite(ruta_db: str | Path, origenes=("csv", "mqtt")) -> pd.DataFrame:
    """Abre la base SOLO LECTURA y devuelve las lecturas reales.
    Nunca incluye origen = 'prueba' (contrato, seccion 6)."""
    import sqlite3

    uri = f"file:{Path(ruta_db).as_posix()}?mode=ro"
    con = sqlite3.connect(uri, uri=True)
    try:
        marcas = ",".join("?" for _ in origenes)
        df = pd.read_sql_query(
            f"SELECT * FROM lecturas WHERE origen IN ({marcas}) AND recibido_en IS NOT NULL "
            f"ORDER BY recibido_en",
            con, params=list(origenes),
        )
    finally:
        con.close()
    df["t_utc"] = pd.to_datetime(df["recibido_en"], utc=True, errors="coerce", format="ISO8601")
    df = df.dropna(subset=["t_utc"]).sort_values("t_utc").reset_index(drop=True)
    df["t_local"] = df["t_utc"].dt.tz_convert(ZONA_LOCAL)
    return df


# ---------------------------------------------------------------------------
# 3. Bitacora eventos.md -> intervalos a excluir
# ---------------------------------------------------------------------------
@dataclass
class Evento:
    inicio: pd.Timestamp   # UTC
    fin: pd.Timestamp      # UTC
    tipo: str
    descripcion: str


_PATRON_FECHA = re.compile(r"\d{4}-\d{2}-\d{2}[ T]\d{1,2}:\d{2}")


def leer_eventos(ruta: str | Path | None) -> list[Evento]:
    """Lee las filas de tabla de eventos.md con este formato (hora LOCAL de Colombia):

    | inicio           | fin              | tipo               | descripcion                 |
    | ---------------- | ---------------- | ------------------ | --------------------------- |
    | 2026-11-04 14:20 | 2026-11-04 14:35 | descenso_provocado | Saque 1 L con una jarra     |

    Tipos sugeridos: corte_energia, reinicio, mantenimiento, cambio_lugar,
    llenado, descenso_provocado, sensor_desconectado, otro.
    Las lineas que no tengan dos fechas en las dos primeras celdas se ignoran.
    """
    if not ruta:
        return []
    p = Path(ruta)
    if not p.exists():
        raise FileNotFoundError(f"No encuentro la bitacora de eventos: {p}")
    eventos = []
    for linea in p.read_text(encoding="utf-8-sig").splitlines():
        if "|" not in linea:
            continue
        celdas = [c.strip() for c in linea.strip().strip("|").split("|")]
        if len(celdas) < 2 or not (_PATRON_FECHA.fullmatch(celdas[0]) and _PATRON_FECHA.fullmatch(celdas[1])):
            continue
        ini = pd.Timestamp(celdas[0]).tz_localize(ZONA_LOCAL).tz_convert("UTC")
        fin = pd.Timestamp(celdas[1]).tz_localize(ZONA_LOCAL).tz_convert("UTC")
        if fin < ini:
            raise ValueError(f"eventos.md: el fin es anterior al inicio en la linea: {linea}")
        tipo = celdas[2] if len(celdas) > 2 else "otro"
        desc = celdas[3] if len(celdas) > 3 else ""
        eventos.append(Evento(ini, fin, tipo, desc))
    return eventos


def mascara_eventos(t_utc: pd.Series, eventos: list[Evento], margen_min: int = 15) -> pd.Series:
    """True en las filas que caen dentro de un evento (con un margen despues del fin,
    para que el agua se asiente y el sensor se estabilice)."""
    m = pd.Series(False, index=t_utc.index)
    margen = pd.Timedelta(minutes=margen_min)
    for e in eventos:
        m |= (t_utc >= e.inicio) & (t_utc <= e.fin + margen)
    return m


def datos_para_analisis(df: pd.DataFrame, eventos: list[Evento]) -> pd.DataFrame:
    """Filas con hora conocida y fuera de los intervalos de eventos.md."""
    d = df.dropna(subset=["t_utc"]).copy()
    d = d[~mascara_eventos(d["t_utc"], eventos)]
    d = d.sort_values("t_utc").reset_index(drop=True)
    d.attrs = dict(df.attrs)
    return d


# ---------------------------------------------------------------------------
# 4. Linea de base por hora del dia (mediana y MAD) y anomalia robusta
# ---------------------------------------------------------------------------
# Piso de la desviacion robusta: evita que una hora con MAD = 0 marque anomalia
# por cualquier decima. Son del orden de la resolucion practica del BME280 en
# un montaje casero; se declaran como criterio del equipo, no de la literatura.
PISO_DESVIACION = {"temp_c": 0.3, "hum_pct": 1.5, "pres_hpa": 0.5}
UMBRAL_Z_ROBUSTO = 3.5  # Iglewicz y Hoaglin (1993): |z modificado| > 3.5 = posible atipico


def linea_base_por_hora(d: pd.DataFrame, variable: str) -> pd.DataFrame:
    """Para cada hora local 0..23: mediana, MAD escalada (x1.4826, comparable a una
    desviacion estandar si los datos fueran normales) y numero de lecturas."""
    x = d[["t_local", variable]].dropna()
    g = x.groupby(x["t_local"].dt.hour)[variable]
    med = g.median()
    mad = g.apply(lambda s: float(np.median(np.abs(s - np.median(s))))) * 1.4826
    tabla = pd.DataFrame({"mediana": med, "mad_escalada": mad, "n": g.size()})
    tabla.index.name = "hora_local"
    return tabla.reindex(range(24))


def z_robusto(valor: float, hora: int, base: pd.DataFrame, variable: str) -> float | None:
    fila = base.loc[hora] if hora in base.index else None
    if fila is None or pd.isna(fila["mediana"]) or pd.isna(valor):
        return None
    sigma = max(float(fila["mad_escalada"]), PISO_DESVIACION.get(variable, 0.0))
    if sigma <= 0:
        return None
    return (float(valor) - float(fila["mediana"])) / sigma


MIN_LECTURAS_HORA = 20  # con menos lecturas en esa hora del dia, se usa la linea de base global


def z_con_respaldo(valor, hora: int, base_hora: pd.DataFrame, historico: pd.DataFrame,
                   variable: str) -> tuple[float | None, str]:
    """z robusto contra la linea de base de ESA hora del dia si tiene datos suficientes;
    si no (p. ej. una hora en la que nunca se midio), contra la de TODO el historico.
    Devuelve (z, 'hora' | 'global' | 'sin datos')."""
    if valor is None or pd.isna(valor):
        return None, "sin datos"
    fila = base_hora.loc[hora] if hora in base_hora.index else None
    if fila is not None and pd.notna(fila["mediana"]) and (fila["n"] or 0) >= MIN_LECTURAS_HORA:
        return z_robusto(valor, hora, base_hora, variable), "hora"
    s = historico[variable].dropna().astype(float)
    if s.empty:
        return None, "sin datos"
    med = float(s.median())
    sigma = max(float((s - med).abs().median() * 1.4826), PISO_DESVIACION.get(variable, 0.0))
    return ((float(valor) - med) / sigma if sigma > 0 else None), "global"


def sesiones(d: pd.DataFrame, hueco_s: float = 600) -> pd.Series:
    """Numero de sesion continua de cada fila (una sesion se corta con un hueco > hueco_s)."""
    t = d["t_utc"]
    return (t.sort_values().diff().dt.total_seconds() > hueco_s).cumsum().reindex(t.index)


def es_anomalia(z: float | None) -> int:
    return int(z is not None and abs(z) > UMBRAL_Z_ROBUSTO)


# ---------------------------------------------------------------------------
# 5. Tasa de descenso del nivel y horas hasta el nivel critico
# ---------------------------------------------------------------------------
@dataclass
class ResultadoTasa:
    tasa_pct_h: float | None        # pendiente robusta (Theil-Sen), % por hora
    ic_bajo: float | None
    ic_alto: float | None
    ruido_pct: float | None         # desviacion robusta de los residuos
    n: int
    descenso_claro: bool
    horas_a_critico: float | None
    nivel_actual: float | None
    motivo: str


def altura_tanque(d: pd.DataFrame) -> float | None:
    """Altura configurada en el firmware, deducida de las propias filas: nivel = (H - dist) / H.
    (En la recoleccion real salio 40 cm, no los 27 cm del contrato.)"""
    x = d.dropna(subset=["dist_cm", "nivel_pct"])
    x = x[(x["nivel_pct"] > 1) & (x["nivel_pct"] < 99)]
    if x.empty:
        return None
    return float(np.median(x["dist_cm"] / (1 - x["nivel_pct"] / 100.0)))


def nivel_compensado(d: pd.DataFrame) -> pd.Series:
    """Nivel corregido por la temperatura del aire. El firmware convierte el eco con 343 m/s fijos;
    la velocidad real es 331.3 + 0.606*T m/s, asi que al enfriarse el aire el tanque 'parece' bajar.
    Si falta la temperatura o la distancia de una fila, se deja el nivel crudo."""
    H = altura_tanque(d)
    nivel = d["nivel_pct"].astype(float).copy()
    if H is None or "temp_c" not in d or "dist_cm" not in d:
        return nivel
    ok = d["dist_cm"].notna() & d["temp_c"].notna()
    dist = d.loc[ok, "dist_cm"].astype(float) * (331.3 + 0.606 * d.loc[ok, "temp_c"].astype(float)) / 343.0
    nivel.loc[ok] = ((H - dist) / H * 100.0).clip(0, 100)
    return nivel


MIN_HORAS_TASA = 3.0     # con menos de 3 h seguidas, una pendiente pequena es ruido o efecto de temperatura...
CAIDA_RAPIDA_PCT = 3.0   # ...salvo una caida grande (>= 3 % del tanque), como una extraccion o una fuga


def tasa_nivel(d: pd.DataFrame, ventana_h: float = 6.0, hasta: pd.Timestamp | None = None,
               min_lecturas: int = 12, horizonte_max_h: float = 168.0,
               min_horas: float = MIN_HORAS_TASA) -> ResultadoTasa:
    """Pendiente robusta del nivel en las ultimas `ventana_h` horas.

    'Descenso claro' exige las tres cosas:
      1. pendiente negativa con el intervalo de confianza del 95 % entero por debajo de 0,
      2. caida total en la ventana mayor que 2 veces el ruido del HC-SR04 medido en esa ventana,
      3. al menos `min_lecturas` lecturas validas que cubran al menos `min_horas` horas.
    El nivel se compensa por temperatura antes de calcular (nivel_compensado).
    Solo entonces se extrapola hasta NIVEL_CRITICO_PCT. Si la extrapolacion pasa de
    `horizonte_max_h` (una semana), se devuelve None: es mas lejos que todo lo observado.
    """
    from scipy.stats import theilslopes

    x = d.dropna(subset=["t_utc", "nivel_pct"]).copy()
    if hasta is not None:
        x = x[x["t_utc"] <= hasta]
    if not x.empty:
        x["nivel_pct"] = nivel_compensado(x)
    if x.empty:
        return ResultadoTasa(None, None, None, None, 0, False, None, None, "sin lecturas de nivel")
    fin = x["t_utc"].iloc[-1]
    x = x[x["t_utc"] >= fin - pd.Timedelta(hours=ventana_h)]
    nivel_actual = float(x["nivel_pct"].iloc[-1])
    n = len(x)
    if n < min_lecturas:
        return ResultadoTasa(None, None, None, None, n, False, None, nivel_actual,
                             f"solo {n} lecturas en {ventana_h} h")
    horas = (x["t_utc"] - x["t_utc"].iloc[0]).dt.total_seconds().to_numpy() / 3600.0
    y = x["nivel_pct"].to_numpy(dtype=float)
    if horas[-1] <= 0:
        return ResultadoTasa(None, None, None, None, n, False, None, nivel_actual, "ventana sin duracion")
    corta = horas[-1] < min_horas
    pend, intercepto, ic_b, ic_a = theilslopes(y, horas, 0.95)
    resid = y - (intercepto + pend * horas)
    ruido = float(np.median(np.abs(resid - np.median(resid))) * 1.4826)
    caida = -pend * horas[-1]
    claro = bool(pend < 0 and ic_a < 0 and caida > 2.0 * max(ruido, 1e-9))
    if corta and claro and caida < CAIDA_RAPIDA_PCT:
        return ResultadoTasa(float(pend), float(ic_b), float(ic_a), ruido, n, False, None, nivel_actual,
                             f"datos insuficientes: {horas[-1]:.1f} h seguidas (minimo {min_horas:.0f} h) "
                             f"y caida de {caida:.1f} % (< {CAIDA_RAPIDA_PCT:.0f} %)")
    hc = None
    motivo = "descenso claro" if claro else "sin descenso claro (pendiente dentro del ruido)"
    if claro:
        if nivel_actual <= NIVEL_CRITICO_PCT:
            hc = 0.0
            motivo = "nivel ya en zona critica"
        else:
            hc = (nivel_actual - NIVEL_CRITICO_PCT) / (-pend)
            if hc > horizonte_max_h:
                motivo = f"descenso claro pero la extrapolacion supera {horizonte_max_h:.0f} h"
                hc = None
    return ResultadoTasa(float(pend), float(ic_b), float(ic_a), ruido, n, claro, hc, nivel_actual, motivo)


# ---------------------------------------------------------------------------
# 6. ET0 diario recalculado desde el CSV
# ---------------------------------------------------------------------------
def radiacion_extraterrestre(lat_grados: float, dia_juliano: int) -> float:
    """Ra en MJ m-2 dia-1 (FAO-56, ecuaciones 21 a 25). Igual que calcularRa() del .ino."""
    phi = math.radians(lat_grados)
    dr = 1 + 0.033 * math.cos(2 * math.pi * dia_juliano / 365)
    delta = 0.409 * math.sin(2 * math.pi * dia_juliano / 365 - 1.39)
    ws = math.acos(-math.tan(phi) * math.tan(delta))
    return (24 * 60 / math.pi) * 0.0820 * dr * (
        ws * math.sin(phi) * math.sin(delta) + math.cos(phi) * math.cos(delta) * math.sin(ws))


def et0_diario(d: pd.DataFrame, lat_grados: float = LATITUD_GRADOS,
               cobertura_min: float = 0.8) -> pd.DataFrame:
    """ET0 por dia local con dos metodos, usando Tmax y Tmin del DIA COMPLETO
    (no la ventana de 5 minutos del firmware) y el dia juliano real.

      et0_turc_mm : la misma formula de calcularET0Turc() del .ino (Turc con la
                    correccion de humedad de Xu y Singh y Rs de la ec. 50 de FAO-56),
                    para comparar directamente con lo que calcula el dispositivo.
      et0_hs_mm   : Hargreaves-Samani (FAO-56, ec. 52), referencia cuando solo hay temperatura.

    Solo se calcula en dias con al menos `cobertura_min` de las lecturas esperadas
    (288 por dia a 5 minutos). Advertencia: el sensor esta en un montaje casero y
    probablemente bajo techo, asi que el valor describe ese microclima, no una estacion.
    """
    x = d.dropna(subset=["t_local", "temp_c"]).copy()
    x["dia"] = x["t_local"].dt.date
    esperadas = 86400 / d.attrs.get("intervalo_s", INTERVALO_REGISTRO_S)
    filas = []
    for dia, g in x.groupby("dia"):
        cobertura = len(g) / esperadas
        tmax, tmin = float(g["temp_c"].max()), float(g["temp_c"].min())
        tmed = (tmax + tmin) / 2
        hr = float(g["hum_pct"].mean()) if g["hum_pct"].notna().any() else float("nan")
        dj = pd.Timestamp(dia).dayofyear
        ra = radiacion_extraterrestre(lat_grados, dj)
        rs = KRS * math.sqrt(max(tmax - tmin, 0.0)) * ra
        k = 1.0 + (50.0 - hr) / 70.0 if (not math.isnan(hr) and hr < 50) else 1.0
        turc = max(0.013 * (tmed / (tmed + 15)) * (23.8846 * rs + 50) * k, 0.0)
        hs = max(0.0023 * (tmed + 17.8) * math.sqrt(max(tmax - tmin, 0.0)) * 0.408 * ra, 0.0)
        ok = cobertura >= cobertura_min
        filas.append({
            "dia": dia, "lecturas": len(g), "cobertura": round(cobertura, 3),
            "tmax_c": round(tmax, 2), "tmin_c": round(tmin, 2), "hr_media_pct": round(hr, 1),
            "dia_juliano": dj, "ra_mj": round(ra, 2), "rs_mj": round(rs, 2),
            "et0_turc_mm": round(turc, 2) if ok else None,
            "et0_hs_mm": round(hs, 2) if ok else None,
            "et0_firmware_mediana_mm": round(float(g["et0_mm_dia"].median()), 2)
            if g["et0_mm_dia"].notna().any() else None,
        })
    return pd.DataFrame(filas)


# ---------------------------------------------------------------------------
# 7. Riesgo a 24 h: regla fija y explicable (NO la decide el modelo generativo)
# ---------------------------------------------------------------------------
def riesgo_24h(horas_a_critico: float | None, estado_actual: int | None, anomalia: int) -> str:
    """ALTO  : nivel critico en <= 24 h, o el ESP32 ya esta en CRITICO.
    MEDIO : nivel critico en <= 72 h, o el ESP32 esta en ALERTA, o hay anomalia termica/higrica.
    BAJO  : nada de lo anterior.
    La regla apoya la recomendacion; las alertas oficiales siguen siendo las del ESP32."""
    if (horas_a_critico is not None and horas_a_critico <= 24) or estado_actual == 2:
        return "ALTO"
    if (horas_a_critico is not None and horas_a_critico <= 72) or estado_actual == 1 or anomalia:
        return "MEDIO"
    return "BAJO"
```

## 6.6 Evidencias del Challenge #3

### Serial Monitor, Gateway y Ubidots

<img width="1766" height="737" alt="Serial Monitor" src="https://github.com/user-attachments/assets/8caa961e-fd8d-414b-9867-158b937fd97a" />

<img width="1917" height="732" alt="GATEWAY" src="https://github.com/user-attachments/assets/e15c26c1-a2d0-47c5-995b-e074fd904694" />

<img width="1917" height="795" alt="Ubidots" src="https://github.com/user-attachments/assets/a36e409a-a2c8-4374-9335-6091b5981354" />

### Algunos correos

<img width="800" height="1600" alt="TanqueAlerta" src="https://github.com/user-attachments/assets/657497eb-113e-49a4-8a0a-a0fe9e1b49ec" />

<img width="774" height="1600" alt="TanqueCritico" src="https://github.com/user-attachments/assets/e404f821-58e8-4ecc-b794-92654da907c1" />

### Montaje

<img width="1212" height="757" alt="Montaje" src="https://github.com/user-attachments/assets/a8ecf1c8-d7ac-47c4-a4b7-2bac88eb676b" />

<img width="785" height="441" alt="Montaje2" src="https://github.com/user-attachments/assets/9d4b56cb-c216-4dd9-8d06-9666041a9519" />

