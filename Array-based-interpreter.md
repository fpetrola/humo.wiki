```java
public class HumoInterpreter {

	private StringBuilder result = new StringBuilder("a{12}b{23}c{abz{3}}d{1223z{4}}e{3{d}}");
	private int resultIndex;
	private int startIndex;
	private int length;

	public HumoInterpreter() {
		length = result.length();
		resultIndex = length;
		startIndex = resultIndex;
		appendCharacters(1000, ' ', result);
	}

	private int parse(int readingIndex) {
		char currentChar;
		do {
			currentChar = result.charAt(readingIndex++);

			if (currentChar == '{') {
				result.setCharAt(writingIndex, '[');
				int curlyIndex = writingIndex;
				startIndex = ++writingIndex;
				readingIndex = parse(readingIndex);
				result.setCharAt(curlyIndex, '{');
				startIndex = writingIndex;
			} else {
				result.setCharAt(writingIndex++, currentChar);
				for (int position = writingIndex, found = -1, keyLength = writingIndex - startIndex; position >= this.length; position--) {
					if (found == -1 && result.charAt(position) == '{')
						found = keyLength;
					else if (found > 0)
						found = result.charAt(position) == result.charAt(startIndex + found - 1) ? found - 1 : -1;

					if (found == 0) {
						writingIndex = startIndex;
						parse(position + keyLength + 1);
						startIndex = --writingIndex;
						break;
					}
				}
			}
		} while (readingIndex != length && currentChar != '}');

		return readingIndex;
	}
`
