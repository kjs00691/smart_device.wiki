# Node RED
## Node-RED 개요
* 흐름 기반 프로그래밍 도구
* 웹브라우저 기반 플로우 편집기
* IBM에서 개발하여 2013년에 오픈소스화
 
## Node-RED 장점
* 가볍다 (라즈베리파이와 같은 작은 컴퓨터에서도 운영가능)
* 이해하기 쉬운 흐름기반 프로그래밍 도구
* 이벤트 기반 및 Non-blocking 모델을 지원한다.
* JavaScript로 프로그램 가능
* Node-RED 대시보드 (UI) 제공한다.
* 자신만의 UI를 제작할 수 잇다. (커스터 마이징)
* 잘 정리된 개발 가이드 제공
* 필요한 노드를 직접 제작할 수 있다.

## 설치하기
1.  https://nodejs.org/en 접속해서 다운로드후 설치

<img width="625" alt="화면 캡처 2023-04-21 125748" src="https://user-images.githubusercontent.com/63302658/233537569-7c16282d-cf4b-4871-9205-a4b7cd67e3ed.png">


2.  관리자모드로 cmd 시작

c:\windows\System32



3. 노드레드설치

npm install -g --unsafe-perm node-red



4. 윈도우즈용 파이선, 비주얼스튜디오관련 의존성 처리

npm install --global --production windows-build-tools



5. 웹에디터의 관리자비밀번호 설정

npm install -g --unsafe-perm node-red-admin



6. 실행확인후 종료(사용자계정내 노드레드 폴더생성)

node-red



7. 비밀번호등록-해시값복사

node-red-admin hash-pw

$2b$08$LZ/7rbIB26wVsX1i0G00ne5ljRdgHbO54KzrI6VbKYVPMMkNsYNem



8. 노드레드 설치폴더 settings.js 수정


adminAuth: {

    type: "credentials",

    users: [{

      username: "admin",

      password: "$2b$08$LZ/7rbIB26wVsX1i0G00ne5ljRdgHbO54KzrI6VbKYVPMMkNsYNem",

      permissions: "*"

    }]

},




9. 노드레드 재실행

node-red




10. 웹에디터 접속

http://127.0.0.1:1800




11. 예제플로우작성


<img width="599" alt="화면 캡처 2023-04-21 201138" src="https://user-images.githubusercontent.com/63302658/233623192-7525e1c5-9443-4eb1-8ceb-4a611be46167.png">

## 실행 오류
<img width="735" alt="화면 캡처 2023-04-21 194840" src="https://user-images.githubusercontent.com/63302658/233623857-04449f39-b5cf-4633-bfa6-caa8aa894887.png">
설치 4번 단계를 실행하는데 제대로 실행이 안된 것 같다.
오류는 해결하지 못했다.


## dashboard
### dashboard 설치
우측상단에 세줄모양을 클릭하고 팔렛트 관리에 들어간다
<img width="338" alt="화면 캡처 2023-04-21 215957" src="https://user-images.githubusercontent.com/63302658/233643035-9b8944f3-b459-405f-b942-e9d3edd10eb0.png">

설치가능한 노드에서 node-red-dashboard를 검색하고 설치한
<img width="533" alt="화면 캡처 2023-04-21 215911" src="https://user-images.githubusercontent.com/63302658/233643226-37ff44ee-5b13-4f47-a920-b502a10aae37.png">

### slider gague 사용
<img width="422" alt="화면 캡처 2023-04-21 220145" src="https://user-images.githubusercontent.com/63302658/233643532-1a8a4db4-d371-4950-9f83-6cb92d60ff77.png">
<img width="561" alt="화면 캡처 2023-04-21 220222" src="https://user-images.githubusercontent.com/63302658/233643544-6b422753-8994-4c7d-a03d-ea97e4f0137e.png">




## 실습후기
이번 실습을 통해 Node RED라는것을 처음 알게 되었는데 설치부터 cmd를 사용하여 설치를 하는 등 익숙지 않은 것이 많은 수업이었습니다.

설치 중간에는 오류가 뜨는 등 제대로 되지 않았고 어떻게 해결해야 하는지 모르겠습니다. 그래도 일단 실행은 문제 없이 되었습니다.

Node RED를 간단하게 이용해 보았는데 이것으로 간단하면서 다양한 것들을 만들 수 있겠다 라는 생각이 들었고 앞으로 이것을 이용하면서 다양한 실습을 하게 될텐데 기대가 되기도 하면서 너무 어렵지는 않을까 하는 걱정도 들었습니다.



