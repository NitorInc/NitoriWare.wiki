**NitorInc. will be entirely localized. The microgame commands and names are automatically handled by the game code, but if you need in-game text or an extra command, or if you're programming something outside of microgames, then follow this guide:**

### How it works
* Localized text is gotten using keys corresponding to a text value that varies by language.
* All keys and their corresponding values are in the [Localization Sheet](https://docs.google.com/spreadsheets/d/1mN7SnA_Qk8O2ilwlHSSKB_-nN38OsoAUFfSUpO3C3A8), which includes multiple sub-sheets.
* Keys for extra microgame text are formatted "microgame.[Microgame ID].[key]", all of which are found in the [Microgame Text](https://docs.google.com/spreadsheets/d/1mN7SnA_Qk8O2ilwlHSSKB_-nN38OsoAUFfSUpO3C3A8/edit#gid=1268038370) section of the sheet.
* Notify me if you use text so I can add a new key to the localization sheet.

### Getting localized text from a script
* To get localized text from a script, call TextHelper.getLocalizedText(string, string) or TextHelper.getLocalizedMicrogameText(). The former will require you to enter the whole key, but the latter works only in microgames and will automatically prefix "microgame.[ID].", saving you from typing it.
* The first string argument is the key for the text. The second is the default string to return if the key isn't found.

### Localizing a text component
* If you have a TextMesh or Text component, attach a LocalizedText instance to it. For microgames, it's recommended to set the Key Prefix to "Current Microgame" so you won't need to specify "microgame.[ID]." in the key.
* LocalizedText will edit the text automatically and will do nothing if no string with that key is found.
* LocalizedText.setKey() can be used to change the text from a new key value.

### Localizing a second microgame command
* If you need to display an extra command mid-game, use MicrogameController.instance.displayLocalizedCommand(key, defaultValue). This function will also automaticaly add the "microgame.[ID]." so don't include that in your key string.

### Updating localization files
* for any of the above methods, the player will log a warning if the key isn't found, which is to be expected if the key hasn't been updated from the google sheet yet.
* **Updating text in repo (Windows only)**: To update localization from the Google Sheet to test in your game, run the external program "Localization Updater/NitorIncLocalizationUpdater.exe" in the repo's base. If you are on a microgame branch, do NOT submit the updated localization strings in your PR.
* **Updating text in Discord server**: Use the \`localize KappaTech command in the server (you can also DM the bot). Use "\`localize" for a .zip with all updated languages, or "\`localize [Language]" for a specific language, then move the language files into Assets/StreamingAssets/Languages" in the repo.