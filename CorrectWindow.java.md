```java
package LangTrivia;

import java.awt.BorderLayout;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

import javax.swing.JButton;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JPanel;

public class CorrectWindow extends JPanel implements ActionListener { // Opens a window, listens for close button

	
	JFrame window = new JFrame(); //Creates the new frame
	JLabel boxText = new JLabel("Correct!"); // Creates a label named Correct
	JButton closeButton = new JButton("CLOSE"); // Has a close button
	
	CorrectWindow() // Runs the window
	{
		
		window.add(this); // adds this to the window
		
		closeButton.addActionListener(this); // Adds a action listener to the close button
		
		window.add(boxText, BorderLayout.CENTER); // Places a boxText in the center of the borderlayout
		window.add(closeButton, BorderLayout.SOUTH); // adds the close button at the bottom
		
		window.setSize(200, 200); // sets size of window, by width/heigth
		window.setLocation(800,600); // sets location on the screen for window popup
		window.setVisible(true); // sets visible to be true to show up
		
	}
	
	
	
	@Override
	public void actionPerformed(ActionEvent ae) {
		if (ae.getSource() == closeButton) {
			window.dispose();
			MainOfGame.counter = 2;
			EasyMode em = new EasyMode();
		}
		
	}

	
	
	
}
```