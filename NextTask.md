Asynchronous Task methods.

Tasks are able to return a value asynchronously, performing slow operations
without blocking time-sensitive requests as well as triggering User Events.

## Module import

```
require(['SuiteScripts/NextSweep/next-task'], nextTask => {
    // your code here
});
```

# Classes

## AsyncTaskResult

Encapsulates an Asynchronous Task result

|   Key    |  Type  | Description                                                                                      |
|:--------:|:------:|:-------------------------------------------------------------------------------------------------|
|   `id`   | string | Asynchronous Task record ID                                                                      |
| `status` | string | Task status human-readable ID                                                                    |
| `result` |  any   | Task result (the value returned by the requested function)                                       |
| `error`  | object | Task error (a serialized representation of the error that caused the function execution to fail) |

# Functions

## dispatchAsyncTask

Dispatches a new Asynchronous Task.

### Parameters

|     Key      |             Type              | Required | Description                                                                                                   |
|:------------:|:-----------------------------:|:--------:|:--------------------------------------------------------------------------------------------------------------|
|   `module`   |            string             | &#x3007; | Module to be called on task execution                                                                         |
|  `function`  |            string             | &#x3007; | Function (name) to be called on task execution                                                                |
| `parameters` | any<br>(serializable to JSON) | &#x2715; | Parameters to be passed to the function (must be serializable to JSON)                                        |
|   `spread`   |            boolean            | &#x2715; | Parameter spread flag &mdash; whether to interpret array parameters as one parameter, or multiple parameters. |

### Returns

An Asynchronous Task record ID

## dispatchAsyncTaskProcessor (SERVER ONLY)

Dispatches the Asynchronous Task processor.

**_CALLING THIS FUNCTION MANUALLY IS NEVER NECESSARY._**

### Returns

Nothing

## getOpenAsyncTasks

Gets various data for open Asynchronous Tasks.

### Returns

An array of objects representing open Asynchronous Tasks

## getAsyncTaskResult

Gets the result and/or status of an Asynchronous Task by ID.

### Parameters

| Key  |  Type  | Required | Description |
|:----:|:------:|:--------:|:------------|
| `id` | string | &#x3007; | The task ID |

### Returns

An AsyncTaskResult instance
