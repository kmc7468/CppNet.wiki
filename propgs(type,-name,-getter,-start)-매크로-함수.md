수정 시간: 2016년 10월 15일 오후 5시 17분 (UTC+9)<br><br>
초기 값이 있는 읽기 전용 프로퍼티를 생성합니다.

## 구문
```
#define propgs(type, name, getter, start) \
class{\
private:\
type value = start;\
public:\
operator type() const {\
getter\
;\
}\
} name;
```

## 설명
익명 클래스를 만들고 바로 인스턴스를 만듭니다. 초기화 시 초기 값을 value 변수에 대입합니다.

## 버전 정보
1.0.0 Alpha 버전부터 사용 가능