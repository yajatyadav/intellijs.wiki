Frq 2
I think understanding the format of how the FRQ works was quite a challenge at first. I was able to use some of the things I learned in unit 5 like constructors and class notation. 
I also learned how to manipulate strings in this FRQ as well to create the new string function
I also learned how to use the math class to perform computations 
I additionally learned how to construct new Lightsequence objects 







FRQ 3

The first question in this FRQ involved taking in information about an event including if the user would rsvp and what their food selection would be. 
``` java
public void Part2 () {
    if (rsvp == true) {
            String finalString = "Thank you for attending! You will be served ";
            if (selection == 3) {
                finalString = finalString.concat("pasta.");
            }
            else if (selection == 2) {
                finalString = finalString.concat("chicken.");
            }
            else {
                finalString = finalString.concat("beef.");
            }
        }
    
  }
```
More code 
``` java
public DinnerParty (boolean reserve, int select) {

      rsvp = reserve;
      selection = select;
```

I learned how to use if, else if, else statements. I learned how to concatenate strings: put them together. I also learned how to integrate user input into the code as well. I  furthermore was able to use overloaded constructors and understand that logic as well. This project gave me a good understanding of the basics of java. 

