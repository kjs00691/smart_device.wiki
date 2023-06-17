## 코드
```#include "secrets.h" 

#include <WiFiClientSecure.h>

#include <MQTTClient.h>

#include <ArduinoJson.h>

#include "WiFi.h"

// The MQTT topics that this device should publish/subscribe

#define AWS_IOT_PUBLISH_TOPIC   "esp32/pub"

#define AWS_IOT_SUBSCRIBE_TOPIC "esp32/sub"

WiFiClientSecure net = WiFiClientSecure();

MQTTClient client = MQTTClient(256);

void connectAWS()
{
  // Wi-Fi 연결 설정
  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);
  
  Serial.println("Wi-Fi에 연결 중");

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  // AWS IoT 디바이스 자격증명을 위한 WiFiClientSecure 설정
  net.setCACert(AWS_CERT_CA);
  net.setCertificate(AWS_CERT_CRT);
  net.setPrivateKey(AWS_CERT_PRIVATE);

  // AWS 엔드포인트에 MQTT 브로커 연결
  client.begin(AWS_IOT_ENDPOINT, 8883, net);

  // 메시지 핸들러 생성
  client.onMessage(messageHandler);

  Serial.print("AWS IoT에 연결 중");

  while (!client.connect(THINGNAME)) {
    Serial.print(".");
    delay(100);
  }

  if (!client.connected()) {
    Serial.println("AWS IoT 연결 실패!");
    return;
  }

  // 토픽 구독
  client.subscribe(AWS_IOT_SUBSCRIBE_TOPIC);

  Serial.println("AWS IoT 연결 완료!");
}

void publishMessage()
{
  // JSON 문서 생성
  StaticJsonDocument<200> doc;
  doc["time"] = millis();
  doc["sensor_a0"] = analogRead(0);

  char jsonBuffer[512];
  serializeJson(doc, jsonBuffer); // JSON 데이터를 문자열로 직렬화

  // MQTT를 통해 메시지 발행
  client.publish(AWS_IOT_PUBLISH_TOPIC, jsonBuffer);
}

void messageHandler(String &topic, String &payload) {
  Serial.println("수신: " + topic + " - " + payload);

  // JSON 데이터 처리 예시
  // StaticJsonDocument<200> doc;
  // deserializeJson(doc, payload);
  // const char* message = doc["message"];
}

void setup() {
  Serial.begin(9600);

  // AWS IoT에 연결
  connectAWS();
}

void loop() {
  // 메시지 발행
  publishMessage();

  // MQTT 클라이언트 루프 실행
  client.loop();

  delay(1000);
}
```

## 코드2
```
#include "secrets.h"
#include <WiFiClientSecure.h>
#include <MQTTClient.h>
#include <ArduinoJson.h>
#include <DHT.h>
#include <WiFi.h>

#define AWS_IOT_PUBLISH_TOPIC   ""
#define AWS_IOT_SUBSCRIBE_TOPIC ""

#define DHT_PIN 13
#define DHT_TYPE DHT11

WiFiClientSecure net;
MQTTClient client;

DHT dht(DHT_PIN, DHT_TYPE);

void connectAWS()
{
  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED){
    delay(500);
  }

  net.setCACert(AWS_CERT_CA);
  net.setCertificate(AWS_CERT_CRT);
  net.setPrivateKey(AWS_CERT_PRIVATE);

  client.begin(AWS_IOT_ENDPOINT, 8883, net);

  client.onMessage(messageHandler);

  while (!client.connect(THINGNAME)) {
    delay(100);
  }

  if(!client.connected()){
    Serial.println("AWS IoT Timeout!");
    return;
  }

  client.subscribe(AWS_IOT_SUBSCRIBE_TOPIC);
}

void publishMessage(float temperature, float humidity)
{
  StaticJsonDocument<200> doc;
  doc["temperature"] = temperature;
  doc["humidity"] = humidity;
  char jsonBuffer[512];
  serializeJson(doc, jsonBuffer);

  client.publish(AWS_IOT_PUBLISH_TOPIC, jsonBuffer);
}

void messageHandler(String &topic, String &payload) {
  Serial.println("incoming: " + topic + " - " + payload);
}

void setup() {
  Serial.begin(9600);
  connectAWS();
  dht.begin();
}

void loop() {
  float temperature = dht.readTemperature();
  float humidity = dht.readHumidity();
  
  Serial.print("Temperature: ");
  Serial.print(temperature);
  Serial.print(" °C, Humidity: ");
  Serial.print(humidity);
  Serial.println(" %");

  StaticJsonDocument<200> doc;
  doc["temperature"] = temperature;
  doc["humidity"] = humidity;
  char jsonBuffer[512];
  serializeJson(doc, jsonBuffer);
  client.publish("node-red/esp32-data", jsonBuffer);

  publishMessage(temperature, humidity);

  client.loop();

  delay(1000);
}
```