##### Overview

`atoms` command-line tool works with Windows global and user atom tables.

##### Syntax

```
atom <-command>

atom <-command:parameter>
```

`-ga` command adds a string to Windows global atom table (GlobalAddAtom).

`-gd` command deletes global atom (GlobalDeleteAtom).

`-gf` command finds a string in Windows global atom table (GlobalFindAtom).

`-gq` command queries basic information about global atom (GlobalGetAtomName).

`-ge` command enumerates Windows global atom table strings (GlobalGetAtomName).

`-na` command adds a string to Windows global atom table (NtAddAtom).

`-nd` command deletes global atom (NtDeleteAtom).

`-nf` command finds a string in Windows global atom table (NtFindAtom).

`-nq` command queries basic information about global atom (NtQueryInformationAtom).

`-ne` command enumerates Windows global atom table strings (NtQueryInformationAtom).

`-ua` command adds a string to Windows user atom table (RegisterClipboardFormat).

`-uf` command finds a string in Windows user atom table (GetClipboardFormatName).

`-uq` command queries basic information about user atom (GetClipboardFormatName).

`-ue` command enumerates Windows user atom table strings (GetClipboardFormatName).

##### Examples

```dos
atoms -na:vurdalakov
atoms -nd:50802
atoms -nf:vurdalakov
atoms -nq:50802
atoms -ne
```

##### Keywords

`C#`, `NtAddAtom`, `NtFindAtom`, `NtDeleteAtom`, `NtQueryInformationAtom`, `GlobalAddAtom`, `GlobalDeleteAtom`, `GlobalFindAtom`, `GlobalGetAtomName`, `GetClipboardFormatName`

##### Links

  * [Atom Tables on MSDN](https://msdn.microsoft.com/en-us/library/windows/desktop/ms649053.aspx)
  * [Smashing The Atom: Extraordinary String-based Attacks (PPT)](http://www.azimuthsecurity.com/resources/recon2012_mandt.pptx)