http://www.mqtt-dashboard.com/
<Br>
<img width="1211" alt="화면 캡처 2023-05-19 154342" src="https://github.com/kjs00691/smart_device/assets/63302658/b6939fce-63d6-40b0-b424-eb7494ca1c48">


http://www.hivemq.com/demos/websocket-client/
<img width="628" alt="image" src="https://github.com/kjs00691/smart_device/assets/63302658/bdde27b9-68c3-4b58-9c5a-d131a1133b08">



## 코드
<pre>
//#include <WiFi.h> //WIFI 라이브러리
#include <EspMQTTClient.h> // PubSubclient 라이브러리를 포함한 ESP32 MQTT Client 라이브러리
#include <DHT.h> //DHT11 라이브러리
#define DHTTYPE DHT11 // DHT 센서 타입 정의
DHT dht(13, DHTTYPE); //DHT 설정 dht( 핀, DHT 종류)
float temp1,humid1;
char temp[10]; // temp, humid 를 문자열로 합쳐서 전송하기 위한 변수 정의
char humid[10];
EspMQTTClient client(
"", // SSID
"", // PW
"mqtt-dashboard.com", // MQTT Broker 서버 IP
"smartdevice1", // 클라이언트 이름
1883// MQTT 포트번호
);
//WiFiClient client;
//클라이언트 공식문서 참고할 것 https://github.com/plapointe6/EspMQTTClient
void setup()
{
Serial.begin(9600); //Initialize serial
dht.begin();
client.enableDebuggingMessages();
client.enableLastWillMessage("TestClient/lastwill", "I am going offline");
}
void onConnectionEstablished(){
}
void loop() {
client.loop();
temp1 = dht.readTemperature(); // 온도를 읽어서 tem에 저장
humid1 = dht.readHumidity(); // 습도를 읽어서 hum에 저장
sprintf(temp, "%.2f" ,dht.readTemperature());
sprintf(humid, "%.2f" ,dht.readHumidity());
Serial.print(F("Humidity : "));
Serial.println(humid1);
Serial.print(F("Temperature : "));
Serial.println(temp1);
client.publish("temp", temp);
client.publish("humid", humid);
delay(2000);
}

</pre>
라이브러리 매니저에서 EspMQTTClient 설치
<br>
<img width="151" alt="화면 캡처 2023-05-21 201121" src="https://github.com/kjs00691/smart_device/assets/63302658/290418bd-f7d5-487f-a9ef-f62cef4a6015">

## 결과
<img width="576" alt="화면 캡처 2023-05-20 233652" src="https://github.com/kjs00691/smart_device/assets/63302658/20986b59-bf0d-47b0-9ff6-ed1198c107a8">
<br>
<img width="379" alt="화면 캡처 2023-05-20 233709" src="https://github.com/kjs00691/smart_device/assets/63302658/f8bdea0f-2644-4d5f-85db-f949b7390dc4">
<br>
<img width="593" alt="화면 캡처 2023-05-20 233723" src="https://github.com/kjs00691/smart_device/assets/63302658/2830a6fa-7b94-493f-bb86-93d590c7ea94">


## 문제점
### 1.
시리얼 모니터에 습도가 제대로 표시 되지 않는 문제점이 있었다.
<br>
<img width="472" alt="image" src="https://github.com/kjs00691/smart_device/assets/63302658/eb252b9f-b0ba-4155-8479-6482ddf9875d">
<br>
chat gpt에 물어보니 Serial 통신의 속도 설정이 일치하지 않아서 발생하는 문제였다.
9600으로 바꿔주니 해결되었다.
<br>
<img width="557" alt="화면 캡처 2023-05-20 235029" src="https://github.com/kjs00691/smart_device/assets/63302658/6152994d-5655-4c87-a130-11503a841b8e">
<br>
### 2.
mqtt가 자꾸만 끊기는 문제가 있어서 이것 때문에 실습결과를 볼 수가 없어서 곤란하였다. 
<br>

https://github.com/kjs00691/smart_device/assets/63302658/2616a682-3962-4ed7-9434-9cb9e218ff49


<br>
이 문제의 해결은 다른학생의 보고서를 보고 알게 되었는데 delay시간을 짧게 주면 해결할 수 있다고 한다.<br>
그래서 delay를 조금 짧게 주니 끊기지 않고 결과가 제대로 나왔다.
