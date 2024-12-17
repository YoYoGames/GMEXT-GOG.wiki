<a id="top"></a>

# **Management**

This a module that contains a couple of general management functions.

## Functions

The following functions are provided:

* [GOG_GetError](management#gog_geterror)
* [GOG_ProcessData](management#gog_processdata)

## Structs

The following structs can be used:

* [Error](management#error)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_GetError

This function retrieves the error connected with the last API call on the local thread.

> [!NOTE]
>
>  If there was no error the return struct will be empty.

<br>

**Syntax:**

> ```gml
> GOG_GetError()
> ```

<br>

 <br>

<br>

**Returns:**

> [Error](management#error)

<br>

**Example:**

```gml
var error = GOG_GetError();
if (variable_struct_names_count(error) != 0)
{
    var _type = error.Type;
    var _message = error.Msg;
    var _name = error.Name;
}
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_ProcessData

This function should be called each frame while the GOG extension is active. It's recommended to use a persistent Controller object that is created or placed in the first room and this call is in the [Step Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm).

<br>

**Syntax:**

> ```gml
> GOG_ProcessData()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GOG_ProcessData();
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Error

A struct containing error information

This struct is referenced by the following functions:

* [GOG_GetError](management#gog_geterror)

<br>

|Member|Type|Description|
|----|----|----|
|Type|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The type of the error.|
|Msg|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message.|
|Name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the error.|

<br>