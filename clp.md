##### Overview

`clp` command-line tool saves, restores and parses Windows Clipboard files (.CLP).

It is based on [ClipboardDotNet](https://github.com/vurdalakov/clipboarddotnet) library.

##### Syntax

```
clp </command> <file name>
```

`/parse` command parses .CLP file.

`/text` command extracts text from .CLP file.

`/save` command saves Clipboard content to .CLP file.

`/restore` command restores Clipboard content from .CLP file.

##### Examples

```dos
clp /parse c:\temp\clipboard.clp
clp /text c:\temp\clipboard.clp
clp /save c:\temp\clipboard.clp
clp /restore c:\temp\clipboard.clp
```
