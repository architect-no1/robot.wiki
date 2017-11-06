## Protocol Rule
* 모든 Protocol은 공백으로 구분
* 모든 value는 case sensitive

## REQUEST Protocol
> {COMMAND}

**COMMAND :**
* init : initialize 
* forward : Go Forward
* backward : Go Backward
* left : Go Left
* right : Go Right
* turn : Turn (제자리에서)

## RESPONSE Protocol
> ack {COMMAND} {MAP}

**Example**
* REQUEST : forward
* RESPONSE : ack forward . x . x o x . - . 

## Map Data Protocol
![](https://user-images.githubusercontent.com/32930680/32019119-279f74b4-b99a-11e7-8037-6957ca4b3c40.png)

* width, height는 현재까지 발견한 map 의 size만 명시
* 'o' : black line
* 'x' : wall
* '.' : empty
* 'd' : red dot
* 'd__' : wall with sign + directiton (w, s, a, d) + sign index: 
  - Ex-1) dw1 - 벽 북쪽 방향에 sign이 Ball
  - Ex-2) dw1d2 - 북쪽 벽에 Ball sign이 있고 동시에 동쪽 벽에 Go sign이 있음
  - ![](https://user-images.githubusercontent.com/32930680/32447163-3c8a81e6-c2d9-11e7-8f87-4a95c9c7816d.png)
* 'r_' : robot + direction (w, s, a, d) : Ex) rs - 남쪽 방향을 보고 있는 로봇
* 's' : start square center (칸의 가운데만 표시하면 됨. ex) x x x x s x x x x )
* 'e' : end square center (칸의 가운데만 표시하면 됨)
  * 's' 와 'e'는 red dot과 robot의 위치와 같이 표현될 가능성도 있기 때문에 무조건 마지막에 붙인다.
  * Ex) 'rwe' : Goal 지점에서 북쪽을 바라보는 로봇
* '-' : unknown (아직 뭔지 모르는 칸 ex) 로봇의 뒷면 or 아직 발견하지 못한 곳)

## Autonomous Sequence Diagram
![](https://user-images.githubusercontent.com/32930680/32466199-1c336f3a-c314-11e7-9f47-a483e081681a.png)
![](https://user-images.githubusercontent.com/32930680/32466221-331f7ca2-c314-11e7-9982-f7126525ad27.png)
