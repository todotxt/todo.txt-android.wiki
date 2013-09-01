Interested in learning Android development? Todo.txt for Android is a simple, fun app to hack on, and all the source code is available right here on GitHub, with a community of developers and users available to answer questions [[via email |http://tech.groups.yahoo.com/group/todotxt/]] and [[on IRC| http://twitter.com/mcguiresm/status/35779814937853952]]. Once you've worked your way through the [[Hello World | http://developer.android.com/guide/tutorials/hello-world.html]] Android tutorial, try grabbing the Todo.txt code and running it in the Android emulator. 

[[http://farm6.static.flickr.com/5257/5430802245_4412a88653.jpg]]


Here's how.

First, [[install Eclipse and the Android SDK | http://developer.android.com/sdk/installing.html]]. Then, [[fork and clone the todo.txt-android repository|http://help.github.com/forking/]]. 

Create a new Android project in Eclipse (File->New Project->Android->Android Project from Existing Code). Tick "Create project from existing source" and set the location to the folder where you saved the source code.

It is important that you **follow these steps exactly** and perform the clone as a separate step outside of Eclipse and then create the project as described above.  To clone the project directly from within Eclipse may cause problems that cannot be easily resolved.

Initially, the todo.txt-android project will not compile. Do the following to correct any errors and get ready to develop:

1. Log into [[Dropbox | http://dropbox.com]] and create a new Dropbox app in the [[Developers Section | https://www.dropbox.com/developers/apps]].  Click the "Create App" button, select "Dropbox API App" -> "Files and datastores" -> "No - My app needs access to files already on Dropbox" -> "Specific file types - My app only needs access to certain file types, like text or photos" -> "Text files TXT, Markdown, Code files, HTML, etc.".  Click the "Create App" button and your own personal "App key" and "App secret" will be provided by Dropbox for your new app. 

2. Create the `\res\values\dropbox.xml` file as per the instructions in `\res\values\sample-dropbox.xml`. Make sure your new consumer key and secret are listed in `dropbox.xml`.  You will need to append a 'db-' prefix in front of the "App key" provided by Dropbox in your dropbox_consumer_key string.

Note: Always use Control+Shift+F to format your files. To prevent Eclipse from re-formatting XML file license header blocks, uncheck the "Join Lines" feature under Preferences->XML->XML Files->Editor.