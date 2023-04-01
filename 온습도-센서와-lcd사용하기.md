# 온습도 센서


![KakaoTalk_20230401_163859640_02](https://user-images.githubusercontent.com/63302658/229272710-cfce3f5e-ea00-4cb0-9f43-004206b64c9a.jpg)



https://user-images.githubusercontent.com/63302658/229272733-b280b29d-8a87-4b01-8a8a-16569bf712a4.mp4



## 코드


<img width="314" alt="화면 캡처 2023-04-01 164341" src="https://user-images.githubusercontent.com/63302658/229272944-b094c4b7-c689-4b5d-9642-39963c0bd0a7.png">





# lcd


## 코드


<img width="310" alt="화면 캡처 2023-04-01 164452" src="https://user-images.githubusercontent.com/63302658/229272991-31b43a3f-28e8-48d1-8548-d4dca7189c24.png">


코드는 ESP32와 I2C 인터페이스를 사용하여 16x2 LCD 화면에 "Hello, World!"를 출력하는 코드입니다.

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
