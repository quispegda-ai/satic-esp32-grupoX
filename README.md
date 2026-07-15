# SATIC-ESP32: Sistema de Alerta Temprana de Inundaciones
Proyecto comunitario para zonas vulnerables de la región Puno

---

## 1. INTRODUCCIÓN Y OBJETIVOS
### Objetivo General
Diseñar e implementar un prototipo funcional basado en IoT que monitoree el nivel de ríos en tiempo real, emita alertas automáticas ante desbordes y proteja a las comunidades ribereñas de la región Puno.

### Objetivos Comunitarios
- Brindar avisos de emergencia en menos de 5 minutos
- Funcionar sin depender de red eléctrica ni internet fijo
- Generar registros inalterables y transparentes para autoridades y familias

### Diagrama de Bloques General
`Sensor ultrasónico HC-SR04 → ESP32 → Plataforma de registro / Blockchain → Alerta sonora + Notificación remota`

---

## 2. COMPONENTES Y CONEXIONES
### Lista de Materiales
- Microcontrolador: **ESP32-WROOM-32**
- Sensor de distancia: **HC-SR04**
- Actuador: **Buzzer / Sirena piezoeléctrica de 5 V**
- Fuente de energía autónoma: Panel solar 5 W + batería recargable 2600 mAh
- Cables jumpers, gabinete estanco y materiales de montaje

### Tabla de Conexiones
| Componente | Pin ESP32 | Función |
|---|---|---|
| TRIG (disparo del sensor) | GPIO 23 | Envía señal ultrasónica |
| ECHO (recepción del sensor) | GPIO 22 | Recibe señal de retorno |
| Terminal (+) del Buzzer | GPIO 5 | Activación de alerta |
| VCC (alimentación) | 5 V / VIN | Energía para sensor y buzzer |
| GND (tierra) | GND | Conexión común |

---

## 3. CÓDIGO DEL FIRMWARE
```cpp
// Configuración de pines
const int trigPin = 23;
const int echoPin = 22;
const int buzzerPin = 5;

// Parámetros del proyecto
const float H_sensor = 3.0;   // Altura de instalación del sensor (metros)
const float umbral_critico = 2.5; // Nivel de desborde (metros)

void setup() {
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(buzzerPin, OUTPUT);
  Serial.begin(115200);
  Serial.println("=== SISTEMA SATIC-ESP32 INICIADO ===");
}

void loop() {
  // Enviar pulso ultrasónico
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  // Calcular distancia y nivel del agua
  long tiempo = pulseIn(echoPin, HIGH, 30000);
  float distancia = tiempo * 0.00343 / 2;
  float nivel_rio = H_sensor - distancia;

  // Mostrar datos en consola
  Serial.print("Nivel del río: ");
  Serial.print(nivel_rio, 2);
  Serial.println(" m");

  // Activar alerta de emergencia
  if (nivel_rio > umbral_critico) {
    Serial.println("🔴 ALERTA: RÍO A PUNTO DE DESBORDAR!");
    digitalWrite(buzzerPin, HIGH);
  } else {
    Serial.println("🟢 Nivel normal");
    digitalWrite(buzzerPin, LOW);
  }

  delay(1000);
}
