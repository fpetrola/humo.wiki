```java
public class HumoInterpreter {

	private char[] result = "a{12}b{23}c{abz{3}}d{1223z{4}}e{3{d}}".toCharArray();
	private int resultIndex;
	private int startIndex;
	private int length;

	public HumoInterpreter() {
		length = result.length;
		writingIndex = length;
		startIndex = writingIndex;
		char[] t = new char[1000];
		System.arraycopy(result, 0, t, 0, result.length);
		result = t;
	}

	private int parse(int readingIndex) {
		for (char currentChar, keyLength = 1; readingIndex != length && (currentChar = result[readingIndex++]) != '}'; keyLength++) {
			if (currentChar == '{') {
				int curlyIndex = writingIndex++;
				readingIndex = parse(readingIndex);
				result[curlyIndex] = '{';
				result[writingIndex++] = '}';
				keyLength = 0;
			} else {
				result[writingIndex++] = currentChar;
				for (int position = writingIndex, found = -1; found != 0 && position >= length; position--) {
					found = found == -1 && result[position] == '{' ? keyLength : (found > 0 ? result[position] == result[writingIndex - keyLength + found - 1] ? found - 1 : -1 : found);
					if (found == 0) {
						writingIndex -= keyLength;
						parse(position + keyLength + 1);
						keyLength = 0;
					}
				}
			}
		}

		return readingIndex;
	}
```
