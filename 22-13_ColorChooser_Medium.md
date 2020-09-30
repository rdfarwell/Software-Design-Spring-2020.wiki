[Home](Home)

# Problem Statement

Create a GUI with a rectangle that you can edit the RGB values of. This is done by creating three text boxes and three sliders that the user can edit. When either the sliders or text boxes are changed, the corresponding text box or slider should update to the appropriate value. When these values are changed, the corresponding RGB value of the rectangle is changed.

# User Documentation

The user will see a window with three text boxes and three sliders. The user can type in their own values for the text box between 0 and 255 for each color (Red, Green, and Blue). This will update the corresponding slider. Likewise, they can also move the slider and the text box will update with the value of the slider. All of these things change the corresponding RGB values of the rectangle seen.

# Developer Documentation

The main class contains the initializer for the JFrame object and adds a JPanel `ColorChooserGUI` that contains all the text boxes, sliders, and rectangle the user sees.

In the `ColorChooserGUI` class, a JPanel is created. For each color (Red, Green, and Blue) there is a text box and slider. Each of these update the other if changed and also update the color of the rectangle for their corresponding RGB value. The color is handled by a `Color` object that is updated when a value is changed, and `.repaint()` is called to update the color of the rectangle.

### UML Diagram

![UML Diagram](https://raw.githubusercontent.com/rdfarwell/Software-Design-Spring-2020/master/oral_exam2/22-13_ColorChooser_Medium/ColorChooserUML.png)

# Source Code

[Source Code](https://github.com/rdfarwell/Software-Design-Spring-2020/tree/master/oral_exam2/22-13_ColorChooser_Medium/src)