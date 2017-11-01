`WELCOME TO THE HSCORE HOME WIKI`

### What is hscore?

**H**ypersoft **S**ytems **Core**[ Android Library Module].

### What can I do with hscore?

* Add custom plugins to your coding toolbox
* Bring independently-maintained JSON Support to your project
* Create serializable components for your applications
* Maintain backward/forward compatibility using time-proven effective coding techniques
* Reduce overall project development time
* Develop a full featured context based logging system with read-back capabilities by using the exemplary hscore SmartLog technology

A better question is what can you not do with the software.

If you need to run some tests with JSON support, this module can be a workaround for the "android mockable" issue.

#### I am not developing for Android, or I don't understand this module theory. Can I use the hscore code elsewhere?

Sure. Use your `java-package-hacking-skills` to obtain a new level of `java-package-hacking-mastery`.

### Getting Started with Android Studio Module Development using hscore

`[Android Studio v. 2.3.3]`

1. Create an Android Studio Project if you don't have one.
2. From within your project, create a new library project: FILE->NEW->NEW MODULE->ANDROID LIBRARY

Enter the library name: `HSUSA Core Library`

Enter the module name: `hscore`

Enter the package name: `git.hsusa.core`

Other settings are not used by the library package.

3. Navigate with your file explorer to the project directory and open a terminal session in the directory, or just complete this step with your terminal client.

Windows:
`dir`

Nix:
`ls`

You should see a directory called hscore.

4. Exit Android Studio.

5. Delete that directory.

Nix:
`rm -rf hscore`

6. Import the repository

Nix:
`git clone https://github.com/hypersoft/hscore.git`

if you do not plan on doing any shared development, or recieving any updates with this repository, you should delete the .git directory.

`rm -rf hscore/.git`

If you enable the Android Studio Git plugins, you should be able to pull new code points into your project. Due to the nature of software development, using this feature is likely to break your code. Make sure you are knowledgeable about using git so you can recover your work if needed.

7. Go back to Android Studio and develop your project with hscore library support, by configuring the module settings for your app.

Open Module Settings [Nix Hotkey: F4]
Your app should be selected. Click on the dependencies tab.
On the dependices tab you should see the option to add a dependency [+]. Click on the add dependency option.
Select module dependency from the menu. Select the hscore module from the module dependency dialog.

Everything should be ready to go at this point.

If you do not see the hscore module listed in the module dependency dialog, and the module is not already in the dependency tab list, you will need to use google search/android-studio-support-resources to learn about configuring modules.
