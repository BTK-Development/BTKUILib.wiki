There's a few less documented features and functionality with BTKUILib, I'll try to keep some of them listed here as they pop up.

 - PlayerSelectPage
   - This can be accessed from [[QuickMenuAPI]] and lets you create categories that appear on the user selection menu when a user is selected

 - MiscPage
   - This can accessed from [[QuickMenuAPI]] and gives mods that don't require their own entire tab a place to put a category with their buttons, when a mod uses it the tab will automatically appear.

 - How do I use icons?
   - To use icons you first need to "prepare" the icon, you can find this function [here](https://github.com/BTK-Development/BTKUILib/wiki/QuickMenuAPI#prepareiconmodname-iconname-resourcestream), this function takes your stream from an Embedded resource and exports it to the correct folder by mod name, which then can be used within the UI properly

 - Using existing tabs
   - BTKUILib allows you to use existing tabs in other mods, so if you have multiple mods that need UI elements you can have them all "create" the same root menu, that root menu will be shared between them all.

 - 