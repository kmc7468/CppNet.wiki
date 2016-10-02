수정 시간: 2016년 10월 2일 오후 3시 8분 (UTC+9)<br><br>
분수 처리를 위한 클래스입니다.<br>
**네임스페이스: [[CppNet.KMC|CppNet.KMC 네임스페이스]]**

## 상속 계층 구조
- [[System.Object|Object 클래스 (System)]]
  - [[System.ICloneable|ICloneable 인터페이스 (System)]]
    - CppNet.KMC.Fraction

## 구문
```
template<typename integer>
class Fraction : public virtual Object, public ICloneable
```

## 함수
**C O** [[ToString(void)|Fraction.ToString(void) 함수]]: 인스턴스에 있는 정보를 문자열로 만듭니다. _[[System.Object|Object 클래스 (System)]]에서 상속됨_<br>
[[Clone(void)|Fraction.Clone(void) 함수]]: 인스턴스에 담긴 내용을 복사해 새 인스턴스를 만듭니다.<br>
**C** [[ToReal64(void)|Fraction.ToReal64(void) 함수]]: 분자를 분모로 나눕니다.<br>
**C W** [[ToReal(void)|Fraction.ToReal(void) 함수]]: 분자를 분모로 나눕니다.<br>
**S** [[Irreducible(const Fraction&lt;integer&gt;)|Fraction.Irreducible(const Fraction&lt;integer&gt;&) 함수]]: 분수를 약분하여 기약분수로 만듭니다.<br>
[[Irreducible(void)|Fraction.Irreducible(void) 함수]]: 현재 분수를 약분하여 기약분수로 만듭니다.<br>
**S** [[Reduce(const Fraction&lt;integer&gt;&, const Fraction&lt;integer&gt;&)|Reduce.Reduce(const Fraction&lt;integer&gt;&, const Fraction&lt;integer&gt&;) 함수]]: 두 분수의 가장 작은 공통 분모로 통분합니다.<br>
[[Reduce(const Fraction&lt;integer&gt;)|Fraction.Reduce(const Fraction&lt;integer&gt;) 함수]]: 현재 분수와 다른 분수의 가장 작은 공통 분모로 통분합니다.

## 연산자
[[대입(=)(const Fraction&lt;integer&gt;&)|Fraction.=(const Fraction&lt;integer&gt;&) 연산자]]: 현재 인스턴스에 다른 인스턴스의 값을 집어 넣습니다.<br>
[[대입(=)(Fraction&lt;integer&gt;&&)|Fraction.=(Fraction&lt;integer&gt;&&) 연산자]]: 현재 인스턴스에 다른 인스턴스의 값을 이동시킵니다.<br>
**C O** [[같음(==)(const Object&)|Fraction.==(const Object&) 연산자]]: 현재 인스턴스와 다른 인스턴스가 같은지 확인합니다. _[[System.Object|Object 클래스 (System)]]에서 상속됨_<br>
**C O** [[다름(!=)(const Object&)|Fraction.!=(const Object&) 연산자]]: 현재 인스턴스와 다른 인스턴스가 다른지 확인합니다. _[[System.Object|Object 클래스 (System)]]에서 상속됨_<br>
**C** [[덧셈(+)(const Fraction&lt;integer&gt;)|Fraction.+(const Fraction&lt;integer&gt;) 연산자]]: 현재 인스턴스와 다른 인스턴스에 저장된 값을 더한 뒤 새 인스턴스에 저장해 반환합니다.<br>
[[더하기(+=)(const Fraction&lt;integer&gt;)|Fraction.+=(const Fraction&lt;integer&gt;) 연산자]]: 현재 인스턴스에 다른 인스턴스에 저장된 값을 더한 뒤 현재 인스턴스를 반환합니다.<br>
[[증가(++)(void)|Fraction.++(void) 연산자]]: 현재 인스턴스에 1을 더한 뒤 현재 인스턴스를 반환합니다.<br>
[[증가(++(int)|Fraction.++(int) 연산자]]: 현재 인스턴스에 1을 더한 뒤 1을 더하기 전 인스턴스를 반환합니다.

## 생성자
[[Fraction(integer)|Fraction.Fraction(integer) 생성자]]: 새 인스턴스를 만든 뒤 분모는 1, 분자는 입력받은 값을 저장합니다.<br>
[[Fraction(integer, integer)|Fraction.Fraction(integer, integer) 생성자]]: 새 인스턴스를 만든 뒤 분모 및 분자에 입력받은 값을 각각 저장합니다.<br>
[[Fraction(const Decimal&)|Fraction.Fraction(const Decimal&) 생성자]]: 초 정밀 실수 클래스의 인스턴스에 저장된 값을 바탕으로 새 인스턴스를 만듭니다.<br>
[[Fraction(const String&)|Fraction.Fraction(const String&) 생성자]]: 분자와 분모가 기록된 문자열을 바탕으로 새 인스턴스를 만듭니다.<br>
[[Fraction(const Fraction&lt;integer&gt;&)|Fraction.Fraction(const Fraction&lt;integer&gt;&) 생성자]]: 다른 인스턴스에 저장된 값을 바탕으로 새 인스턴스를 만듭니다. 복사 생성자입니다.<br>
[[Fraction(Fraction&lt;integer&gt;&&)|Fraction.Fraction(Fraction&lt;integer&gt;&&) 생성자]]: 새 인스턴스를 만든 뒤 다른 인스턴스에 저장된 값을 현재 인스턴스로 이동시킵니다. 복사 생성자입니다.

## 버전 정보
1.0.0 Alpha 버전부터 사용 가능