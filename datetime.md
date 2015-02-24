##### Overview

`datetime` command-line tool prints date and/or time in specified format.

##### Syntax

```
datetime [/options]
```

`/format` option sets the date and/or time output format. See [here](http://msdn.microsoft.com/ru-ru/library/zdtaw1bw.aspx) for details.

`/adddays` option adds the specified number of days to the current date. The number of days can be negative or positive.

`/newline` option adds a new line (CRLF) after output.

##### Examples

```dos
datetime
datetime /format:"dd.MM.yyyy HH.mm.ss.ffff"
datetime /adddays:-1 /format:yyyyMMdd
datetime /newline
```

Usage in .BAT files:

```
for /f "usebackq" %%i in (`datetime.exe /adddays:-1 /format:yyyy-MM-dd`) do set date=%%i
echo %date%
```