# AWS
<img width="500" alt="image" src="https://github.com/kjs00691/smart_device/assets/63302658/23193777-25e0-4dd2-81ad-ea8cefe356fb">

AWS는 Amazon Web Services의 약자로, 아마존닷컴이 제공하는 클라우드 컴퓨팅 플랫폼입니다. <br>
클라우드 컴퓨팅은 인터넷을 통해 IT 리소스를 제공하고 관리하는 방식을 말합니다. <br>
AWS는 사용자에게 필요한 IT 인프라를 온디맨드로 제공하여 애플리케이션을 구축, 배포 및 관리할 수 있는 환경을 제공합니다.<br><br>
AWS는 서버, 데이터베이스, 스토리지, 네트워킹, 인공지능, 분석 등 다양한 서비스와 도구를 제공합니다. <br>
이를 통해 기업이나 개발자는 자신들의 애플리케이션을 확장 가능하고 안정적으로 운영할 수 있습니다. AWS는 글로벌 인프라스트럭처를 보유하고 있으며, 전세계에 분산된 데이터 센터와 네트워크를 운영하여 사용자에게 높은 가용성과 성능을 제공합니다.<br><br>
AWS의 주요 서비스로는 가상 서버를 제공하는 Amazon EC2, 안전하고 확장 가능한 스토리지를 제공하는 Amazon S3, 관리형 데이터베이스 서비스인 Amazon RDS, 서버리스 컴퓨팅 서비스인 AWS Lambda 등이 있습니다.<br>
이 외에도 AWS는 다양한 분야에 걸친 서비스를 제공하고 있으며, 기업이나 개발자들은 이를 활용하여 자신들의 비즈니스 또는 프로젝트를 구축하고 운영할 수 있습니다.
## AWS의 장점
* 확장성: 필요에 따라 컴퓨팅 리소스를 신속하게 확장하거나 축소할 수 있습니다.
* 유연성: 다양한 서비스와 도구를 제공하여 애플리케이션을 구축하고 운영할 수 있습니다.
* 글로벌 인프라: 전세계에 분산된 데이터 센터와 네트워크를 통해 높은 가용성과 성능을 제공합니다.
* 보안: 강력한 보안 조치를 적용하여 데이터를 안전하게 보호합니다.
* 비용 효율성: 필요한 만큼의 리소스를 사용하므로 비용을 절감할 수 있습니다.
## AWS의 단점
* 복잡성: AWS는 매우 다양한 서비스와 기능을 제공하며, 초기에는 사용자에게 복잡해 보일 수 있습니다. 서비스들의 설정과 관리에 대한 학습 곡선이 존재할 수 있습니다.
* 비용 예측의 어려움: AWS의 비용은 사용한 리소스의 양과 유형에 따라 달라지므로, 정확한 비용 예측이 어려울 수 있습니다. 잘못된 리소스 구성이나 관리 부실로 인해 예상보다 높은 비용이 발생할 수 있습니다.
* 의존성: AWS를 사용하면 서비스와 데이터가 클라우드에 의존하게 됩니다. 따라서 AWS의 서비스 중단이나 장애 발생 시에는 애플리케이션의 가용성과 기능에 영향을 줄 수 있습니다.
* 데이터 전송 비용: AWS는 데이터 전송에 대한 비용을 부과할 수 있습니다. 특히 대량의 데이터를 전송하거나 지리적으로 분산된 애플리케이션을 구축하는 경우 추가 비용이 발생할 수 있습니다.
* 기술 지원 한계: AWS는 광범위한 기술 지원을 제공하지만, 사용자에게 고급 기술적인 지식과 경험이 필요한 경우에는 추가적인 지원이 필요할 수 있습니다.
# 코드
<pre>
#include "secrets.h"
#include &lt;WiFiClientSecure.h&gt;
#include &lt;MQTTClient.h&gt;
#include &lt;ArduinoJson.h&gt;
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
</pre>
**코드설명**<br>
이 코드는 ESP32 기반의 장치가 AWS IoT와 통신하기 위한 Arduino 스케치입니다.

1. WiFi 연결 설정: `WIFI_SSID` 및 `WIFI_PASSWORD`를 사용하여 Wi-Fi에 연결합니다.
2. AWS IoT와 연결: `connectAWS()` 함수는 Wi-Fi에 연결한 후, AWS IoT에 연결합니다. `AWS_IOT_ENDPOINT`를 통해 AWS IoT 엔드포인트에 연결하며, `AWS_CERT_CA`, `AWS_CERT_CRT`, `AWS_CERT_PRIVATE`를 사용하여 보안 인증서를 설정합니다.
3. 메시지 발행: `publishMessage()` 함수는 센서 데이터를 JSON 형식으로 구성하고, 해당 데이터를 AWS IoT에 발행합니다. 발행할 주제 및 데이터는 `AWS_IOT_PUBLISH_TOPIC`과 `jsonBuffer` 변수에 정의됩니다.
4. 메시지 처리: `messageHandler()` 함수는 AWS IoT로부터 수신된 메시지를 처리합니다. 현재 주석 처리되어 있으며, 필요에 따라 메시지 처리 로직을 구현할 수 있습니다.
5. Setup 및 Loop 함수: `setup()` 함수는 초기 설정을 수행하고, `loop()` 함수는 메시지 발행 및 AWS IoT와의 통신을 지속적으로 처리합니다.

이 코드를 사용하면 ESP32 기반 장치가 AWS IoT와 통신하여 센서 데이터를 발행하고, AWS IoT로부터 메시지를 수신할 수 있습니다.

## 실습 후기
이번 실습은 어떻게 해야 하는지 모르겠어서 AWS와 AWS장단점에 대해서 알아 봤고<BR>
코드가 어떻게 작동하는지를 알아보았습니다.