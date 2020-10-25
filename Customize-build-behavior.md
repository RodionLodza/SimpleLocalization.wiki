On the Settings tab, you can configure `PreprocessBuildDownloadingType` ([about Unity preprocess](https://docs.unity3d.com/ScriptReference/Build.IPreprocessBuildWithReport.OnPreprocessBuild.html)).

There are several preprocess build downloading typies:
1. **NotUse** - translations are not downloaded before building.
2. **OnlyDevelopmentBuild** - translations are downloaded only for the development version.
3. **OnlyReleaseBuild** - translations are downloaded only for the release version.
4. **AnyBuild** - translations are downloaded for any build.

**Important!** Localizator uses different links of google tables for release and development versions. For example, if you are building a development build, then only the translations will be downloaded via the development link.

![0](https://github.com/RodionLodza/SimpleLocalization/blob/master/WikiImages/settings_tab.png)