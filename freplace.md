##### Overview

`freplace` command-line tool replaces text in a text file.

##### Syntax

```dos
freplace <file name> <text to replace> <text to replace with> [-silent]
```

###### Options

`-silent` shows no error messages; please check exit code

##### Examples

```dos
freplace dostools.wxs "ApplicationVersion" "%version%"
```
