## Contents:
- How do controllers work?
- Controller Elements
  - Button
  - Joystick
  - Text
  - TextInput
- Placement and spacing
- Changing controllers

## How do controllers work?
When using Totality, you must define what the controller will look like on the user's phone. You do this by creating a GameController object, adding ControllerElement objects to it, and sending it to the Totality server. 

ControllerElements include buttons, joysticks, input boxes, and anything that will be visible to the user. Each of these elements is described in detail below. You can add as many elements to your controller as you want.

## Controller Elements

### Button
A button element simulates a simple button on a controller. The button will send a message to the server when it is pressed by the user.

You can add a button to your controller like this:
```
GameController controller = new GameController();
Button button1 = new Button("button1", 0, 0, 1.0f, 1.0f); //Arguments are id, x, y, width, height
controller.addControllerElement(button1);
```
Or if you prefer, you can use the following convenience method:
```
controller.addButton("loginButton", 0, 0, 1.0f, 1.0f); 
```
### Joystick

### Text

### TextInput

## Placement and spacing

## Changing controllers
