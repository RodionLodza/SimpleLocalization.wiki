## How to install?
Download [SimpleLocalization.unitypackage](https://github.com/RodionLodza/SimpleLocalization/blob/master/SimpleLocalization.unitypackage) and using UnityPackageManager.

## Configuration
After importing the plugin into your project, you need to configure the plugin. To do this, open the editor window `Tools\SimpleLocalizator`. Editor window has four tabs: Settings, Loading, Parsing, Testing.

### Settings tab
In the settings tab, you need:
* Provide links to Google Docs with translations (documents must be shared).
* Configure the timeout for downloading files with translations.
* Configure the type of translation `Downloading type` in the game. You can read more about this on this page.
* Configure the type of translation `Downloading type when building a project` (preprocess). You can read more about this on this page.

**Don't forget to save all settings**. The settings are stored in the LocalizatorSettings.json file in the resources folder.

### Loading tab
In loading tab you can download translations (development or release sheet) manually.

**Important!** If you are using `Downloading type` as `Manual In Editor` you need download the translations before using the localizator.