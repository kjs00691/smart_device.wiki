## 아두이노 설치
아두이노를 설치를 한다.
![화면 캡처 2023-03-11 003612](https://user-images.githubusercontent.com/63302658/224358212-ee266f26-92be-40da-aaac-bfe210aeaa8b.png)
https://www.arduino.cc/

## 설정
아두이노 설정을 한다.
file > preferences > 링크 넣기

![화면 캡처 2023-03-11 011010](https://user-images.githubusercontent.com/63302658/224367975-846182a1-c094-4205-96d2-387c58a1f443.png)

tools > board > boardsmanager > esp32 install

![화면 캡처 2023-03-11 012443](https://user-images.githubusercontent.com/63302658/224369305-b59d3e38-d7c7-4f22-a6a0-bba20041dff8.png)

## 코드
아두이노에 아래 코드를 입력한다.


<img width="476" alt="KakaoTalk_20230310_192851128" src="https://user-images.githubusercontent.com/63302658/224357881-03ce2db4-8c2d-4ffb-b9a0-e93731cef36f.png">

이 코드는 ESP32 개발보드 내부에 있는 LED를 깜빡이는 코드입니다.


* 먼저 int LED_BUILTIN = 2; 라인은 ESP32 개발보드 내부에 있는 LED의 핀 번호를 변수 LED_BUILTIN에 할당합니다.
* 보통 ESP32의 내부 LED는 핀 번호 2번에 연결되어 있으므로, 해당 코드에서는 변수 LED_BUILTIN에 2를 할당하고 있습니다.


* void setup() 함수에서는 pinMode(LED_BUILTIN, OUTPUT); 구문을 사용하여, LED_BUILTIN 핀을 출력으로 설정합니다.
* 이 구문을 통해 ESP32의 GPIO 핀이 출력용으로 사용될 수 있도록 설정됩니다.


* void loop() 함수에서는 digitalWrite(LED_BUILTIN, HIGH); 구문으로 LED를 켜고, delay(1000); 구문으로 1초간 대기한 뒤, digitalWrite(LED_BUILTIN, LOW); 구문으로 LED를 끄고, 다시 1초간 대기합니다.
* 이렇게 켜졌다 꺼졌다를 반복하면, LED가 깜빡이는 것을 볼 수 있습니다.

## 결과

esp32보드를 연결하고 실행한다.




https://user-images.githubusercontent.com/63302658/224357627-9c58b12d-cb8a-4a38-8626-bea3863682d7.mp4






## 실습 오류

esp32 내부 led 점멸 실습을 하는 중에 아두이노가 제대로 실행되지 않는 오류가 있었다.
알고 보니 관련 드라이버가 설치가 안되어 있었다. 
관련 드라이버를 구글에 검색해 설치해주고 실행하니 제대로 실행되었다. 

드라이버 설치 사이트 
https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers


<img width="309" alt="화면 캡처 2023-03-24 145213" src="https://user-images.githubusercontent.com/63302658/227436072-3050818f-c003-4d38-8cb4-1fbc3ed4c9a6.png">