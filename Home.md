## 기록용
가나다라마

* 일
* 이

>삼

> 사

```
public class Main {
    public static void main(String[] args) {
        // Press Alt+Enter with your caret at the highlighted text to see how
        // IntelliJ IDEA suggests fixing it.
        System.out.println("Hello and welcome!");

        // Press Shift+F10 or click the green arrow button in the gutter to run the code.
        for (int i = 1; i <= 5; i++) {

            // Press Shift+F9 to start debugging your code. We have set one breakpoint
            // for you, but you can always add more by pressing Ctrl+F8.
            System.out.println("i = " + i);
        }
    }
}
```

java: incompatible types: int cannot be converted to java.lang.String

(String 변수에 int형의 값을 넣으려고 하는 경우)

 

java: incompatible types: java.lang.String cannot be converted to int

(int형 변수에 String 값을 넣으려고 하는 경우)

 

등의 에러가 발생하는 경우 형변환이 필요합니다.
```
String strNum = "999";
int intNum;
float fltNum;
double douNum; 

intNum = Integer.valueOf(strNum);
fltNum = Float.valueOf(strNum);
douNum = Double.valueOf(strNum);
```

```
int intNum = 111;
float fltNum = 1.1f;
double douNum = 1.45;
String strNum = new String();

strNum = String.valueOf(intNum);
strNum = String.valueOf(fltNum);
strNum = String.valueOf(douNum);
```


.zshrc

.bashrc

윈도우 탐색기에서 C:\Users\woaks\Desktop\java1-master\Programming

라는 경로는 리눅스 우분투에서

/mnt/c/Users/woaks/Desktop/java1-master/Programming

로 변환해야 한다. (cd 등)


qcy 윈도우
(1) 장치 및 프린터 --> 블루투스 기기 선택 --> 속성 --> 서비스 탭 -->  핸즈 프리 및 전화 통신의 체크를 없앤 후 확인