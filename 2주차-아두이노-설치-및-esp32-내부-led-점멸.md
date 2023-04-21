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


## esp32


![617453_1](https://user-images.githubusercontent.com/63302658/233533874-99a28952-b2dc-4ca7-ada3-9321ac068d46.jpg)


ESP32는 Espressif Systems에서 개발한 저전력 WiFi 및 Bluetooth 모듈입니다. 이 모듈은 아날로그 및 디지털 입력 및 출력을 제공하며, 센서, 액추에이터, 모터 등의 다양한 기기를 제어할 수 있습니다.

ESP32는 32비트 듀얼코어 Tensilica Xtensa LX6 마이크로프로세서와 520KB의 SRAM 및 4MB의 플래시 메모리를 갖추고 있습니다. 또한, Wi-Fi 및 Bluetooth 기능, AES 하드웨어 암호화 및 디코딩 기능 등이 내장되어 있어 IoT 기기 및 다양한 임베디드 시스템에서 사용할 수 있습니다.

ESP32는 아두이노 IDE와 Micropython, Espressif의 IoT 개발 플랫폼인 ESP-IDF 등 다양한 개발 툴과 프로그래밍 언어를 지원합니다. 또한, ESP32는 저전력 모드를 지원하여 배터리 작동 기기나 이동성 있는 IoT 기기 등에 적합합니다.

ESP32는 저비용, 저전력, 고성능 등의 장점을 갖춘 IoT 시스템에서 광범위하게 사용되고 있으며, IoT 및 임베디드 개발 분야에서 매우 인기 있는 모듈 중 하나입니다.



## esp32 사용 시 주의 사항



ESP32는 다양한 기능과 장점을 가진 뛰어난 마이크로컨트롤러입니다. 그러나 사용자가 실수를 할 수 있는 몇 가지 주의사항이 있습니다. 아래는 ESP32를 사용할 때 주의해야 할 몇 가지 점입니다.

1. 전압 입력 범위 확인 : ESP32는 3.3V의 전압을 사용합니다. 따라서 ESP32의 핀에 전압이 3.3V를 초과하여 인가되면 손상될 수 있습니다. 따라서 ESP32에 연결되는 장치의 전압을 확인하고 필요한 경우 전압 조절 회로를 추가해야 합니다.

2. 점퍼 와이어 사용 시 주의 : ESP32와 연결되는 장치에 점퍼 와이어를 사용할 경우, 와이어의 끝 부분을 실수로 다른 장치에 연결하지 않도록 주의해야 합니다. 이렇게 되면 ESP32에 손상을 입힐 수 있습니다.

3. 오버클럭 시 주의 : ESP32는 오버클럭으로 동작할 수 있습니다. 그러나 이는 장치의 수명을 줄이거나 오작동을 유발할 수 있으므로 주의해야 합니다.

4. WiFi 모듈 사용 시 주의 : ESP32는 WiFi 모듈을 내장하고 있습니다. 따라서 WiFi 연결 시 보안과 인증에 대한 적절한 조치를 취해야 합니다. 또한, WiFi 사용 시 전력 소모량이 증가하므로 전원 관리에 주의해야 합니다.

5. 전원 관리 : ESP32는 저전력 모드를 지원합니다. 따라서 전원 관리에 신경을 써야 합니다. ESP32를 사용하지 않는 동안에는 저전력 모드로 설정하여 전력 소모를 최소화할 수 있습니다.

6. 과열 방지 : ESP32는 과열로 인해 손상될 수 있습니다. 따라서 사용 중에는 온도가 높아지지 않도록 주의해야 합니다. 또한, 적절한 냉각장치를 사용하여 온도를 조절해야 합니다.

7. 올바른 핀 사용 : ESP32는 다양한 핀이 있으며 각 핀의 용도가 다릅니다. 따라서 올바른 핀을 사용하여 연결해야 합니다. 또한, 핀의 최대 전류와 전압 등의 사양을 확인하여 핀에 연결되는 장치의 사양과 일치하는지 확인해야 합니다.

이러한 주의사항을 준수하면 ESP32를 안전하게 사용할 수 있습니다.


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