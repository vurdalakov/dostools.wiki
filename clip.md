##### Overview

`clip` command-line tool works with Windows Clipboard.

It is based on [ClipboardDotNet](https://github.com/vurdalakov/clipboarddotnet) library.

##### Syntax

```
clip </command>
```

`/erase` command erases Clipboard.

`/parse` command parses Clipboard content.

`/text` command extracts text Clipboard.

`/formats` command lists all registered Clipboard formats.

##### Examples

```dos
clip /erase
clip /parse c:\temp\clipboard.clp
clip /text c:\temp\clipboard.clp
clip /formats
```
