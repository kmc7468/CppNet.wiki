수정 시간: 2016년 10월 15일 오후 5시 17분 (UTC+9)<br><br>
value 변수가 내장되지 않은 일반적인 프로퍼티를 생성합니다.

## 구문
```
#define propv(type, name, getter, setter) \
class{\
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
value 변수가 내장되지 않은 익명 클래스를 만들고 바로 인스턴스를 만듭니다. 1바이트의 메모리 낭비가 발생합니다.

## 버전 정보
1.0.0 Alpha 버전부터 사용 가능