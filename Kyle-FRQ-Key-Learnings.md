## **Unit 2**

This FRQ involved creating a Light Sequence object and then performing various changes such as inserting segments, removing segments, and replacing the value of the string.

```java
  public String insertSegment(String segment, int ind){
    sequence = sequence.substring(0, ind) + segment + sequence.substring(ind, sequence.length()); 
    return sequence;
  }

  public String remover(String oldseq, String segment){
    this.oldSeq = oldseq;
    this.segment = segment;
    int start = oldSeq.indexOf(segment);
    String newSeq = oldSeq.substring(0,start) + oldSeq.substring (start+segment.length());
    return newSeq;
  }

  public void changeSequence(String seq){ 
    sequence = seq;
  }
```

Though not the main focus, I also got practice with creating classes like with the constructor below, taking in a user input from earlier.

```java
      Scanner sc8 = new Scanner(System.in);
      System.out.println("Enter a light sequence (0s/1s)");
      String user_sequence = sc8.nextLine();
      LightSequence ls = new LightSequence(user_sequence);

  public LightSequence(String seq){ 
    sequence = seq;
  }
```

Finally, I was able to execute code with a menu to take in user input -

![](https://cdn.discordapp.com/attachments/933718247239483392/936287258884046888/unknown.png)


## **Unit 3**

The first question in this FRQ involved taking in information about an event including if the user would rsvp and what their food selection would be

```java
boolean rsvp;
  int selection;
  String option1;
  String option2;

  public event(boolean rsvp, int selection){
    this.rsvp = rsvp;
    this.selection = selection;
  }


  public void attending(){
    if(rsvp == true){
      System.out.println("attending");
    }else{
      System.out.println("not attending");
    }
  }

  public void selection(){
    if(selection == 1){
      System.out.println("beef");
    }else if(selection == 2){
      System.out.println("chicken");
    }else if(selection == 3){
      System.out.println("pasta");
    }else{
      System.out.println("fish");
    }
  }
```

The main learning from this was the use of if, else if, and else statements as seen in the selection method.

After taking in all of the information by user input, it would return a string putting it all together, in which I used concatentation.

```java
  public void message(){
  if (rsvp == true){
    option1 = "Thanks for attending. You will be served ";
    if (selection == 1){
      option1 = option1 + "beef.";
    }else if(selection == 2){
      option1 = option1 + "chicken.";
    }else if (selection == 3){
      option1 = option1 + "pasta.";
    }else{option1 = option1 + "fish.";
  }
  }else{
    option1 = "Sorry you can't make it.";
  }
```

The second question asked us to draw a square using preset methods;

```java
public static void drawLine(int x1, int y1, int x2, int y2){
  }

  public static void drawSquare(int x, int y, int len){
    if(x + len > 10 && y -len < 0){
      len = Math.min(10-x, y);
    }else if (x + len > 10){
      len = 10-x; 
    }else if(y - len < 0){
      len = y;
    }
```

In it, I used if/else statements as well as Math.min to set restrictions for the dimensions of the square, so that it would fit within the given area.  

I then called the functions to draw the square

```java
  drawLine(x, y, x + len, y);
  drawLine(x, y, x, y - len);
  drawLine(x, y - len, x + len, y - len);
  drawLine(x + len, y - len, x + len, y);
```

and finally returned a string, formatted to include certain variables

```java
  System.out.println(String.format("Side Length = %d, Square Area = %d", len, area));
```

## **Unit 4**

The first question in unit 4 asked us to create functions to take in a string and find the longest continuous streak of the same character.

To achieve this, I used a loop to go through the string, checking if each character was the same as the previous one, and then keeping track of the most in a row.

```java
for (int i = 0; i < str.length(); i++){

        // Clear streak when reaching a new character
        currentChar = str.charAt(i);
        // Makes currentChar case insensitive; comment this line to make sensitive
        currentChar = Character.toLowerCase(currentChar);

        if (currentChar != previousChar){
            currentStreak = "";
        }

        currentStreak += str.charAt(i);

        // Set largest streak if it's longer than the previous one
        if (currentStreak.length() > largestStreak.length()){
            largestStreak = currentStreak;
        }

        // Set new previousChar
        previousChar = str.charAt(i);
```

I also added string methods so that it would be case-insensitive - the line could be removed if I wanted it to be case sensitive

```java
 previousChar = Character.toLowerCase(previousChar);
        }
```

The second question of unit 4 was about a coin game, in which 2 players would bet coins and then gain or lose them based on preset rules.

I used an overarching while loop to keep the game going until one player won

```java
while (round <= maxRounds){
      if(player1coins < 3 || player2coins < 3){
        break;
      }

      int player1spent = getPlayer1Move();
      player1coins -= player1spent;

      int player2spent = getPlayer2Move(round);
      player2coins -= player2spent;

      if(Math.abs(player1spent - player2spent) == 2){
        player1coins = player1coins + 2;
      }else{
        player2coins++;
      }

      round++;
    }
```

Including method calls to get the move from each person and a math function to determine who gained coins.  The round would then increase after each turn.

The player moves were determined in different ways - for player 1 I used Math.random and for player 2, there were specific conditions given by the question

```java
  public int getPlayer1Move(){
    return (int)(Math.random() * 3) + 1;
  }

  public int getPlayer2Move(int round){
    int spent = 0;

    if(round%3 == 0){
      spent = 3;
    }
    if(round%3 != 0 && round%2 == 0){
      spent = 2;
    }
    if(round%3 != 0 && round%2 != 0){
      spent = 1;
    }
```

Finally, a win condition would be evaluated and we would return the winner of the game.

```java
  if(player1coins == player2coins){
    System.out.println("tie game");
  }else if(player1coins > player2coins){
    System.out.println("player 1 wins");
  }else{
    System.out.println("player 2 wins");
  }
```

## **Unit 5**

asdf