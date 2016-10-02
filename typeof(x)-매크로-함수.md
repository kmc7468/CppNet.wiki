수정 시간: 2016년 10월 2일 오후 5시 3분 (UTC+9)<br><br>
typeid 키워드를 내부적으로 호출합니다. RTTI가 켜져 있어야 합니다.

## 구문
```#define typeof(x) typeid(x)```

## 설명
닷넷 프레임워크에서 typeof 키워드는 그 인스턴스 또는 타입을 System.Type으로 만들어 반환합니다. CppNet에서의 typeof 매크로 함수는 닷넷 프레임워크에서의 typeof 키워드와 비슷하게 작동합니다. typeid 키워드를 내부적으로 호출하며 typeid 키워드는 닷넷 프레임워크의 System.Type과 유사한 `std::type_info` 객체를 반환합니다. RTTI가 켜져 있어야 사용 가능합니다.

## 버전 정보
1.0.0 Alpha 버전부터 사용 가능