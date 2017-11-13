# CMU Architect Course Project : Maze Robot
### Team #1 YOLO
***

### Development Done
**Week #1**
> Goal : 개발환경 구축
* Line Tracer Sample 코드 동작 확인 (10/19, 2 hour, 박종민/송형)
***

**Week #2**
> Goal : Manual 동작이 가능한 Robot/UI 개발
* Web Streaming 확인 완료 (10/23, 1 hour, 박종민) : Camera -> Web Server -> Web Page
  * Web Server를 Robot에서 돌렸을 때도 CPU 점유율 16% 수준으로 여유로운 수준
* MQTT Pub/Sub 확인 완료 (10/23, 1 hour, 박종민) : Robot -> Web Page & Web Page -> Robot 
  * MQTT Broker는 Mosquitto 사용. WebSocket 지원을 위해 별도 package 설치
* Maze start/end 바닥 인식 테스트 중 (10/23, 2hour, 송형)
* Web 이미지에서 Color Reader Feasibility 확인 (10/24, 1 hour, 박종민)
* 로봇 미로 이동 manual mode prototyping - 전진, 좌회전, 우회전, 180도회전 (10/25, 4시간, 송형, 전형신)
* 통신 Protocol 정리 (10/25, 1 hour, 박종민)
  * https://github.com/architect-no1/robot/wiki/Interface-&-Protocols
* RecvImageUDP.java 에 fps, 마우스 위치 색상정보 rgb, hsv, grayscale 추가 (10/26, 2시간, 김회선, 송형)
* 빨간점 찾았다고 가정하고 정면/좌/우 sign 찾는 동작 추가 (10/28, 4시간, 전형신, 송형)
* 프로토타입 코드 정리, stdin에서 json으로 forward, left, right 추가 (10/28, 3시간, 송형)
* 로봇이 이동, 벽, sign 인식한것을 이용해 지도 저장 및 출력 (10/29, 2시간, 전형신, 송형)
* UI Sketch-Up & Base HTML 작성 완료 + Web Hosting Server 구축 완료 (10/29, 2 hour, 박종민)
* Web UI Page 구현 (10/29, 4 hour, 박종민)
  * Test Site : https://d1fir6z9uqh6lq.cloudfront.net/
* 프로토타입 uturn, 빨간점일때 check 추가. (10/29, 2시간, 송형)
* Sensor 코드 분리, 센서값 업데이트 스레드 분리. 프로토타입에 포함 안됨 (10/30, 2시간, 송형)
* 프로토타입 정지중일때도 카메라 업데이트 (10/30, 1시간, 송형)
***

**Week #3**
> Goal : Autonomous 동작, Remote Map/Stream 표시 UI 완성
* MQTT Broker 연동 Client 모듈 작성 완료 (10/29, 2시간, 박종민)
* Web Manual Mode 연동 (forward, left, right) (10/30, 2시간, 박종민)
* MJPEG 스트리밍 확인 중 (10/31, 4시간, 박종민)
* Robot에서 처리된 영상을 웹 UI로 전송 연동 개발 (11/1, 5시간 박종민)
* 센서 업데이트 프로토타입에 적용 (11/01, 1시간, 송형)
* 11/03 발표용 UI-Robot Manual mode 촬영 (11/01, 1시간, 박종민, 송형)
* CMake로 빌드체계 변경, Behavior 구조 적용, mainloop tick 단위 적용, pause/resume 구현 (11/4, 5시간, 송형)
* 로봇 바퀴 속도 테스트 (11/5, 1시간, 송형)
* 웹 UI에서 Map Draw 모듈 개발 (11/5, 5시간, 박종민)
***

**Week #4**
> Goal : Autonomous 동작 완성, Connection Loss 처리
* Robot Emulator 개발 (11/7, 4시간, 박종민)
* Path -> Map 개발 for Algorithm 모듈 (11/7, 2시간, 박종민)
* 강의실에서 start/end 인식 확인. 움직임에 추가 필요 (11/6, 1시간, 송형)
* 강의실에서 checkSign 개선 중 (11/6~11/7, 4시간, 송형)
* Robot EventHandler 추가 (11/7, 1시간, 송형)
***

**Week #5**
> Goal : 성능 개선, Demo
***


### Development TO-DO
* MQTT Disconnet를 검출해내는 시간 측정 필요 
* 표지판 인식 수치 조정
* 표지판 이미지 파일 위치 설정 필요
* 시작/끝/빨간점 바닥 정보 덮어쓰지 않도록 수정 <- 완료
* 파란 바닥 십자 인식 문제
* 표지판 인식 stop, ball을 straight로 헷갈림
* 동작 모드 정리 (좀더 명확히 정리가 필요할것 같습니다.)
  - Auto 모드, Manual 모드, Suspend 모드 를 가진다
    . Auto 모드 : 로봇이 혼자서 돌아다니는 모드
       * 진입 : 사용자가 auto start 명령
       * 끝 : 지도 완성, manual 시작, 사인찾기 실패, 빨간점/시작/끝 바닥 찾기 실패, 네트웍 끊김
    . Manual 모드 : 사용자가 수동으로 움직이게 하는 모드
       * 진입 : 처음 시작 시, 사용자 Manual Mode 시작시
       * 끝 : 사용자 auto start 명령, 네트웍 끊김
    . Suspend 모드 : 멈춰있고 화면에 suspend 모드 떠있고, 수동조작 불가
       * 진입 : auto 중 sign 찾기 실패, 빨간/시작/끝 바닥 찾기 실패, 네트웍 끊김
       * 끝 : auto 시작, manual 시작

### Optional
* 좌회전/우회전 알고리즘 개선
* Config 추가?