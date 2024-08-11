# Editor UI

![Image of how display ingame](https://github.com/user-attachments/assets/7d49b0de-a07b-41c8-b70d-e72308f2f3c2)
Has some built-in features to help the player.

## Syncronization

If press the button "Sync" will ask to syncronize the code of the building with a file. With this we can edit the code freely in the file, and will change in the editor (only will edit if the editor ingame is open, if you close, it will update automaticly if you open the editor again).

## Search Classes

If press the button "Search Classes", will open a menu with a search bar where you can search for classes.
You can open the menu too pressing `f1`, in this way the editor will copy the last word behind the cursor and automaticly put in the search bar.

![image](https://github.com/user-attachments/assets/6a701ab8-bac4-4c6c-b8f2-bda707b7850e)

### Search Bar

Localizated at the top of the dialog.
Contains 2 buttons:
-Copy Button: to copy the text to the clipboard.
-Send Button: to send the text to the code.

and has the search Bar where you can search almost anything,
its not possible to use the character space and not the parentesis, to avoid running functions that could break the game by accident.

### Search Results
Localizated at the left.
Contains the results from the search, all properties from the class searched with some information.

**Green Eye**/**Red Eye**: If exist the property in the object or not, sometimes the property is not available, maybe because its from an instance and you are using class, it's privated or rhino bug.
**Method/Field/Unknown**: If is a method, a instance or is a value that don't exist in the original class (majority of times is the rhyno messing with getters and setters).

All the results can be selected from arrows and can be selected to the search-bar (enter) or send directly to the code (ctrl - enter).

### Information

Localizated at the right-center
Contains informations about the class/method/value selected and has a documentation button, that sends to the [Mindustry Documentation](https://mindustrygame.github.io/docs/index.html) or [Java Documentation](https://docs.oracle.com/en/java/javase/16/docs/api/index.html).

### Filter

Can filter only the results accesssible, method or/and fields.

# Testers Configuration

## SafeMode