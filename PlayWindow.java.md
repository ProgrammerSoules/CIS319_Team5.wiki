```java
package LangTrivia;

import java.awt.BorderLayout;
import java.awt.Color;
import java.awt.Font;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.awt.event.KeyEvent;
import java.awt.event.KeyListener;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JComboBox;
import javax.swing.JFrame;
import javax.swing.JOptionPane;
import javax.swing.JPanel;

public class PlayWindow extends JPanel implements ActionListener, KeyListener {
	
	JFrame window = new JFrame();
	String[] s = {"Easy-Mode", "Medium-Mode","Hard-Mode"};
	JComboBox nameOfLanguage = new JComboBox(s);
	JButton enterButton = new JButton();
	JButton backButton = new JButton();
	
	Font fontCustom = new Font("Bold",Font.BOLD,30); // Set the name, Font Style, and size of font
	Font comboFont = new Font("Italic", Font.ITALIC, 25); // Set the name, Font Style, and Size of font
			
	
	PlayWindow()
	{
		this.setBackground(Color.BLACK); // set the panel as color black
		window.add(this);
		
		nameOfLanguage.setFont(comboFont);
		nameOfLanguage.setForeground(Color.DARK_GRAY);
		nameOfLanguage.setBackground(Color.BLACK);
		window.add(nameOfLanguage,BorderLayout.PAGE_START); 
		
		backButton.setFont(fontCustom);
		backButton.setText("Back");
		backButton.setForeground(Color.WHITE);
		backButton.setBackground(Color.BLACK);
		backButton.addKeyListener(this);
		backButton.addActionListener(this);
		window.add(backButton, BorderLayout.PAGE_END );
		
		enterButton.setIcon(new ImageIcon("images//langbackgroundTwo.jpg"));
		enterButton.addKeyListener(this);
		enterButton.addActionListener(this);
		window.add(enterButton, BorderLayout.CENTER);
		
		window.setSize(1000, 750);
		window.setLocation(450,150);
		window.setVisible(true);
		
		
	}

	@Override
	public void keyPressed(KeyEvent kpOne) {
		if(kpOne.getKeyCode()== KeyEvent.VK_ESCAPE) // if escape is pressed, window is disposed, opens menu
		{
			window.dispose(); //closes window
			Menu m = new Menu(); // reopens the menu
		}
		else if (kpOne.getKeyCode()==KeyEvent.VK_ENTER&&nameOfLanguage.getSelectedIndex() == 0)
		{
			window.dispose();
			EasyMode em = new EasyMode();
			
		}
		else if (kpOne.getKeyCode()==KeyEvent.VK_ENTER&&nameOfLanguage.getSelectedIndex() == 1)
		{
			JOptionPane.showMessageDialog(null, "Medium mode not ready");
		}
		else if (kpOne.getKeyCode()==KeyEvent.VK_ENTER&&nameOfLanguage.getSelectedIndex() == 2)
		{
			JOptionPane.showMessageDialog(null, "Hard mode not ready");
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
	public void actionPerformed(ActionEvent ae) {
		if(ae.getSource() == backButton) // press the back button, disposes of window
		{
			window.dispose();
			Menu m = new Menu();
		}
		else if (ae.getSource() == enterButton&&nameOfLanguage.getSelectedIndex()==0) // If easy mode is selected and enter is pressed
		{
			window.dispose();
			EasyMode em = new EasyMode();
		}
		else if (ae.getSource() == enterButton&&nameOfLanguage.getSelectedIndex()==1) // If medium mode is selected and enter is pressed
		{
			JOptionPane.showMessageDialog(null, "Medium mode is still under maintenance");
		}
		else if (ae.getSource() == enterButton&&nameOfLanguage.getSelectedIndex()==2) // If hard mode is selected and enter is pressed
		{
			JOptionPane.showMessageDialog(null, "Hard mode is still under maintenance");
		}
	}

}
```