CompetitiveProgramming 

1. BufferedReader is faster than Scanner
```
import java.io.BufferedReader;
import java.io.InputStreamReader;

BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
String s = br.readLine();

int n = Integer.parseInt(s); // if s is an integer
```

2. Array single line input using BufferedReader
```
int[] input = Arrays.stream(br.readLine().split("\\s+")).mapToInt(Integer::parseInt).toArray();
```
```
String line = br.readLine(); // to read multiple integers line
String[] strs = line.trim().split("\\s+"); // or br.readLine().split(" ");
for (int i = 0; i < n; i++) {
    a[i] = Integer.parseInt(strs[i]);
}
```
