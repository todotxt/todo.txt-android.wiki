First, [[install Eclipse and the Android SDK | http://developer.android.com/sdk/installing.html]]. Then, fork the todo.txt-touch repository on GitHub and clone it to your local machine. Finally, create a new Android project in Eclipse, and set the source location to the folder where you saved the source code.

Initially, the todo.txt-touch project will not compile. Do the following to correct any errors and get ready to develop:

1. Log into [[Dropbox | http://dropbox.com]] and create a new Dropbox app to get a development consumer key and secret. Create the \res\values\dropbox.xml file as per the instructions in \res\values\sample-dropbox.xml. 

2. Clear @Override errors by setting the Java compiler to version 1.6: Project Properties->Compiler Compliance Level->1.6.

3. Always use Control+Shift+F to format your files. To prevent Eclipse from re-formatting XML file license header blocks, uncheck the "Join Lines" feature under Preferences->XML->XML Files->Editor.