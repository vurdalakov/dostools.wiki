##### Overview

`xslt` is a command-line XSLT processor.

It is a wrapper around [`XslCompiledTransform`](https://msdn.microsoft.com/en-us/library/system.xml.xsl.xslcompiledtransform.aspx) class.

##### Syntax

```
xslt <data file> <style sheet file> <output file> [/options] ...
```

`/EnableScript` option enables support for embedded script blocks in XSLT style sheets.

##### Examples

```
xslt userdata.xml template.xsl userdata.html /EnableScript
```