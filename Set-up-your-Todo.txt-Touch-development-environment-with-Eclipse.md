Interested in learning Android development? The Todo.txt Touch application is simple, fun, and all the source code is available right here on GitHub, with a community of developers and users available to answer questions [[via email |http://tech.groups.yahoo.com/group/todotxt/]] and [[on IRC| http://twitter.com/mcguiresm/status/35779814937853952]]. Once you've worked your way through the [[Hello World | http://developer.android.com/guide/tutorials/hello-world.html]] Android tutorial, try grabbing the Todo.txt Touch code and running it in the Android emulator. 

[[http://farm6.static.flickr.com/5257/5430802245_4412a88653.jpg]]


Here's how.

First, [[install Eclipse and the Android SDK | http://developer.android.com/sdk/installing.html]]. Then, [[fork and clone the todo.txt-touch repository|http://help.github.com/forking/]]. Make a copy of `AndroidManifest.sample.xml` to `AndroidManifest.xml` (Don't delete the sample file). Finally, create a new Android project in Eclipse (File->New Project->Android Project). Tick "Create project from existing source" and set the location to the folder where you saved the source code.

Initially, the todo.txt-touch project will not compile. Do the following to correct any errors and get ready to develop:

1. Log into [[Dropbox | http://dropbox.com]] and create a new Dropbox app in the [[Developers Section | https://www.dropbox.com/developers/apps]]. Make sure the Access Level is set to "Full Dropbox." Dropbox will provide a development consumer key and secret for your new app. Create the `\res\values\dropbox.xml` file as per the instructions in `\res\values\sample-dropbox.xml`. 

2. Put your Dropbox consumer key into the manifest as described in `AndroidManifest.sample.xml`

3. Clear @Override errors by setting the Java compiler to version 1.6: Project Properties->Compiler Compliance Level->1.6.

4. Always use Control+Shift+F to format your files. To prevent Eclipse from re-formatting XML file license header blocks, uncheck the "Join Lines" feature under Preferences->XML->XML Files->Editor.

If you changed the `AndroidManifest.xml` make sure you use Control+Shift+F to format your file, revert the consumer key back to the sample, and then save your `AndroidManifest.xml` to `AndroidManifest.sample.xml` before uploading to github and opening a pull request. The manifest is untracked by git as it has to contain your private Dropbox key at the moment.