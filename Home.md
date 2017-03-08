Welcome to the Algorithms and Data Structure wiki!

In this Wiki we will try to share tips and tricks and other algorithm stuff.

Some nice links:

 * [Min Heap Simulation](http://cs.usfca.edu/~galles/visualization/Heap.html)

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