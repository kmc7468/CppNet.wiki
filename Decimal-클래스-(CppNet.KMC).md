수정 시간: 2016년 10월 3일 오후 11시 40분<br><br>
초 정밀 실수 클래스입니다.<br>
**네임스페이스: [[CppNet.KMC|CppNet.KMC 네임스페이스]]**

## 상속 계층 구조
- [[System.Object|Object 클래스 (System)]]
  - CppNet.KMC.Decimal

## 구문
```class Decimal final : public Object```

## 함수
**C** [[ToString(void)|Decimal.ToString(void) 함수]]: 저장된 데이터를 문자열로 만듭니다.<br>
**C** [[ToString(size_t)|Decimal.ToString(size_t) 함수]]: 저장된 데이터를 문자열로 만들되 실수 부분은 지정된 범위까지만 나타냅니다.<br>
**S** [[Parse(const String&)|Decimal.Parse(const String&) 함수]]: 문자열을 파싱하여 인스턴스를 만들어 반환합니다.<br>
**S** [[Parse(Int64)|Decimal.Parse(Int64) 함수]]: 8바이트 정수를 이용해 인스턴스를 만들어 반환합니다.<br>
**S** [[Parse(Int64, const String&)|Decimal.Parse(Int64, const String&)]]: 8바이트 정수와 문자열을 이용해 인스턴스를 만들어 반환합니다.<br>
**S** [[Parse(Double)|Decimal.Parse(Double) 함수]]: 8바이트 부동소수점을 이용해 인스턴스를 만들어 반환합니다.

## 연산자
**O** [[같음(==)(const Object&)|Decimal.==(const Object&) 연산자]]: 현재 인스턴스와 다른 Object 인스턴스가 같으면 true, 다르면 false를 반환합니다. _[[System.Object|Object 클래스 (System)]]에서 상속됨_<br>
**O** [[다름(!=)(const Object&)|Decimal.!=(const Object&) 연산자]]: 같음 연산자와 정 반대의 값을 반환합니다. _[[System.Object|Object 클래스 (System)]]에서 상속됨_<br>
[[큼(&gt;)(const Decimal&)|Decimal.&gt;(const Decimal&) 연산자]]: 현재 인스턴스와 다른 인스턴스의 값을 비교해서 현재 인스턴스가 더 크면 true를 반환합니다.<br>
[[큼(&gt;)(Decimal&&)|Decimal.&gt;(Decimal&&) 연산자]]: 현재 인스턴스와 다른 인스턴스의 값을 비교해서 현재 인스턴스가 더 크면 true를 반환합니다.<br>
[[크거나 같음(&gt;=)(const Decimal&)|Decimal.&gt;=(const Decimal&) 연산자]]: 현재 인스턴스와 다른 인스턴스의 값을 비교해서 현재 인스턴스가 더 크거나 같으면 true를 반환합니다.<br>
[[크거나 같음(&gt;=)(Decimal&&)|Decimal.&gt;=(Decimal&&) 연산자]]: 현재 인스턴스와 다른 인스턴스의 값을 비교해서 현재 인스턴스가 더 크거나 같으면 true를 반환합니다.<br>
[[작음(&lt;)(const Decimal&)|Decimal.&lt;(const Decimal&) 연산자]]: 현재 인스턴스와 다른 인스턴스의 값을 비교해서 현재 인스턴스가 더 작으면 true를 반환합니다.<br>
[[작음(&lt;)(Decimal&&)|Decimal.&lt;(Decimal&&) 연산자]]: 현재 인스턴스와 다른 인스턴스의 값을 비교해서 현재 인스턴스가 더 작으면 true를 반환합니다.<br>
[[작거나 같음(&lt;=)(const Decimal&)|Decimal.&lt;=(const Decimal&) 연산자]]: 현재 인스턴스와 다른 인스턴스의 값을 비교해서 현재 인스턴스가 더 작거나 같으면 true를 반환합니다.<br>
[[작거나 같음(&lt;=)(Decimal&&)|Decimal.&lt;=(Decimal&&) 연산자]]: 현재 인스턴스와 다른 인스턴스의 값을 비교해서 현재 인스턴스가 더 작거나 같으면 true를 반환합니다.<br>
[[대입(=)(const Decimal&)|Decimal.=(const Decimal&) 연산자]]: 다른 인스턴스의 데이터를 이 인스턴스로 복사합니다.<br>
[[대입(=)(Decimal&&)|Decimal.=(Decimal&&) 연산자]]: 다른 인스턴스의 데이터를 이 인스턴스로 복사합니다.<br>
**C M** [[덧셈(+)(const Decimal&)|Decimal.+(const Decimal&) 연산자]]: 현재 인스턴스의 값에서 다른 인스턴스의 값을 더한 후 결과가 담긴 인스턴스를 반환합니다.<br>
**C M** [[덧셈(+)(Decimal&&)|Decimal.+(Decimal&&) 연산자]]: 현재 인스턴스의 값에서 다른 인스턴스의 값을 더한 후 결과가 담긴 인스턴스를 반환합니다.<br>
**M** [[더하기(+=)(const Decimal&)|Decimal.+=(const Decimal&) 연산자]]: 두 실수 클래스를 더한 뒤 현재 인스턴스에 더한 결과를 저장합니다.<br>
**M** [[더하기(+=)(Decimal&&)|Decimal.+=(Decimal&&) 연산자]]: 두 실수 클래스를 더한 뒤 현재 인스턴스에 더한 결과를 저장합니다.<br>
**M** [[증가(++)(void)|Decimal.++(void) 연산자]]: 현재 인스턴스에 1을 더하고 현재 인스턴스를 반환합니다.<br>
**M** [[증가(++)(int)|Decimal.++(int) 연산자]]: 현재 인스턴스를 복사한 뒤 현재 인스턴스에 1을 더하고 복사한 인스턴스를 반환합니다.<br>
**C M** [[뺄셈(-)(const Decimal&)|Decimal.-(const Decimal&) 연산자]]: 현재 인스턴스의 값에서 다른 인스턴스의 값을 뺀 후 결과가 담긴 인스턴스를 반환합니다.

## 필드
**S** [[PI|Decimal.PI 필드]]: 원주율을 소수점 아래 20번째 자리까지 나타냅니다.<br>
**S** [[E|Decimal.E 필드]]: 자연 상수를 소수점 아래 20번째 자리까지 나타냅니다.<br>
**S** [[Zero|Decimal.Zero 필드]]: 0입니다.<br>
**S** [[One|Decimal.One 필드]]: 1입니다.<br>
**S** [[Two|Decimal.Two 필드]]: 2입니다.<br>
**S** [[Three|Decimal.Three 필드]]: 3입니다.<br>
**S** [[Four|Decimal.Four 필드]]: 4입니다.<br>
**S** [[Five|Decimal.Five 필드]]: 5입니다.<br>
**S** [[Six|Decimal.Six 필드]]: 6입니다.<br>
**S** [[Seven|Decimal.Seven 필드]]: 7입니다.<br>
**S** [[Eight|Decimal.Eight 필드]]: 8입니다.<br>
**S** [[Nine|Decimal.Nine 필드]]: 9입니다.<br>
**S** [[Ten|Decimal.Ten 필드]]: 10입니다.

## 생성자
[[Decimal(void)|Decimal.Decimal(void) 생성자]]: 값이 0.0인 새 인스턴스를 만듭니다.<br>
[[Decimal(const String&)|Decimal.Decimal(const String&) 생성자]]: 문자열을 바탕으로 새 인스턴스를 만듭니다.<br>
[[Decimal(Int64)|Decimal.Decimal(Int64) 생성자]]: 8바이트 정수를 바탕으로 새 인스턴스를 만듭니다.<br>
[[Decimal(Int64, const String&)|Decimal.Decimal(Int64, const String&) 생성자]]: 8바이트 정수와 문자열을 바탕으로 새 인스턴스를 만듭니다.<br>
[[Decimal(Double)|Decimal.Decimal(Double) 생성자]]: 8바이트 부동소수점을 바탕으로 새 인스턴스를 만듭니다.<br>
[[Decimal(Decimal&&)|Decimal.Decimal(Decimal&&) 생성자]]: 다른 인스턴스를 바탕으로 새 인스턴스를 만듭니다. 복사 생성자입니다.<br>
[[Decimal(const Decimal&)|Decimal.Decimal(const Decimal&) 생성자]]: 다른 인스턴스를 바탕으로 새 인스턴스를 만듭니다. 복사 생성자입니다.

## 설명
이 클래스는 10진수를 기반으로 하는 초 정밀 실수 클래스입니다. static(kmc7468)의 [Decimal](https://github.com/kmc7468/Decimal) 프로젝트를 옮겨오면서 개선한것 입니다. 속도 및 최적화는 보장할 수 없으나 정확성은 보장됩니다.

### 사용시 경고
연산자를 호출할때 현재 인스턴스가 할당 받은 메모리의 약 2배-3배 정도가 추가로 필요합니다. 연산이 완료되면 메모리는 자동으로 해제됩니다.

## 버전 정보
1.0.0 Alpha 버전부터 사용 가능