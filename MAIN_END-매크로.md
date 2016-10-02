수정 시간: 2016년 10월 2일 오후 5시 10분 (UTC+9)<br><br>
system("pause"); return 0;으로 치환합니다.

## 구문
```#define MAIN_END system("pause");return 0;```

## 설명
프로그램이 할 일을 모두 수행한 뒤 바로 종료되지 않고 대기하도록 합니다. main 함수의 가장 아래에 사용하면 됩니다.

## 예제
- 예제1: 사용자가 입력한 숫자를 출력한 뒤 대기하는 예제입니다.<br>
```
int main()
{
    int i;
    i = std::stoi(Console::ReadLine());

    Console::WriteLine(i);

    MAIN_END
}
```

## 버전 정보
1.0.0 Alpha 버전부터 사용 가능