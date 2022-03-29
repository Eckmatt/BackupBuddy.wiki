# Error and Bug Tracker

Common Errors and Bugs and ways to troubleshoot it


#### ConvertFrom-Json and other Json issues
* `Unrecognized escape sequence` - most often this is an issue with using characters in a json file that work as unique operators, like backslash in file paths. Using double of these operators seems to make them work as intended
* `Invalid JSON primitive` - use json formatter to try and resolve problems