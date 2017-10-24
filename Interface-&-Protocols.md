## Command Protocol
> { "command" : "COMMAND", "param" : "PARAM" }

**{command}**
* E : Go Forward
* D : Go Backward
* A : Go Left
* D : Go Right
* T : Turn (제자리에서)

**{parameter}**
* Distance : 0~1.0 (1칸은 교차점부터 다음 교차점까지의 거리)
* Angle : -1.0~1.0 (1은 1 Radian을 의미함 = 180도)

**Example**
* { "command" : "E", "param" : "0.5" } : 반칸 앞으로 전진
* { "command" : "T", "param" : "0.5" } : 제자리에서 오른쪽으로 90도 회전

## Status Protocol
> { "sensor" : "SENSOR_NAME", "param" : "PARAM" }

**Example**
* { "sensor" : "distance", "param" : "0.5" } : distance sensor의 값이 0.5임을 의미

## Map Data Protocol

