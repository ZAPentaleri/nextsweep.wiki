Client-supporting helper methods.

## Module import

```
require(['SuiteScripts/NextSweep/next-client'], nextRuntime => {
    // your code here
});
```

# Functions

## requestSuitelet

Makes a network request to a Suitelet, returning a JSON (as object), blob, or
string response.

### Parameters

|      Key       |  Type  | Required | Description                                                                                                |
|:--------------:|:------:|:--------:|:-----------------------------------------------------------------------------------------------------------|
|     `url`      | string | &#x2715; | A URL to request                                                                                           |
|   `scriptId`   | string | &#x2715; | The script ID of a Suitelet to call                                                                        |
| `deploymentId` | string | &#x2715; | The deployment ID of a Suitelet to call                                                                    |
|    `method`    | string | &#x2715; | Request method (defaults to "GET")                                                                         |
|  `parameters`  | string | &#x2715; | Request URL params                                                                                         |
|     `body`     | string | &#x2715; | Request body                                                                                               |
|   `headers`    | string | &#x2715; | Request headers                                                                                            |
| `responseType` | string | &#x2715; | Request response type override (e.g. if JSON isn't identified automatically, this should be set to "JSON") |

_Note: Either `url`, or a combination of `scriptId` and `deploymentId` should be
provided. If neither option is provided, the URL of the requesting client will
be requested (useful for calling the backend of a Suitelet from its associated
Client execution environment; probably not useful in any other case)_

### Returns

An object (derived from JSON), Blob, or string representing a network response

## escapeHtml

Escapes various symbols that have syntactic meaning in HTML with their
corresponding HTML entities for the purpose of later inserting the resultant
strings into the DOM.

Escaped characters: `&`, `<`, `>`, `"`, `'`

Optionally escaped characters: `\n`

### Parameters

|      Parameter      |  Type   | Required | Description                                                                             |
|:-------------------:|:-------:|:--------:|:----------------------------------------------------------------------------------------|
|     `unescaped`     | string  | &#x3007; | The unescaped input string                                                              |
| `convertLineBreaks` | boolean | &#x2715; | Whether to replace line breaks with <br> elements or leave them intact (defaults false) |

### Returns

A sanitized string

***
