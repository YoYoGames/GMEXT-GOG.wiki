<a id="top"></a>

# **Apps**

This a module that manages application activities.

## Functions

The following functions are provided to interact with this module:

* [GOG_Apps_GetCurrentGameLanguage](apps#gog_apps_getcurrentgamelanguage)
* [GOG_Apps_IsDlcInstalled](apps#gog_apps_isdlcinstalled)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Apps_GetCurrentGameLanguage

This function returns the current game language for the given product ID.

<br>

**Syntax:**

> ```gml
> GOG_Apps_GetCurrentGameLanguage(productID)
> ```

|Argument|Type|Description|
|----|----|----|
|productID|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the game or DLC to check.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _language = GOG_Apps_GetCurrentGameLanguage(productID);
```
The code sample above will return the current game language for the provided product identifier.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Apps_IsDlcInstalled

This function checks if the specified DLC is installed.

<br>

**Syntax:**

> ```gml
> GOG_Apps_IsDlcInstalled(productID)
> ```

|Argument|Type|Description|
|----|----|----|
|productID|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the DLC to check.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if(GOG_Apps_IsDlcInstalled(productID))
{
    //Do something with this DLC
}
```
The code sample above will check if a given DLC is installed. The developer can then decide what should be done if it is.

<br>

<br>