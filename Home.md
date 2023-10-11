## 시험용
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