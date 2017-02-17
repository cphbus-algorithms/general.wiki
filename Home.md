Welcome to the Algorithms and Data Structure wiki!

In this Wiki we will try to share tips and tricks and other algorithm stuff.


## A helper class to read files into string arrays
```java
package dk.cphbusiness.shakespeare;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.stream.Stream;

public class FileUtility {
  
  public static String[] toStringArray(
      String path,
      String delimiterPattern
      ) throws IOException {
    return Files.lines(Paths.get(path))
        .flatMap(line -> Stream.of(line.split(delimiterPattern)))
        .filter(word -> !word.isEmpty())
        .map(word -> word.toLowerCase())
        .toArray(String[]::new);
    }
  
  }
  
  // usage:
  // ------------------------
  //   String[] words = 
  //       FileUtility.toStringArray("PathToTheFile.txt", "[^A-Za-z]");
```

## A small method that can be used to ensure the array `words` is actually sorted
```java
public boolean isSorted(int limit) {
  if (limit <= 0 || words.length < limit) limit = words.length;
  String temp = words[0];
  for (int i = 1; i < limit; i++) {
    if (temp.compareTo(words[i]) > 0) return false;
    temp = words[i];
    }
  return true;
  }
```

## An implementation of a flexible array
```java
package dk.cphbusiness.shakespeare;

// import java.util.ArrayList;

public class FlexibleArray<T> {
  private T[] less = null;
  private T[] more = null;
  private int split = 0;
  
  // TODO: Refactor
  public void add(T element) {
    if (more == null) {
      more = (T[]) new Object[] { element };
      }
    else if (less == null) {
      less = more;
      more = (T[]) new Object[2];
      more[0] = less[0];
      more[1] = element;
      split = 1;
      }
    else if (split == less.length) {
      less = more;
      more = (T[]) new Object[2*less.length];
      more[0] = less[0];
      more[less.length] = element;
      split = 1;
      }
    else {
      more[split] = less[split];
      more[less.length + split] = element;
      split++;
      }
    }
  
  public T get(int index) {
    if (less != null && split <= index && index < less.length) return less[index];
    if (index < less.length + split) return more[index];
    throw new ArrayIndexOutOfBoundsException();
    }
  
  public void set(int index, T element) {
    if (less != null && split <= index && index < less.length) less[index] = element;
    else if (index < less.length + split) more[index] = element;
    else add(element);
    }
  
  public int size() { 
    if (more == null) return 0;
    if (less == null) return 1;
    return less.length + split;
    }
  
  public static void main(String[] args) {
    FlexibleArray<Integer> list = new FlexibleArray<>();
    // ArrayList<Integer> list = new ArrayList();

    long t0 = System.currentTimeMillis();
    for (int i = 0; i < 1_000_000; i++) list.add(i);
    long t1 = System.currentTimeMillis();
    
    System.out.println("Time: "+((t1 - t0)/1000.0));
    System.out.println("Value at index 123456: "+list.get(123456));
    }
  
  }
```
