수정 시간: 2016년 10월 26일 오후 8시 28분 (UTC+9)<br><br>
바이트 배열을 2진수 문자열로 바꿉니다.<br>
**네임스페이스: [[CppNet.System|CppNet.System 네임스페이스]]**

## 구문
```
public:
    template<size_t size>
    String BytesToBinString(std::array<Byte, size> arr);
```
### 반환 값
**Type:** [[System.String|String 별칭 (System)]]

### 인자
_arr_<br>
2진수 문자열로 바꿀 바이트 배열입니다.

## 설명
인자로 바이트 배열을 넘기면 2진수 문자열이 반환됩니다. template는 특별히 설정해 주지 않아도 인자의 값을 바탕으로 유추하여 처리합니다.

## 예제
- 예제1: 이 예제는 사용자로부터 숫자를 입력받아 2진수로 변환하여 출력하는 예제입니다.<br>
```
int main()
{
    int i;
    i = std::stoi(Console::ReadLine());

    var arr = BitConverter::GetBytes(i);
    var binary = BitConverter::BytesToBinString(arr);

    Console::WriteLine(binary);

    return 0;
}
```

## 버전 정보
1.0.0 Alpha 버전부터 사용 가능