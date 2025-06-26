Custom List mapping methods.

## Module import

```
require(['SuiteScripts/NextSweep/next-list'], nextList => {
    // your code here
});
```

# Classes

## CustomListOrder

An enum representing Custom List sort types.

|         Key          |        Value         | Description                             |
|:--------------------:|:--------------------:|:----------------------------------------|
| `THE_ORDER_ENTERED`  | "THE_ORDER_ENTERED"  | List entries are ordered as entered     |
| `ALPHABETICAL_ORDER` | "ALPHABETICAL_ORDER" | List entries are ordered alphabetically |

## CustomListEntry

Encapsulates a Custom List entry

|     Key      |  Type   | Description                     |
|:------------:|:-------:|:--------------------------------|
|   `value`    | string  | Entry label ("Value" in the UI) |
|     `id`     | string  | Entry Script ID                 |
| `internalId` | string  | Entry Internal ID (numeric ID)  |
|  `inactive`  | boolean | Entry inactive flag             |

## CustomList

Encapsulates a Custom List definition

|      Key      |         Type          | Description                                                                      |
|:-------------:|:---------------------:|:---------------------------------------------------------------------------------|
|    `name`     |        string         | List title                                                                       |
|     `id`      |        string         | List Script ID                                                                   |
| `internalId`  |        string         | List Internal ID (numeric ID)                                                    |
|    `owner`    |        string         | List owner ID                                                                    |
| `description` |        string         | List description                                                                 |
|    `order`    |    CustomListOrder    | List entry order                                                                 |
|  `inactive`   |        boolean        | Inactive flag                                                                    |
|   `entries`   | CustomListEntry array | List entries &mdash; should not be used directly, use accessor functions instead |

### Class Methods

|             Name              | Description                                |
|:-----------------------------:|:-------------------------------------------|
|         `get(index)`          | Gets a list entry by index                 |
|      `getById(scriptId)`      | Gets a list entry by Script ID             |
| `getByInternalId(internalId)` | Gets a list entry by Internal ID           |
|          `getAll()`           | Gets all list entries (including inactive) |
|         `getActive()`         | Gets all list entries not flagged inactive |
|        `getInactive()`        | Gets all list entries flagged inactive     |

# Functions

## load

Loads a Custom List.

### Parameters

|     Key      |  Type  | Required | Description      |
|:------------:|:------:|:--------:|:-----------------|
|     `id`     | string | &#x25B3; | List Script ID   |
| `internalId` | string | &#x25B3; | List Internal ID |

### Returns

A CustomList instance

***
