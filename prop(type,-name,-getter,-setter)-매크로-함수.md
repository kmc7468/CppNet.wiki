수정 시간: 2016년 10월 15일 오후 5시 (UTC+9)<br><br>
일반적인 프로퍼티를 생성합니다.

## 구문
```
#define prop(type, name, getter, setter) \
class{\
private:\
type value;\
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
익명 프로퍼티 클래스를 만든 후 바로 인스턴스를 생성합니다.

## 예제
- 예제1: TestA라는 이름의 int형 프로퍼티를 A클래스 안에 만듭니다.<br>
```
class A
{
public:
    prop(int, TestA,
    GET {
        return value;
    }, SET {
        this->value = value;
    })
}

int main() 
{
    A a;
    Console::WriteLine(a.TestA);
    a.TestA = 10;
    Console::WriteLine(a.TestA);

    return 0;
}
```

## 버전 정보
1.0.0 Alpha 버전부터 사용 가능