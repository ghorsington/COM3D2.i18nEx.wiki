# UI translations

UI translations are handled by I2LocalizationManager. With them you can translate some UI elements, like yotogi skills, yotogi commands and subtitles for songs. 

## General format

All UI translations are put into `i18nEx/<Language>/UI` folder.  
Inside the folder, all translations are separated into subfolders called *translation units*. The name of the translation units determine the order in which the UI translations are loaded. Units are loaded in lexicographical order: for instance, the translations in unit with name `0_unit` override the translations in unit `1_unit`.

Inside each translation unit, all translations are separated into `.csv` files called *categories*. CSV files are simple [Comma Separated Values](https://fi.wikipedia.org/wiki/CSV) and can be edited either with Notepad or separate tools like LibreOffice Calc.

Inside each CSV file **the first line must be the following**:

```
Key,Type,Desc,Japanese,English
```

Next, every translation is on a separate row following the format:

```
<Key>,Text,<Description>,<Japanese>,<Translation>
```

Explanation of each item:

* `<Key>`: the main translation term for the text. In game, each UI element references the translation using a *translation term* in format `<Category>/<Key>` where `<Category>` is the name of the `.csv` file that has the key.
* `<Description>`: An *optional* description of the term. Not used by the game; only for translators.
* `<Japanese>`: The text that should be shown when Japanese is selected as the UI language in-game.
* `<Translation>`: The text that should be shown when the other language is selected as the UI language.

### Some examples

* The translation for term `Config/VR/VR空間優先` is located in `Config.csv` and its key is `VR/VR空間優先`.
* The translation for term `YotogiSkillName/MP全身洗い` is located in `YotogiSkillName.csv` and its key is `MP全身洗い`.

## How to translate specific items

The game uses specific translation format for some items. Here are guides how to add some specific translations

### Yotogi skills

**Yotogi skill names** are defined in `YotogiSkillName.csv`. Each key is the *Japanese name of the skill* as defined in `yotogi_skill_list.nei` (in `csv.arc`).  

**Yotogi skill commands** are defined in `YotogiSkillCommand.csv`. Each key is the *Japanese name of the command* as defined in `yotogi_skill_command_data.nei` (in `csv.arc`).

### Clothes, accessories, other parts

UI translations allow you to specify translations for the *name* and the *description* of each item.  
To translate an item, define two translation items in `<item_category>.csv`:  
```
<menu_name>|info,Text,,,<item_info>
<menu_name>|name,Text,,,<item_title>
```

Here:

* `<item_category>` is the category where the item belongs in-game (for example `accashi`, `acchat`, `eye`, etc...). You can obtain the data from the item's `.menu` file
* `<menu_name>` is the name of the `.menu` file excluding the file extensions. For example, for `_i_accashi_del.menu`, `<menu_name>` is `_i_accashi_del`. 
* `<item_info>` is the description of the item. You can obtain the Japanese one from the `.menu` file.
* `<item_title>` is the name of the item itself. You can obtain the Japanese one from the `.menu` file.
