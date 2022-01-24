Unit 2

In this FRQ, I learned

Unit 3

* In these FRQs, I practiced implementing if/else if/else statements
* I also practiced concatenating different data types to form a message
* I also used the this keyword in a constructor to set the instance variables




* In the second FRQ, I practiced calling a method inside a method to accomplish a particular task
* I also used some string formatting to print a custom message
* I also had compound boolean expressions to deal with the different restrictions (the square had to fit inside the grid)

Unit 4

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



