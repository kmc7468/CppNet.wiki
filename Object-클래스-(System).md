수정 시간: 2016년 9월 20일 오후 4시 40분 (UTC+9)<br><br>
CSClasses가 직접 만든 모든 인터페이스와 클래스, 구조체의 부모 클래스입니다.<br>
**네임스페이스: [[System|System 네임스페이스]]**

## 상속 계층 구조
- System.Object

## 구문
`class Object`

## 함수
**S** [[Equals(Object, Object)|Object.Equals(Object, Object) 함수]]: 두 Object 인스턴스를 비교합니다.<br>
**S** [[ReferenceEquals(Object, Object)|Object.ReferenceEquals(Object, Object) 함수]]: 두 Object 인스턴스의 주소를 비교합니다.<br>
**V** [[Equals(Object)|Object.Equals(Object) 함수]]: 현재 Object 인스턴스와 다른 Object 인스턴스를 비교합니다.<br>
**V** **C** [[ToString(void)|Object.ToString(void) 함수]]: 현재 Object 인스턴스를 문자열로 나타냅니다.

## 연산자
**V** [[같음(==)|Object.== 연산자]]: 두 Object 인스턴스가 같으면 true, 다르면 false를 반환합니다.<br>
**V** [[다름(!=)|Object.!= 연산자]]: 두 Object 인스턴스가 같으면 false, 다르면 true를 반환합니다.<br>

## 생성자
[[Object()|Object.Object() 생성자]]: 일반적인 Object 인스턴스를 만듭니다.<br>
[[Object(const Object&)|Object.Object(const Object&) 생성자]]: 기존 Object 인스턴스를 복사합니다. 얕은 복사임으로 메모리 중복 참조가 발생할 수 있습니다.<br>

## 소멸자
**V** [[~Object()|Object.~Object() 소멸자]]: 이 Object 인스턴스가 소멸되기 전 호출됩니다. 별도의 추가적인 작업을 하지 않습니다.

## 버전 정보
1.0.0 버전부터 사용 가능