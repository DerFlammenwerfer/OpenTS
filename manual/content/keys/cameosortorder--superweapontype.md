---
key: CameoSortOrder
scope: superweapontype
label: Cameo sort order on a super weapon
see_also: ["system:sidebar", "SidebarSorting"]
when_omitted:
  kind: value
  value: "0"
---

While [`SidebarSorting`](/keys/sidebarsorting/) is on, `CameoSortOrder=` orders superweapon cameos among themselves, lowest first. Cameos with equal values keep their order in `[SuperWeaponTypes]`. With sorting off, the value has no effect.

In the Defenses & Powers category, superweapon cameos sort before structural defenses. No value moves a structural defense ahead of them. [The sidebar page](/systems/sidebar/#the-order-of-the-strips) covers how the order spans both cameo columns.
