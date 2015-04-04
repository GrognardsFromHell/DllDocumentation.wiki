# Sector Lights

A light in the sector file has the following basic structure:

```c
struct SectorLight {
  int field0;
  int field4;
  int type;
  int fieldc;
  int field10;
  int field14;
  location pos; // x, y, offsx, offsy
  float offsetZ; // Speculation
  int field_2c;
  int field_30;
  int field_34;
  int field_38;
  int field_3c;
};
```

If the type field has flag `0x10` set, the following structure is used instead:

```c
struct SectorLightWithParticles : public SectorLight {
  int particleSystemHash; // Hash of the particle system name. Can be 0 to disable particles.
  int particleSystemHandle; // Should be 0. Is set at runtime
};
```

If the type field has flag `0x40` and *not* `0x10` set (they are mutually exclusive), the following structure is used:

```c 
struct SectorLightWithDayNightCycle : public SectorLightWithParticles {
  int field0;
  int field4;
  int field8;
  int fieldc;
  int field10;
  int field14;
  int field18;
  int partsysHashCode; // See above. This particle sys only plays at night.
  int partsysHandle; // See above.
};
```
