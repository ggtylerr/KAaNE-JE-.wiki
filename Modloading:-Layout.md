**This page is for mod creators looking to create custom modules.**

This page describes the layout and basic model of a module.

## Initialization

When you make a .java file in an IDE, it should automatically make the class name the same as the file name. If it isn't, either change the class name, the file name, or specify the class name in your mod.

After you make a file, if you're making a new project, it'll automatically change the method to `public static void main(String[] args)` The preferred method name is `module()`, but if you want to name it differently, you can specify the module name in your mod. The method needs to be public, static, void, and have no arguments.

Your project should now look something like this:

```java
class exModule {
    public static void module() {
        
    }
}
```

## Imports

KAaNE [JE] comes packaged with the SwingX library and mods will be able to use it. This can be done using `import org.jdesktop.swingx.*;`

KAaNE [JE] also comes with be.pcl.swing which is a small library that adds an ImprovedFormattedTextField (used by the settings menu and various other modules to only allow numeric values.) It can be imported using `import be.pcl.swing.*;`

```java
// imports
import org.jdesktop.swingx.*;
import be.pcl.swing.*;

// class / method
class exModule {
    public static void module() {
        
    }
}
```

## The Actual Module Making

If you want to follow how the base KAaNE [JE] modules are made, it looks somewhat like this:

```java
// imports
import org.jdesktop.swingx.*;
import be.pcl.swing.*;

// class / method
class exModule {
    static JFrame f; // Declaring frame
    public static void module() {
        // Frame Title + Icon
        f = new JFrame("KAaNE example module"); // Making the JFrame with a name
        ImageIcon icon = new ImageIcon("imgs/icons/exModule.png"); // Making an icon
        f.setIconImage(icon.getImage()); // Setting the icon
        // Swing Definitions
        JLabel text = new JLabel("I'm an example text!"); // Text / JLabel Declaration
        text.setBounds(10,10,200,20); // Setting the location and size of the text
        JButton button = new JButton("I'm a button!"); // Button / JButton Declaration
        button.setBounds(10,40,50,50); // Setting the location and size of the button
        String selections[] = {"A","B"}; // Make a set of selections for a combo box
        JComboBox comboBox = new JComboBox(selections); // Combo Box / JComboBox Declaration
        comboBox.setBounds(10,100,100,20); // Setting the location and size of the combo box
        // Adding everything in to the JFrame
        f.add(text); f.add(button); f.add(comboBox);
        // Defining the JFrame
        f.setLayout(null); // Setting the layout to 'null' so the locations we set doesn't break
        f.setSize(500,500); // Setting the size
        f.setResizable(false); // Setting the frame to not be resizable so the user doesn't break the layout
        f.setVisible(true); // Making the frame visible to the user
        Dimension dim = Toolkit.getDefaultToolkit().getScreenSize(); // Getting the screen dimensions
        f.setLocation(dim.width/2-f.getSize().width/2, dim.height/2-f.getSize().height/2); // Setting the location of the frame to the center of the screen
        f.setDefaultCloseOperation(JFrame.DISPOSE_ON_CLOSE); // Making it so when the frame closes it'll close only the window
        // Make a button action listener so the user can confirm inputs
        button.addActionListener((ActionEvent e) -> {
            String input = comboBox.getItemAt(comboBox.getSelectedIndex()); // Get the selected item
            // Logic goes here
            text.setText(output); // Set the text to whatever the output was.
        });
    }
}
```

This is by all means not the requirement for modules, but it can serve as a foundation on how your mods can be laid out.

If you can't understand the code, or you're having trouble reading it, here's the basics of it:

```
Imports

Class {
    Method {
        Define elements of Swing
        Define the JFrame
        Button {
            Logic
        }
    }
}
```

## Option Dialogs

If you aren't comfortable using Swing, you can also use option dialogs. This is by all means non recommended since it can encourage a disjointed GUI, but it can be helpful for beginners.

```java
String input = JOptionPane.showInputDialog(JFrame,"What is your name?", null);
```