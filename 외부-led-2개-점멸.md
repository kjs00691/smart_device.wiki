## 실습

![KakaoTalk_20230324_161915408](https://user-images.githubusercontent.com/63302658/227452480-0b45d8c1-7b55-4ba6-b1b9-bbb6bbca763a.jpg)

led의 -에는 esp32의 GND에 연결해준다.

+에는 저항을 하나 달고 esp32의 23번 22번에 연결한다.


## 코드


<img width="303" alt="화면 캡처 2023-03-27 101005" src="https://user-images.githubusercontent.com/63302658/227817697-5b5fc714-93ff-4b69-9110-52d1f3c815a0.png">



led가 같이 점멸하는 코드



<img width="283" alt="화면 캡처 2023-03-27 100512" src="https://user-images.githubusercontent.com/63302658/227817515-caa55e13-280a-4c86-b6f4-072384a97f52.png">


led가 따로 점멸하는코드


* 첫 번째 코드는 2개의 LED를 교대로 켜고 끄는 코드입니다.
* LED_BUILTIN 이 2로 설정되어 있으므로, 내장 LED를 사용합니다. 
* loop() 함수에서 먼저 digitalWrite() 함수로 내장 LED를 HIGH(켜기) 합니다. 
* 그리고 delay() 함수로 1초를 기다린 후, 다시 digitalWrite() 함수로 내장 LED를 LOW(끄기) 합니다. 
* 그리고 다시 delay() 함수로 1초를 기다린 후, 위의 과정을 무한 반복합니다.

* 두 번째 코드는 2개의 LED를 교대로 깜박이는 코드입니다.
* 설정된 A, B 핀을 출력 모드로 설정한 후 loop() 함수에서 A 핀에 HIGH, B 핀에 LOW를 주면 A 핀이 켜지고 B 핀이 꺼집니다.
* 이후 delay() 함수로 1초를 기다린 후, A 핀에 LOW, B 핀에 HIGH를 주면 A 핀이 꺼지고 B 핀이 켜집니다. 
* 이후 다시 delay() 함수로 1초를 기다린 후, 위의 과정을 무한 반복합니다.

## 결과



https://user-images.githubusercontent.com/63302658/227455346-f0d174e3-e2a5-4783-9dd4-f13b9b6afb82.mp4


led가 같이 점멸하는 영상


https://user-images.githubusercontent.com/63302658/227455582-1907bbf9-e994-4e50-94d7-d95af93b4c07.mp4


led가 따로 점멸하는 영상
