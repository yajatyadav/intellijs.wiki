### Casting, for truncating or rounding or division

Java will always round down, or truncate, automatically, but it will always cast up. 

```
public class Main {
  public static void main(String[] args) {
    int a = 20;
    long b = a;     // automatic casting from int to long 20
    double c = b;   // automatic casting from long to double 20.0

    System.out.println(a);
    System.out.println(b);
    System.out.println(c);
  }
}
```
If we want to cast down, we must use the () operator. Casting down results in data loss due to rounding down. Below is a code segment that can truncate to whole numbers through the (int) operator.
```
public class Main  {  
  public static void main(String args[])  {  
    double d = 20.22;  
    int i = (int)d;  // narrowing casting from long to int data type
    System.out.println(d);  
    System.out.println(i);  // the decimal part is lost, output will now be 20
  }  
}
```
For applying it to division, all decimals will be rounded down or truncated, so 0.999 will rounded to 0. However, because Java always casts up, if we use at least one double (using 1.0, 2.0, instead of 1, 2) then Java will cast all values to doubles.

```
public class Main {
  public static void main(String[] args) {
    double a = 3/4;     // 
    double b = 3.0/4;   // casted to double, prints out 0.75
    double c = 3/4.0;   // casted to double, prints out 0.75
    double d = 3.0/4.0  // both use doubles, prints out 0.75

    System.out.println(a);
    System.out.println(b);
    System.out.println(c);
    System.out.println(d);
  }
}
```

For rounding up, the Math.ceil() function can be called to round up on any number.

```
public class Main {
  public static void main(String[] args) {
    int a = 142;
    System.out.println(a / 100);
    System.out.println(Math.ceil(a / 100));
    System.out.println(a / 100.0);
    System.out.println(Math.ceil(a / 100.0));
    System.out.println((int) Math.ceil(a / 100.0));
   }
}
```
