수정 시간: 2016년 10월 15일 오후 5시 16분 (UTC+9)<br><br>
읽기 전용인 프로퍼티를 생성합니다.

## 구문
```
#define propg(type, name, getter) \
class{\
private:\
type value;\
public:\
operator type() const {\
getter\
;\
}\
} name;
```

## 설명
익명 클래스를 만들고 바로 인스턴스를 생성합니다. 읽기만 가능합니다.

## 버전 정보
1.0.0 Alpha 버전부터 사용 가능