수정 시간: 2016년 9월 24일 오후 6시 22분 (UTC+9)<br><br>
8바이트 정수형 2개로 이루어진 16바이트 초정밀 소수 클래스입니다.<br>
**네임스페이스: [[CSClasses.KMC|CSClasses.KMC 네임스페이스]]**

## 구문
```class Decimal64 final```

## 함수
[[ToString(void)|Decimal64.ToString(void) 함수]]: 이 클래스에 저장된 정수부와 소수부를 문자열로 만들어 합칩니다.<br>
[[ToString(size_t)|Decimal64.ToString(size_t) 함수]]: 이 클래스에 저장된 정수부와 소수부를 문자열로 만들되, 소수부는 지정된 범위까지만 나타냅니다.<br>
[[ToReal64(void)|Decimal64.ToReal64(void) 함수]]: 이 클래스에 저장된 정수부와 소수부를 8바이트 부동소수점으로 바꿉니다.<br>
[[ToReal64(size_t)|Decimal64.ToReal64(size_t) 함수]]: 이 클래스에 저장된 정수부와 소수부를 8바이트 부동소수점으로 바꾸되, 소수부는 지정된 범위까지만 바꿉니다.<br>
[[ToInt64(void)|Decimal64.ToInt64(void) 함수]]: 이 클래스에 저장된 정수부를 반환합니다.

## 필드
**S** [[MaxValue|Decimal64.MaxValue 필드]]: 이 클래스가 처리할 수 있는 가장 큰 수입니다.<br>
**S** [[MinValue|Decimal64.MinValue 필드]]: 이 클래스가 처리할 수 있는 가장 작은 수입니다.

## 연산자
[[덧셈(+)(const Decimal64&)|Decimal64.+(const Decimal64&) 연산자]]: 이 클래스에 저장된 정보와 인자로 넘어온 클래스에 저장된 정보를 더해 반환합니다.<br>
[[덧셈(+)(Decimal64&&)|Decimal64.+(Decimal64&&) 연산자]]: 이 클래스에 저장된 정보와 인자로 넘어온 클래스에 저장된 정보를 더해 반환합니다.<br>
[[더하기(+=)(const Decimal64&)|Decimal64.+=(const Decimal64&) 연산자]]: 이 클래스에 저장된 정보에 인자로 넘어온 클래스에 저장된 정보를 더한 뒤 이 클래스를 반환합니다.<br>
[[더하기(+=)(Decimal64&&)|Decimal64.+=(Decimal64&&) 연산자]]: 이 클래스에 저장된 정보에 인자로 넘어온 클래스에 저장된 정보를 더한 뒤 이 클래스를 반환합니다.<br>
[[전위 증가(++)|Decimal64.++(void) 연산자]]: 이 클래스의 정수부에 1을 더한뒤 반환합니다.<br>
[[후위 증가(++)|Decimal64.++(int) 연산자]]: 이 클래스의 정수부에 1을 더하기 전 상태를 복사한 뒤 1을 더하고 복사한 값을 반환합니다.<br>
[[뺄셈(-)(const Decimal64&)|Decimal64.-(const Decimal64&) 연산자]]: 이 클래스에 저장된 정보와 인자로 넘어온 클래스에 저장된 정보를 빼 반환합니다.<br>
[[뺄셈(-)(Decimal64&&)|Decimal64.-(Decimal64&&) 연산자]]: 이 클래스에 저장된 정보와 인자로 넘어온 클래스에 저장된 정보를 빼 반환합니다.<br>
[[빼기(-=)(const Decimal64&)|Decimal64.-=(const Decimal64&) 연산자]]: 이 클래스에 저장된 정보에 인자로 넘어온 클래스에 저장된 정보를 뺀 뒤 이 클래스를 반환합니다.<br>
[[빼기(-=)(Decimal64&&)|Decimal64.-=(Decimal64&&) 연산자]]: 이 클래스에 저장된 정보에 인자로 넘어온 클래스에 저장된 정보를 뺀 뒤 이 클래스를 반환합니다.<br>
[[전위 감소(--)|Decimal64.--(void) 연산자]]: 이 클래스의 정수부에 1을 뺀뒤 반환합니다.<br>
[[후위 감소(--)|Decimal64.--(int) 연산자]]: 이 클래스의 정수부에 1을 빼기 전 상태를 복사한 뒤 1을 빼고 복사한 값을 반환합니다.

## 생성자
[[Decimal64(void)|Decimal64.Decimal64(void) 생성자)]]: 일반적인 인스턴스를 만듭니다.<br>
[[Decimal64(const String&)|Decimal64.Decimal64(const String&) 생성자]]: 문자열을 파싱하여 인스턴스를 만듭니다.<br>
[[Decimal64(Int64)|Decimal64.Decimal64(Int64) 생성자]]: 정수부에 인자 값을 넣어 인스턴스를 만듭니다.<br>
[[Decimal64(Double)|Decimal64.Decimal64(Real) 생성자]]: 8바이트 부동소수점의 값을 파싱하여 인스턴스를 만듭니다.<br>
[[Decimal64(Int64, const String&)|Decimal64.Decimal64(Int64, const String&) 생성자]]: 인자의 값을 정수부와 소수부에 각각 넣습니다.<br>
[[Decimal64(Decimal64&&)|Decimal64.Decimal64(Decimal64&&) 생성자]]: 인스턴스의 값을 복사하여 새 인스턴스를 만듭니다.<br>
[[Decimal64(const Decimal64&)|Decimal64.Decimal64(const Decimal64&) 생성자]]: 인스턴스의 값을 복사하여 새 인스턴스를 만듭니다.

## 설명
8바이트 부호 있는 정수 2개를 기반으로 하는 16바이트 초정밀 소수 클래스로, static(kmc7468)의 [Decimal](https://github.com/kmc7468/Decimal) 프로젝트를 기반으로 하여 매우 많은 개선을 시킨 안정적이며 빠르고 정확도 높은 소수 클래스입니다.

## 버전 정보
1.0.0 버전부터 사용 가능