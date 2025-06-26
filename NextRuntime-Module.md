Runtime data retrieval methods.

## Module import

```
require(['SuiteScripts/NextSweep/next-runtime'], nextRuntime => {
    // your code here
});
```

# Functions

## getCurrentScheduledTaskId

Gets the Task ID of the calling Scheduled or Map/Reduce Script.

The task ID is normally not known to the script execution environment itself, so
this function retrieves it by running a search of current scheduled script
instances filtered by the caller's runtime Script ID and Deployment ID.

### Returns

A native Task ID

***
