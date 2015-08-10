##### Overview

`clip` command-line tool works with Windows Clipboard.

It is based on [ClipboardDotNet](https://github.com/vurdalakov/clipboarddotnet) library.

##### Syntax

```
clip </command>
```

`/erase` or `/e` command erases Clipboard.

`/parse` or `/p` command parses Clipboard content.

`/text` or `/t` command extracts text Clipboard.

`/formats` or `/f` command lists all registered Clipboard formats.

##### Examples

```dos
clip /erase
clip /parse c:\temp\clipboard.clp
clip /text c:\temp\clipboard.clp
clip /formats
```
