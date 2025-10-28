# コマンドライン引数について

```java
public class Main {
public static void main(String[] args) {
  System.out.println(args[0]);
}
}
```

Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 0 out of bounds for length 0
        at Main.main(Main.java:3)

Exception(例外)が発生する
