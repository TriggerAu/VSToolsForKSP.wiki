The Extension keeps track of the loaded projects and only interacts when a project includes a settings file **.ksplocalizer.settings** in the folder alongside the .csproj file

## Initial Setup
The settings are accessed via the "Other Windows" menu as shown below:

![Accessing the Settings...](https://github.com/TriggerAu/VSToolsForKSP/blob/master/images/OtherWindows.png)

Once you have the window open it will show you a list of projects in your solution and selecting them you can see the state of the settings.

![A clean project...](https://github.com/TriggerAu/VSToolsForKSP/blob/master/images/NewProjectWindow.png)

If you click on *Create Localizer Settings File* this will initialize the project for use by creating two settings files alongside the csproj (will explain these later):
* .ksplocalizer.settings
* .ksplocalizer.settings.user

![Created Settings...](https://github.com/TriggerAu/VSToolsForKSP/blob/master/images/SettingsFiles.png)

## Configuring your project
Once this is done you will have a default set of settings like these shown here for KerbalAlarmClock with some anotation
![Annotated Settings...](https://github.com/TriggerAu/VSToolsForKSP/blob/master/images/DefaultProjectSettings.png)

The key one to consider here is the File Components. This is where the extension will write your data when you use it.

Here's my settings for KAC once I adjust the Project portion and set the file.

![Updated Settings...](https://github.com/TriggerAu/VSToolsForKSP/blob/master/images/CustomizedProjectSettings.png)

## So Why Two Settings Files
I created this with two sets of numbers so that if you are working on a project with multiple developers then you can have individual IDs and be refactoring at the same time without having to deal with number overlaps, or waiting for the other developer to push the project files.

For a single developer type situation, just use Project ids, but in shared teams you could use the user based one and exclude the .user file from the version control system

## Debug Output
Of special note is that the extension writes its output to an Output window called *VS Tools for KSP* so any errors/feedback will show up here:  
![outut Window...](https://github.com/TriggerAu/VSToolsForKSP/blob/master/images/OutputWindow.png)
