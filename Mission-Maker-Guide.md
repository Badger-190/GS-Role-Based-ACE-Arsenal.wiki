## Overview

The **Mission Maker Guide** explains how to use **GSRA Role Based Arsenal** inside Eden Editor when building Arma 3 missions.

This guide is intended for mission makers, Zeus staff, operation builders, and unit staff who need to place and configure the arsenal system before an operation.

GSRA Role Based Arsenal is designed to make mission setup cleaner by allowing players to access equipment based on their assigned role instead of giving everyone access to a full unrestricted ACE Arsenal.

---

## Purpose of the Mission Maker Guide

The goal of this guide is to help mission makers:

- Place the correct arsenal modules
- Configure role-based arsenal access

---

## Required Mods

Before using GSRA Role Based Arsenal in a mission, make sure the following mods are loaded:

- **CBA_A3**
- **ACE3**
- **GSRA Role Based Arsenal**

If an item is included in a role arsenal but the mod containing that item is not loaded, the item will not appear correctly.

---

## Basic Mission Setup

To use the role-based arsenal system in a mission:

1. Open the mission in **Eden Editor**.
2. Place the Arsenal Core Module found under [GSRA] Arsenal Modules.
3. Place two sets of units one for the arsenal that contains one of each type of unit. So if you have three UAV Operators you only need to place one for the system.
4. Place an Arsenal Units for each unit and sync one unit to one module.
> If you want a role to have more items than what you can put on a standard unit place a crate with storage and put the items in and sync that to the units module as well. You can also add items into the module its self via the items section like ["Item1","Item2","Item3"]
5. Place a Arsenal Boxes module and sync any object/s that you want to be arsenals to the module.
6. If you have items for all units then place a common items module and either input the items in the module or sync a crate to the module.
7. Test the arsenal using multiple player roles.
