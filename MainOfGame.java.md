```java
package LangTrivia;

import LangTrivia.OpeningWindow;

public class MainOfGame {

	static int[] userPointsArray = new int[] {0,1};
	static int counter = 1;
	private static int questionCounter = 0;


	public static void main(String[] args) {
		 OpeningWindow ow = new OpeningWindow();
		//Menu m = new Menu(); // Can be added to skip opening screen, shows how screens work
		// PlayWindow pw = new PlayWindow(); // Added to skip to PlayWindow.Java
		 
	}

	
	public void setCounter(int questionNumber)
	{
		counter = questionNumber;
	}


	public static int getQuestionCounter() {
		return questionCounter;
	}


	public static void setQuestionCounter(int questionCounter) {
		MainOfGame.questionCounter = questionCounter;
	}
}
```
