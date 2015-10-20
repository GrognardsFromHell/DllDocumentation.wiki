# Overview

The clipping geometry is organized into three types of files:

- An index file called `clipping.cgf` in the map directory, which defines the actual geometry mesh files used by the map.
- An instance file called `clipping.cif` in the map directory, which instantiates the geometry defined in `clipping.cgf`.
- The actual geometry files referenced by `clipping.cgf`.

## clipping.cgf

Has a very simple structure.

```
struct CgfFile {
  uint32_t count;
  char filename[260][count];
}
```

## clipping.cif

## Geometry Files