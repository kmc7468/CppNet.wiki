수정 시간: 2016년 9월 22일 오후 10시 46분 (UTC+9)<br><br>
인스턴스의 복사를 위한 추상 함수를 제공합니다.<br>
**네임스페이스: [[System|System 네임스페이스]]**

## 상속 계층 구조
- **V** [[System.Object|Object 클래스 (System)]]
  - System.ICloneable

## 구문
```interface ICloneable : private virtual Object```

## 함수
**A** [[Clone(void)|ICloneable.Clone(void) 함수]]: 인스턴스를 복사하는 추상 함수입니다.

## 설명
CSClasses 에서 기본적으로 제공하는 클래스에서의 Clone 함수 구현은 그 클래스의 복사 생성자를 호출하도록 되어 있습니다. 속도가 중요하다면 Clone 함수 구현체보다는 복사 생성자를 직접 사용하십시오. 단, 복사 생성자가 구현되지 않은 클래스의 경우 얕은 복사가 발생하여 메모리 중복 참조 문제가 발생할 수도 있으니 주의하십시오.

## 버전 정보
1.0.0 Alpha 버전부터 사용 가능