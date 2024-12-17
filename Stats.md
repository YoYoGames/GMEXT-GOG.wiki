<a id="top"></a>

# **Stats**

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [GOG_Stats_ClearAchievement](stats#gog_stats_clearachievement)
* [GOG_Stats_FindLeaderboard](stats#gog_stats_findleaderboard)
* [GOG_Stats_FindOrCreateLeaderboard](stats#gog_stats_findorcreateleaderboard)
* [GOG_Stats_GetAchievement](stats#gog_stats_getachievement)
* [GOG_Stats_GetAchievementDescription](stats#gog_stats_getachievementdescription)
* [GOG_Stats_GetAchievementDisplayName](stats#gog_stats_getachievementdisplayname)
* [GOG_Stats_GetLeaderboardDisplayName](stats#gog_stats_getleaderboarddisplayname)
* [GOG_Stats_GetLeaderboardDisplayType](stats#gog_stats_getleaderboarddisplaytype)
* [GOG_Stats_GetLeaderboardEntryCount](stats#gog_stats_getleaderboardentrycount)
* [GOG_Stats_GetLeaderboardSortMethod](stats#gog_stats_getleaderboardsortmethod)
* [GOG_Stats_GetStatFloat](stats#gog_stats_getstatfloat)
* [GOG_Stats_GetStatInt](stats#gog_stats_getstatint)
* [GOG_Stats_GetUserTimePlayed](stats#gog_stats_getusertimeplayed)
* [GOG_Stats_IsAchievementVisible](stats#gog_stats_isachievementvisible)
* [GOG_Stats_IsAchievementVisibleWhileLocked](stats#gog_stats_isachievementvisiblewhilelocked)
* [GOG_Stats_RequestLeaderboardEntriesAroundUser](stats#gog_stats_requestleaderboardentriesarounduser)
* [GOG_Stats_RequestLeaderboardEntriesGlobal](stats#gog_stats_requestleaderboardentriesglobal)
* [GOG_Stats_RequestLeaderboards](stats#gog_stats_requestleaderboards)
* [GOG_Stats_RequestUserStatsAndAchievements](stats#gog_stats_requestuserstatsandachievements)
* [GOG_Stats_RequestUserTimePlayed](stats#gog_stats_requestusertimeplayed)
* [GOG_Stats_ResetStatsAndAchievements](stats#gog_stats_resetstatsandachievements)
* [GOG_Stats_SetAchievement](stats#gog_stats_setachievement)
* [GOG_Stats_SetLeaderboardScore](stats#gog_stats_setleaderboardscore)
* [GOG_Stats_SetLeaderboardScoreWithDetails](stats#gog_stats_setleaderboardscorewithdetails)
* [GOG_Stats_SetStatFloat](stats#gog_stats_setstatfloat)
* [GOG_Stats_SetStatInt](stats#gog_stats_setstatint)
* [GOG_Stats_StoreStatsAndAchievements](stats#gog_stats_storestatsandachievements)
* [GOG_Stats_UpdateAvgRateStat](stats#gog_stats_updateavgratestat)
* [GOG_Stats_GetAchievementsNumber](stats#gog_stats_getachievementsnumber)
* [GOG_Stats_GetAchievementName](stats#gog_stats_getachievementname)

## Structs

This module offers a collection of structs, which serve as custom data models for organizing and structuring data. Explore the provided structs to better understand the relationships between data elements and simplify your data manipulation tasks.

* [LeaderboardEntry](stats#leaderboardentry)
* [UnlockedInfo](stats#unlockedinfo)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [LeaderboardDisplayType](stats#leaderboarddisplaytype)
* [LeaderboardSortMethod](stats#leaderboardsortmethod)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_ClearAchievement

This function clears an achievement.

> [!NOTE]
>
>  In order to make this and other changes persistent, call [GOG_Stats_StoreStatsAndAchievements](stats#gog_stats_storestatsandachievements).

> [!WARNING]
>
>  REQUIREMENT Retrieve the achievements first by calling [GOG_Stats_RequestUserStatsAndAchievements](stats#gog_stats_requestuserstatsandachievements).

<br>

**Syntax:**

> ```gml
> GOG_Stats_ClearAchievement(name)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The code name of the achievement.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GOG_Stats_ClearAchievement("100kills");
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_FindLeaderboard

This function performs a request for the definition of a specified leaderboard.
This is an asynchronous function that will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GOG_Stats_FindLeaderboard(name)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the leaderboard.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"GOG_Stats_FindLeaderboard"`|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the leaderboard|

<br>

**Example:**

```gml
GOG_Stats_FindLeaderboard("BestScoresLeaderboard");
```
The code sample above starts a task for finding a leaderboard which results can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "GOG_Stats_FindLeaderboard")
{
    if (ds_map_exists(async_load, "error"))
    {
        show_debug_message(async_load[?"error"]);
        exit;
    }
    var _name = async_load[?"name"];
    show_debug_message(" FindLeaderboard SUCCESS");
}
```
This code sample provides an example of handling the returned callback data.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_FindOrCreateLeaderboard

This function performs a request for definition of a specified leaderboard, creating it if there's no such leaderboard yet.
This is an asynchronous function that will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GOG_Stats_FindOrCreateLeaderboard(name, displayName, sortMethod, displayType)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the leaderboard.|
|displayName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The display name of the leaderboard.|
|sortMethod|[LeaderboardSortMethod](stats#leaderboardsortmethod)|The sort method of the leaderboard.|
|displayType|[LeaderboardDisplayType](stats#leaderboarddisplaytype)|The display method of the leaderboard.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"GOG_Stats_FindOrCreateLeaderboard"`|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the leaderboard|

<br>

**Example:**

```gml
GOG_Stats_FindOrCreateLeaderboard("BestScoresLeaderboard");
```
The code sample above starts a task for finding or creating a leaderboard which results can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "GOG_Stats_FindOrCreateLeaderboard")
{
    if (ds_map_exists(async_load, "error"))
    {
        show_debug_message(async_load[?"error"]);
        exit;
    }
    var _name = async_load[?"name"];
    show_debug_message(" FindOrCreateLeaderboard SUCCESS");
}
```
This code sample provides an example of handling the returned callback data.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_GetAchievement

Reads the state of an achievement of a specified user.

> [!WARNING]
>
>  REQUIREMENT Retrieve the achievements first by calling [GOG_Stats_RequestUserStatsAndAchievements](stats#gog_stats_requestuserstatsandachievements).

<br>

**Syntax:**

> ```gml
> GOG_Stats_GetAchievement(name)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The code name of the achievement.|

<br>

 <br>

<br>

**Returns:**

> [UnlockedInfo](stats#unlockedinfo)

<br>

**Example:**

```gml
var _struct = GOG_Stats_GetAchievement("100kills");
var _unlocked = _struct.unlocked;
if(_unlocked)
{
    unlockTime = _struct.unlockTime;
    //Achievement unlocked, do something....
}
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_GetAchievementDescription

This function returns the description of a specified achievement.

> [!WARNING]
>
>  REQUIREMENT Retrieve the achievements first by calling [GOG_Stats_RequestUserStatsAndAchievements](stats#gog_stats_requestuserstatsandachievements).

<br>

**Syntax:**

> ```gml
> GOG_Stats_GetAchievementDescription(name)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the achievement.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _description = GOG_Stats_GetAchievementDescription("100kills");
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_GetAchievementDisplayName

This function returns the display name of a specified achievement.

> [!WARNING]
>
>  REQUIREMENT Retrieve the achievements first by calling [GOG_Stats_RequestUserStatsAndAchievements](stats#gog_stats_requestuserstatsandachievements).

<br>

**Syntax:**

> ```gml
> GOG_Stats_GetAchievementDisplayName(name)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the achievement.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _displayName = GOG_Stats_GetAchievementDisplayName("100kills");
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_GetLeaderboardDisplayName

This function returns the display name of a specified leaderboard.

> [!WARNING]
>
>  REQUIREMENT You need to retrievethe  definition of this particular leaderboard first by calling either  [GOG_Stats_FindLeaderboard](stats#gog_stats_findleaderboard)  or [GOG_Stats_FindOrCreateLeaderboard](stats#gog_stats_findorcreateleaderboard), or definitions of all existing leaderboards by calling [GOG_Stats_RequestLeaderboards](stats#gog_stats_requestleaderboards).

<br>

**Syntax:**

> ```gml
> GOG_Stats_GetLeaderboardDisplayName(name)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the leaderboard.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _displayName = GOG_Stats_GetLeaderboardDisplayName("100kills");
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_GetLeaderboardDisplayType

This function returns the display type of a specified leaderboard.

> [!WARNING]
>
>  REQUIREMENT Retrieve the definition of this particular leaderboard first by calling either  [GOG_Stats_FindLeaderboard](stats#gog_stats_findleaderboard)  or [GOG_Stats_FindOrCreateLeaderboard](stats#gog_stats_findorcreateleaderboard), or definitions of all existing leaderboards by calling [GOG_Stats_RequestLeaderboards](stats#gog_stats_requestleaderboards).

<br>

**Syntax:**

> ```gml
> GOG_Stats_GetLeaderboardDisplayType(name)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the leaderboard.|

<br>

 <br>

<br>

**Returns:**

> [LeaderboardDisplayType](stats#leaderboarddisplaytype)

<br>

**Example:**

```gml
var _displayType = GOG_Stats_GetLeaderboardDisplayType(name);
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_GetLeaderboardEntryCount

This function returns the leaderboard entry count for the requested leaderboard.

> [!WARNING]
>
>  REQUIREMENT In order to retrieve the leaderboard entry count, first you need to call [GOG_Stats_RequestLeaderboardEntriesGlobal](stats#gog_stats_requestleaderboardentriesglobal).

<br>

**Syntax:**

> ```gml
> GOG_Stats_GetLeaderboardEntryCount(name)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the leaderboard.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _count = GOG_Stats_GetLeaderboardEntryCount(name);
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_GetLeaderboardSortMethod

This function returns the sort method of a specified leaderboard.

> [!WARNING]
>
>  REQUIREMENT Retrieve definition of this particular leaderboard first by calling either  [GOG_Stats_FindLeaderboard](stats#gog_stats_findleaderboard)  or [GOG_Stats_FindOrCreateLeaderboard](stats#gog_stats_findorcreateleaderboard), or definitions of all existing leaderboards by calling [GOG_Stats_RequestLeaderboards](stats#gog_stats_requestleaderboards).

<br>

**Syntax:**

> ```gml
> GOG_Stats_GetLeaderboardSortMethod(name)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the leaderboard.|

<br>

 <br>

<br>

**Returns:**

> [LeaderboardSortMethod](stats#leaderboardsortmethod)

<br>

**Example:**

```gml
GOG_Stats_GetLeaderboardSortMethod(name);
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_GetStatFloat

This function reads a floating point value of a statistic of a specified user.

> [!WARNING]
>
>  REQUIREMENT Retrieve the statistics first by calling [GOG_Stats_RequestUserStatsAndAchievements](stats#gog_stats_requestuserstatsandachievements).

<br>

**Syntax:**

> ```gml
> GOG_Stats_GetStatFloat(name, userID)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The code name of the statistic.|
|userID|[GalaxyID](user#galaxyid)|The ID of the user. It can be omitted when requesting for own data.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _value = GOG_Stats_GetStatFloat(nameStat, GOG_User_GetGalaxyID());
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_GetStatInt

This function reads an integer value of a statistic of a specified user.

> [!WARNING]
>
>  REQUIREMENT Retrieve the statistics first by calling [GOG_Stats_RequestUserStatsAndAchievements](stats#gog_stats_requestuserstatsandachievements).

<br>

**Syntax:**

> ```gml
> GOG_Stats_GetStatInt(name, userID)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The code name of the statistic.|
|userID|[GalaxyID](user#galaxyid)|The ID of the user. It can be omitted when requesting for own data.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _value = GOG_Stats_GetStatInt(name, GOG_User_GetGalaxyID());
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_GetUserTimePlayed

This function reads the number of seconds played by a specified user.

> [!WARNING]
>
>  REQUIREMENT Retrieve the statistics first by calling [GOG_Stats_RequestUserTimePlayed](stats#gog_stats_requestusertimeplayed).

<br>

**Syntax:**

> ```gml
> GOG_Stats_GetUserTimePlayed(userID)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](user#galaxyid)|The ID of the user. It can be omitted when requesting for own data.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
GOG_Stats_GetUserTimePlayed(GOG_User_GetGalaxyID());
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_IsAchievementVisible

This function returns the visibility status of a specified achievement.

> [!WARNING]
>
>  REQUIREMENT Retrieve the achievements first by calling [GOG_Stats_RequestUserStatsAndAchievements](stats#gog_stats_requestuserstatsandachievements).

<br>

**Syntax:**

> ```gml
> GOG_Stats_IsAchievementVisible(name)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the achievement.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if(GOG_Stats_IsAchievementVisible(name))
{
    //Achievement is visible, do something...
}
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_IsAchievementVisibleWhileLocked

This function returns the visibility status of a specified achievement before unlocking.

> [!WARNING]
>
>  REQUIREMENT Retrieve the achievements first by calling [GOG_Stats_RequestUserStatsAndAchievements](stats#gog_stats_requestuserstatsandachievements).

<br>

**Syntax:**

> ```gml
> GOG_Stats_IsAchievementVisibleWhileLocked(name)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the achievement.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if(GOG_Stats_IsAchievementVisibleWhileLocked(appId))
{
    //Achievement visible while locked
}
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_RequestLeaderboardEntriesAroundUser

This function performs a request for entries of a specified leaderboard for and near the specified user.
The specified numbers of entries before and after the specified user are treated as hints. If the requested range would go beyond the set of all leaderboard entries, it is shifted so that it fits in the set of all leaderboard entries and preserves its size if possible.

This is an asynchronous function that will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:warning: REQUIREMENT**
>
> Retrieve the definition of this particular leaderboard first by calling either [GOG_Stats_FindLeaderboard](stats#gog_stats_findleaderboard)  or [GOG_Stats_FindOrCreateLeaderboard](stats#gog_stats_findorcreateleaderboard), or definitions of all existing leaderboards by calling [GOG_Stats_RequestLeaderboards](stats#gog_stats_requestleaderboards).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GOG_Stats_RequestLeaderboardEntriesAroundUser(name, countBefore, countAfter)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the leaderboard.|
|countBefore|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of entries placed before the user's entry to retrieve (hint).|
|countAfter|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of entries placed after the user's entry to retrieve (hint).|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"GOG_Stats_RequestLeaderboardEntriesAroundUser"`|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the leaderboard being queried; only if request succeeded :eight_pointed_black_star: OPTIONAL|
|entryCount|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of retrieved entries; only if request succeeded :eight_pointed_black_star: OPTIONAL|
|entries|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [LeaderboardEntry](stats#leaderboardentry)|An array of LeaderboardEntry data for for each queried entry; only if request succeeded :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_Stats_RequestLeaderboardEntriesAroundUser("NearScores", 1, 10);
```
The code sample above starts a task that requests leaderboard entries around user which results can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "GOG_Stats_RequestLeaderboardEntriesAroundUser")
{
    if (ds_map_exists(async_load, "error"))
    {
        show_debug_message(async_load[?"error"]);
        exit;
    }

    show_debug_message("DeleteRichPresence SUCCESS");
}

```
This code sample provides an example of handling the returned callback data.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_RequestLeaderboardEntriesGlobal

This function performs a request for entries of a specified leaderboard in a global scope, i.e. without any specific users in the scope of interest.
This is an asynchronous function that will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> [!WARNING]
>
>  REQUIREMENT Retrieve definition of this particular leaderboard first by calling either [GOG_Stats_FindLeaderboard](stats#gog_stats_findleaderboard)  or [GOG_Stats_FindOrCreateLeaderboard](stats#gog_stats_findorcreateleaderboard), or definitions of all existing leaderboards by calling [GOG_Stats_RequestLeaderboards](stats#gog_stats_requestleaderboards).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GOG_Stats_RequestLeaderboardEntriesGlobal(name, rangeStart, rangeEnd)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The name of the leaderboard.|
|rangeStart|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index position of the entry to start with.|
|rangeEnd|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The index position of the entry to finish with.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"GOG_Stats_RequestLeaderboardEntriesGlobal"`|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the leaderboard being queried; only if request succeeded :eight_pointed_black_star: OPTIONAL|
|entryCount|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of retrieved entries; only if request succeeded :eight_pointed_black_star: OPTIONAL|
|entries|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [LeaderboardEntry](stats#leaderboardentry)|An array of LeaderboardEntry data for each queried entry; only if request succeeded :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_Stats_RequestLeaderboardEntriesGlobal("BestScores", 1, 10);
```
The code sample above starts a task that requests global leadboard entries which results can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "GOG_Stats_RequestLeaderboardEntriesGlobal")
{
    if (ds_map_exists(async_load, "error"))
    {
        show_debug_message(async_load[?"error"]);
        exit;
    }

    show_debug_message("DeleteRichPresence SUCCESS");
}

```
This code sample provides an example of handling the returned callback data.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_RequestLeaderboards

Performs a request for definitions of leaderboards.
This is an asynchronous function that will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GOG_Stats_RequestLeaderboards()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"GOG_Stats_RequestLeaderboards"`|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_Stats_RequestLeaderboards();
```
The code sample above starts a task that requests all leadboard definitions which results can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "GOG_Stats_RequestLeaderboards")
{
    if (ds_map_exists(async_load, "error"))
    {
        show_debug_message(async_load[?"error"]);
        exit;
    }

    show_debug_message("RequestLeaderboards SUCCESS");
}

```
This code sample provides an example of handling the returned callback data.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_RequestUserStatsAndAchievements

Performs a request for statistics and achievements of a specified user.
This is an asynchronous function that will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GOG_Stats_RequestUserStatsAndAchievements(userID=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](user#galaxyid)|The ID of the user. It can be omitted when requesting for own data.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"GOG_Stats_RequestUserStatsAndAchievements"`|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_Stats_RequestUserStatsAndAchievements(GOG_User_GetGalaxyID());
```
The code sample above starts a task that requests data for stats and achievements which results can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "GOG_Stats_RequestUserStatsAndAchievements")
{
    if (ds_map_exists(async_load, "error"));
    {
        show_debug_message(async_load[?"error"]);
        exit;
    }

    show_debug_message("RequestUserStatsAndAchievements SUCCESS");
}

```
This code sample provides an example of handling the returned callback data.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_RequestUserTimePlayed

This function performs a request for user time played.
This is an asynchronous function that will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GOG_Stats_RequestUserTimePlayed(userID=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](user#galaxyid)|The ID of the user. It can be omitted when requesting for own data.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"GOG_Stats_RequestUserTimePlayed"`|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_Stats_RequestUserTimePlayed (GOG_User_GetGalaxyID());
```
The code sample above starts a task that requests the user's play time and which results can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "GOG_Stats_RequestUserTimePlayed")
{
    if (ds_map_exists(async_load, "error"))
    {
        show_debug_message(async_load[?"error"]);
        exit;
    }
    var _userID = async_load[?"userID"];
    show_debug_message("RequestUserTimePlayed SUCCESS");
}
```
This code sample provides an example of handling the returned callback data.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_ResetStatsAndAchievements

This function resets all statistics and achievements.
This is an asynchronous function that will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> [!NOTE]
>
>  This is the same as setting statistics and achievements to their initial values and calling [GOG_Stats_StoreStatsAndAchievements](stats#gog_stats_storestatsandachievements).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GOG_Stats_ResetStatsAndAchievements()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"GOG_Stats_ResetStatsAndAchievements "`|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_Stats_ResetStatsAndAchievements();
```
The code sample above starts a task for resetting stats and achievements and which results can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "GOG_Stats_ResetStatsAndAchievements")
{
    if (ds_map_exists(async_load, "error"))
    {
        show_debug_message(async_load[?"error"]);
        exit;
    }
    show_debug_message("ResetStatsAndAchievements SUCCESS");
}
```
This code sample provides an example of handling the returned callback data.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_SetAchievement

This function unlocks an achievement.

> [!NOTE]
>
>  In order to make this and other changes persistent, call [GOG_Stats_StoreStatsAndAchievements](stats#gog_stats_storestatsandachievements).

> [!WARNING]
>
>  REQUIREMENT Retrieve the achievements first by calling [GOG_Stats_RequestUserStatsAndAchievements](stats#gog_stats_requestuserstatsandachievements).

<br>

**Syntax:**

> ```gml
> GOG_Stats_SetAchievement(name)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The code name of the achievement.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GOG_Stats_SetAchievement("100kills");
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_SetLeaderboardScore

This function updates the entry for own user in a specified leaderboard.
This is an asynchronous function that will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> [!WARNING]
>
>  REQUIREMENT Retrieve definition of this particular leaderboard first by calling either [GOG_Stats_FindLeaderboard](stats#gog_stats_findleaderboard) or [GOG_Stats_FindOrCreateLeaderboard](stats#gog_stats_findorcreateleaderboard), or definitions of all existing leaderboards by calling [GOG_Stats_RequestLeaderboards](stats#gog_stats_requestleaderboards).

> [!NOTE]
>
>  For this call to work while the user is logged off, the definition of the leaderboard must have been retrieved at least once while the user was logged on.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GOG_Stats_SetLeaderboardScore(name, score, forceUpdate=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the leaderboard.|
|score|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The score to set.|
|forceUpdate|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If the update should be performed in case the score is worse than the previous score.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"GOG_Stats_SetLeaderboardScore "`|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the Leaderboard|
|score|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The score submitted|

<br>

**Example:**

```gml
GOG_Stats_SetLeaderboardScore ("BestScores", 992, false);
```
The code sample above starts a task for updating the score of a given leaderboard, of which the results can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "GOG_Stats_SetLeaderboardScore")
{
    if (ds_map_exists(async_load, "error"))
    {
        show_debug_message(async_load[?"error"]);
        exit;
    }
    show_debug_message("SetLeaderboardScore SUCCESS");
}
```
This code sample provides an example of handling the returned callback data.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_SetLeaderboardScoreWithDetails

This function updates an entry with details for the current user in a specified leaderboard.

This is an asynchronous function that will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> [!WARNING]
>
>  REQUIREMENT You have to retrieve the definition of this particular leaderboard first by calling either [GOG_Stats_FindLeaderboard](stats#gog_stats_findleaderboard) or [GOG_Stats_FindOrCreateLeaderboard](stats#gog_stats_findorcreateleaderboard), or definitions of all existing leaderboards by calling [GOG_Stats_RequestLeaderboards](stats#gog_stats_requestleaderboards).

> [!NOTE]
>
>  For this call to work while the user is logged off, the definition of the leaderboard must have been retrieved at least once while the user was logged on.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GOG_Stats_SetLeaderboardScoreWithDetails(name, score, forceUpdate, details)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the leaderboard.|
|score|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The score to set.|
|forceUpdate|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If the update should be performed in case the score is worse than the previous score.|
|details|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|An extra game-defined information regarding how the user got that score with the limit of 3071 bytes.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"GOG_Stats_SetLeaderboardScore"`|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the Leaderboard|
|score|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The score submitted|

<br>

**Example:**

```gml
GOG_Stats_SetLeaderboardScore("BestScores", 992, false);
```
The code sample above starts a task for updating the score (with extra details) of a given leaderboard, of which the results can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "GOG_Stats_SetLeaderboardScore")
{
    if (ds_map_exists(async_load, "error"))
    {
        show_debug_message(async_load[?"error"]);
        exit;
    }
    show_debug_message("SetLeaderboardScore SUCCESS");
}
```
This code sample provides an example of handling the returned callback data.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_SetStatFloat

This function updates a statistic with a floating point value.

> [!NOTE]
>
>  In order to make this and other changes persistent, call [GOG_Stats_StoreStatsAndAchievements](stats#gog_stats_storestatsandachievements).

> [!WARNING]
>
>  REQUIREMENT Retrieve the statistics first by calling [GOG_Stats_RequestUserStatsAndAchievements](stats#gog_stats_requestuserstatsandachievements).

<br>

**Syntax:**

> ```gml
> GOG_Stats_SetStatFloat(name, value)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The code name of the statistic.|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The value of the statistic to set.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GOG_Stats_SetStatFloat("speed", 12.2);
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_SetStatInt

This function updates a statistic with an integer value.

> [!NOTE]
>
>  In order to make this and other changes persistent, call [GOG_Stats_StoreStatsAndAchievements](stats#gog_stats_storestatsandachievements).

> [!WARNING]
>
>  REQUIREMENT Retrieve the statistics first by calling [GOG_Stats_RequestUserStatsAndAchievements](stats#gog_stats_requestuserstatsandachievements).

<br>

**Syntax:**

> ```gml
> GOG_Stats_SetStatInt(name, value)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The code name of the statistic.|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The value of the statistic to set.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GOG_Stats_SetStatInt("attack", 100);
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_StoreStatsAndAchievements

This function persists all changes in statistics and achievements.
This is an asynchronous function that will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GOG_Stats_StoreStatsAndAchievements()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"GOG_Stats_StoreStatsAndAchievements"`|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_Stats_StoreStatsAndAchievements();
```
The code sample above starts a task to store stats and achievements data. The results can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "GOG_Stats_StoreStatsAndAchievements")
{
    if (ds_map_exists(async_load, "error"))
    {
        show_debug_message(async_load[?"error"]);
        exit;
    }
    var _userID = async_load[?"userID"];
    show_debug_message("StoreStatsAndAchievements SUCCESS");
}
```
This code sample provides an example of handling the returned callback data.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_UpdateAvgRateStat

This function updates an average-rate statistic with a delta.

> [!WARNING]
>
>  REQUIREMENT You have to retrieve the statistics first by calling [GOG_Stats_RequestUserStatsAndAchievements](stats#gog_stats_requestuserstatsandachievements).

<br>

**Syntax:**

> ```gml
> GOG_Stats_UpdateAvgRateStat(name, countThisSession, sessionLenght)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The code name of the statistic.|
|countThisSession|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The delta of the count.|
|sessionLenght|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The delta of the session.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GOG_Stats_UpdateAvgRateStat("coins", 100, 1000);
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_GetAchievementsNumber

This function returns the total amount of achievements registered in the GOG DevPortal.

> [!WARNING]
>
>  REQUIREMENT You have to retrieve the statistics first by calling [GOG_Stats_RequestUserStatsAndAchievements](stats#gog_stats_requestuserstatsandachievements).

<br>

**Syntax:**

> ```gml
> GOG_Stats_GetAchievementsNumber()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var count = GOG_Stats_GetAchievementsNumber();
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Stats_GetAchievementName

This function returns the name of an achievement from an index, where index is a value from 0 to [GOG_Stats_RequestUserStatsAndAchievements](stats#gog_stats_requestuserstatsandachievements) exclusive.

> [!WARNING]
>
>  REQUIREMENT You have to retrieve the statistics first by calling [GOG_Stats_RequestUserStatsAndAchievements](stats#gog_stats_requestuserstatsandachievements).

<br>

**Syntax:**

> ```gml
> GOG_Stats_GetAchievementName(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the achievement|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
// print all registered achievements for debugging
var count = GOG_Stats_GetAchievementsNumber();
for (var index = 0; index < count; ++index) {
    // use this name with other Stats functions as needed
    var name = GOG_Stats_GetAchievementName(index);
    show_debug_message(name);
}
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# LeaderboardDisplayType

These constants represent the display type of the leaderboard data.

These constants are referenced by the following functions:

* [GOG_Stats_FindOrCreateLeaderboard](stats#gog_stats_findorcreateleaderboard)
* [GOG_Stats_GetLeaderboardDisplayType](stats#gog_stats_getleaderboarddisplaytype)

<br>

|Member|Description|
|----|----|
|`GOG_LEADERBOARD_DISPLAY_TYPE_NONE`|No display type specified.|
|`GOG_LEADERBOARD_DISPLAY_TYPE_NUMBER`|Simple numerical score.|
|`GOG_LEADERBOARD_DISPLAY_TYPE_TIME_SECONDS`|The score represents time, in seconds.|
|`GOG_LEADERBOARD_DISPLAY_TYPE_TIME_MILLISECONDS`|The score represents time, in milliseconds.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# LeaderboardSortMethod

These constants represent the method used to sort scores within a leaderboard.

These constants are referenced by the following functions:

* [GOG_Stats_FindOrCreateLeaderboard](stats#gog_stats_findorcreateleaderboard)
* [GOG_Stats_GetLeaderboardSortMethod](stats#gog_stats_getleaderboardsortmethod)

<br>

|Member|Description|
|----|----|
|`GOG_LEADERBOARD_SORT_METHOD_NONE`|No sorting method specified.|
|`GOG_LEADERBOARD_SORT_METHOD_ASCENDING`|Top score is lowest number.|
|`GOG_LEADERBOARD_SORT_METHOD_DESCENDING`|Top score is highest number.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# LeaderboardEntry

A leaderboard entry struct's members.

> [!NOTE]
>
>  The data member of this struct will be base64 encoded and so you will need to use the function [buffer_base64_decode](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_base64_decode.htm) on the data before reading from the buffer.

This struct is referenced by the following functions:

* [GOG_Stats_RequestLeaderboardEntriesAroundUser](stats#gog_stats_requestleaderboardentriesarounduser)
* [GOG_Stats_RequestLeaderboardEntriesGlobal](stats#gog_stats_requestleaderboardentriesglobal)

<br>

|Member|Type|Description|
|----|----|----|
|rank|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The rank of the entry on the specified leaderboard|
|data|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The base64 encoded string with the data provided when uploading scores|
|score|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The score attributed to this entry|
|userID|[GalaxyID](user#galaxyid)|The unique user id of the player for this entry|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# UnlockedInfo

This structure represents unlocked info about an achievement.

This struct is referenced by the following functions:

* [GOG_Stats_GetAchievement](stats#gog_stats_getachievement)

<br>

|Member|Type|Description|
|----|----|----|
|unlocked|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Indicates if the achievement has been unlocked.|
|unlockedTime|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The time at which the achievement was unlocked.|

<br>