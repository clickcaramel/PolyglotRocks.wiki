This tutorial will guide you through the process of adding Polyglot to an Xcode project. The completed project can be found in the `Examples/TutorialStoryboard` directory of the repository.

## Contents

- [Create Xcode project](#create-xcode-project)
- [Create localizable file](#create-localizable-file)
- [Add localization](#add-localization)
- [Add Polyglot](#add-polyglot)
- [Localize storyboards](#localize-storyboards)

## Create Xcode project

To create a new Xcode project, follow these steps:

1. Open Xcode on your Mac.
2. If you don't see the welcome screen, go to File > New > Project.
3. Choose the type and platform of the project you want to create. For this tutorial, we will create an iOS application, so select "App" in the iOS tab.
4. Choose a name for your project and select a location to save it. For this tutorial, we will create a Storyboard-based application, so make sure to select that option in the "Interface" field.
5. Click "Create" to create your new Xcode project.

<img width="740" alt="Create Xcode project" src="https://user-images.githubusercontent.com/29783070/230391216-c7fdd6a2-46a0-47b2-a882-9080cc7df1cf.png">

When you create a new Xcode project, it includes support for a few common localizations.
- The default language for Xcode projects is **English**, which means that any strings that are not localized will be displayed in English.
- Additionally, the project includes a **Base** localization, which serves as a fallback for any strings that are not translated into a specific language. This localization is also used for any resources that don't need to be translated, such as images or other non-textual assets.

As a result, your application is currently only translated into English, but you can add support for other languages by adding new localizations.

![Localization](https://user-images.githubusercontent.com/29783070/230395627-8366afe8-9167-47dc-8866-af3a2f9bd4d5.png)

## Create localizable file

To store localization strings in Xcode, you typically create files called `Localizable.strings` that are located in special localization directories. Here's how to create a `.strings` file in Xcode:

1. In the Project navigator, select the folder where you want to add the strings file.
2. Right-click on the folder and select "New File" from the contextual menu.
3. Under the "Resource" category, select "Strings File" from the list of templates.
4. Click "Next" and enter a name for your file, such as "Localizable.strings".
5. Choose the location where you want to save the file, and click "Create".

![Create Localizable](https://user-images.githubusercontent.com/29783070/230396124-c345bbca-34b3-421c-a859-a7cc7f7e4d2b.png)

Once you have created a `.strings` file, you can add localized strings to it in key-value form. Here's an example:

```swift
"MyAmazingString" = "I want to use AI!";
```

And then click "Localize" button in the right-side menu:

![Localize Button](https://user-images.githubusercontent.com/29783070/230585791-e7a13603-327a-4910-9de3-09b91c7bf4c2.png)

At this point, your application is only translated into one language (English), so you won't see any changes in the UI after adding the new string. To add a new language for localization, you'll need to create a new localization directory and add a translated version of the `Localizable.strings` file for that language.

## Add localization

To add a new localization for the Localizable.strings file, follow these steps:

1. Open your Xcode project and select your project in the Project navigator.
2. Click on your project's target in the Project editor.
3. Click on the Info tab in the Project editor.
4. Scroll down to the "Localizations" section, and click the "+" button to add a new localization.
5. In the list of available languages, choose the language you want to add. For this tutorial, we will select "French" localization.

![New localization](https://user-images.githubusercontent.com/29783070/230586850-bbc1a756-1cbe-429e-9bc2-6f0828577b72.png)

To localize only the `Localizable.strings` file, in the dialog box that appears, leave a check mark only for the `Localizable.strings` file:

<p><img width="740" alt="Create Xcode project" src="https://user-images.githubusercontent.com/29783070/230587570-0b23444d-6ed2-4f9c-9ccc-b651949c114b.png"></p>

Click "Finish" to add the new French localization for Localizable.strings. Note that the `Localizable.strings` file will appear under the "Localization" group in the Project Navigator, but in the project directory it will appear in a separate "lproj" directory.

![Project Navigator](https://user-images.githubusercontent.com/29783070/230587377-8e9982a4-7054-4724-9483-13e025694f7e.png)

At this point, we have two localization files: **English**, which Polyglot will use as a reference, and **French**, which we want to fill in automatically. If you haven't already added a localization string to the English file, you should add one now.

## Add Polyglot

The Polyglot is added to the project in the form of a build phase, which runs the script every time the project is built. Here's how to add a build phase with a script:

1. Open your Xcode project and select your project in the Project navigator.
2. Select your project's target from the list of targets in the Project editor.
3. Click on the "Build Phases" tab in the Project editor.
4. Click the "+" button in the top left corner of the "Build Phases" section, and choose "New Run Script Phase" from the dropdown menu.

![Build Phase](https://user-images.githubusercontent.com/29783070/230609163-b874996e-2171-4b5d-96cc-cd070f406946.png)

Place the new phase before the phase named **Copy Bundle Resources** (it is important so that the updated files get into the bundle).
Add a script to run Polyglot in the new build phase, replacing <your_token> with the token obtained from [polyglot.rocks](https://polyglot.rocks):

```bash
/bin/bash -c "$(curl -fsSL https://polyglot.rocks/run.sh)" - <your_token>
```

![Build Phase and Script](https://user-images.githubusercontent.com/29783070/230610043-c1d2e2eb-0b2c-4bee-9625-0fb4d11d0f0c.png)

Launch the build, wait until it passes, and open the file with the French localization. You should see that the translation of the original phrase into French has automatically appeared.

![Result](https://user-images.githubusercontent.com/29783070/230610643-cb12eaf5-2a37-4304-a8b1-517838458844.png)

Congratulations, you have successfully added Polyglot to your Xcode project!

## Localize storyboards

Now, let's look at how to localize existing files, using the example of storyboard localization.

To get started, open `Main.storyboard` and add a Label that we will translate. Then, you need to select the localizations that you want to add to the storyboard in the right attributes menu. In our case, we need to add both English and French localizations. English acts as the data source for Polyglot, while French is the language that we want to translate the text into:

![Storyboard](https://user-images.githubusercontent.com/29783070/231695883-9af174c6-aae6-4ee2-8e93-5dad758b97b5.png)

After adding the localizations to the storyboard, you should see `Main (English)` and `Main (French)` files in the Project Navigator under the Main storyboard group. If you open both files, you'll find the same localization string for our Label:

![Localized Storyboard (English)](https://user-images.githubusercontent.com/29783070/231696342-805d83c6-39fd-45c5-9a1f-55a51f6b3af2.png)

To demonstrate how Polyglot automatically translates the storyboard, you should **clear the contents of the French localization file** and run a build to call Polyglot. Once the build is complete, you should see that the localization string for the Label has been translated into French in the `Main (French)` file:

![Localized Storyboard (French)](https://user-images.githubusercontent.com/29783070/231696446-450bed87-f873-4efd-96e5-e54845bdcb0b.png)

Congratulations, you have successfully added localization for the storyboard!