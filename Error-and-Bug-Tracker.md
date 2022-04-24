# Error and Bug Tracker

Common Errors and Bugs and ways to troubleshoot it


#### ConvertFrom-Json and other Json issues
* `Unrecognized escape sequence` - most often this is an issue with using characters in a json file that work as unique operators, like backslash in file paths. Using double of these operators seems to make them work as intended
* `Invalid JSON primitive` - use json formatter to try and resolve problems
* `Exception calling "Remove" with "1" argument(s)` - due to Object Arrays having a fixed size, we cannot just "remove" an entry from the array. We can perform a slick trick where we create a new array that simply doesn't include the old entry. We can do this using `$array = $array | Where-Object {$_ -ne $entry}`