```java
public class HumoInterpreter
{
  public void run(char[] result, int length) {
    int[] readIndexes = new int[result.length];
    for (int write = length, read = 0, keyLen = 0, chars = 0, position = 0, closed = 0, depth = 0; read != length; keyLen = chars == 0 ? 1 : keyLen + 1, chars = 0) {
      if ((result[write++] = result[read++]) == '{') {
        readIndexes[++depth] = 0;
      } else if (result[read - 1] != '}') {
        for (position = write, closed = 0, chars = -1; chars != 0 && position >= length; position--) {
          closed = result[position] == '}' ? (closed < 0 ? 1 : closed + 1) : (result[position] == '{' ? closed - 1 : closed);
          if (chars == -1 && result[position] == '{' && (result[position - keyLen - 1] == '}' || result[position - keyLen - 1] == '{'))
            chars = keyLen;
          else
            chars = (chars > 0 && closed >= 0 ? result[position] == result[write - keyLen + chars - 1] ? chars - 1 : -1 : chars);
        }
        if (chars == 0) {
          readIndexes[++depth] = read;
          read = position + keyLen + 2;
          write -= keyLen;
        }
      } else if (readIndexes[depth--] != 0 && (depth == 0 || readIndexes[depth] != 0 || readIndexes[depth] < readIndexes[depth + 1])) {
          read = readIndexes[depth + 1];
          write--;
      }
    }
  }
}
```

``` java
public class HumoInterpreter {
  public void parse(char[] s, int k) {
    int[] i = new int[s.length];
    for (int w = k, r = 0, l = 0, c = 0, p = 0, z = 0, d = 0; r != k; l = c == 0 ? 1 : l + 1, c = 0) {
      if ((s[w++] = s[r++]) == '{') {
        i[++d] = 0;
      } else if (s[r - 1] != '}') {
        for (p = w, z = 0, c = -1; c != 0 && p >= k; p--) {
          z = s[p] == '}' ? (z < 0 ? 1 : z + 1) : (s[p] == '{' ? z - 1 : z);
          if (c == -1 && s[p] == '{' && (s[p - l - 1] == '}' || s[p - l - 1] == '{'))
            c = l;
          else
            c = (c > 0 && z >= 0 ? s[p] == s[w - l + c - 1] ? c - 1 : -1 : c);
        }
        if (c == 0) {
          i[++d] = r;
          r = p + l + 2;
          w -= l;
        }
      } else if (i[d--] != 0 && (d == 0 || i[d] != 0 || i[d] < i[d + 1])) {
        r = i[d + 1];
        w--;
      }
    }
  }
}
```