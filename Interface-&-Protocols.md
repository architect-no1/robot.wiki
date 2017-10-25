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
* { "command" : "E", "param" : "0.5" } : 반칸 앞으로 전진
* { "command" : "T", "param" : "0.5" } : 제자리에서 오른쪽으로 90도 회전

## Status Protocol
> { "status" : [ { "sensor" : "SENSOR_NAME", "param" : "PARAM" }, ... ] }

**Example**
* { "sensor" : "distance", "param" : "0.5" } : distance sensor의 값이 0.5임을 의미

## Map Data Protocol

