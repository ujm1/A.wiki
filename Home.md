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

컨 D 한줄복사
컨 Y 한줄 삭제

Alt +Shift+↑/↓ – 줄 이동
Ctrl+위쪽 방향키 또는 Ctrl+아래쪽 방향키 - 스크롤

컨트롤 / 통쨰로주석
```
import java.util.Scanner;
public class Main {
    public static void main(String[] args) {
//        for (int i = 1; i < 10; i++) {
//            System.out.println(i+"단");
//            for (int j = 1; j < 10; j++) {
//                System.out.println(i+"*"+j+"="+i*j);
//
//            }
//            System.out.println("");
//        }

        System.out.println("출력할 단에 해당하는 숫자를 입력하세요.");
        Scanner scan=new Scanner(System.in);
        int scanNumber= scan.nextInt();
        System.out.println(scanNumber+"단의 구구단 결과는 ");
        for (int i = 0; i < 9; i++) {
            int result = scanNumber * (i+1);

            System.out.println(scanNumber+"*"+(i+1)+"="+result);

        }

        }
    }
```




강제개행 System.lineSeparator()


```
 public static int[] calculate(int number) {
        int[] result = new int[9];
        for (int i = 0; i < result.length; i++) {
            result[i] = number * (i + 1);
        }
        return result;
    }


    public static void print(int[] result) {
        for (int i = 0; i < result.length; i++) {
            System.out.println(result[i]);

        }
    }
```

```
Scanner scan = new Scanner(System.in);
        System.out.println("숫자 입력");
        int scanNumber = scan.nextInt();
        int[] result = calculate(scanNumber);
        print(result);
```

```
public class Playground {
    public static void main(String[] args) {
        Scanner scan = new Scanner(System.in);
        String s1, s2;
        s1 = scan.next();
        s2 = scan.next();
        int a = Integer.parseInt(s1);
        int b = Integer.parseInt(s2);
        System.out.println(a + "," + b);
        //System.out.println("두 수의 합은 " + (a + b) + "입니다");
        System.out.printf("%d와 %d의 합은 %d입니다",a,b, a+b);
        scan.close();
    }
}
```
---
역슬래시
---
```
   Scanner scan = new Scanner(System.in);
        String s1, s2;
        s1 = scan.next();
        int a = Integer.parseInt(s1);
        int[] month = {31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};
        System.out.printf("%d월은 \n%d일까지 있습니다", a, month[a-1]);
        scan.close();
```