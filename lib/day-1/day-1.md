# Day-1
Create a new Flutter Project
🧠 Explanation (Line by Line):
import 'package:flutter/material.dart';
➤ This line lets you use Flutter widgets like buttons, text, layout, etc.

void main() { runApp(MyApp()); }
➤ This is the starting point of the app. It runs your custom widget called MyApp.

class MyApp extends StatelessWidget
➤ This defines a screen (widget) that does not change (stateless).

MaterialApp(...)
➤ Wraps your app with Material Design (the default look of Android apps).

home: Scaffold(...)
➤ Scaffold provides a structure: App bar, body, floating button, etc.

appBar: AppBar(...)
➤ Adds a top bar to the screen with the title "My First App".

body: Center(...)
➤ Centers whatever is inside it on the screen.

Text("My App", style: TextStyle(fontSize: 30))
➤ Displays the text "My App" in large font (size 30).

📱 What You Will See:
A screen with a top blue bar saying "My First App".

In the center of the screen, it shows "My App" in big text.