**Unit 2**

In this FRQ, I learned

**Unit 3**
``` java
public Unit_3_1(boolean rsvp, int selection){
  this.rsvp = rsvp;
  this.selection = selection;
}

public void selection(){
if (selection == 1){
  System.out.println("beef");
  }
else if (selection == 2){
  System.out.println("chicken");
    }
else if (selection == 3){
      System.out.println("pasta");
      }
else {
  System.out.println("fish");
  }
}

public void message(){
if (rsvp == true){
option1 = "Thanks for attending. You will be served ";
if (selection == 1){
option1 = option1 + "beef.";
}
else if (selection == 2){
option1 = option1 + "chicken.";
}
else if (selection == 3){
option1 = option1 + "pasta.";
}
else {
option1 = option1 + "fish.";
}
}
else {
option1 = "Sorry you can't make it.";
}
}
```

* In these FRQs, I practiced implementing if/else if/else statements
* I also practiced concatenating different data types to form a message
* I also used the this keyword in a constructor to set the instance variables


``` java
public static void drawSquare(int x, int y, int len){
  if (x + len >10 && y -len < 0) {
    len = Math.min(10-x, y);
    }
  else if (x + len >10){
    len = 10-x; 
    }
    else if (y - len < 0) {
      len = y;
      }


drawLine(x, y, x+len, y);
drawLine(x, y, x, y-len);
drawLine(x, y-len, x+len, y-len);
drawLine(x+len, y-len, x+len, y);
int area = len * len;
System.out.println(String.format("Side length = %d, area = %d", len, area));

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
