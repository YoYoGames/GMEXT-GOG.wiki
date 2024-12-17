<a id="top"></a>

# **User**

This is a module for handling the user account.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [GOG_User_DeleteUserData](user#gog_user_deleteuserdata)
* [GOG_User_GetAccessToken](user#gog_user_getaccesstoken)
* [GOG_User_GetGalaxyID](user#gog_user_getgalaxyid)
* [GOG_User_GetRefreshToken](user#gog_user_getrefreshtoken)
* [GOG_User_GetSessionID](user#gog_user_getsessionid)
* [GOG_User_GetUserData](user#gog_user_getuserdata)
* [GOG_User_GetUserDataByIndex](user#gog_user_getuserdatabyindex)
* [GOG_User_GetUserDataCount](user#gog_user_getuserdatacount)
* [GOG_User_IsLoggedOn](user#gog_user_isloggedon)
* [GOG_User_IsUserDataAvailable](user#gog_user_isuserdataavailable)
* [GOG_User_ReportInvalidAccessToken](user#gog_user_reportinvalidaccesstoken)
* [GOG_User_RequestUserData](user#gog_user_requestuserdata)
* [GOG_User_SetUserData](user#gog_user_setuserdata)
* [GOG_User_SignedIn](user#gog_user_signedin)
* [GOG_User_SignInAnonymous](user#gog_user_signinanonymous)
* [GOG_User_SignInAnonymousTelemetry](user#gog_user_signinanonymoustelemetry)
* [GOG_User_SignInCredentials](user#gog_user_signincredentials)
* [GOG_User_SignInGalaxy](user#gog_user_signingalaxy)
* [GOG_User_SignInLauncher](user#gog_user_signinlauncher)
* [GOG_User_SignInServerKey](user#gog_user_signinserverkey)
* [GOG_User_SignInToken](user#gog_user_signintoken)
* [GOG_User_SignOut](user#gog_user_signout)

## Structs

This module offers a collection of structs, which serve as custom data models for organizing and structuring data. Explore the provided structs to better understand the relationships between data elements and simplify your data manipulation tasks.

* [GalaxyID](user#galaxyid)
* [KeyValuePair](user#keyvaluepair)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_User_DeleteUserData

This function clears a property of user data storage.
This is an asynchronous function that will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> [!WARNING]
>
>  REQUIREMENT Retrieve the user data first by calling [GOG_User_RequestUserData](user#gog_user_requestuserdata).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GOG_User_DeleteUserData(key)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the property of the user data storage.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"GOG_User_DeleteUserData"`|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_User_DeleteUserData("weapon");
```
The code sample above starts a task for deleting user data, which results can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "GOG_User_DeleteUserData")
{
    if (ds_map_exists(async_load, "error"))
    {
        show_debug_message(async_load[?"error"]);
        exit;
    }
    show_debug_message("DeleteUserData SUCCESS");
}
```
This code sample provides an example of handling the returned callback data.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_User_GetAccessToken

This function returns the access token for current session.

<br>

**Syntax:**

> ```gml
> GOG_User_GetAccessToken()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _accessToken = GOG_User_GetAccessToken();
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_User_GetGalaxyID

This function returns the ID of the user, provided that the user is signed in.

<br>

**Syntax:**

> ```gml
> GOG_User_GetGalaxyID()
> ```

<br>

 <br>

<br>

**Returns:**

> [GalaxyID](user#galaxyid)

<br>

**Example:**

```gml
var _myUsedID = GOG_User_GetGalaxyID();
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_User_GetSessionID

This function returns the ID of current session.

<br>

**Syntax:**

> ```gml
> GOG_User_GetSessionID()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _sessionID = GOG_User_GetSessionID();
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_User_GetRefreshToken

This function returns the refresh token for the current version.

<br>

**Syntax:**

> ```gml
> GOG_User_GetRefreshToken()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _refreshToken = GOG_User_GetRefreshToken();
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_User_GetUserData

This function returns an entry from the data storage of current user.

> [!WARNING]
>
>  REQUIREMENT Retrieve the user data first by calling [GOG_User_RequestUserData](user#gog_user_requestuserdata).

<br>

**Syntax:**

> ```gml
> GOG_User_GetUserData(key, userID=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the property of the user data storage.|
|userID|[GalaxyID](user#galaxyid)|The ID of the user. It can be omitted when reading own data.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _data = GOG_User_GetUserData("data", GOG_User_GetGalaxyID());
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_User_GetUserDataByIndex

This function returns a property from the user data storage by index.

> [!WARNING]
>
>  REQUIREMENT Retrieve the user data first by calling [GOG_User_RequestUserData](user#gog_user_requestuserdata).

<br>

**Syntax:**

> ```gml
> GOG_User_GetUserDataByIndex(index, userID=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index as an integer in the range of [0, number of entries].|
|userID|[GalaxyID](user#galaxyid)|The ID of the user. It can be omitted when reading own data.|

<br>

 <br>

<br>

**Returns:**

> [KeyValuePair](user#keyvaluepair)

<br>

**Example:**

```gml
for(var a = 0 ; a < GOG_User_GetUserDataCount(GOG_User_GetGalaxyID()) ; a ++ )
    draw_text(100, 220 + a*30, GOG_User_GetUserDataByIndex(a, GOG_User_GetGalaxyID()));
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_User_GetUserDataCount

This function returns the number of entries in the user data storage.

> [!WARNING]
>
>  REQUIREMENT Retrieve the user data first by calling [GOG_User_RequestUserData](user#gog_user_requestuserdata).

<br>

**Syntax:**

> ```gml
> GOG_User_GetUserDataCount(userID=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](user#galaxyid)|The ID of the user. It can be omitted when reading own data.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
for(var a = 0 ; a < GOG_User_GetUserDataCount(GOG_User_GetGalaxyID()) ; a ++ )
    draw_text(100, 220 + a*30, GOG_User_GetUserDataByIndex(a, GOG_User_GetGalaxyID()));
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_User_IsLoggedOn

This function checks if the user is logged on to Galaxy backend services.

<br>

**Syntax:**

> ```gml
> GOG_User_IsLoggedOn()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if(GOG_User_IsLoggedOn())
{
   //User is logged, do something...
}
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_User_IsUserDataAvailable

This function checks if user data exists.

> [!WARNING]
>
>  REQUIREMENT Retrieve the user data first by calling [GOG_User_RequestUserData](user#gog_user_requestuserdata).

<br>

**Syntax:**

> ```gml
> GOG_User_IsUserDataAvailable(userID=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](user#galaxyid)|The ID of the user. It can be omitted when reading own data.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if(GOG_User_IsUserDataAvailable())
{
   //User data is available, do something
}
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_User_ReportInvalidAccessToken

This function reports the current access token as no longer working.

<br>

**Syntax:**

> ```gml
> GOG_User_ReportInvalidAccessToken(accessToken, info)
> ```

|Argument|Type|Description|
|----|----|----|
|accessToken|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The invalid access token.|
|info|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Additional information.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GOG_User_ReportInvalidAccessToken(accessToken, "A hacker wanna be...");
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_User_RequestUserData

This function retrieves/refreshes user data storage.
This is an asynchronous function that will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GOG_User_RequestUserData(userID=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](user#galaxyid)|The ID of the user. It can be omitted when reading own data.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"GOG_User_RequestUserData"`|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_User_RequestUserData("BestScoresLeaderboard");
```
The code sample above starts a task for requesting user data, which results can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "GOG_User_RequestUserData")
{
    show_debug_message("RequestUserData SUCCESS");
}
```
This code sample provides an example of handling the returned callback data.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_User_SetUserData

This function creates or updates an entry in the user data storage.

> [!WARNING]
>
>  REQUIREMENT Retrieve the user data first by calling [GOG_User_RequestUserData](user#gog_user_requestuserdata).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GOG_User_SetUserData(key, value)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the property of the user data storage with the limit of 1023 bytes.|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value of the property to set with the limit of 4095 bytes.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"GOG_User_SetUserData"`|
|userID|[GalaxyID](user#galaxyid)|The ID of the user.|

<br>

**Example:**

```gml
GOG_User_SetUserData("weapon", "sword");
```
The code sample above starts a task for setting user data, which results can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "GOG_User_SetUserData")
{
    show_debug_message("User data was set for user {0}", async_load[? "userID"]);
}
```
This code sample provides an example of handling the returned callback data.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_User_SignedIn

This function checks if the user is signed in to Galaxy.
The user should be reported as signed in as soon as the authentication process is finished.
If the user is not able to sign in or gets signed out, there might be either a networking issue or a limited availability of Galaxy backend services.
After loosing authentication the user needs to sign in again in order for the Galaxy Peer to operate.

<br>

**Syntax:**

> ```gml
> GOG_User_SignedIn()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if(GOG_User_SignedIn())
{
   //user signed in, do something
}
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_User_SignInAnonymous

This function authenticates the Galaxy Game Server anonymously.
This is an asynchronous function that will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GOG_User_SignInAnonymous()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"GOG_User_SignInAnonymous"`|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_User_SignInAnonymous();
```
The code sample above starts a task for signing in anonymously, which results can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "GOG_User_SignInAnonymous")
{
    if (ds_map_exists(async_load, "error"))
    {
        show_debug_message(async_load[?"error"]);
        exit;
    }

    show_debug_message("SignInAnonymous SUCCESS");
}
```
This code sample provides an example of handling the returned callback data.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_User_SignInAnonymousTelemetry

This function authenticates the Galaxy Peer anonymously.
This authentication method enables the peer to send anonymous telemetry events.
This is an asynchronous function that will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GOG_User_SignInAnonymousTelemetry()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"GOG_User_SignInAnonymousTelemetry"`|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message; only if the request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_User_SignInAnonymousTelemetry();
```
The code sample above starts a task for signing in anonymously (with anonymous telemetry), which results can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "GOG_User_SignInAnonymousTelemetry")
{
    if (ds_map_exists(async_load, "error"))
    {
        show_debug_message(async_load[?"error"]);
        exit;
    }

    show_debug_message("SignInAnonymousTelemetry SUCCESS");
}

```
This code sample provides an example of handling the returned callback data.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_User_SignInCredentials

This function authenticates the Galaxy Peer with specified user credentials.
This is an asynchronous function that will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GOG_User_SignInCredentials(login, password)
> ```

|Argument|Type|Description|
|----|----|----|
|login|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's login.|
|password|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's password.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"GOG_User_SignInCredentials"`|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_User_SignInServerKey(refreshToken);
```
The code sample above starts a task for signing in with credentials, which results can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "GOG_User_SignInCredentials")
{
    if (ds_map_exists(async_load, "error"))
    {
        show_debug_message(async_load[?"error"]);
        exit;
    }

    show_debug_message("SignInToken SUCCESS");
}
```
This code sample provides an example of handling the returned callback data.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_User_SignInGalaxy

This function authenticates the Galaxy Peer based on Galaxy Client authentication.
This is an asynchronous function that will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GOG_User_SignInGalaxy(requireOnline=undefined, timeout=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|requireOnline|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|OPTIONAL: Indicates if sing in with Galaxy backend is required.|
|timeout|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|OPTIONAL: How much time to wait until giving up the login process|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"GOG_User_SignInGalaxy"`|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_User_SignInGalaxy(false, 4); // don't require online, wait at least 4 seconds before giving up
```
The code sample above starts a task for signing in with galaxy client authentication, which results can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "GOG_User_SignInGalaxy")
{
    if (ds_map_exists(async_load, "error"))
    {
        show_debug_message(async_load[?"error"]);
        exit;
    }

    show_debug_message("SignInGalaxy SUCCESS");
}
```
This code sample provides an example of handling the returned callback data.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_User_SignInLauncher

This function authenticates the Galaxy Peer based on launcher authentication.
This is an asynchronous function that will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GOG_User_SignInLauncher()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"GOG_User_SignInLauncher"`|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_User_SignInLauncher();
```
The code sample above starts a task for signing in with launcher authentication, which results can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "GOG_User_SignInLauncher")
{
    if (ds_map_exists(async_load, "error"))
    {
        show_debug_message(async_load[?"error"]);
        exit;
    }

    show_debug_message("SignInLauncher SUCCESS");
}

```
This code sample provides an example of handling the returned callback data.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_User_SignInServerKey

This function authenticates the Galaxy Peer with a specified server key.
This is an asynchronous function that will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GOG_User_SignInServerKey(key)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The server key.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"GOG_User_SignInServerKey"`|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_User_SignInServerKey(key);
```
The code sample above starts a task for signing in using a server key, which results can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "GOG_User_SignInServerKey")
{
    if (ds_map_exists(async_load, "error"))
    {
        show_debug_message(async_load[?"error"]);
        exit;
    }

    show_debug_message("SignInServerKey SUCCESS");
}
```
This code sample provides an example of handling the returned callback data.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_User_SignInToken

This function authenticates the Galaxy Peer with refresh token.
This is an asynchronous function that will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GOG_User_SignInToken(refreshToken)
> ```

|Argument|Type|Description|
|----|----|----|
|refreshToken|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The refresh token obtained from Galaxy login page.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"GOG_User_SignInToken"`|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_User_SignInToken(refreshToken);
```
The code sample above starts a task for signing in using a refresh token, which results can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "GOG_User_SignInToken")
{
    if (ds_map_exists(async_load, "error"))
    {
        show_debug_message(async_load[?"error"]);
        exit;
    }

    show_debug_message("SignInToken SUCCESS");
}
```
This code sample provides an example of handling the returned callback data.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_User_SignOut

This function signs the Galaxy Peer out.

<br>

**Syntax:**

> ```gml
> GOG_User_SignOut()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GOG_User_SignOut();
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GalaxyID

This structure represents a GOG ID (User or Lobby) and is used all across the GOG API as either a return value or function argument.

> [!WARNING]
>
>  These values shouldn't be used or changed and are to be passed back into the extension to perform the desired actions.

This struct is referenced by the following functions:

* [GOG_Friends_DeleteFriend](friends#gog_friends_deletefriend)
* [GOG_Friends_FindUser](friends#gog_friends_finduser)
* [GOG_Friends_GetFriendAvatarImageID](friends#gog_friends_getfriendavatarimageid)
* [GOG_Friends_GetFriendAvatarImageRGBA](friends#gog_friends_getfriendavatarimagergba)
* [GOG_Friends_GetFriendAvatarUrl](friends#gog_friends_getfriendavatarurl)
* [GOG_Friends_GetFriendByIndex](friends#gog_friends_getfriendbyindex)
* [GOG_Friends_GetFriendPersonaName](friends#gog_friends_getfriendpersonaname)
* [GOG_Friends_GetFriendPersonaState](friends#gog_friends_getfriendpersonastate)
* [GOG_Friends_GetRichPresence](friends#gog_friends_getrichpresence)
* [GOG_Friends_GetRichPresenceByIndex](friends#gog_friends_getrichpresencebyindex)
* [GOG_Friends_GetRichPresenceCount](friends#gog_friends_getrichpresencecount)
* [GOG_Friends_GetRichPresenceKeyByIndex](friends#gog_friends_getrichpresencekeybyindex)
* [GOG_Friends_IsFriend](friends#gog_friends_isfriend)
* [GOG_Friends_IsFriendAvatarImageRGBAAvailable](friends#gog_friends_isfriendavatarimagergbaavailable)
* [GOG_Friends_IsUserInformationAvailable](friends#gog_friends_isuserinformationavailable)
* [GOG_Friends_IsUserInTheSameGame](friends#gog_friends_isuserinthesamegame)
* [GOG_Friends_RequestRichPresence](friends#gog_friends_requestrichpresence)
* [GOG_Friends_RequestUserInformation](friends#gog_friends_requestuserinformation)
* [GOG_Friends_RespondToFriendInvitation](friends#gog_friends_respondtofriendinvitation)
* [GOG_Friends_SendFriendInvitation](friends#gog_friends_sendfriendinvitation)
* [GOG_Friends_SendInvitation](friends#gog_friends_sendinvitation)
* [GOG_Stats_GetStatFloat](stats#gog_stats_getstatfloat)
* [GOG_Stats_GetStatInt](stats#gog_stats_getstatint)
* [GOG_Stats_GetUserTimePlayed](stats#gog_stats_getusertimeplayed)
* [GOG_Stats_RequestUserStatsAndAchievements](stats#gog_stats_requestuserstatsandachievements)
* [GOG_Stats_RequestUserTimePlayed](stats#gog_stats_requestusertimeplayed)
* [GOG_Storage_GetSharedFileOwner](storage#gog_storage_getsharedfileowner)
* [GOG_User_GetGalaxyID](user#gog_user_getgalaxyid)
* [GOG_User_GetUserData](user#gog_user_getuserdata)
* [GOG_User_GetUserDataByIndex](user#gog_user_getuserdatabyindex)
* [GOG_User_GetUserDataCount](user#gog_user_getuserdatacount)
* [GOG_User_IsUserDataAvailable](user#gog_user_isuserdataavailable)
* [GOG_User_RequestUserData](user#gog_user_requestuserdata)
* [GOG_User_SetUserData](user#gog_user_setuserdata)

This struct is referenced by the following structs:

* [FriendInvitationDetails](friends#friendinvitationdetails)
* [LeaderboardEntry](stats#leaderboardentry)

<br>

|Member|Type|Description|
|----|----|----|
|ID|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The real ID value.|
|IDType|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The type of the ID.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# KeyValuePair

A struct containing a key-value pair.

This struct is referenced by the following functions:

* [GOG_User_GetUserDataByIndex](user#gog_user_getuserdatabyindex)

<br>

|Member|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the property of the user data storage.|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value of the property of the user data storage.|

<br>