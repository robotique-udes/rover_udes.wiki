# Installing Qt Designer
The easiest way to install Qt Designer is to install PySide6 from `pip` using `pip install pyside6`, then you can launch it using `pyside6-designer`.

# Creating a UI: learning from example
1.
Always start by adding a Grid Layout (QGridLayout) to your Widget or MainWindow. Use drag-and-drop to do so.
![image](https://user-images.githubusercontent.com/55722645/201488748-91ee0eca-7a97-48ba-9c1f-8adf812530f2.png)
This will be your main container.

2.
Add an element. Drag-and-drop a Label (QLabel) within the boundaries of the grid Layout.
Select the Label you've just added. The rightmost part of the screen represents the properties of your selected component.
One of the most important of these properties is the `objectName`. This is the name that you will use to access this element from within your code.
![image](https://user-images.githubusercontent.com/55722645/201488902-00d2ff3e-6916-49ea-b64d-adea91c84513.png)
You can explore the properties for the objects you add.
Here, we can see that there are properties to configure the font of the text that will be displayed by our label.
![image](https://user-images.githubusercontent.com/55722645/201488947-045e00da-a7ff-4318-bdc9-3e63d4599506.png)
The properties are grouped by the class hierarchy. QObject is always at the top, with the `objectName` property.
Then, you usually have QWidget, and after that it depends on the element you selected.
In case of the Label, we can change the text that is displayed using the `text` property in the QLabel section.
![image](https://user-images.githubusercontent.com/55722645/201489045-56d49986-0d4d-4230-8b1d-2a9840c5c137.png)

3.
We will now add a second element to our grid and learn how to position them within the grid.
Drag a Double Spin Box (QDoubleSpinBox) and hover above the right side of the grid.
A blue line will appear, this is the place where your new element will be inserted if you drop it now.
![image](https://user-images.githubusercontent.com/55722645/201489101-290955f9-938b-4884-a928-1f8b3727dd4d.png)
Drop it there.

4.
Add a QLabel in between the first label ("Position") and the newly inserted QSpinBox, and set it's `text` to "x". You can also change the text of a QLabel by double-clicking on it.
Then, add two more QLabel and two more QSpinBox underneath the first row.
Set the `text` of the labels to "y" and "z".
![image](https://user-images.githubusercontent.com/55722645/201489333-ad896d93-2530-4ba1-9f0a-0fee58710a53.png)

5.
Select each QSpinBox, and check the property `readOnly` in the QAbstractSpinBox section (`QAbstractSpinBox::readOnly`).
![image](https://user-images.githubusercontent.com/55722645/201489303-ecedf9d0-1608-493c-afdd-45f0a7046391.png)
(The image shows QSpinBox instead of QDoubleSpinBox, but the rest should still be valid as both are very similar elements.)

6.
You can resize elements in the grid so that they take more than one spot.
Select the "Position" label, and drag the bottom blue dot down one spot in the grid, than do it again.
![image](https://user-images.githubusercontent.com/55722645/201489422-de46752c-0159-4a73-8421-0ed7b966e405.png)
![image](https://user-images.githubusercontent.com/55722645/201489438-3501c4d0-2238-4e56-a71f-c08b9588b773.png)

7.
This is too spaced out, we want it to be grouped at the top.
Add a Vertical Spacer (QSpacerItem) under the "z" label (red annotation).
![image](https://user-images.githubusercontent.com/55722645/201489520-24079927-5793-4f86-8ba0-86814a5f7c10.png)
Expand it left and right (blue annotation).
Notice the properties of the spacer (green annotation).
First, you can see that a Spacer is not a QObject.
You can also see a property called `sizeType`.
QWidget also has a similar property, called `sizePolicy`.
These properties define what the element will do to take up the space.
By default, spacers are "Expanding": they will take the most space that they can in the direction that they act upon.
This property accepts a fixed set of values.
If you click on it, you will see a drop-down appear, letting you choose a value.
Many properties are like that, and you will always get a dropdown menu like this so that you can know the list of available values.
If you want to know what each value meens, you can refer to the Qt documentation.
For the `sizeType` here, see the doc on [QSizePolicy](https://doc.qt.io/qt-6/qsizepolicy.html#Policy-enum).
For instance, if you wanted to put a specific amount of space between two elements, you could choose "Fixed".
For now, we will stick to "Expanding".

8.
We will now learn a way to fix mistakes or changes of ideas in placing an element.
Imagine that I added two Push Button (QPushButton) like that:
![image](https://user-images.githubusercontent.com/55722645/201489892-315ea9e4-d9e1-4de7-ba76-399b37febb68.png)
Then, I decide that I want them next to each other instead of one above the another, and aligned right.
I can simply replace it using drag-and-drop: 
![image](https://user-images.githubusercontent.com/55722645/201489931-a24ef35d-8aeb-499b-aa71-c896a8d69456.png)
By moving the buttons, I removed the last element of a row, which meens that there is now an empty row in the layout, with no element in it.
You can see it because there is a bolder red line than usual where the empty row lies:
![image](https://user-images.githubusercontent.com/55722645/201489992-aba10c75-8e79-4c65-bb7b-fe051fe20dd9.png)
This will also happen if you remove the last element of a column, not just a row.
To remove this, select the QGridLayout in the top-right objects browser.
(You can also select it in the editor, but some elements like layout are hard to select in the editor because they don't have a big surface to click on.
Then, use right-click on the QGridLayout in the objects browser, and in the "Page layout" section ("Mise en page" in the image), select "Simplify the grid layout" ("Simplifier le layout de grille" in the image).
![image](https://user-images.githubusercontent.com/55722645/201490135-cf11782e-4c9a-47d6-9f8e-9e79a855feef.png)
You can see that the red line is no longer bolder:
![image](https://user-images.githubusercontent.com/55722645/201490157-56c00b8e-3006-4094-bfbb-cb33706fcc62.png)

9.
Set the `text` of the two buttons.
Add a Horizontal Spacer to push them to the right.
![image](https://user-images.githubusercontent.com/55722645/201490208-c9039a85-5dcd-4bea-8ac5-6d858d3846b6.png)

10. 
Now, we want to test the UI.
We can preview it by hitting `Ctrl-R`, or by going to `Form > Preview...` (`Formulaire > Prévisualisation...` in the image):
![image](https://user-images.githubusercontent.com/55722645/201490251-4f99e3d2-57cd-4aa7-b7c5-abb930a740a2.png)
You can try changing the values in the spin box, and clicking the buttons.
Clicking them won't do anything yet, but they will make a clicked animation (become bolder as you click them).
![image](https://user-images.githubusercontent.com/55722645/201490294-d020540d-b716-4611-8e9c-7e9a80704c36.png)
Now, try to shrink the window by dragging one of its corners:
![image](https://user-images.githubusercontent.com/55722645/201490313-ce693e9e-bb9b-4f5c-b0fd-8cf28f433394.png)
We see that our elements don't get resized with the window.
This is because our main Grid Layout is only placed on the window, and not bound to it.

11.
To fix this, we need to turn the main window itself into a Grid Layout.
Close the preview window.
First, select the main window in the top-right objects browser, or by clicking on it in the editor (in that case, use the top-right objects browser to validate that you selected the right thing).
Then, press the small grid logo in the top menu bar.
![image](https://user-images.githubusercontent.com/55722645/201490409-31723ef8-7ea2-4714-8921-2cec9a574478.png)
Now, the grid adjusted itself to the window.
![image](https://user-images.githubusercontent.com/55722645/201490417-df0eb816-5e9b-4215-8187-78941cdd68e0.png)
Use the preview option again, and shrink the window.
It works now!
![image](https://user-images.githubusercontent.com/55722645/201490432-79547fde-d05c-4785-86c9-c65bcefe20fb.png)
The window can't be reduced in size to anything smaller than the minimum size to fix every element on it.
This is based on the minimum size of each element in the window.
the minimum size of an element can be changed in its properties.

12.
Now, we want to add a "Random 2" button with most properties that are the same to the "Random" button.
Inserting a new button and settings its properties one by one would work, but if we changed a lot of properties, it can be tedious, and we might need to do many back-and-forths between the "Random 2" and the "Random" buttons, to go look at the values and come back to set them in the new button.
Instead, we can just copy the "Random" button.
Try it.
Select the "Random" button, and it `Ctrl-C`, then `Ctrl-V`.
You will get an error message saying that there is no place to put the new element.
This is because your window is in grid mode.
You need to put it back to free mode in a similar way that we used to put it in grid mode.
Select the main window, and choose the icon with an "interdiction" logo:
![image](https://user-images.githubusercontent.com/55722645/201490667-4804c8a7-a5b7-40d7-8b0c-f92dd36e2763.png)
![image](https://user-images.githubusercontent.com/55722645/201490702-3b2f009b-c4f4-4081-a322-c987c75b0517.png)
Now, we can copy-paste without worries.
When we are done, we put it back in grid mode:
![image](https://user-images.githubusercontent.com/55722645/201490726-b74dfabc-54fe-4ff6-ae09-1bbc6171a9a9.png)
This is one of the main reasons to use a main grid layout as a container for everything else, instead of relying on the "natural" grid layout of the main window.
If we used the "grid layout" of the main window only, we would loose the relative positionning of all of our elements every time we'd want to copy-paste.
This way, we don't.

We now have a UI, congratulations!
We will see how to use it from Python later on.

# Overview of the available elements in QtDesigner
## Layouts and spacers
- Grid layouts are the most versatile, but you can also use vertical layouts (one column), horizontal layouts (one row), or form layouts (two columns).
- We saw spacers in the example above, use them to put blank space between elements or to force their positionning.

## Buttons
- Push Button (QPushButton) -> Standard button
- Tool Button (QToolButton) -> Small button used for a kind of "more options" button. By default, shows "...".
- Radio Button (QRadioButton) -> May can be grouped together: selecting one will deselect the others.
- Check Box (QCheckBox) -> Classic checkbox. Can be configured to have three states, the third one showing a dash "-".
- Command Link Button -> No idea what this is, use the documentation.
- Dialog Button Box -> A pair of Cancel and OK buttons, mostly useful when creating a dialog window (like a confirmation popup, for instance). Buttons are preconfigured so that clicking "OK" will return a success from the dialog, while clicking "Cancel" will return a failure. We can then use this value to decide what we do. A standard QPushButton can be added and configured on a QDialog too. See the documentation for more information.

## Not covered topics
- QtDesigner can be used to connect slots and signals directly, using the Slots and Signals editor tab in the bottom-right.
- QMenuBar and actions can be created and configured in QtDesigner (like a "File" menu with "Open and "Close" actions, etc.)
- It is possible to configure the order of fields and buttons when the `Tab` key is pressed to make the GUI keyboard-friendly, directly in QtDesigner.
- It is possible to configure keyboard shortcuts for buttons, actions and other interactive elements to make the GUI keyboard-friendly, directly in QtDesigner.