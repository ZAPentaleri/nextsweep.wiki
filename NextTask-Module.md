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

## PdfTaskResult

Encapsulates an Asynchronous Task result

|        Key         |     Type     | Description                                                                                  |
|:------------------:|:------------:|:---------------------------------------------------------------------------------------------|
|        `id`        |    string    | PDF Render Task record ID                                                                    |
|      `status`      |    string    | Task status human-readable ID                                                                |
|      `folder`      |    string    | Render output folder ID                                                                      |
|      `staged`      | object array | An array of staged record data objects                                                       |
|  `staged[*].type`  |    string    | Staged record render type                                                                    |
|   `staged[*].id`   |    string    | Staged record ID                                                                             |
|  `staged[*].name`  |    string    | Staged record render file name                                                               |
|     `rendered`     | object array | An array of rendered record data objects                                                     |
| `rendered[*].type` |    string    | Rendered record render type                                                                  |
|  `rendered[*].id`  |    string    | Rendered record ID                                                                           |
| `rendered[*].name` |    string    | Rendered record render file name                                                             |
| `rendered[*].file` |    string    | Rendered record render file ID                                                               |
|      `error`       |    object    | Task error (a serialized representation of the error that caused the task execution to fail) |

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

Gets an array of various data for open Asynchronous Tasks.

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

## dispatchPdfTask

Dispatches a new PDF Render Task.

### Parameters

|        Key        |     Type     | Required | Description                                                                     |
|:-----------------:|:------------:|:--------:|:--------------------------------------------------------------------------------|
|  `configuration`  |    object    | &#x3007; | Render configuration options (currently unused)                                 |
|     `folder`      |    string    | &#x25B3; | The ID of the folder to which rendered PDFs should be saved                     |
|   `folderPath`    |    string    | &#x25B3; | The path of the folder to which rendered PDFs should be saved                   |
|     `records`     | object array | &#x3007; | An array of data representing records to be rendered                            |
| `records[*].type` |    string    | &#x3007; | Render method (currently only a value of "transaction" is supported)            |
|  `records[*].id`  |    string    | &#x3007; | Rendered record ID (currently must represent a transaction)                     |
| `records[*].name` |    string    | &#x2715; | The name that should be assigned to the rendered PDF (e.g. "Invoice_12345.pdf") |

### Returns

A PDF Render Task record ID

## dispatchPdfTaskProcessor (SERVER ONLY)

Dispatches the PDF Render Task processor.

**_CALLING THIS FUNCTION MANUALLY IS NEVER NECESSARY._**

### Returns

Nothing

## getOpenPdfTasks

Gets an array of various data for open PDF Render Tasks.

### Returns

An array of objects representing open PDF Render Tasks

## getPdfTaskResult

Gets the result and/or status of a PDF Render Task by ID.

### Parameters

| Key  |  Type  | Required | Description |
|:----:|:------:|:--------:|:------------|
| `id` | string | &#x3007; | The task ID |

### Returns

A PdfTaskResult instance

***
