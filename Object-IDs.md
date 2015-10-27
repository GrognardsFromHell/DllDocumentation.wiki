There are two major forms of object ids, which are permanent object ids (size 24 bytes) and object handles, which are only valid as long as the object is resident in memory.

The objects storage space is handled by the master object table, which gives out the handles to identify the location of objects in the table. It also manages an index that maps from permanent object ids to handles.

# Permanent Object IDs

A permanent object id is in reality a union whose content depends on the type of the id. The union will start with a type value, which is 16-bit. The following types are known to exist:

1. NULL (0)
2. Proto (1)
3. GUID (2)
4. Positional (3)
5. Handle (0xFFFE)
6. Blocked (0xFFFF)

```
enum ObjectIDType : uint16_t {
  OIT_NULL = 0,
  OIT_PROTO = 1,
  OIT_GUID = 2,
  OIT_POSITIONAL = 3,
  OIT_HANDLE = 0xFFFE,
  OIT_BLOCKED = 0xFFFF
};

#pragma pack(push, 8)
struct ObjectID {
  ObjectIDType type;
  union { 
    int protoId;
    GUID guid;
    struct Positional {
      locXY pos; // Position (x,y)
      int tempId; // Unknown purpose
      int map;
    } pos;
  } id;
};
#pragma pack(pop)
```

# Object Handles

Object handles are 64-bit values that contain information about the runtime location of an object in memory.

