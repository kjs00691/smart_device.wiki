# 온습도 센서

![images](https://user-images.githubusercontent.com/63302658/230721554-c670ff8b-a062-4af0-b0e0-6b53cfcd653e.jpg)


온습도 센서는 주변의 온도와 습도를 측정하는 센서로, 다양한 분야에서 사용됩니다. 온습도 센서는 대부분 디지털 출력을 가지며, 주로 DHT11, DHT22, AM2302 등의 모델이 있습니다.


온습도 센서는 센서 내부에 있는 습도 및 온도 측정기로부터 수집된 정보를 처리하여 디지털 값을 출력합니다. 이러한 값을 아두이노와 같은 마이크로컨트롤러에 연결하여 사용할 수 있습니다.


온습도 센서는 다양한 분야에서 사용됩니다. 예를 들어, 실내 및 실외 온도/습도 모니터링, 온도 제어, 기상 관측, 작물 재배 등에 사용됩니다. 또한, 온습도 센서는 난방 시스템, 에어컨, 냉장고, 가습기, 제습기 등과 같은 가전 제품에서 사용됩니다.


## 온습도 센서 사용시 주의 사항


1. 전원 공급: 온습도 센서를 사용할 때는 올바른 전원 공급이 중요합니다. 대부분의 온습도 센서는 3.3V 또는 5V의 전원을 사용하므로 ESP32의 전원과 일치하는지 확인해야 합니다.

2. 극성 확인: 일부 온습도 센서에는 극성이 있으므로 올바른 극성으로 연결해야 합니다. 잘못된 극성으로 연결하면 센서가 손상될 수 있습니다.

3. 라이브러리 사용: 온습도 센서를 사용하려면 해당 센서에 대한 라이브러리가 필요합니다. 라이브러리를 사용하여 센서를 제어할 수 있습니다. 적절한 라이브러리를 선택하고, 라이브러리의 문서를 읽어보고, 적절한 설정 값을 사용해야 합니다.

4. 인터페이스: 일부 온습도 센서는 I2C 또는 SPI 인터페이스를 사용합니다. 이러한 센서를 사용할 때는 올바른 인터페이스를 사용해야 합니다. I2C 또는 SPI 라이브러리를 사용하여 올바른 인터페이스를 설정하고 센서를 제어할 수 있습니다.

5. 측정 주기: 온습도 센서의 측정 주기는 센서에 따라 다릅니다. 측정 주기를 설정할 수 있는 경우, 적절한 주기를 선택하여 배터리 수명을 연장하고 전력 소모를 최소화해야 합니다.

6. 보정: 일부 온습도 센서는 보정이 필요합니다. 보정 값을 적절하게 설정하면 더 높은 정확도를 얻을 수 있습니다.

7. 노이즈 방지: 온습도 센서는 주변 환경에 노이즈가 많을 수 있습니다. 이러한 노이즈를 방지하기 위해 적절한 케이스나 보호 장치를 사용하는 것이 좋습니다.

이러한 주의 사항을 준수하면 ESP32에서 온습도 센서를 안전하게 사용할 수 있으며, 높은 정확도와 안정성을 유지할 수 있습니다.


## 결과
<img width="400" src="https://user-images.githubusercontent.com/63302658/229272710-cfce3f5e-ea00-4cb0-9f43-004206b64c9a.jpg"/>




https://user-images.githubusercontent.com/63302658/229272733-b280b29d-8a87-4b01-8a8a-16569bf712a4.mp4



## 코드


<img width="314" alt="화면 캡처 2023-04-01 164341" src="https://user-images.githubusercontent.com/63302658/229272944-b094c4b7-c689-4b5d-9642-39963c0bd0a7.png">


위 코드는 DHT11 온습도 센서를 사용하여 온도와 습도를 측정하고, 시리얼 모니터와 시각화 툴에 출력하는 코드입니다.

아래는 코드의 각 부분에 대한 설명입니다.

#include <DHT.h>

#define DHTPIN 13

#define DHTTYPE DHT11

DHT dht(DHTPIN, DHTTYPE);


* DHT 라이브러리를 불러옵니다.
* #define으로 DHT11 센서가 연결된 핀 번호를 DHTPIN 상수로 정의합니다.
* #define으로 DHT11 센서의 종류를 DHTTYPE 상수로 정의합니다.
* DHT 객체를 생성하고, DHTPIN과 DHTTYPE을 매개변수로 전달하여 초기화합니다.

void setup() {

  Serial.begin(9600);

  dht.begin();

}

* setup() 함수에서는 시리얼 통신을 시작하고, DHT11 센서를 초기화합니다.

void loop() {

  delay(2000);


  float temp = dht.readTemperature();

  float hum = dht.readHumidity();


  Serial.print("Temperature: ");

  Serial.print(temp);

  Serial.print(" °C, Humidity: ");

  Serial.print(hum);

  Serial.println(" %");


  Serial.print("T:")

  Serial.print(temp);

  Serial.print(",H:");

  Serial.println(hum);

}


* loop() 함수에서는 2초 간격으로 온습도를 측정하고, 시리얼 모니터와 시각화 툴에 출력합니다.
* delay(2000) 함수를 사용하여 2초 동안 기다립니다.
* dht.readTemperature() 함수를 사용하여 온도를 측정하고, dht.readHumidity() 함수를 사용하여 습도를 측정합니다.
* Serial.print() 함수를 사용하여 온도와 습도를 시리얼 모니터에 출력합니다. 온도와 습도 값 사이에는 쉼표(,)로 구분됩니다.
* Serial.println() 함수를 사용하여 시리얼 모니터에 줄바꿈을 추가합니다.
* Serial.print() 함수를 사용하여 온도와 습도를 시각화 툴에 출력합니다. 온도와 습도 값 사이에는 쉼표(,)로 구분되고, 끝에는 줄바꿈을 추가합니다. 시각화 툴에서는 "T"와 "H"가 붙어 있는 값으로 온습도를 표시합니다.

이렇게 작성된 코드를 실행하면, 시리얼 모니터와 시각화 툴에서 온도와 습도 값을 확인할 수 있습니다.

# LCD

![images (1)](https://user-images.githubusercontent.com/63302658/230721834-15910a3c-795a-4053-be20-9cf9f97b3012.jpg)


I2C LCD는 I2C(Inter-Integrated Circuit) 버스 프로토콜을 사용하여 연결되는 LCD 모듈을 의미합니다. I2C 프로토콜은 두 개의 선으로 데이터와 클럭을 전송하는 통신 규약으로, 마이크로컨트롤러와 다양한 센서 및 디바이스 간의 통신에 많이 사용됩니다.


I2C LCD는 주로 16x2 또는 20x4와 같은 문자 LCD 모듈을 사용하며, I2C 인터페이스를 갖춘 컨트롤러 칩(예: PCF8574)을 사용하여 마이크로컨트롤러와 연결됩니다. 이를 통해, 마이크로컨트롤러는 간단한 명령어를 사용하여 LCD 모듈의 문자와 위치를 제어할 수 있습니다.


I2C LCD 모듈은 일반적으로 4개의 핀으로 구성되어 있으며, VCC, GND, SDA, SCL 핀이 있습니다. VCC 핀은 전원을 공급하며, GND 핀은 접지입니다. SDA와 SCL 핀은 I2C 프로토콜에서 데이터와 클럭을 전송하는 핀으로, 마이크로컨트롤러와 I2C LCD 모듈 간의 통신에 사용됩니다.


I2C LCD 모듈은 주로 아두이노와 같은 마이크로컨트롤러 개발보드와 함께 사용됩니다. 아두이노와 같은 개발보드에서는 Wire 라이브러리를 사용하여 I2C 통신을 지원하며, LiquidCrystal_I2C 라이브러리를 사용하여 I2C LCD 모듈을 쉽게 제어할 수 있습니다.


I2C LCD 모듈은 다양한 프로젝트에서 사용됩니다. 예를 들어, 자동차 계기판, 온도 및 습도 측정기, 스마트 홈 제어 장치, 스마트 토이 등에서 사용됩니다.


## LCD 사용 시 주의 사항

1. 전원 공급: LCD를 사용할 때는 올바른 전원 공급이 중요합니다. 대부분의 LCD는 5V 또는 3.3V의 전원을 사용하므로 ESP32의 전원과 일치하는지 확인해야 합니다.

2. 극성 확인: LCD에는 극성이 있으므로 올바른 극성으로 연결해야 합니다. 잘못된 극성으로 연결하면 LCD가 손상될 수 있습니다.

3. 라이브러리 사용: LCD를 사용하려면 해당 LCD에 대한 라이브러리가 필요합니다. 라이브러리를 사용하여 LCD를 제어할 수 있습니다. 적절한 라이브러리를 선택하고, 라이브러리의 문서를 읽어보고, 적절한 설정 값을 사용해야 합니다.

4. 인터페이스: 대부분의 LCD는 병렬 또는 시리얼 인터페이스를 사용합니다. 이러한 LCD를 사용할 때는 올바른 인터페이스를 사용해야 합니다. 라이브러리를 사용하여 올바른 인터페이스를 설정하고 LCD를 제어할 수 있습니다.

5. 백라이트: 대부분의 LCD에는 백라이트가 있으며, 백라이트를 제어할 수 있는 핀이 필요합니다. 백라이트를 적절하게 설정하면 LCD를 더 잘 볼 수 있습니다.

6. 제어 핀: LCD에는 데이터 핀 외에도 제어 핀이 필요합니다. 제어 핀을 사용하여 LCD의 동작을 제어할 수 있습니다. 라이브러리를 사용하여 올바른 제어 핀을 설정하고 LCD를 제어해야 합니다.

7. 디스플레이 크기: LCD의 크기와 해상도는 다양합니다. 적절한 디스플레이 크기를 선택하여 적절한 해상도를 설정해야 합니다.

8. 노이즈 방지: LCD는 주변 환경에 노이즈가 많을 수 있습니다. 이러한 노이즈를 방지하기 위해 적절한 케이스나 보호 장치를 사용하는 것이 좋습니다.

이러한 주의 사항을 준수하면 ESP32에서 LCD를 안전하게 사용할 수 있으며, 높은 품질의 출력을 유지할 수 있습니다.



## 결과
<img width="400" src="https://user-images.githubusercontent.com/63302658/229275156-957bfe25-a453-4cb6-b678-583e40b9a72c.jpg"/>



## 코드


<img width="310" alt="화면 캡처 2023-04-01 164452" src="https://user-images.githubusercontent.com/63302658/229272991-31b43a3f-28e8-48d1-8548-d4dca7189c24.png">


위 코드는 ESP32와 I2C 인터페이스를 사용하여 16x2 LCD 화면에 "Hello, World!"를 출력하는 코드입니다.

아래는 코드의 각 부분에 대한 설명입니다.

#include <Wire.h>

#include <LiquidCrystal_I2C.h>


* Wire 라이브러리와 LiquidCrystal_I2C 라이브러리를 불러옵니다.

LiquidCrystal_I2C lcd(0x27, 16, 2);

* LiquidCrystal_I2C 라이브러리의 객체를 생성합니다.
* 첫 번째 인자인 0x27은 LCD 모듈의 I2C 주소를 지정합니다.
* 두 번째 인자인 16은 LCD 화면의 열 수를 지정합니다.
* 세 번째 인자인 2는 LCD 화면의 행 수를 지정합니다.

void setup() {

  lcd.init();

  lcd.backlight();

  lcd.setCursor(0,0);

  lcd.print("Hello, World!");

}


* setup 함수에서는 LCD 모듈을 초기화하고 "Hello, World!"를 출력합니다.
* lcd.init() 함수는 LCD 모듈을 초기화합니다.
* lcd.backlight() 함수는 LCD 모듈의 백라이트를 켭니다.
* lcd.setCursor(0,0) 함수는 커서를 LCD 화면의 첫 번째 행, 첫 번째 열 위치로 이동시킵니다.
* lcd.print("Hello, World!") 함수는 "Hello, World!" 문자열을 출력합니다.

void loop() {

  // Do nothing

}

* loop 함수는 아무것도 하지 않습니다.
* 이 코드에서는 한 번만 "Hello, World!"를 출력하고 종료되므로, loop 함수는 필요하지 않습니다.


# lcd에 온습도 출력하기
온습도 센서와 lcd를 사용하여 온습도를 lcd에 출력하는 것을 해보았습니다.

## 결과


<img width="400" src="https://user-images.githubusercontent.com/63302658/229275094-3d4986f3-ceac-47e9-bf62-d4508c3f2e45.jpg"/>

https://user-images.githubusercontent.com/63302658/229275122-d05c5882-a696-4f2d-ad73-21f681bf61f3.mp4



## 코드
<img width="288" alt="화면 캡처 2023-04-01 172403" src="https://user-images.githubusercontent.com/63302658/229274992-1a37a2e4-cd5a-465b-8862-1f5a36bee66d.png">

아래는 위 코드에 대한 설명입니다

* #include <DHT.h> : DHT 라이브러리를 불러옵니다.
* #include <Wire.h> : I2C 통신 라이브러리인 Wire를 불러옵니다.
* #include <LiquidCrystal_I2C.h> : LiquidCrystal_I2C 라이브러리를 불러옵니다.
* #define DHTPIN 13 : DHT11 센서의 데이터 핀 번호를 13으로 정의합니다.
* #define DHTTYPE DHT11 : 사용할 DHT 센서의 타입을 DHT11으로 정의합니다.
* DHT dht(DHTPIN, DHTTYPE); : DHT 센서 객체를 생성합니다.
* LiquidCrystal_I2C lcd(0x27, 16, 2); : LCD 객체를 생성합니다. 주소는 0x27이며, 16x2 크기의 LCD를 사용합니다.
* void setup() : 초기화 함수입니다.
* Serial.begin(9600) : 시리얼 통신을 시작합니다.
* dht.begin() : DHT11 센서를 초기화합니다.
* lcd.init() : LCD를 초기화합니다.
* lcd.backlight() : LCD 백라이트를 켭니다.
* lcd.setCursor(0, 0) : LCD 커서를 (0, 0) 위치로 이동합니다.
* lcd.print("Temp: Hum: ") : LCD에 "Temp: Hum: "를 출력합니다. 뒤에 공백이 추가되어 있으므로 나중에 값이 출력될 위치를 잡을 수 있습니다.
* void loop() : 반복 실행 함수입니다.
* delay(2000) : 2초 간격으로 측정합니다.
* float temp = dht.readTemperature() : 온도 값을 읽어옵니다.
* float hum = dht.readHumidity() : 습도 값을 읽어옵니다.
* lcd.setCursor(5, 0) : LCD 커서를 (5, 0) 위치로 이동합니다. "Temp: " 다음의 위치입니다.
* lcd.print(temp, 1) : 온도 값을 1자리 소수점까지 출력합니다.
* lcd.setCursor(13, 0) : LCD 커서를 (13, 0) 위치로 이동합니다. "Hum: " 다음의 위치입니다.
* lcd.print(hum, 1) : 습도 값을 1자리 소수점까지 출력합니다.

## 실습 후기
오늘은 새로운 장치인 온습도 센서와 LCD를 사용하였는데 온습도 센서를 사용하면서 + -를 잘못 연결하면 장치가 망가질 수도 있다는 것을 알게 되었고 주의를 갖게 되었습니다.

두 장치 다 새롭게 사용하는 것으로 한번에 같이 사용하여 실습을 하려고 하니 막히게 되었습니다. 

그래서 장치를 하나씩 사용하여 장치에 대한 이해도를 높이고 두 장치를 사용하니 문제가 풀리게 되었습니다. 

그리고 코드가 복잡하여 chatgpt를 이용하여 코드를 작성과 같이 코드에 대한 설명을 보고 코드에 대한 이해도가 더욱 올라가게 되었습니다.  
