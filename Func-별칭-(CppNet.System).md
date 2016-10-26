수정 시간: 2016년 10월 26일 오후 8시 32분 (UTC+9)<br><br>
std::function 의 별칭입니다.<br>
**네임스페이스: [[CppNet.System|CppNet.System 네임스페이스]]**

## 구문
```
template<typename TResult, typename... Args>
using Func = std::function<TResult(Args...)>;
```

## 설명
`std::function`의 별칭으로, 람다 함수나 함수 포인터 등을 저장할 때 사용합니다.

## 버전 정보
1.0.0 Alpha 버전부터 사용 가능