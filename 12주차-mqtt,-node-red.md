# 코드
### 아래의 코드를 입력하고 실행
```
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
"broker.mqtt-dashboard.com", // MQTT Broker 서버 IP
"", // 클라이언트 이름
1883// MQTT 포트번호
);
//WiFiClient client;
//클라이언트 공식문서 참고할 것 https://github.com/plapointe6/EspMQTTClient
void setup()
{
Serial.begin(115200); //Initialize serial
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
client.publish("mytopic/temp", temp);
client.publish("mytopic/humid", humid);
delay(5000);
}
```
<img width="299" alt="화면 캡처 2023-05-27 161507" src="https://github.com/kjs00691/smart_device/assets/63302658/0de0ea6f-a9b2-44c2-9875-f59af0620603">

# mqtt노드 설정

<img width="379" alt="화면 캡처 2023-05-27 155918" src="https://github.com/kjs00691/smart_device/assets/63302658/1b7b3cb5-f890-4722-ad80-78f7c36604ea">

## 서버에 mqtt-dashboard.com 입력

<img width="439" alt="화면 캡처 2023-05-27 155937" src="https://github.com/kjs00691/smart_device/assets/63302658/fd3e4dba-fec7-4430-a1ad-2ff3c5dd4562">

# guage와 chart 추가

<img width="436" alt="화면 캡처 2023-05-27 160340" src="https://github.com/kjs00691/smart_device/assets/63302658/d19454cc-4e9f-4950-89c0-efd29b83295f">

# 노드 위치 설정
### group을 추가해주고 노드들을 옮겨준다

<img width="234" alt="화면 캡처 2023-06-02 154709" src="https://github.com/kjs00691/smart_device/assets/63302658/5f9eadb8-bcfd-411e-92f7-74a7423cbe0e">


# 결과

<img width="545" alt="화면 캡처 2023-05-27 161303" src="https://github.com/kjs00691/smart_device/assets/63302658/d0b37ae2-5074-4670-9b3d-86271ad039a7">

## 실습 후기
mqtt와 node-red를 같이 사용한 실습으로 연결이 제대로 되지 않는 문제들이 발생하였었습니다. 그래도 mqtt와 node-red를 연결하여 사용하는 방법을 경험하게 된 실습이었습니다. 
