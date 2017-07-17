```java
package LangTrivia;

import java.awt.BorderLayout;
import java.awt.Color;
import java.awt.Font;
import java.awt.Graphics;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.awt.event.KeyEvent;
import java.awt.event.KeyListener;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JPanel;

public class Menu extends JPanel implements ActionListener, KeyListener { // extends off the JPanel, calling ActionListener and KeyListener

	JFrame window = new JFrame(); // created window as a New JFrame
	
	
	JButton playButton = new JButton(); // created the JButton called playButton
	JButton exitButton = new JButton(); // Created the JButton called exitButton
	JButton backgroundButton = new JButton();
	JLabel infoLabel = new JLabel();
	JLabel infoLabelTwo = new JLabel();
	JLabel centerImageLabel = new JLabel();

	
	Font fontCustom = new Font("Italic",Font.ITALIC,22);
	
	Menu()
	{
		this.setBackground(Color.DARK_GRAY); // Sets the background for the window as Dark_Gray
		this.setForeground(Color.DARK_GRAY); // Sets the foreground for the window as Dark_Gray
		window.add(this); // adds the panel MENU to the window
		
		
		playButton.setBackground(Color.DARK_GRAY); // sets the background color of the playButton as DarkGray
		playButton.setIcon(new ImageIcon("images//playbuttonTwo.png")); // this is the playbutton image located in the folder
		playButton.addActionListener(this);
		playButton.addKeyListener(this);
		window.add(playButton,BorderLayout.PAGE_START); // Start of the page is where the play button is set
		
		exitButton.setBackground(Color.DARK_GRAY); // sets the background color as DARK_GRAY
		exitButton.setIcon(new ImageIcon("images//exitbuttonTwo.png")); // grabs from images folder
		exitButton.addActionListener(this);
		exitButton.addKeyListener(this);
		window.add(exitButton,BorderLayout.PAGE_END); // End of the page is where the exit button is set
		
		backgroundButton.setBackground(Color.DARK_GRAY);
		backgroundButton.setIcon(new ImageIcon("images//backgroundbuttonOne.png"));
		backgroundButton.addActionListener(this);
		backgroundButton.addKeyListener(this);
		window.add(backgroundButton, BorderLayout.WEST);
		
		infoLabel.setText("LangTrivia! - Team Five"); // infoLabel's text
		infoLabel.setFont(fontCustom);
		infoLabel.setOpaque(true); //Blends in InfoLabel with rest of background
		infoLabel.setBackground(Color.DARK_GRAY);
		infoLabel.setForeground(Color.WHITE); //Sets font color to red
		window.add(infoLabel, BorderLayout.EAST);
		
		infoLabelTwo.setText("A True Test Of Metal");
		infoLabelTwo.setFont(fontCustom);
		infoLabelTwo.setOpaque(true);
		infoLabelTwo.setBackground(Color.DARK_GRAY);
		infoLabelTwo.setForeground(Color.red);
		window.add(infoLabelTwo, BorderLayout.CENTER);
		
		centerImageLabel.setBackground(Color.DARK_GRAY);
		centerImageLabel.setIcon(new ImageIcon("images//langbackground.jpg"));
		window.add(centerImageLabel,BorderLayout.CENTER);
		
		window.setLocation(450,150); // sets window location based on the x and y coordinates
		window.setUndecorated(true); //Removes the title bar
		window.setSize(1000, 750); //sets the size of the window
		window.setVisible(true);
		
	}

	@Override
	public void keyPressed(KeyEvent kpOne) { // Created kpOne which activates if the user presses escape
		if (kpOne.getKeyCode() == KeyEvent.VK_ESCAPE) // If escape is pressed, window closes
		{
			window.dispose(); // Window is disposed here
		}
		else if (kpOne.getKeyCode()==KeyEvent.VK_ENTER)
		{
			window.dispose();
			PlayWindow pw = new PlayWindow();
		}
	}

	@Override
	public void keyReleased(KeyEvent arg0) { 
		// TODO Auto-generated method stub
		
	}

	@Override
	public void keyTyped(KeyEvent arg0) {
		// TODO Auto-generated method stub
		
	}

	@Override
	public void actionPerformed(ActionEvent ae) { // Created ae, and action event, which gets it source from a user clicking with a mouse on the exit button
		if (ae.getSource() == exitButton)
		{
			window.dispose();
		}
		else if (ae.getSource() == playButton)
		{
			window.dispose();
			PlayWindow pw = new PlayWindow();
		}
		
	}
	
	/*public void paint(Graphics g)   // Test concept for incorporating background image
	{
		ImageIcon background = new ImageIcon("images//langbackground.jpg"); //Pulls background image from the Images Folder
		
		g.drawImage(background.getImage(), 0, 0, null);
	}*/
	
}
```