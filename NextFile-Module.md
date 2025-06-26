File management methods.

## An important note on file and folder functions

For functions that accepts parameters similar to the following:

- `path`: File/folder path
- `id`: File/folder ID
- `name`: File/folder name
- `folder`: File/folder parent folder ID
- `folderPath`: File/folder parent folder path

_**Only exactly enough information to identify the target file or folder must
be provided to the function.**_

For example, `path` **must not** be passed alongside `id`, because then a
determination would need to be made in which File Cabinet item is intended to be
operated on if the ID refers to a different item than the path.

All legal parameter combinations are listed below:

- `path`
- `id`
- `name` + `folder`
- `name` + `folderPath`

## Module import

```
require(['SuiteScripts/NextSweep/next-file'], nextFile => {
    // your code here
});
```

# Classes

## SearchType

An enum representing search types.

|   Key    |  Value   | Description                                      |
|:--------:|:--------:|:-------------------------------------------------|
|  `ALL`   |  "ALL"   | Return search results for both files and records |
|  `FILE`  |  "FILE"  | Return search results for files only             |
| `FOLDER` | "FOLDER" | Return search results for folders only           |

## ResultType

An enum representing search result types.

|   Key    |  Value   | Description                                  |
|:--------:|:--------:|:---------------------------------------------|
|  `FILE`  |  "FILE"  | A search result representing a File record   |
| `FOLDER` | "FOLDER" | A search result representing a Folder record |

## SearchResult

Encapsulates a search result representing a single file or folder

|    Key    |     Type     | Description                                                                                                  |
|:---------:|:------------:|:-------------------------------------------------------------------------------------------------------------|
| `idPath`  | string array | A file or folder's path within the File Cabinet, as folder and file IDs                                      |
|  `path`   |    string    | A file or folder's path within the File Cabinet, as a slash-delimited string                                 |
|  `type`   |    string    | Search result type (file or folder)                                                                          |
|   `id`    |    string    | A file or folder's internal ID                                                                               |
|  `name`   |    string    | A file or folder's internal name, including file extension for file results                                  |
| `folder`  |    string    | A file or folder's parent folder (nullable only for folders)                                                 |
| `subtype` |    string    | A file or folder's subtype (e.g. "PDF" or "PLAINTEXT" for files, or "DEFAULT" or "SUITESCRIPTS" for folders) |

# Functions

## search

Searches files and folders in the File Cabinet.

### Parameters

|          Key          |  Type   | Required | Default Value | Description                                                                                                                  |
|:---------------------:|:-------:|:--------:|:-------------:|:-----------------------------------------------------------------------------------------------------------------------------|
|        `type`         | string  | &#x2715; |    `FILE`     | Search type (all, file-only, folder-only)                                                                                    |
|        `query`        | string  | &#x3007; |    &mdash;    | Search query &mdash; a name, path, or partial path                                                                           |
|     `baseFolder`      | boolean | &#x2715; |      `0`      | The base folder under which to search (defaults to `0`, representing the File Cabinet root)                                  |
|        `flags`        | object  | &#x2715; |     `{}`      | Search flags (all flags default disabled)                                                                                    |
|  `flags.directChild`  | boolean | &#x2715; |    `false`    | Search only direct children of the base folder                                                                               |
| `flags.caseSensitive` | boolean | &#x2715; |    `false`    | Search only case-matched results (if enabled, "A" does not return results for "a"). If unset, defaults to `exactMatch` value |
|  `flags.exactMatch`   | boolean | &#x2715; |    `false`    | Search only whole-name matches (if enabled, "A" does not return "ABC")                                                       |

### Returns

An array of SearchResult instances

## copy

Copies a single file.

### Parameters

_See note on file and folder functions above._

|       Key        |  Type  | Required | Description                      |
|:----------------:|:------:|:--------:|:---------------------------------|
|      `path`      | string | &#x25B3; | Original file path               |
|       `id`       | string | &#x25B3; | Original file ID                 |
|      `name`      | string | &#x25B3; | Original file name               |
|     `folder`     | string | &#x25B3; | Original file parent folder ID   |
|   `folderPath`   | string | &#x25B3; | Original file parent folder path |
|    `copyPath`    | string | &#x25B3; | Copied file path                 |
|    `copyName`    | string | &#x25B3; | Copied file name                 |
|   `copyFolder`   | string | &#x25B3; | Copied file parent folder ID     |
| `copyFolderPath` | string | &#x25B3; | Copied file parent folder path   |

### Returns

A File instance

## create

Creates a single new file.

### Parameters

_See note on file and folder functions above._

|      Key      |  Type  | Required | Description                                                                                           |
|:-------------:|:------:|:--------:|:------------------------------------------------------------------------------------------------------|
|  `fileType`   | string | &#x3007; | File type (derived from `N/file` > `Type`)                                                            |
|    `path`     | string | &#x25B3; | New file path                                                                                         |
|    `name`     | string | &#x25B3; | New file name                                                                                         |
|   `folder`    | string | &#x25B3; | New file parent folder ID                                                                             |
| `folderPath`  | string | &#x25B3; | New file parent folder path                                                                           |
|  `contents`   | string | &#x2715; | Initial file contents; if the file type is binary (e.g. PDF), the file content must be base64 encoded |
| `description` | string | &#x2715; | File description                                                                                      |
|  `encoding`   | string | &#x2715; | File character encoding (derived from `N/file` > `Encoding`)                                          |
| `isInactive`  | string | &#x2715; | Inactive status                                                                                       |
|  `isOnline`   | string | &#x2715; | Available Without Login status                                                                        |

### Returns

A File instance

## delete

Deletes a single file.

### Parameters

_See note on file and folder functions above._

|     Key      |  Type  | Required | Description             |
|:------------:|:------:|:--------:|:------------------------|
|    `path`    | string | &#x25B3; | File path               |
|     `id`     | string | &#x25B3; | File ID                 |
|    `name`    | string | &#x25B3; | File name               |
|   `folder`   | string | &#x25B3; | File parent folder ID   |
| `folderPath` | string | &#x25B3; | File parent folder path |

### Returns

Nothing

## load

Loads a single file.

### Parameters

_See note on file and folder functions above._

|     Key      |  Type  | Required | Description             |
|:------------:|:------:|:--------:|:------------------------|
|    `path`    | string | &#x25B3; | File path               |
|     `id`     | string | &#x25B3; | File ID                 |
|    `name`    | string | &#x25B3; | File name               |
|   `folder`   | string | &#x25B3; | File parent folder ID   |
| `folderPath` | string | &#x25B3; | File parent folder path |

### Returns

A File instance

## move

Moves a single file.

### Parameters

_See note on file and folder functions above._

|       Key       |  Type  | Required | Description                     |
|:---------------:|:------:|:--------:|:--------------------------------|
|     `path`      | string | &#x25B3; | Initial file path               |
|      `id`       | string | &#x25B3; | File ID                         |
|     `name`      | string | &#x25B3; | Initial file name               |
|    `folder`     | string | &#x25B3; | Initial file parent folder ID   |
|  `folderPath`   | string | &#x25B3; | Initial file parent folder path |
|    `newPath`    | string | &#x25B3; | New file path                   |
|    `newName`    | string | &#x25B3; | New file name                   |
|   `newFolder`   | string | &#x25B3; | New file parent folder ID       |
| `newFolderPath` | string | &#x25B3; | New file parent folder path     |

### Returns

The moved file's ID as a string

## createFolder

Creates a single new folder.

### Parameters

_See note on file and folder functions above._

|     Key      |  Type   | Required | Description                                                            |
|:------------:|:-------:|:--------:|:-----------------------------------------------------------------------|
|    `path`    | string  | &#x25B3; | New folder path                                                        |
|    `name`    | string  | &#x25B3; | New folder name                                                        |
|   `folder`   | string  | &#x25B3; | New folder parent folder ID                                            |
| `folderPath` | string  | &#x25B3; | New folder parent folder path                                          |
| `recursive`  | boolean | &#x25B3; | Enable recursive mode: if parents don't exist, create them recursively |

### Returns

The new folder's ID as a string

## deleteFolder

Deletes a single folder.

### Parameters

_See note on file and folder functions above._

|     Key      |  Type   | Required | Description               |
|:------------:|:-------:|:--------:|:--------------------------|
|    `path`    | string  | &#x25B3; | Folder path               |
|     `id`     | string  | &#x25B3; | Folder ID                 |
|    `name`    | string  | &#x25B3; | Folder name               |
|   `folder`   | string  | &#x25B3; | Folder parent folder ID   |
| `folderPath` | string  | &#x25B3; | Folder parent folder path |

### Returns

The new folder's ID as a string

## moveFolder

Moves a single folder (and its children).

### Parameters

_See note on file and folder functions above._

|       Key       |  Type  | Required | Description                       |
|:---------------:|:------:|:--------:|:----------------------------------|
|     `path`      | string | &#x25B3; | Initial folder path               |
|      `id`       | string | &#x25B3; | Folder ID                         |
|     `name`      | string | &#x25B3; | Initial folder name               |
|    `folder`     | string | &#x25B3; | Initial folder parent folder ID   |
|  `folderPath`   | string | &#x25B3; | Initial folder parent folder path |
|    `newPath`    | string | &#x25B3; | New folder path                   |
|    `newName`    | string | &#x25B3; | New folder name                   |
|   `newFolder`   | string | &#x25B3; | New folder parent folder ID       |
| `newFolderPath` | string | &#x25B3; | New folder parent folder path     |

### Returns

The moved folder's ID as a string

## splitPath

Segments a file path.

E.g. `"SuiteScripts/NextSweep/next-file.js"` becomes
`["SuiteScripts", "NextSweep", "next-file.js"]`

Initial and final slashes are ignored.

### Parameters

| Parameter |  Type  | Required | Description           |
|:---------:|:------:|:--------:|:----------------------|
|  `path`   | string | &#x3007; | A file or folder path |

### Returns

The input path split by forward slash (`/`)

## joinPath

Joins file path segments.

E.g. `["SuiteScripts", "NextSweep", "next-file.js"]` becomes
`"SuiteScripts/NextSweep/next-file.js"`

### Parameters

|  Parameter  |                Type                 | Required | Description                 |
|:-----------:|:-----------------------------------:|:--------:|:----------------------------|
| (arguments) | string arguments \|<br>string array | &#x3007; | A split file or folder path |

### Returns

The input path joined by forward slashes (`/`)

## sanitizeFileName

Sanitizes a file name by replacing illegal characters with underscores.

E.g. `"asdf?gh/jkl.txt"` becomes `asdf_gh_jkl.txt`

### Parameters

| Parameter  |  Type  | Required | Description |
|:----------:|:------:|:--------:|:------------|
| `fileName` | string | &#x3007; | A file name |

### Returns

The input path split by forward slash (`/`)

## getFileId

Gets a file's ID by path.

### Parameters

| Parameter |  Type  | Required | Description |
|:---------:|:------:|:--------:|:------------|
|  `path`   | string | &#x3007; | A file path |

### Returns

A file's ID as a string, or null if it doesn't exist

## getFilePath

Gets a file's path by ID.

### Parameters

| Parameter |  Type  | Required | Description |
|:---------:|:------:|:--------:|:------------|
|   `id`    | string | &#x3007; | A file ID   |

### Returns

A file's path, or null if it doesn't exist

## getFileName

Gets a file's name (extension inclusive) by ID.

### Parameters

| Parameter |  Type  | Required | Description |
|:---------:|:------:|:--------:|:------------|
|   `id`    | string | &#x3007; | A file ID   |

### Returns

A file's name, or null if it doesn't exist

## getFileParent

Get's a file's parent folder (ID) by ID.

### Parameters

| Parameter |  Type  | Required | Description |
|:---------:|:------:|:--------:|:------------|
|   `id`    | string | &#x3007; | A file ID   |

### Returns

A file's parent folder ID as a string, or null if the file doesn't exist

## getFolderId

Get's a folder's ID by path.

### Parameters

| Parameter |  Type  | Required | Description   |
|:---------:|:------:|:--------:|:--------------|
|  `path`   | string | &#x3007; | A folder path |

### Returns

A folder's ID as a string, or null if it doesn't exist

## getFolderPath

Gets a folder's path by ID.

### Parameters

| Parameter |  Type  | Required | Description |
|:---------:|:------:|:--------:|:------------|
|   `id`    | string | &#x3007; | A folder ID |

### Returns

A folder's path, or null if it doesn't exist

## getFolderName

Get's a folder's name by ID.

### Parameters

| Parameter |  Type  | Required | Description |
|:---------:|:------:|:--------:|:------------|
|   `id`    | string | &#x3007; | A folder ID |

### Returns

A folder's name, or null if it doesn't exist

## getFolderParent

Gets a folder's parent (ID) by ID.

### Parameters

| Parameter |  Type  | Required | Description |
|:---------:|:------:|:--------:|:------------|
|   `id`    | string | &#x3007; | A folder ID |

### Returns

A folder's parent folder ID as a string, or null if the target is a root folder
or it doesn't exist

***
