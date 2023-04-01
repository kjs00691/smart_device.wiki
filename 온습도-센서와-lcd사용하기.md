# 온습도 센서


![KakaoTalk_20230401_163859640_02](https://user-images.githubusercontent.com/63302658/229272710-cfce3f5e-ea00-4cb0-9f43-004206b64c9a.jpg)



https://user-images.githubusercontent.com/63302658/229272733-b280b29d-8a87-4b01-8a8a-16569bf712a4.mp4



## 코드
#include <DHT.h> // 온습도 실습코드

#define DHTPIN 13          // DHT11 센서 연결 핀
#define DHTTYPE DHT11     // DHT11 센서 사용

DHT dht(DHTPIN, DHTTYPE); // DHT11 객체 생성

void setup() {
  Serial.begin(9600);    // 시리얼 통신 시작
  dht.begin();           // DHT11 초기화
}

void loop() {
  delay(2000);           // 2초 간격으로 측정

  float temp = dht.readTemperature(); // 온도 측정
  float hum = dht.readHumidity();     // 습도 측정

  // 시리얼 모니터 출력
  Serial.print("Temperature: ");
  Serial.print(temp);
  Serial.print(" °C, Humidity: ");
  Serial.print(hum);
  Serial.println(" %");

  // 시각화 툴 출력
  Serial.print("T:");
  Serial.print(temp);
  Serial.print(",H:");
  Serial.println(hum);
}





# lcd

## 코

#include <Wire.h>
#include <LiquidCrystal_I2C.h>

LiquidCrystal_I2C lcd(0x27, 16, 2);

void setup() {
  lcd.init();
  lcd.backlight();
  lcd.setCursor(0,0);
  lcd.print("Hello, World!");
}

void loop() {
  // Do nothing
}
