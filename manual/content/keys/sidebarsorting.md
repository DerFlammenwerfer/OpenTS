---
key: SidebarSorting
summary: Keeps cameos in a fixed order across the selected category's two columns.
see_also: ["system:sidebar"]
when_omitted:
  kind: value
  value: "yes"
---

With sorting on, cameos in the selected category follow the order that [the sidebar page](/systems/sidebar/#the-order-of-the-strips) describes across both columns. With `SidebarSorting=no`, each new cameo goes to the end of its underlying list, so the order depends on when each type was offered.

The game reads the setting once at startup, and no dialog changes it.

A saved game loaded with sorting off keeps the order its lists had when it was saved, because the order in which the cameos arrived is not recorded.
