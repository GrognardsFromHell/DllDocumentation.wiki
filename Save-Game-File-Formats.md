This page lists the file formats related to save games in ToEE.

= Archive Files

Once the savegame is written, it gets archived into two files: *.tfai and *.tfaf. tfai is in an index file while tfaf contains the actual data files.

== TFAI format

To read or write an index file, continuously read 32-bit integers which specify the type of the entry. The following types are supported:

Type | Description
--- | ---
0 | File
1 | Directory
2 | End of Directory This entry has no body.
3 | End of Index. This entry has no body.

```c
```
