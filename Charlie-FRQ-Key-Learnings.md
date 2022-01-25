**Unit 2**

``` java
public String insertSegment(String segment, int ind){
  int IndexOF = oldSeq.indexOf(segment);
  String newSeq = oldSeq.substring(0, IndexOF) + oldSeq.substring(IndexOF + segment.length());
  System.out.println(newSeq);
  return newSeq;  
  }
```

* In this FRQ, I learned about how to use indexes of previous strings to construct new strings
``` java
gradShow.display(); // part b
```
* I also learned how to call objects like with the above code
``` java
LightSequence gradShow = new LightSequence("0101 0101 0101");
```
* It also taught me how to construct new objects like this construction of the LightSequence object with the parameter "0101 0101 0101" being passed into it.

**Unit 3**
``` java
public class frq3{
  public String option1;

  public void attending(boolean rsvp){
    if(rsvp){
      System.out.println("attending");
    }
    else {
      System.out.println("not attending");
      System.exit(0);
    }
  }
  public void meal(int selection){
      if(selection == 1){
        option1 = "Thanks for attending. You will be served beef.";
      }
      else if(selection == 2){
        option1 = "Thanks for attending. You will be served chicken.";
      }
      else if(selection == 3){
        option1 = "Thanks for attending. You will be served pasta.";
      }
      else{
        option1 = "Thanks for attending. You will be served fish.";
      }
      System.out.println(option1);
    }
  }
```

* In these FRQs, I practiced implementing if/else statements and conditionals.
* I also practiced setting the variable option 1 to different strings based on the user's selection
``` java
else if(answer.equals("n")){
      rsvp = false;
      System.out.println("Sorry you can't attend.");
      }
```
* I also practiced using .equals as shown above with strings to check if the strings inputted are the same.


``` java
public static void drawSquare(int x, int y, int len) {
        if(x+len>10)
            len = 10-x;
        if(y+len>10)
            len = 10-y; 
        System.out.println("side length = " + len + ", area = " + len*len);
        drawLine(x, y, x+len, y);
        drawLine(x+len,y,x+len,y-len);
        drawLine(x+len, y-len, x, y-len);
        drawLine(x, y-len, x, y);
    }
```

* In the second FRQ, I practiced calling a methods inside a method to accomplish a particular task
* I used concatenation and math operations within the print statement to correctly display side length and area.
* I also practiced with conditionals to check if the square actually fit into the box

**Unit 4**

``` java
public class frq4_1{
  public static String longestStreak(String str){

    char previousChar = ' ';

    String largestStreak = "", currentStreak = "";

    for (int i = 0; i < str.length(); i++){

        if (str.charAt(i) != previousChar){

            currentStreak = "";

        }

        currentStreak += str.charAt(i);


        if (currentStreak.length() > largestStreak.length()){

            largestStreak = currentStreak;

        }

        previousChar = str.charAt(i);

        }

        return (largestStreak.charAt(0)+" "+largestStreak.length());
    } 
}
```
* In this FRQ, I learned how to use a for loop with specific conditions to write an algorithm 
* I used different if statements and variables to track the longest streak of letters and retain the longest streak while traversing down the String

``` java
public class frq4_2 {
    private int startingCoins; // starting number of coins

    private int maxRounds; // maximum number of rounds played



    public frq4_2(int s, int r)

    {

        startingCoins = s;

        maxRounds = r;

    }



    /** Returns the number of coins (1, 2, or 3) that player 1 will spend.

     */

    public int getPlayer1Move(int round){
        int result = 1;

        if (round % 3 == 0){
            result = 3;
        }
        else if (round % 2 == 0){
            result = 2;
        }
        return result;
    }



    /** Returns the number of coins (1, 2, or 3) that player 2 will spend, as described in part (a).

     */

    public int getPlayer2Move(int round){
        int result = 1;

        if (round % 3 == 0){
            result = 3;
        }
        else if (round % 2 == 0){
            result = 2;
        }
        return result;
    }



    /** Plays a simulated game between two players, as described in part (b).

     */

    public void playGame() {
        int Roundnumber = 1;
        int r = 1;
        int p1coins = startingCoins;
        int p2coins = startingCoins;
        while (Roundnumber <= maxRounds && p1coins >= 3 && p2coins >= 3){
            p1coins -= getPlayer1Move(r);
            p2coins -= getPlayer2Move(r);
            if(Math.abs(getPlayer1Move(r) - getPlayer2Move(r)) == 1){
                p2coins += 1;
            }
            else if(Math.abs(getPlayer1Move(r) - getPlayer2Move(r)) == 2){
                p1coins += 2;
            }

        }
        if (p1coins > p2coins){
            System.out.println("player 1 wins");
        }
        else if (p1coins < p2coins){
            System.out.println("player 2 wins");
        }
        else{
            System.out.println("tie game");
        }

    }
}
```
* In this FRQ, I learned how to use compound boolean expressions to ensure multiple criteria were met
* While loops were also used to check that if maxrounds are reached or if any player's coins fall below 3
* Conditionals in the loop were also used to update the player's coin values correctly

**Unit 5**
``` java
public class frq5_1 {
    private String hostName;

    private String address;



    public frq5_1(String n, String a)

    {

        hostName = n;

        address = a;

    }

    public String getHostName(){
        return hostName;
    }  //part 1a

    public String updateAddress(String newAddress) {  //part 1b
        String newaddress = newAddress;
        return newaddress;
    }
    public String whoInvited( String personInvited){
        String personInvited1 = personInvited;
        String greeting = "Dear " + personInvited1 + ", please attend my event at " + address + ". See you then, " + hostName;
        System.out.println(greeting);
        return greeting;
    }
}
```
* In this FRQ, I learnt about the anatomy of a class, including how to use instance variables and methods
* I created mutator methods to update the address, which would make a new address and return it.
* I also practiced writing accessor methods and using concatenation

``` java
import java.util.Random;

public class frq5_2 {


    private static Random random = new Random();

    private String prefix;

    private static int passwordsGenerated =0;

    private int length;

    public frq5_2(int length,String prefix) {

        this.prefix = prefix;

        this.length = length;

    }

    public frq5_2(int length) {

        this.prefix = "A";

        this.length = length;

    }

    public String pwGen(){

        String pwd= this.prefix+".";

        for(int i=1;i<=this.length;i++){

            pwd+=random.nextInt(10);

        }

        passwordsGenerated+=1;

        return pwd;

    }

    public int pwCount(){
      
        return passwordsGenerated;

    }

    public static void main(String[] args) {

        frq5_2 pw1 = new frq5_2(4,"chs");
        
        System.out.println(pw1.pwGen());

        System.out.println(pw1.pwCount());

        System.out.println(pw1.pwGen());

        System.out.println(pw1.pwCount());

        frq5_2 pw2 = new frq5_2(6);

        System.out.println(pw2.pwCount());

        System.out.println(pw2.pwGen());

        System.out.println(pw2.pwCount());

        System.out.println(pw1.pwCount());

    }

}
```
* In this FRQ, I again practiced loops, this time to generate different passwords
* I also learned how to use the Math.random() function with casting and multiplication to get a custom range of random numbers
* Finally, I learnt how to use a static variable to count how many times the class was instantiated, and therefore print the count of the passwords generated in main.

**Unit 6**
``` java
 public static void main(String[] args) {    
   String ing[] = {"ten","fading","post","card","thunder","hinge","trailing","batting"};    
   for (String i: ing){      
     if (i.endsWith("ing")){
      System.out.println(i);     
      }    
    }  
  }

```
* In this FRQ, I learned how to use an enhanced for loop to go through an array
* I also learned how to use the .endsWith function in a conditional to check for the end of the word

``` java
//  unit 6, question 2
// part a
public double computeBonusThreshold() {
  int total = itemsSold[0];
  int min = itemsSold[0];
  int max = itemsSold[0];
  for(int i = 1; i < itemsSold.length; i++) {
    total += itemsSold[i];
    if(itemsSold[i] < min) {
      min = itemsSold[i];
    }
    if(itemsSold[i] > max) {
      max = itemsSold[i];
    }
  }
  System.out.println((total - min - max) / (double) (itemsSold.length - 2));
  return (total - min - max) / (double) (itemsSold.length - 2);
}

// part b
public void computeWages(double fixedWage, double perItemWage) {
  double threshold = computeBonusThreshold();
  for(int i = 0; i < itemsSold.length; i++) {
    double baseWage = fixedWage + perItemWage * itemsSold[i];
    if(itemsSold[i] > threshold) {
      wages[i] = baseWage * 1.1;
    }
    else {
      wages[i] = baseWage;
    }
  }
}
```
* I also wrote a method to iterate through an array and print the contents
* I also used math operators to return a value from the method computeBonusThreshhold
* Used a loop to find the average items sold to return that value
* Used a for loop and conditionals to set the values in an array
