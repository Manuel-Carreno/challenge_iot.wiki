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

## 6.2 Proyecto Wokwi
[Simulación Wokwi](https://wokwi.com/projects/472298863408540673)

## 6.3 Fotos del circuito físico
<img width="1600" height="500" alt="WhatsApp Image 2026-08-22 at 15 55 47" src="https://github.com/user-attachments/assets/12bb2859-397d-4d97-bb64-55cce1f5ee48" />

<img width="1600" height="500" alt="CRITICO" src="https://github.com/user-attachments/assets/8a56abe0-ba91-4d53-90b7-793d7b081424" />



## 6.4 Video demostrativo
[Video](https://drive.google.com/file/d/1P2EVXW7vv0kwAGzXGNZH_OP_AUegjNyq/view?usp=sharing&t=2.583)