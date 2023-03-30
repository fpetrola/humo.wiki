```java
public class HumoInterpreter {
  public void run(char[] result, int length) {
    int[] readIndexes = new int[result.length];
    for (int depth = 0, write = length, read = 0, keyLen = 0, chars = 0; read != length; keyLen = (chars == 0 ? 1 : keyLen + 1), chars = 0)
      if ((result[write++] = result[read++]) == '{')
        readIndexes[++depth] = 0;
      else if (result[read - 1] != '}')
        for (int position = write, closed = chars--; chars != 0 && position >= length; position--, closed = (result[position] == '}' ? (closed < 0 ? 1 : closed + 1) : (result[position] == '{' ? closed - 1 : closed))) {
          if ((chars = (chars > 0 && closed >= 0 ? result[position] == result[write - keyLen + chars - 1] ? chars - 1 : -1 : (chars == -1 && result[position] == '{' && (result[position - keyLen - 1] == '}' || result[position - keyLen - 1] == '{') ? keyLen : chars))) == 0) {
            readIndexes[++depth] = read;
            read = position - 1 + keyLen + 2;
            write -= keyLen;
          }
        }
      else if (readIndexes[depth--] != 0 && (depth == 0 || readIndexes[depth] != 0 || readIndexes[depth] < readIndexes[depth + 1])) {
        read = readIndexes[depth + 1];
        write--;
      }
  }
}
```

``` java
public class HumoInterpreter {
  public void run(char[] o, int l) {
    int[] i = new int[o.length];
    for (int d = 0, w = l, r = 0, k = 0, c = 0; r != l; k = (c == 0 ? 1 : k + 1), c = 0)
      if ((o[w++] = o[r++]) == '{')
        i[++d] = 0;
      else if (o[r - 1] == '}') {
        if (i[d--] != 0 && (d == 0 || i[d] != 0 || i[d] < i[d + 1])) {
          r = i[d + 1];
          w--;
        }
      } else
        for (int p = w, f = c--; c != 0 && p >= l; p--, f = (o[p] == '}' ? (f < 0 ? 1 : f + 1) : (o[p] == '{' ? f - 1 : f)))
          if ((c = (c > 0 && f >= 0 ? o[p] == o[w - k + c - 1] ? c - 1 : -1 : (c == -1 && o[p] == '{' && (o[p - k - 1] == '}' || o[p - k - 1] == '{') ? k : c))) == 0) {
            i[++d] = r;
            r = p - 1 + k + 2;
            w -= k;
          }
  }
}
```