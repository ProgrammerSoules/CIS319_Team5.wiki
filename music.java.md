```java
package LangTrivia;
import java.applet.Applet;
import java.applet.AudioClip;
public class music {
String difficulty;
public static final AudioClip EASY = Applet.newAudioClip(music.class.getResource("easy.wav"));
public static final AudioClip NORMAL = Applet.newAudioClip(music.class.getResource("normal.wav"));
public static final AudioClip HARD = Applet.newAudioClip(music.class.getResource("hard.wav"));
public static final AudioClip GAMEOVER = Applet.newAudioClip(music.class.getResource("gameover.wav"));
public static final AudioClip MENU = Applet.newAudioClip(music.class.getResource("menu.wav"));
public void music(String difficulty){
	this.difficulty = difficulty;
}
public void playMusic(){ //determines witch song to play, then plays it
	if (difficulty == "EASY"){
		music.EASY.play();
		music.EASY.loop();
	}
	if (difficulty == "NORMAL"){
		music.NORMAL.play();
		music.NORMAL.loop();
	}
	if (difficulty == "HARD"){
		music.HARD.play();
		music.HARD.loop();
	}
}
public void stopMusic(){ // stops ALL music
	music.EASY.stop();
	music.NORMAL.stop();
	music.HARD.stop();
	music.MENU.stop();
}
public void gameOver(){ //plays game over sound effect
	music.GAMEOVER.play();
}
public void playMenu(){ //play the menu theme
	music.MENU.play();
	music.MENU.loop();
}
}
```