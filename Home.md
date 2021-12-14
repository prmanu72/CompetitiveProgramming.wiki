CompetitiveProgramming 

1. BufferedReader is faster than Scanner
```
import java.io.BufferedReader;
import java.io.InputStreamReader;

BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
String s = br.readLine();

int n = Integer.parseInt(s); // if s is an integer
```
