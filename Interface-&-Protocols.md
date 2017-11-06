## Protocol Rule
* 모든 Protocol은 JSON으로 포멧으로 통일하여 전달함
* 모든 key / value는 case sensitive

## Command Protocol
> { "command" : "COMMAND", "param" : "PARAM" }

**COMMAND :**
* forward : Go Forward
* backward : Go Backward
* left : Go Left
* right : Go Right
* turn : Turn (제자리에서)

**PARAM :**
* Distance : 0~1.0 (1칸은 교차점부터 다음 교차점까지의 거리)
* Angle : -1.0~1.0 (1은 1 Radian을 의미함 = 180도)

**Example**
* { "command" : "forward", "param" : "1" } : 한칸 앞으로 전진
* { "command" : "left", "param" : "0.5" } : 제자리에서 왼쪽으로 90도 회전

## Status Protocol
> { "status" : [ { "sensor" : "SENSOR_NAME", "param" : "PARAM" }, ... ] }

**Example**
* { "sensor" : "distance", "param" : "0.5" } : distance sensor의 값이 0.5임을 의미

## Map Data Protocol
![](https://user-images.githubusercontent.com/32930680/32019119-279f74b4-b99a-11e7-8037-6957ca4b3c40.png)

* width, height는 현재까지 발견한 map 의 size만 명시
* 'o' : black line
* 'x' : wall
* '.' : empty
* 'd' : red dot
* 's__' : wall with sign + directiton (w, s, a, d) + sign index: Ex) sw1 - 벽 북쪽 방향에 sign이 Ball
   ![](https://user-images.githubusercontent.com/32930680/32420696-63e96d74-c25c-11e7-910c-3db2efdb2d51.png)
* 'r_' : robot + direction (w, s, a, d) : Ex) rs - 남쪽 방향을 보고 있는 로봇
* 's' : start square center (칸의 가운데만 표시하면 됨. ex) x x x x s x x x x )
* 'e' : end square center (칸의 가운데만 표시하면 됨)




