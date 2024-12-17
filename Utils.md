<a id="top"></a>

# **Utils**

This is a module for managing various aspects of the framework (i.e.: overlay, images, services...).

## Functions

The following functions are provided to interact with this module:

* [GOG_Utils_DisableOverlayPopups](utils#gog_utils_disableoverlaypopups)
* [GOG_Utils_GetGogServicesConnectionState](utils#gog_utils_getgogservicesconnectionstate)
* [GOG_Utils_GetImageRGBA](utils#gog_utils_getimagergba)
* [GOG_Utils_GetImageSize](utils#gog_utils_getimagesize)
* [GOG_Utils_GetOverlayState](utils#gog_utils_getoverlaystate)
* [GOG_Utils_IsOverlayVisible](utils#gog_utils_isoverlayvisible)
* [GOG_Utils_ShowOverlayWithWebPage](utils#gog_utils_showoverlaywithwebpage)

## Constants

This module exposes the following constants:

* [OverlayState](utils#overlaystate)
* [ServicesConnectionState](utils#servicesconnectionstate)

## Structs

This module offers a collection of structs, which serve as custom data models for organizing and structuring data. Explore the provided structs to better understand the relationships between data elements and simplify your data manipulation tasks.

* [Size](utils#size)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Utils_DisableOverlayPopups

This function disables overlay pop-up notifications.
It hides overlay pop-up notifications based on the group specified below:

* `"chat_message"` - New chat messages received.
* `"friend_invitation"` - Friend request received, new user added to the friend list.
* `"game_invitation"` - Game invitation sent or received.

> [!NOTE]
>
>  For this call to work, the overlay needs to be initialized first. To check whether the overlay is initialized successfully, call [GOG_Utils_GetOverlayState](utils#gog_utils_getoverlaystate).

<br>

**Syntax:**

> ```gml
> GOG_Utils_DisableOverlayPopups(popupGroup)
> ```

|Argument|Type|Description|
|----|----|----|
|popupGroup|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the notification pop-up group.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GOG_Utils_DisableOverlayPopups("chat_message");
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Utils_GetGogServicesConnectionState

This function returns the current state of the connection to GOG services, see [ServicesConnectionState](utils#servicesconnectionstate).

<br>

**Syntax:**

> ```gml
> GOG_Utils_GetGogServicesConnectionState()
> ```

<br>

 <br>

<br>

**Returns:**

> [ServicesConnectionState](utils#servicesconnectionstate)

<br>

**Example:**

```gml
GOG_Utils_GetGogServicesConnectionState();
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Utils_GetImageRGBA

This function reads the image of a specified ID into a buffer.

> [!NOTE]
>
>  The size of the output buffer will be 4 * height * width (see function [GOG_Utils_GetImageSize](utils#gog_utils_getimagesize)).

> [!WARNING]
>
>  This function creates a new buffer everytime it is called, unless a buffer is already specified. You need to ensure you correctly delete the buffer when you don't need it anymore using the [buffer_delete](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Buffers/buffer_delete.htm) function. Failing to do so will result in memory leaks.

<br>

**Syntax:**

> ```gml
> GOG_Utils_GetImageRGBA(imageID, bufferID=undefined, byteOffset=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|imageID|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the image.|
|bufferID|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|OPTIONAL: use an existing buffer instead of allocating a new one|
|byteOffset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|OPTIONAL: write data to a specific offset in the buffer|

<br>

 <br>

<br>

**Returns:**

> [Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)

<br>

**Example:**

```gml
var _buff = GOG_Utils_GetImageRGBA(imageID);

var _size = buffer_get_size(_buff);
var _L = sqrt(_size / 4);

surf = surface_create(_L, _L);
buffer_set_surface(_buff, _surf, 0);

buffer_delete(_buff);
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Utils_GetImageSize

This function reads the width and height of the image of a specified ID.

<br>

**Syntax:**

> ```gml
> GOG_Utils_GetImageSize(imageID)
> ```

|Argument|Type|Description|
|----|----|----|
|imageID|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the image.|

<br>

 <br>

<br>

**Returns:**

> [Size](utils#size)

<br>

**Example:**

```gml
var _struct = GOG_Utils_GetImageSize(imageID);
var _width = _struct.width;
var _height = _struct.height;
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Utils_GetOverlayState

This function returns the current state of the overlay.

<br>

**Syntax:**

> ```gml
> GOG_Utils_GetOverlayState()
> ```

<br>

 <br>

<br>

**Returns:**

> [OverlayState](utils#overlaystate)

<br>

**Example:**

```gml
if(GOG_Utils_GetOverlayState() == GOG_OVERLAY_STATE_INITIALIZED)
{
   //Overlay initialized, do something
}
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Utils_IsOverlayVisible

This function returns the current visibility of the overlay.

<br>

**Syntax:**

> ```gml
> GOG_Utils_IsOverlayVisible()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if(GOG_Utils_IsOverlayVisible())
{
   //Overlay visible, do something
}
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Utils_ShowOverlayWithWebPage

This function shows a web page in the overlay.

<br>

**Syntax:**

> ```gml
> GOG_Utils_ShowOverlayWithWebPage(url)
> ```

|Argument|Type|Description|
|----|----|----|
|url|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The URL address of a specified web page with the limit of 2047 bytes.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GOG_Utils_ShowOverlayWithWebPage("https://gamemaker.io");
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# OverlayState

These constants represent the currect overlay state.

These constants are referenced by the following functions:

* [GOG_Utils_GetOverlayState](utils#gog_utils_getoverlaystate)

<br>

|Member|Description|
|----|----|
|`GOG_OVERLAY_STATE_UNDEFINED`|Overlay state is undefined.|
|`GOG_OVERLAY_STATE_NOT_SUPPORTED`|Overlay is not supported.|
|`GOG_OVERLAY_STATE_DISABLED`|Overlay is disabled by the user in the Galaxy Client.|
|`GOG_OVERLAY_STATE_FAILED_TO_INITIALIZE`|Galaxy Client failed to initialize the overlay or inject it into the game.|
|`GOG_OVERLAY_STATE_INITIALIZED`|Overlay has been successfully injected into the game.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ServicesConnectionState

These constants represent the current state of the services connection.

These constants are referenced by the following functions:

* [GOG_Utils_GetGogServicesConnectionState](utils#gog_utils_getgogservicesconnectionstate)

<br>

|Member|Description|
|----|----|
|`GOG_SERVICES_CONNECTION_STATE_UNDEFINED`|Connection state is undefined.|
|`GOG_SERVICES_CONNECTION_STATE_CONNECTED`|Connection to the GOG services has been established.|
|`GOG_SERVICES_CONNECTION_STATE_DISCONNECTED`|Connection to the GOG services has been lost.|
|`GOG_SERVICES_CONNECTION_STATE_AUTH_LOST`|Connection to the GOG services has been lost due to lose of peer authentication.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Size

This struct contains an image's size

This struct is referenced by the following functions:

* [GOG_Utils_GetImageSize](utils#gog_utils_getimagesize)

<br>

|Member|Type|Description|
|----|----|----|
|width|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The width of the image.|
|height|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The height of the image.|

<br>