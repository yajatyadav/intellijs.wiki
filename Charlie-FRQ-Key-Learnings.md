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
* Concatenation was also used with different data types to form a message to send to the user.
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

* In the second FRQ, I practiced calling a method inside a method to accomplish a particular task
* I also used some string formatting to print a custom message
* I also had compound boolean expressions to deal with the different restrictions (the square had to fit inside the grid)

**Unit 4**

``` java
public static void longestStreak(String str){

    String previous = str.substring(0,1);
    String longest = "";
    String current = "";


    for (int x = 0; x < str.length(); x++){

      if (!str.substring(x,x+1).equals(previous)){
        current = "";
      }

      current += str.substring(x,x+1);

        
      if (current.length() > longest.length() ){
        longest = current;
        }


    previous = str.substring(x,x+1);

       

    }

    System.out.println(longest.substring(0,1) + " " + longest.length());

}
```
* In this FRQ, I learned how to use a for loop with specific conditions to write an algorithm 
* I used different if statements as well as variables to track the longest streak of letters while traversing down the String

``` java
public int getPlayer2Move(int round){
int result = 0;

if (round%3 == 0){result = 3;}
if (round%3 != 0 && round%2 == 0) {result = 2;}
if (round%3 != 0 && round%2 != 0) {result = 1;}

return result;

}

while (round <= maxRounds){
if(player1coins < 3 || player2coins <3){break;}


int player1spent = getPlayer1Move();
player1coins -= player1spent;

int player2spent = getPlayer2Move(round);
player2coins -= player2spent;


if(player1spent == player2spent){player2coins++;}
else if (Math.abs(player1spent - player2spent) == 1){player2coins++;}
else{player1coins = player1coins+2;}

round++;
}
```
* In this FRQ, I learned how to use compound boolean expressions to ensure multiple criteria were met
* I also practiced writing a while loop that goes until maxrounds are reached or if any player's coins fall below 3
* I also used conditionals in the loop to update the player's coin values correctly

**Unit 5**
``` java
public class Invitation{
  private String hostName;
  private String address;
  
public Invitation(String n, String a){
    hostName = n;
    address = a;
    }
// part a
public String getName(){
  return hostName;
}

// part b
public void updateaddress(String s){
address = s;

}

// part c
public String invite(String person){
return "Dear " + person + ", please attend my event at " + address + ". See you then, " + hostName + ".";

}

// part d
public Invitation(String a){
  hostName = "Host";
  address = a;
}

}

```
* In this FRQ, I learnt about the anatomy of a class, including instance variables and methods
* I created overloaded constructors requiring different number of parameters
* I also practiced writing accessor methods, mutator methods, as well as concatenation

``` java
private int suffix_length;
  private String prefix = "A.";
  private static int counter;

    public String pwGen(){
      for (int i = 1; i<=suffix_length; i++){
        prefix += Integer.toString((int) (Math.random()*10));
      }
      counter+=1;
      return prefix;

    }

    public int pwCount(){
      return counter;

    }
```
* In this FRQ, I again practiced using overloaded constructors to generate passwords based on the parameters the user provided
* I practiced using a for loop to generate different passwords
* I also learned how to use the Math.random() function with casting and multiplication to get a custom range of random numbers
* Finally, I learnt how to use a static variable to count how many times the class was instantiated
