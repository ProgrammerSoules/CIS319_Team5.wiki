```java
package LangTrivia;

import java.awt.Graphics;
import java.io.File;

import javax.sound.sampled.AudioInputStream;
import javax.sound.sampled.AudioSystem;
import javax.sound.sampled.Clip;
import javax.swing.ImageIcon;
import javax.swing.JFrame;
import javax.swing.JPanel;

public class OpeningWindow extends JPanel{
	
	JFrame window = new JFrame("LangTrivia!");
	
	
	OpeningWindow()
	{
		window.add(this);
		
		/*	This is the audio clip that will play during the window.
		 	
		 	try {
			File backgroundSound = new File("sounds//"); // Imports file into system from located directory
		AudioInputStream ais = AudioSystem.getAudioInputStream(backgroundSound); // Sets the input for audio under AIS, pulls from file backgroundSound
		Clip clip = AudioSystem.getClip(); //creates a clip for the audio system
		clip.open(ais); // Opens the clip
		clip.start(); //Starts playing the background music
		
		}catch(Exception e) {System.out.println(e);}
		
		*/
		
		window.setLocation(450,0); //Sets window location on the screen
		window.setUndecorated(false); //Removes the title bar if its set to TRUE
		window.setSize(1079, 979); //Sets size of window
		window.setVisible(true); // Sets this window to be visible
		
		try {
			Thread.sleep(3000); // After 10 seconds, windows closes
			window.dispose(); // closes the window JFrame
			Menu m = new Menu();
		}catch(Exception e) {System.out.println(e);}
		
	}
	
	public void paint(Graphics g) 
	{
		ImageIcon background = new ImageIcon("images//loadingScreenTwo.png"); //Pulls background image from the Images Folder
		
		g.drawImage(background.getImage(), 0, 0, null);
	}

}
```