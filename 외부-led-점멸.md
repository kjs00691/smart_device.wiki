## LED
LED란 「발광 다이오드」로 일컬어지는 반도체로,"Light Emitting Diode"의 이니셜을 조합한 것입니다.
1993년에 질화갈륨을 베이스로 한 고휘도 청색 LED가 실용화됨에 따라, 백색 LED가 실현되어, 제4의 조명용 광원으로서 주목받고 있습니다.



LED는 전자 (마이너스 성질)이 많은 N형 (－ : negative) 반도체와 정공 (플러스 성질)이 많은 P형 (+ : positive) 반도체를 접합한 것입니다.
이 반도체에 순방향 전압을 인가하면, 전자와 정공이 이동하여 접합부에서 재결합하고, 이러한 재결합 에너지가 빛이 되어 방출됩니다.
전기 에너지를 일단 열 에너지로 변환하고, 그 후 빛 에너지로 변환하는 기존의 광원에 비해, 전기 에너지를 직접 빛 에너지로 변환하기 때문에 전기 에너지가 낭비되지 않아 고효율의 빛을 얻을 수 있습니다.


<img width="421" alt="화면 캡처 2023-04-08 212448" src="https://user-images.githubusercontent.com/63302658/230720940-aec09c3d-98c7-4362-a9e1-9fe71f81d622.png">


![다운로드](https://user-images.githubusercontent.com/63302658/230721071-cc28a3e8-01d9-4d69-a319-5d7f81f971ec.jpg)


## esp32 pin map

![esp32](https://user-images.githubusercontent.com/63302658/226081378-d42d2c00-29f8-4aa8-adb5-5e5079d0db84.jpg)


## 실습
esp32를 브레드보드에 꽂고 GND를 led -에 연결한다. 22번을 저항을 달고 led +에 연결한다.


![KakaoTalk_20230324_155229519](https://user-images.githubusercontent.com/63302658/227447183-33e99a4d-7da3-4bd5-88d9-de85ccb6785f.jpg)


## 코드

아두이노에 아래 코드를 입력해 준다.



<img width="402" alt="코드" src="https://user-images.githubusercontent.com/63302658/226081237-f7e84b35-78d4-455f-94c1-e528d0f3b2f0.png">



* 이 코드는 Arduino 보드에 내장된 LED가 연결된 22번 핀을 제어하여 1초 간격으로 LED를 켜고 끄는 간단한 코드입니다.

* setup() 함수에서는 pinMode() 함수를 사용하여 LED_BUILTIN 변수에 할당된 핀을 출력으로 설정합니다.

* loop() 함수에서는 digitalWrite() 함수를 사용하여 LED_BUILTIN 핀에 HIGH 값을 출력하면 LED가 켜지고, LOW 값을 출력하면 LED가 꺼집니다.
* delay() 함수를 사용하여 LED가 켜진 상태로 1초간 유지되도록하고, LED가 꺼진 상태로 1초간 유지되도록합니다. 
* 이 과정을 무한 반복하여 LED가 깜박이는 효과를 나타냅니다.




## 결과

https://user-images.githubusercontent.com/63302658/226081249-06271130-1942-4df2-9eae-ca12659a2ef1.mp4

