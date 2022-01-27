**Unit 2**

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


**Unit 3**