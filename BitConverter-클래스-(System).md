기본 데이터 형식 및 바이트 배열을 변환할 수 있는 함수들을 제공합니다.<br>
**네임스페이스: System**

## 상속 계층 구조
- [[System.Object|Object 클래스 (System)]]
  - System.BitConverter

## 구문
`class BitConverter final : public Object`

## 함수
**S** [[DoubleToInt64Bits(Double)|BitConverter.DoubleToInt64Bits(Double) 함수]]: 지정된 Double 값을 64비트 부호 있는 정수로 변환합니다.<br>
**S** [[GetBytes(Boolean)|BitConverter.GetBytes(Boolean) 함수]]: 지정된 Boolean 값을 바이트 배열로 만듭니다.<br>
**S** [[GetBytes(Char)|BitConverter.GetBytes(Char) 함수]]: 지정된 Char 값을 바이트 배열로 만듭니다.<br>
**S** [[GetBytes(Double)|BitConverter.GetBytes(Double) 함수]]: 지정된 Double 값을 바이트 배열로 만듭니다.<br>
**S** [[GetBytes(Int16)|BitConverter.GetBytes(Int16) 함수]]: 지정된 Int16 값을 바이트 배열로 만듭니다.<br>
**S** [[GetBytes(Int32)|BitConverter.GetBytes(Int32) 함수]]: 지정된 Int32 값을 바이트 배열로 만듭니다.<br>
**S** [[GetBytes(Int64)|BitConverter.GetBytes(Int64) 함수]]: 지정된 Int64 값을 바이트 배열로 만듭니다.<br>
**S** [[GetBytes(Single)|BitConverter.GetBytes(Single) 함수]]: 지정된 Single 값을 바이트 배열로 만듭니다.<br>
**S** [[GetBytes(UInt16)|BitConverter.GetBytes(UInt16) 함수]]: 지정된 UInt16 값을 바이트 배열로 만듭니다.<br>
**S** [[GetBytes(UInt32)|BitConverter.GetBytes(UInt32) 함수]]: 지정된 UInt32 값을 바이트 배열로 만듭니다.<br>
**S** [[GetBytes(UInt64)|BitConverter.GetBytes(UInt64) 함수]]: 지정된 UInt64 값을 바이트 배열로 만듭니다.<br>
**S** [[Int64BitsToDouble(Int64)|BitConverter.Int64BitsToDouble(Int64) 함수]]: 지정된 Int64 값을 64비트 부동 소수점 실수로 변환합니다.<br>
**S** [[ToBoolean(std::array<Byte, 1>)|BitConverter.ToBoolean(std::array<Byte, 1>) 함수]]: 바이트 배열을 Boolean 값으로 변환합니다.<br>
**S** [[ToChar(std::array<Byte, 2>)|BitConverter.ToChar(std::array<Byte, 2>) 함수]]: 바이트 배열을 Char 값으로 변환합니다.<br>
**S** [[ToDouble(std::array<Byte, 8>)|BitConverter.ToDouble(std::array<Byte, 8>) 함수]]: 바이트 배열을 Double 값으로 변환합니다.<br>
**S** [[ToInt16(std::array<Byte, 2>)|BitConverter.ToInt16(std::array<Byte, 2>) 함수]]: 바이트 배열을 Int16 값으로 변환합니다.<br>
**S** [[ToInt32(std::array<Byte, 4>)|BitConverter.ToInt32(std::array<Byte, 4>) 함수]]: 바이트 배열을 Int32 값으로 변환합니다.<br>
**S** [[ToInt64(std::array<Byte, 8>)|BitConverter.ToInt64(std::array<Byte, 8>) 함수]]: 바이트 배열을 Int64 값으로 변환합니다.<br>
**S** [[ToSingle(std::array<Byte, 4>)|BitConverter.ToSingle(std::array<Byte, 4>) 함수]]: 바이트 배열을 Single 값으로 변환합니다.<br>
**S** [[ToUInt16(std::array<Byte, 2>)|BitConverter.ToUInt16(std::array<Byte, 2>) 함수]]: 바이트 배열을 UInt16 값으로 변환합니다.<br>
**S** [[ToUInt32(std::array<Byte, 4>)|BitConverter.ToUInt32(std::array<Byte, 4>) 함수]]: 바이트 배열을 UInt32 값으로 변환합니다.<br>
**S** [[ToUInt64(std::array<Byte, 8>)|BitConverter.ToUInt64(std::array<Byte, 8>) 함수]]: 바이트 배열을 UInt64 값으로 변환합니다.

## 필드
**S** [[IsLittleEndian|BitConverter.IsLittleEndian 필드]]: 이 컴퓨터의 메모리 저장 방식이 BigEndian이면 false, LittleEndian이면 true입니다.

## 예제
- 예제1: 이 예제는 16비트 정수를 바이트 배열로 바꾸고 출력한 다음 다시 16비트 정수로 바꾸는 예제입니다.<br>
```
int main()
{
    Int16 i = 20000;

    std::array<Byte, 2> arr = BitConverter::GetBytes((Int16)i);
    // Char와 충돌하는 것을 막기 위해서입니다.

    for(int i = 0; i < 2; i++)
    {
        Console::WriteLine(arr[0]);
    }

    Int16 back = BitConverter::ToInt16(arr);

    Console::WriteLine((Int16)back);

    return 0;
}

// 실행결과
// 78
// 32
// 20000
```

## 버전 정보
1.0.0 버전부터 사용 가능