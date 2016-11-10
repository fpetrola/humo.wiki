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

        public int parse(int sourceIndex) {
		char currentChar;
		do {
			currentChar = result.charAt(sourceIndex++);
			result.setCharAt(resultIndex++, currentChar);

			if (currentChar == '{') {
				int index = resultIndex - 1;
				result.setCharAt(index, '[');
				startIndex = resultIndex;
				sourceIndex = parse(sourceIndex);
				result.setCharAt(index, '{');
				startIndex = resultIndex;
			} else {
				for (int position = resultIndex, found = -1, keyLength = resultIndex - startIndex; position >= this.length; position--) {
					if (found == -1 && result.charAt(position) == '{')
						found = keyLength;
					else if (found > 0)
						found = result.charAt(position) == result.charAt(startIndex + found - 1) ? found - 1 : -1;

					if (found == 0) {
						resultIndex = startIndex;
						parse(position + keyLength + 1);
						startIndex = --resultIndex;
						break;
					}
				}
			}
		} while (sourceIndex != length && currentChar != '}');

		return sourceIndex;
	}`
