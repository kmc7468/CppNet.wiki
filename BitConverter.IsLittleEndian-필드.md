수정 시간: 2016년 10월 26일 오후 8시 29분 (UTC+9)<br><br>
이 컴퓨터의 메모리 저장 방식이 BigEndian이면 false, LittleEndian이면 true입니다.<br>
**네임스페이스: [[CppNet.System|CppNet.System 네임스페이스]]**

## 구문
```
public:
    static const Boolean IsLittleEndian
```
### 필드 값
**Type:** [[CppNet.System.Boolean|Boolean 별칭 (CppNet.System)]]

## 설명
컴퓨터 및 운영체제 환경마다 메모리에 데이터를 저장하는 방법이 다릅니다. 많이 쓰이는 방법으로 BigEndian 과 LittleEndian이 있는데 BigEndian 이면 false, LittleEndian 이면 true입니다.<br>
LittleEndian은 최상위 비트가 최상위 메모리에 있으며 BigEndian은 최상위 비트가 최하위 메모리에 있습니다.<br>

### 0x123456의 BigEndian 및 LittleEndian의 처리 방식
2비트씩 나누어 처리한다고 가정했을 경우입니다.<br>
**Little Endian:** 56 34 12<br>
**Big Endian:** 12 34 56

## 버전 정보
1.0.0 Alpha 버전부터 사용 가능