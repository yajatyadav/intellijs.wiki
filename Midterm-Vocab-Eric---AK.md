## Casting, for truncating or rounding or division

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

## Wrapper Classes
The purpose of wrapper classes it to be able to use primitive data like ints and doubles as functions for autoboxing. It is useful in arraylists that do not accept primitive data types and only take objects.
```
import java.util.ArrayList;
class Autoboxing
{
    public static void main(String[] args)
    {
        char ch = 'a';
  
        // Autoboxing- primitive to Character object conversion
        Character a = ch;
  
        ArrayList<Integer> arrayList = new ArrayList<Integer>();
  
        // Autoboxing because ArrayList stores only objects
        arrayList.add(25);
  
        // printing the values from object
        System.out.println(arrayList.get(0)); // prints out 25
    }
}
```

## Concatenation, rules on mixed type Concatenation
Concatenation is the act of joining two strings together. The + operator is used.
String literals must be enclosed in quotes, variables must not.

Example of mixed string literals and variables from PBL:
```
    else {
    PasswordGenerator pwd = new PasswordGenerator
    (digit_response);
    System.out.println("Generated password: " + pwd.pwGen() + ", total passwords generated: " + pwd.pwCount());
    }
```

## Math random
Math random generates a random double. Example below:

```
class Main {
    public static void main(String[] args) {
    double number = Math.random();
    System.out.println("Random number: " + number);
    }
}
```
Coin game FRQ Example:
```
class Player1 {
    public int getPlayer1Move() {
    return (int)(Math.random() * 3) + 1;
    }
    if(Math.abs(player1spent - player2spent) == 2) {
    player1coins = player1coins + 2;
    }
    else {
    player2coins++;
    }
}
```

## Compound Boolean Expressions
Compound boolean expressions can be combined very well with if statements to check if conditions are true and produce a result. The most common operators are &&, either ||, or not !.

PBL example
```
public class Recommendation
{
   public static void main(String[] args)
   {
     boolean GPAminreq = true;
     boolean SATminreq = true;
     if (GPAreq && SATreq)
     {
     System.out.println("You should apply.");
     }
     if (GPAreq || SATreq)
     {
     System.out.println("You can apply, but chances are low");
     }
     else
     {
     System.out.println("You should not apply.");
     }
   }
}
```
## Truth Tables
Truth Tables use boolean logic to use all the combinations of different scenarios being true to determine an outcome.

![](https://study.com/cimages/multimages/16/truth-tables.png)

FRQ Example
```
public int getPlayer2Move(int round)

{
   int result = 0;
  
   //If round is divided by 3
   if(round%3 == 0) {
       result= 3;
   }
   //if round is not divided by 3 and is divided by 2
   else if(round%3 != 0 && round%2 == 0) {
       result = 2;
   }
   //if round is not divided by 3 or 2
   else {
       result = 1;
   }
  
   return result;

}
```

## De Morgan's Law







