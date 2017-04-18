```java
public class HumoInterpreter
{
  public void run(char[] result, int length) {
    int[] readIndexes = new int[result.length];
    for (int write = length, read = 0, keyLen = 0, chars = 0, position = 0, closed = 0, depth = 0; read != length; keyLen = chars == 0 ? 1 : keyLen + 1, chars = 0) {
       System.out.println(new String(result));
      if ((result[write++] = result[read++]) == '{') {
        readIndexes[++depth] = 0;
      } else if (result[read - 1] == '}') {
        if (readIndexes[depth--] != 0 && (depth == 0 || readIndexes[depth] != 0 || readIndexes[depth] < readIndexes[depth + 1])) {
          read = readIndexes[depth + 1];
          write--;
        }
      } else {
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
      }
    }
  }
}
```
