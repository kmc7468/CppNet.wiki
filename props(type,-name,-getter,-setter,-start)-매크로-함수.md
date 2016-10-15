수정 시간: 2016년 10월 15일 오후 5시 5분 (UTC+9)<br><br>
초기 값이 있는 일반적인 프로퍼티를 생성합니다.

## 구문
```
#define props(type, name, getter, setter, start) \
class{\
private:\
type value = start;\
public:\
operator type() const {\
getter\
;\
}\
type##& operator=(const type##&value){\
setter\
;return this->value;\
}\
} name;
```

## 설명
익명 프로퍼티 클래스를 만든 후 바로 인스턴스를 생성합니다. 또한 초기화 시 내부에 있는 value 변수에 초기 값을 설정합니다.

## 예제
- 예제1: 초기 값이 3.14인 double형 원주율 프로퍼티를 만듭니다.<br>
```
props(double, PI,
GET {
    return value;
}, SET {
    this->value = value;
}, 3.14)

int main()
{
    Console::WriteLine(PI);
    PI = 3.141592;
    Console::WriteLine(PI);

    return 0;
}
```

## 버전 정보
1.0.0 Alpha 버전부터 사용 가능