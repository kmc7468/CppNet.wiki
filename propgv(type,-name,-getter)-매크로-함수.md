수정 시간: 2016년 10월 15일 오후 5시 8분 (UTC+9)<br><br>
value 변수가 내장되지 않은 읽기 전용 프로퍼티를 생성합니다.

## 구문
```
#define propgv(type, name, getter) \
class{\
public:\
operator type() const {\
getter\
;\
}\
} name;
```

## 설명
value 변수가 내장되지 않은 익명 클래스를 만들고 바로 인스턴스를 생성합니다. 1바이트의 메모리 낭비가 발생합니다. 또한 읽기만 가능합니다.

## 예제
- 예제 1: Circle 클래스 안에 double형 넓이 및 원주 프로퍼티를 만듭니다.<br>
```
class Circle final
{
    double r = 0.0;
public:
    Circle(double r)
    {
        this-> r = r;
    }

    propgv(double, Area,
    GET {
        return r * r * 3.14;
    })

    propgv(double, Circumference,
    GET {
        return r * 2 * 3.14;
    })    
};
```

## 버전 정보
1.0.0 Alpha 버전부터 사용 가능