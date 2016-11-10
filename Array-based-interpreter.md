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
		char currentChar;
		do {
			currentChar = result[readingIndex++];

			if (currentChar == '{') {
				result[writingIndex] = '[';
				int curlyIndex = writingIndex;
				startIndex = ++writingIndex;
				readingIndex = parse(readingIndex);
				result[curlyIndex] = '{';
				startIndex = writingIndex;
			} else {
				result[writingIndex++] = currentChar;
				for (int position = writingIndex, found = -1, keyLength = writingIndex - startIndex; found != 0 && position >= this.length; position--) {
					found = found == -1 && result[position] == '{' ? keyLength : (found > 0 ? result[position] == result[startIndex + found - 1] ? found - 1 : -1 : found);
					if (found == 0) {
						writingIndex = startIndex;
						parse(position + keyLength + 1);
						startIndex = --writingIndex;
					}
				}
			}
		} while (readingIndex != length && currentChar != '}');

		return readingIndex;
	}
`
