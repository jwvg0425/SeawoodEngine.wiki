
생성할 윈도우를 초기화하는 역할을 하는 함수입니다. 지정한 인자를 바탕으로 윈도우 창을 만들어 화면에 띄웁니다.

##원형

```C++
bool init(TCHAR* title, int width, int height);
```

##인자 목록

####TCHAR* title

생성할 윈도우의 캡션에 들어갈 문자열입니다.

####int width

 생성할 윈도우의 너비입니다.

####int height

 생성할 윈도우의 높이입니다.

##리턴값

 윈도우를 생성하는데 성공했으면 true, 실패했으면 false를 반환합니다.