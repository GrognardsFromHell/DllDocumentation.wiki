# Path Nodes

Stored on a per-map basis in pathnode.pnd

The file has the following structure (with no padding):

```c 
000000 DWORD count
repeat count times:
  000000 DWORD id
  000004 DWORD x
  000008 DWORD y
  00000C FLOAT xoffset
  000010 FLOAT yoffset
  000014 DWORD neighbourCount
  repeat neighbourCount times:
    000000 DWORD neighbourId
```