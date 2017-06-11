In a project that is initialized the Extension will give you the option to refactor strings whenever the cursor is inside a string - ie text inside two quotes.

## So what does it do?
In the refactor it did this:
* Replaced the string under the cursor with the Localizer.Format call that has the next tag injected
* Made sure that the usings statement is in the top of the file
* Added comment to the end of the line to say what the tag equals do you can still search your code for the text
* Written the key/values to the cfg files as configured
* Updated the ID in the settings so we can move straight to the next one
* Recorded the steps errors to the output pane

## Show me the ~~Money~~ Images
The process of refactoring is as simple as
1. Placing the cursor in the string you want to refactor
2. Opening the quick action menu
![Whats gonna happen](https://github.com/TriggerAu/VSToolsForKSP/blob/master/images/RefactorPreview.png)
3. Decide if thats right for you and click it. Ive highlighted what its done via the arrows and explain it below
![The output](https://github.com/TriggerAu/VSToolsForKSP/blob/master/images/RefactorResult.png)
4. And heres our cfg file
![CFG File](https://github.com/TriggerAu/VSToolsForKSP/blob/master/images/FileOutput.png)
5. And our updated project file
![CFG File](https://github.com/TriggerAu/VSToolsForKSP/blob/master/images/ProjectSettingsFile.png)

