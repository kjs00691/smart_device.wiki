# 온습도 센서

## 결과

![KakaoTalk_20230401_163859640_02](https://user-images.githubusercontent.com/63302658/229272710-cfce3f5e-ea00-4cb0-9f43-004206b64c9a.jpg)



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

# lcd

##결과
![KakaoTalk_20230401_163859640_01](https://user-images.githubusercontent.com/63302658/229275156-957bfe25-a453-4cb6-b678-583e40b9a72c.jpg)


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

## 결과

![KakaoTalk_20230401_172709179](https://user-images.githubusercontent.com/63302658/229275094-3d4986f3-ceac-47e9-bf62-d4508c3f2e45.jpg)


https://user-images.githubusercontent.com/63302658/229275122-d05c5882-a696-4f2d-ad73-21f681bf61f3.mp4



## 코드
<img width="288" alt="화면 캡처 2023-04-01 172403" src="https://user-images.githubusercontent.com/63302658/229274992-1a37a2e4-cd5a-465b-8862-1f5a36bee66d.png">


