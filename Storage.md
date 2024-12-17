<a id="top"></a>

# **Storage**

This is a module for managing cloud storage files.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [GOG_Storage_DownloadSharedFile](storage#gog_storage_downloadsharedfile)
* [GOG_Storage_FileDelete](storage#gog_storage_filedelete)
* [GOG_Storage_FileExists](storage#gog_storage_fileexists)
* [GOG_Storage_FileRead](storage#gog_storage_fileread)
* [GOG_Storage_FileShare](storage#gog_storage_fileshare)
* [GOG_Storage_FileWrite](storage#gog_storage_filewrite)
* [GOG_Storage_GetDownloadedSharedFileByIndex](storage#gog_storage_getdownloadedsharedfilebyindex)
* [GOG_Storage_GetDownloadedSharedFileCount](storage#gog_storage_getdownloadedsharedfilecount)
* [GOG_Storage_GetFileCount](storage#gog_storage_getfilecount)
* [GOG_Storage_GetFileNameByIndex](storage#gog_storage_getfilenamebyindex)
* [GOG_Storage_GetFileSize](storage#gog_storage_getfilesize)
* [GOG_Storage_GetFileTimestamp](storage#gog_storage_getfiletimestamp)
* [GOG_Storage_GetSharedFileName](storage#gog_storage_getsharedfilename)
* [GOG_Storage_GetSharedFileOwner](storage#gog_storage_getsharedfileowner)
* [GOG_Storage_GetSharedFileSize](storage#gog_storage_getsharedfilesize)
* [GOG_Storage_SharedFileClose](storage#gog_storage_sharedfileclose)
* [GOG_Storage_SharedFileRead](storage#gog_storage_sharedfileread)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Storage_DownloadSharedFile

This function downloads a previously shared file.
This is an asynchronous function that will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GOG_Storage_DownloadSharedFile(sharedFileID)
> ```

|Argument|Type|Description|
|----|----|----|
|sharedFileID|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the shared file.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"GOG_Storage_DownloadSharedFile"`|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|
|sharedFileID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the shared file.|
|fileName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the shared file|

<br>

**Example:**

```gml
GOG_Storage_DownloadSharedFile(sharedFileID);
```
The code sample above starts a task to download a shared file. The results can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Storage_DownloadSharedFile")
{
    if (ds_map_exists(async_load, "error"))
    {
        show_debug_message(async_load[?"error"]);
        exit;
    }

    var _sharedFileID = async_load[?"sharedFileID"];
    var _fileName = async_load[?"fileName"];

    show_debug_message("DownloadSharedFile SUCCESS");
}
```
This code sample provides an example of handling the returned callback data.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Storage_FileDelete

This function deletes the given file.

> [!WARNING]
>
>  REQUIREMENT The name that specifies the file has to be provided in the form of a relative path that uses slashes as separators. Every part of the path must not refer to any special or restricted name on any of the supported platforms. Backslashes are not allowed.

<br>

**Syntax:**

> ```gml
> GOG_Storage_FileDelete(fileName)
> ```

|Argument|Type|Description|
|----|----|----|
|fileName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file in the form of a path|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GOG_Storage_FileDelete(fileName);
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Storage_FileExists

This function returns if the given file exists.

> [!WARNING]
>
>  REQUIREMENT The name that specifies the file has to be provided in the form of a relative path that uses slashes as separators. Every part of the path must not refer to any special or restricted name on any of the supported platforms. Backslashes are not allowed.

<br>

**Syntax:**

> ```gml
> GOG_Storage_FileExists(fileName)
> ```

|Argument|Type|Description|
|----|----|----|
|fileName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file in the form of a path|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if(GOG_Storage_FileExists(fileName))
{
   //File exists, do something
}
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Storage_FileRead

This function reads file content into the buffer.

> [!WARNING]
>
>  REQUIREMENT The name that specifies the file has to be provided in the form of a relative path that uses slashes as separators. Every part of the path must not refer to any special or restricted name on any of the supported platforms. Backslashes are not allowed.

> [!WARNING]
>
>  This function creates a new buffer everytime it is called, unless a buffer is already specified. You need to ensure you correctly delete the buffer when you don&#39;t need it anymore using the [buffer_delete](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_delete.htm) function. Failing to do so will result in memory leaks.

<br>

**Syntax:**

> ```gml
> GOG_Storage_FileRead(fileName, bufferID=undefined, byteOffset=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|fileName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file in the form of a path|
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
var _buffer = GOG_Storage_FileRead(fileName);
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Storage_FileShare

This function uploads the file for sharing.
This is an asynchronous function that will trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> [!WARNING]
>
>  REQUIREMENT The name that specifies the file has to be provided in the form of a relative path that uses slashes as separators. Every part of the path must not refer to any special or restricted name on any of the supported platforms. Backslashes are not allowed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GOG_Storage_FileShare(fileName)
> ```

|Argument|Type|Description|
|----|----|----|
|fileName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file in the form of a path|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"GOG_Storage_FileShare"`|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|
|sharedFileID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the shared file.|
|fileName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the shared file|

<br>

**Example:**

```gml
GOG_Storage_FileShare(fileName);
```
The code sample above starts a task for sharing a file, which results can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Storage_FileShare")
{
    if (ds_map_exists(async_load, "error"))
    {
        show_debug_message(async_load[?"error"]);
        exit;
    }

    var _sharedFileID = async_load[?"sharedFileID"];
    var _fileName = async_load[?"fileName"];

    show_debug_message("FileShare SUCCESS");
}

```
This code sample provides an example of handling the returned callback data.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Storage_FileWrite

This function writes data into the file.

> [!WARNING]
>
>  REQUIREMENT The name that specifies the file has to be provided in the form of a relative path that uses slashes as separators. Every part of the path must not refer to any special or restricted name on any of the supported platforms. Backslashes are not allowed.

> [!NOTE]
>
>  The files created using this method will be stored in GOG Galaxy internal directory and should be accessed only via Galaxy SDK methods.

<br>

**Syntax:**

> ```gml
> GOG_Storage_FileWrite(fileName, buffer)
> ```

|Argument|Type|Description|
|----|----|----|
|fileName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the file|
|buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|Buffer with data|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GOG_Storage_FileWrite(fileName, buffer);
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Storage_GetDownloadedSharedFileByIndex

This function returns the ID of the open downloaded shared file.

<br>

**Syntax:**

> ```gml
> GOG_Storage_GetDownloadedSharedFileByIndex(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index as an integer in the range of [0, number of open downloaded shared files].|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
for(var i = 0 ; i < GetDownloadedSharedFileCount() ; i++)
{
   var _sharedFileID= GOG_Storage_GetDownloadedSharedFileByIndex(i);
   var _fileName = GOG_Storage_GetSharedFileName(_sharedFileID);
   var _fileSize = GOG_Storage_GetSharedFileSize(_sharedFileID);
   var _owner = GOG_Storage_GetSharedFileOwner(_sharedFileID);
   var _buffer = GOG_Storage_SharedFileRead(_sharedFileID);
}
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Storage_GetDownloadedSharedFileCount

This function returns the number of open downloaded shared files.

<br>

**Syntax:**

> ```gml
> GOG_Storage_GetDownloadedSharedFileCount()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
for(var i = 0 ; i < GetDownloadedSharedFileCount() ; i++)
{
   var _sharedFileID = GOG_Storage_GetDownloadedSharedFileByIndex(i);
   var _fileName = GOG_Storage_GetSharedFileName(_sharedFileID);
   var _fileSize = GOG_Storage_GetSharedFileSize(_sharedFileID);
   var _owner = GOG_Storage_GetSharedFileOwner(_sharedFileID);
   var _buffer = GOG_Storage_SharedFileRead(_sharedFileID);
}
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Storage_GetFileCount

This function returns the number of files in the storage.

<br>

**Syntax:**

> ```gml
> GOG_Storage_GetFileCount()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
for(i = 0 ; i < GOG_Storage_GetFileCount() ; i++)
{
   var _filename = GOG_Storage_GetFileNameByIndex(i);
   var _fileSize = GOG_Storage_GetFileSize(_filename);
   var _fileTimestamp = GOG_Storage_GetFileTimestamp(_filename);
   var _fileSize = GOG_Storage_GetSharedFileSize(_filename);
}
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Storage_GetFileNameByIndex

This function returns the name of the file.

<br>

**Syntax:**

> ```gml
> GOG_Storage_GetFileNameByIndex(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index as an integer in the range of [0, number of files].|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
for(i = 0 ; i < GOG_Storage_GetFileCount() ; i++)
{
   var _filename = GOG_Storage_GetFileNameByIndex(i);
   var _fileSize = GOG_Storage_GetFileSize(__filename);
   var _fileTimestamp = GOG_Storage_GetFileTimestamp(_filename);
   var _fileSize = GOG_Storage_GetSharedFileSize(_filename);
}
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Storage_GetFileSize

This function returns the size of the file.

> [!WARNING]
>
>  REQUIREMENT The name that specifies the file has to be provided in the form of a relative path that uses slashes as separators. Every part of the path must not refer to any special or restricted name on any of the supported platforms. Backslashes are not allowed.

<br>

**Syntax:**

> ```gml
> GOG_Storage_GetFileSize(filename)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file in the form of a path.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
for(i = 0 ; i < GOG_Storage_GetFileCount() ; i++)
{
   var _filename = GOG_Storage_GetFileNameByIndex(i);
   var _fileSize = GOG_Storage_GetFileSize(_filename);
   var _fileTimestamp = GOG_Storage_GetFileTimestamp(_filename);
   var _fileSize = GOG_Storage_GetSharedFileSize(_filename);
}
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Storage_GetFileTimestamp

This function returns the timestamp of the last file modification.

> [!WARNING]
>
>  REQUIREMENT The name that specifies the file has to be provided in the form of a relative path that uses slashes as separators. Every part of the path must not refer to any special or restricted name on any of the supported platforms. Backslashes are not allowed.

<br>

**Syntax:**

> ```gml
> GOG_Storage_GetFileTimestamp(filename)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file in the form of a path.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
for(i = 0 ; i < GOG_Storage_GetFileCount() ; i++)
{
   var _filename = GOG_Storage_GetFileNameByIndex(i);
   var _fileSize = GOG_Storage_GetFileSize(_filename);
   var _fileTimestamp = GOG_Storage_GetFileTimestamp(_filename);
   var _fileSize = GOG_Storage_GetSharedFileSize(_filename);
}
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Storage_GetSharedFileName

This function gets the name of a downloaded shared file.

<br>

**Syntax:**

> ```gml
> GOG_Storage_GetSharedFileName(sharedFileID)
> ```

|Argument|Type|Description|
|----|----|----|
|sharedFileID|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the shared file.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
for(var i = 0 ; i < GetDownloadedSharedFileCount() ; i++)
{
   var _sharedFileID = GOG_Storage_GetDownloadedSharedFileByIndex(i);
   var _fileName = GOG_Storage_GetSharedFileName(_sharedFileID);
   var _fileSize = GOG_Storage_GetSharedFileSize(_sharedFileID);
   var _owner = GOG_Storage_GetSharedFileOwner(_sharedFileID);
   var _buffer = GOG_Storage_SharedFileRead(_sharedFileID);
}
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Storage_GetSharedFileOwner

This function gets the owner [GalaxyID](user#galaxyid) of a downloaded shared file.

<br>

**Syntax:**

> ```gml
> GOG_Storage_GetSharedFileOwner(sharedFileID)
> ```

|Argument|Type|Description|
|----|----|----|
|sharedFileID|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the shared file.|

<br>

 <br>

<br>

**Returns:**

> [GalaxyID](user#galaxyid)

<br>

**Example:**

```gml
for(var i = 0 ; i < GetDownloadedSharedFileCount() ; i++)
{
   var _sharedFileID = GOG_Storage_GetDownloadedSharedFileByIndex(i);
   var _fileName = GOG_Storage_GetSharedFileName(sharedFileID);
   var _fileSize = GOG_Storage_GetSharedFileSize(sharedFileID);
   var _owner = GOG_Storage_GetSharedFileOwner(sharedFileID);
   var _buffer = GOG_Storage_SharedFileRead(sharedFileID);
}
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Storage_GetSharedFileSize

This function gets the size of a downloaded shared file.

<br>

**Syntax:**

> ```gml
> GOG_Storage_GetSharedFileSize(sharedFileID)
> ```

|Argument|Type|Description|
|----|----|----|
|sharedFileID|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the shared file.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
for(var i = 0 ; i < GetDownloadedSharedFileCount() ; i++)
{
   var _sharedFileID = GOG_Storage_GetDownloadedSharedFileByIndex(i);
   var _fileName = GOG_Storage_GetSharedFileName(_sharedFileID);
   var _fileSize = GOG_Storage_GetSharedFileSize(_sharedFileID);
   var _owner = GOG_Storage_GetSharedFileOwner(_sharedFileID);
   var _buffer = GOG_Storage_SharedFileRead(_sharedFileID);
}
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Storage_SharedFileClose

This function closes the given downloaded shared file and frees the memory.

<br>

**Syntax:**

> ```gml
> GOG_Storage_SharedFileClose(sharedFileID)
> ```

|Argument|Type|Description|
|----|----|----|
|sharedFileID|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the shared file.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GOG_Storage_SharedFileClose(sharedFileID);
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Storage_SharedFileRead

This function reads the given downloaded shared file's contents into the buffer.

> [!WARNING]
>
>  This function creates a new buffer everytime it is called, unless a buffer is already specified. You need to ensure you correctly delete the buffer when you don't need it anymore using the [buffer_delete](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/buffer_delete.htm) function. Failing to do so will result in memory leaks.

<br>

**Syntax:**

> ```gml
> GOG_Storage_SharedFileRead(sharedFileID, bufferID=undefined, byteOffset=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|sharedFileID|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the shared file.|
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
for(var i = 0 ; i < GetDownloadedSharedFileCount() ; i++)
{
   var _sharedFileID = GOG_Storage_GetDownloadedSharedFileByIndex(i);
   var _fileName = GOG_Storage_GetSharedFileName(_sharedFileID);
   var _fileSize = GOG_Storage_GetSharedFileSize(_sharedFileID);
   var _owner = GOG_Storage_GetSharedFileOwner(_sharedFileID);
   var _buffer = GOG_Storage_SharedFileRead(_sharedFileID);
}
```
The code above provides a simple usage example.

<br>

<br>