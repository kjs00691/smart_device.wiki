# AWS와 Node_Red
![image](https://github.com/kjs00691/smart_device/assets/63302658/aa94285e-4560-45d8-82db-448eed3d62a1)

## AWS
![image](https://github.com/kjs00691/smart_device/assets/63302658/3dc30b53-119c-4ca3-aa52-c3f41c28f85d)

AWS는 아마존닷컴이 제공하는 클라우드 컴퓨팅 서비스입니다. 클라우드 컴퓨팅은 인터넷을 통해 컴퓨팅 리소스를 제공하는 것을 말합니다. <br><br>
AWS는 기업과 개발자들이 안정적이고 확장 가능한 애플리케이션을 구축하고 실행할 수 있도록 도와줍니다. 이를 위해 다양한 서비스를 제공하는데, 예를 들면 가상 서버를 제공하는 EC2, 파일 저장과 검색을 위한 S3, 관계형 데이터베이스를 제공하는 RDS 등이 있습니다. <br><br>
AWS를 사용하면 애플리케이션을 쉽게 개발하고 실행할 수 있으며, 필요에 따라 리소스를 확장하거나 축소하여 비용을 절감할 수 있습니다.
## Node_Red
![image](https://github.com/kjs00691/smart_device/assets/63302658/be26335c-cfdc-469f-a64f-f6878bfd6e84)

Node-RED는 시각적 프로그래밍 도구로서, 인터넷으로 연결된 장치들 간의 데이터 흐름을 만들고 관리하기 위해 사용되는 오픈 소스 개발 도구입니다. 이를 통해 IoT (사물 인터넷) 애플리케이션과 워크플로우 자동화를 구축할 수 있습니다.<br><br>

Node-RED는 시각적 흐름으로 데이터 처리를 구성합니다. 작은 기능 블록인 노드(Node)를 시각적으로 연결하여 플로우를 만듭니다. 각 노드는 데이터를 생성, 변환, 필터링, 저장, 표시하는 등의 작업을 수행할 수 있습니다. 데이터는 노드들 사이를 통해 자동으로 전달됩니다.<br><br>

이 도구는 다양한 IoT 기능을 구현할 수 있습니다. MQTT, HTTP, WebSocket 등과 같은 통신 프로토콜을 지원하며, 센서 데이터 수집, 제어 시스템, 대시보드 구축, 데이터 통합 등을 할 수 있습니다. 또한, 다른 시스템과의 통합을 위해 다양한 플러그인과 라이브러리를 제공하고 있어 확장성이 뛰어납니다.<br><br>

Node-RED는 웹 브라우저를 통해 시각적 개발 환경을 제공하며, 드래그 앤 드롭 인터페이스를 통해 플로우를 구성하고 편집할 수 있습니다. Node.js 기반으로 동작하며, 브라우저 기반의 플로우 에디터와 Node.js 서버 사이의 통신을 지원합니다.<br><br>

Node-RED는 사용자들이 코드를 작성하지 않고도 간단하게 IoT 애플리케이션을 개발할 수 있게 해주는 강력한 도구입니다.

## 연결 코드
```
#include "secrets.h"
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
  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  Serial.println("Connecting to Wi-Fi");

  while (WiFi.status() != WL_CONNECTED){
    delay(500);
    Serial.print(".");
  }

  // Configure WiFiClientSecure to use the AWS IoT device credentials
  net.setCACert(AWS_CERT_CA);
  net.setCertificate(AWS_CERT_CRT);
  net.setPrivateKey(AWS_CERT_PRIVATE);

  // Connect to the MQTT broker on the AWS endpoint we defined earlier
  client.begin(AWS_IOT_ENDPOINT, 8883, net);

  // Create a message handler
  client.onMessage(messageHandler);

  Serial.print("Connecting to AWS IOT");

  while (!client.connect(THINGNAME)) {
    Serial.print(".");
    delay(100);
  }

  if(!client.connected()){
    Serial.println("AWS IoT Timeout!");
    return;
  }

  // Subscribe to a topic
  client.subscribe(AWS_IOT_SUBSCRIBE_TOPIC);

  Serial.println("AWS IoT Connected!");
}

void publishMessage()
{
  StaticJsonDocument<200> doc;
  doc["time"] = millis();
  doc["sensor_a0"] = analogRead(0);
  char jsonBuffer[512];
  serializeJson(doc, jsonBuffer); // print to client

  client.publish(AWS_IOT_PUBLISH_TOPIC, jsonBuffer);
}

void messageHandler(String &topic, String &payload) {
  Serial.println("incoming: " + topic + " - " + payload);

//  StaticJsonDocument<200> doc;
//  deserializeJson(doc, payload);
//  const char* message = doc["message"];
}

void setup() {
  Serial.begin(9600);
  connectAWS();
}

void loop() {
  publishMessage();
  client.loop();
  delay(1000);
}
```
## 실습후기
14, 15주차 AWS를 사용한 실습은 제대로 하지 못하였지만 이러한 서비스가 있다는 것을 알게 되었고 경험을 쌓을 수 있어서 후에 이러한 것을 사용할 때에 도움을 줄 수 있는 수업이었습니다.
