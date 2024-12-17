<a id="top"></a>

# **Telemetry**

This is a module for handling telemetry.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [GOG_Telemetry_AddArrayParam](telemetry#gog_telemetry_addarrayparam)
* [GOG_Telemetry_AddBoolParam](telemetry#gog_telemetry_addboolparam)
* [GOG_Telemetry_AddFloatParam](telemetry#gog_telemetry_addfloatparam)
* [GOG_Telemetry_AddIntParam](telemetry#gog_telemetry_addintparam)
* [GOG_Telemetry_AddObjectParam](telemetry#gog_telemetry_addobjectparam)
* [GOG_Telemetry_AddStringParam](telemetry#gog_telemetry_addstringparam)
* [GOG_Telemetry_ClearParams](telemetry#gog_telemetry_clearparams)
* [GOG_Telemetry_CloseParam](telemetry#gog_telemetry_closeparam)
* [GOG_Telemetry_GetVisitID](telemetry#gog_telemetry_getvisitid)
* [GOG_Telemetry_ResetVisitID](telemetry#gog_telemetry_resetvisitid)
* [GOG_Telemetry_SendAnonymousTelemetryEvent](telemetry#gog_telemetry_sendanonymoustelemetryevent)
* [GOG_Telemetry_SendTelemetryEvent](telemetry#gog_telemetry_sendtelemetryevent)
* [GOG_Telemetry_SetSamplingClass](telemetry#gog_telemetry_setsamplingclass)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Telemetry_AddArrayParam

This function adds an array parameter to be applied next time you call [GOG_Telemetry_SendTelemetryEvent](telemetry#gog_telemetry_sendtelemetryevent) or [GOG_Telemetry_SendAnonymousTelemetryEvent](telemetry#gog_telemetry_sendanonymoustelemetryevent).

<br>

**Syntax:**

> ```gml
> GOG_Telemetry_AddArrayParam(name)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the parameter|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GOG_Telemetry_ClearParams();
GOG_Telemetry_AddStringParam("hello", "world");

GOG_Telemetry_AddArrayParam (name);
GOG_Telemetry_AddIntParam("int", 123);
GOG_Telemetry_AddFloatParam("float", 987.765);
GOG_Telemetry_CloseParam();

GOG_Telemetry_AddObjectParam(name);
GOG_Telemetry_AddBoolParam("bool", true);
GOG_Telemetry_AddFloatParam("float", 987.765);
GOG_Telemetry_CloseParam();

GOG_Telemetry_SendTelemetryEvent(eventType);
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Telemetry_AddBoolParam

This function adds a boolean parameter to be applied next time you call [GOG_Telemetry_SendTelemetryEvent](telemetry#gog_telemetry_sendtelemetryevent) or [GOG_Telemetry_SendAnonymousTelemetryEvent](telemetry#gog_telemetry_sendanonymoustelemetryevent).
  <dl>
  </dl>

<br>

**Syntax:**

> ```gml
> GOG_Telemetry_AddBoolParam(name, value)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the parameter or **empty string** when adding a value to an array.|
|value|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The value of the parameter.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GOG_Telemetry_ClearParams();
GOG_Telemetry_AddStringParam("hello", "world");

GOG_Telemetry_AddArrayParam (name);
GOG_Telemetry_AddIntParam("int", 123);
GOG_Telemetry_AddFloatParam("float", 987.765);
GOG_Telemetry_CloseParam();

GOG_Telemetry_AddObjectParam(name);
GOG_Telemetry_AddBoolParam("bool", true);
GOG_Telemetry_AddFloatParam("float", 987.765);
GOG_Telemetry_CloseParam();

GOG_Telemetry_SendTelemetryEvent(eventType);
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Telemetry_AddFloatParam

This function adds a float parameter to be applied next time you call [GOG_Telemetry_SendTelemetryEvent](telemetry#gog_telemetry_sendtelemetryevent) or [GOG_Telemetry_SendAnonymousTelemetryEvent](telemetry#gog_telemetry_sendanonymoustelemetryevent).
  <dl>
  </dl>

<br>

**Syntax:**

> ```gml
> GOG_Telemetry_AddFloatParam(name, value)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the parameter or **empty string** when adding a value to an array.|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The value of the parameter.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GOG_Telemetry_ClearParams();
GOG_Telemetry_AddStringParam("hello", "world");

GOG_Telemetry_AddArrayParam (name);
GOG_Telemetry_AddIntParam("int", 123);
GOG_Telemetry_AddFloatParam("float", 987.765);
GOG_Telemetry_CloseParam();

GOG_Telemetry_AddObjectParam(name);
GOG_Telemetry_AddBoolParam("bool", true);
GOG_Telemetry_AddFloatParam("float", 987.765);
GOG_Telemetry_CloseParam();

GOG_Telemetry_SendTelemetryEvent(eventType);
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Telemetry_AddIntParam

This function adds an integer parameter to be applied next time you call [GOG_Telemetry_SendTelemetryEvent](telemetry#gog_telemetry_sendtelemetryevent) or [GOG_Telemetry_SendAnonymousTelemetryEvent](telemetry#gog_telemetry_sendanonymoustelemetryevent).
  <dl>
  </dl>

<br>

**Syntax:**

> ```gml
> GOG_Telemetry_AddIntParam(name, value)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the parameter or **empty string** when adding a value to an array.|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The value of the parameter.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GOG_Telemetry_ClearParams();
GOG_Telemetry_AddStringParam("hello", "world");

GOG_Telemetry_AddArrayParam (name);
GOG_Telemetry_AddIntParam("int", 123);
GOG_Telemetry_AddFloatParam("float", 987.765);
GOG_Telemetry_CloseParam();

GOG_Telemetry_AddObjectParam(name) ;
GOG_Telemetry_AddBoolParam("bool", true);
GOG_Telemetry_AddFloatParam("float", 987.765);
GOG_Telemetry_CloseParam();

GOG_Telemetry_SendTelemetryEvent(eventType);
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Telemetry_AddObjectParam

This function adds an object parameter to be applied next time you call [GOG_Telemetry_SendTelemetryEvent](telemetry#gog_telemetry_sendtelemetryevent) or [GOG_Telemetry_SendAnonymousTelemetryEvent](telemetry#gog_telemetry_sendanonymoustelemetryevent).

<br>

**Syntax:**

> ```gml
> GOG_Telemetry_AddObjectParam(name)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the parameter or **empty string** when adding a value to an array.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GOG_Telemetry_ClearParams();
GOG_Telemetry_AddStringParam("hello", "world");

GOG_Telemetry_AddArrayParam (name);
GOG_Telemetry_AddIntParam("int", 123);
GOG_Telemetry_AddFloatParam("float", 987.765);
GOG_Telemetry_CloseParam();

GOG_Telemetry_AddObjectParam(name);
GOG_Telemetry_AddBoolParam("bool", true);
GOG_Telemetry_AddFloatParam("float", 987.765);
GOG_Telemetry_CloseParam();

GOG_Telemetry_SendTelemetryEvent(eventType);
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Telemetry_AddStringParam

This function adds a string parameter to be applied next time you call [GOG_Telemetry_SendTelemetryEvent](telemetry#gog_telemetry_sendtelemetryevent) or [GOG_Telemetry_SendAnonymousTelemetryEvent](telemetry#gog_telemetry_sendanonymoustelemetryevent).

<br>

**Syntax:**

> ```gml
> GOG_Telemetry_AddStringParam(name, value)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the parameter or **empty string** when adding a value to an array.|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value of the parameter.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GOG_Telemetry_ClearParams();
GOG_Telemetry_AddStringParam("hello", "world");

GOG_Telemetry_AddArrayParam (name);
GOG_Telemetry_AddIntParam("int", 123);
GOG_Telemetry_AddFloatParam("float", 987.765);
GOG_Telemetry_CloseParam();

GOG_Telemetry_AddObjectParam(name);
GOG_Telemetry_AddBoolParam("bool", true);
GOG_Telemetry_AddFloatParam("float", 987.765);
GOG_Telemetry_CloseParam();

GOG_Telemetry_SendTelemetryEvent(eventType);
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Telemetry_ClearParams

This function clears all parameters that may have been set so far at any level.

<br>

**Syntax:**

> ```gml
> GOG_Telemetry_ClearParams()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GOG_Telemetry_ClearParams();
GOG_Telemetry_AddStringParam("hello", "world");

GOG_Telemetry_AddArrayParam (name);
GOG_Telemetry_AddIntParam("int", 123);
GOG_Telemetry_AddFloatParam("float", 987.765);
GOG_Telemetry_CloseParam();

GOG_Telemetry_AddObjectParam(name);
GOG_Telemetry_AddBoolParam("bool", true);
GOG_Telemetry_AddFloatParam("float", 987.765);
GOG_Telemetry_CloseParam();

GOG_Telemetry_SendTelemetryEvent(eventType);
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Telemetry_CloseParam

This function closes an object or array parameter and leaves its scope.

<br>

**Syntax:**

> ```gml
> GOG_Telemetry_CloseParam()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GOG_Telemetry_ClearParams();
GOG_Telemetry_AddStringParam("hello", "world");

GOG_Telemetry_AddArrayParam (name);
GOG_Telemetry_AddIntParam("int", 123);
GOG_Telemetry_AddFloatParam("float", 987.765);
GOG_Telemetry_CloseParam();

GOG_Telemetry_AddObjectParam(name);
GOG_Telemetry_AddBoolParam("bool", true);
GOG_Telemetry_AddFloatParam("float", 987.765);
GOG_Telemetry_CloseParam();

GOG_Telemetry_SendTelemetryEvent(eventType);
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Telemetry_GetVisitID

This function retrieves the current VisitID.

> [!NOTE]
>
>  Visit ID is used to link subsequent telemetry events that corresponds to the same action (e.g. game session).

<br>

**Syntax:**

> ```gml
> GOG_Telemetry_GetVisitID()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _VisitID = GOG_Telemetry_GetVisitID();
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Telemetry_ResetVisitID

This function resets the current VisitID.

> **:information_source: NOTE**
>
> The visit ID is used to link subsequent telemetry events that correspond to the same action (e.g. game session).

<br>

**Syntax:**

> ```gml
> GOG_Telemetry_ResetVisitID()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GOG_Telemetry_ResetVisitID();
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Telemetry_SendAnonymousTelemetryEvent

This function sends an anonymous telemetry event.

<br>

**Syntax:**

> ```gml
> GOG_Telemetry_SendAnonymousTelemetryEvent(eventType)
> ```

|Argument|Type|Description|
|----|----|----|
|eventType|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The type of the event.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GOG_Telemetry_ClearParams();
GOG_Telemetry_AddStringParam("hello", "world");

GOG_Telemetry_AddArrayParam (name);
GOG_Telemetry_AddIntParam("int", 123);
GOG_Telemetry_AddFloatParam("float", 987.765);
GOG_Telemetry_CloseParam();

GOG_Telemetry_AddObjectParam(name);
GOG_Telemetry_AddBoolParam("bool", true);
GOG_Telemetry_AddFloatParam("float", 987.765);
GOG_Telemetry_CloseParam();

GOG_Telemetry_SendAnonymousTelemetryEvent(eventType);
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Telemetry_SendTelemetryEvent

This function sends a telemetry event.

<br>

**Syntax:**

> ```gml
> GOG_Telemetry_SendTelemetryEvent(eventType)
> ```

|Argument|Type|Description|
|----|----|----|
|eventType|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The type of the event.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GOG_Telemetry_ClearParams();
GOG_Telemetry_AddStringParam("hello", "world");

GOG_Telemetry_AddArrayParam (name);
GOG_Telemetry_AddIntParam("int", 123);
GOG_Telemetry_AddFloatParam("float", 987.765);
GOG_Telemetry_CloseParam();

GOG_Telemetry_AddObjectParam(name);
GOG_Telemetry_AddBoolParam("bool", true);
GOG_Telemetry_AddFloatParam("float", 987.765);
GOG_Telemetry_CloseParam();

GOG_Telemetry_SendTelemetryEvent(eventType);
```
The code above provides a simple usage example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GOG_Telemetry_SetSamplingClass

This function sets a sampling class to be applied next time you call [GOG_Telemetry_SendTelemetryEvent](telemetry#gog_telemetry_sendtelemetryevent) or [GOG_Telemetry_SendAnonymousTelemetryEvent](telemetry#gog_telemetry_sendanonymoustelemetryevent).

<br>

**Syntax:**

> ```gml
> GOG_Telemetry_SetSamplingClass(name)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the sampling class.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GOG_Telemetry_SetSamplingClass(name);
```
The code above provides a simple usage example.

<br>

<br>