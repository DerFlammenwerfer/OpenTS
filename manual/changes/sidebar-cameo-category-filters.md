---
title: Filter sidebar cameos by category
category: feature
release: 0.3.0
targets:
- type: system
  id: sidebar
  effect: changed
- type: command
  id: SidebarUp
  effect: changed
- type: command
  id: LeftSidebarUp
  effect: changed
- type: command
  id: RightSidebarUp
  effect: changed
- type: command
  id: SidebarDown
  effect: changed
- type: command
  id: LeftSidebarDown
  effect: changed
- type: command
  id: RightSidebarDown
  effect: changed
- type: command
  id: SidebarPageUp
  effect: changed
- type: command
  id: LeftSidebarPageUp
  effect: changed
- type: command
  id: RightSidebarPageUp
  effect: changed
- type: command
  id: SidebarPageDown
  effect: changed
- type: command
  id: LeftSidebarPageDown
  effect: changed
- type: command
  id: RightSidebarPageDown
  effect: changed
credit:
- DerFlammenwerfer
---

Six square buttons with house, shield, person, tank, airplane, and anchor icons filter cameos by category; the selected icon is brighter, and each tooltip names its category. The selected category uses both cameo columns, and `SidebarSorting=yes` orders it across both columns; the buttons sit to the left of the power bar. Main Structures is selected at the start of a new or loaded game.
