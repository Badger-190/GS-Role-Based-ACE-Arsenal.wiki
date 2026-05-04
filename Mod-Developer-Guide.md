# Introduction
Below, you can find information and examples on how to define new presets, modules, and some other tricks. This will be explained for all levels of coders so if you know how to set certain things up just skip them.

---
# Custom Modules
There are three types of custom modules Dedicated Arsenal Units (DAU), Qualification, and Common.
The modules themselves are defined in CfgVehicles and the contents are defined in CfgGSRAArsenalDAU, CfgGSRAArsenalQuals, and CfgGSRAArsenalCommon.
> Note: If you make DAU modules and qualification modules it is best to do per player so each player would have there own slot otherwise it is best to skip the qualification modules and only use the DAU modules.
---
### config.ccp Configuration

Like any mod it starts with you CfgPatches you can set this up how you like but make sure you have in required addons "GSRA_Modules"
```
class CfgPatches {
    class ADDON {
        name = COMPONENT_NAME;
        units[] = {};
        weapons[] = {};
        requiredVersion = REQUIRED_VERSION;
        requiredAddons[] = { "GSRA_Modules" };
        author = AUTHOR;
    };
};
```
---
### Module Category
Next setup the category the modules will show up in. You can change the name of these to whatever you may like

```
class CfgFactionClasses
{
    class GSRA_DAU_Modules
    {
        displayName = "[GSRA] DAU Modules";
        priority = 2;
        side = 7;
    };
    class GSRA_Qual_Modules
    {
        displayName = "[GSRA] Qual Modules";
        priority = 2;
        side = 7;
    };
    class GSRA_Common_Modules
    {
        displayName = "[GSRA] Common Modules";
        priority = 2;
        side = 7;
    };
};
```
---
### CfgVehicles
This is where you define the modules for them to show up in the Eden menu.
```
class CfgVehicles
{
    class GSRA_Module_Base;
    class AttributesBase;
    class ModuleDescription;

    // Dedicated Arsenal Unit Modules
    class GSRA_Module_DAU_SquadLeader: GSRA_Module_Base
	{
		scope = 2;
		displayName = "DAU - SquadLeader";
		icon = "z\GSRA\addons\modules\data\DAU_ca.paa";
		category = "GSRA_DAU_Modules";
		class Attributes: AttributesBase
		{
			class ModuleDescription: ModuleDescription{};
		};
		class ModuleDescription: ModuleDescription
		{
			description = "Dedicated Arsenal Unit for SquadLeader. Internal role-definition module.";
			sync[] = {"AnyVehicle","AnyPerson"};
		};
	};

        class GSRA_Module_Qual_ExplosivesSpecialist: GSRA_Module_Base
	{
		scope = 2;
		displayName = "QUAL - ExplosivesSpecialist";
		icon = "z\GSRA\addons\modules\data\qual_ca.paa";
		category = "GSRA_Qual_Modules";
		class Attributes: AttributesBase
		{
			class ModuleDescription: ModuleDescription{};
		};
		class ModuleDescription: ModuleDescription
		{
			description = "Qualification module for ExplosivesSpecialist. Sync to Arsenal Units or DAU modules to append prefilled allowed items.";
			sync[] = {};
		};
	};
        class GSRA_Module_COM_Medical: GSRA_Module_Base
	{
		scope = 2;
		displayName = "COM - Medical";
		icon = "z\GSRA\addons\modules\data\arsenal_common_ca.paa";
		category = "GSRA_Common_Modules";
		class Attributes: AttributesBase
		{
			class ModuleDescription: ModuleDescription{};
		};
		class ModuleDescription: ModuleDescription
		{
			description = "Common Arsenal preset module";
			sync[] = {};
		};
	};
};
```
---
## Setting up your module contents
Here is where we define all the class names of units and items and tie those items to a specific module.

### DAU module contents
```
class CfgGSRAArsenalDAU
{
    class Default;

    class Squad_Leader: Default
    {
        displayName = "Squad Leader";
        moduleClass = "GSRA_Module_DAU_SquadLeader";
        unitClassnames[] = { "B_Soldier_SL_F" };
        items[] = {
            "arifle_MX_Hamr_pointer_F",
            "hgun_P07_F",
            "Binocular",
            "30Rnd_65x39_caseless_mag",
            "30Rnd_65x39_caseless_mag_Tracer",
            "16Rnd_9x21_Mag",
            "HandGrenade",
            "B_IR_Grenade",
            "SmokeShell",
            "SmokeShellGreen",
            "SmokeShellBlue",
            "SmokeShellOrange",
            "Chemlight_green",
            "acc_pointer_IR",
            "optic_Hamr",
            "ACE_fieldDressing",
            "ACE_packingBandage",
            "ACE_morphine",
            "ACE_tourniquet",
            "U_B_CombatUniform_mcam_vest",
            "V_PlateCarrierGL_rgr",
            "H_HelmetB_desert",
            "ItemMap",
            "ItemCompass",
            "ItemWatch",
            "ItemRadio",
            "ItemGPS",
            "NVGoggles"
        };
        function = "";
    };
};
```
---
### Qualification Modules
These modules must be synced to DAU modules to give that role/player the items for that qualification.
```
class CfgGSRAArsenalQuals
{
    class Default;

    class Explosives_Specialist: Default
    {
        displayName = "Explosives Specialist";
        moduleClass = "GSRA_Module_Qual_ExplosivesSpecialist";
        unitClassnames[] = { "B_soldier_exp_F" };
        items[] = {
            "arifle_MXC_Holo_pointer_F",
            "hgun_P07_F",
            "30Rnd_65x39_caseless_mag",
            "Chemlight_green",
            "16Rnd_9x21_Mag",
            "APERSMine_Range_Mag",
            "HandGrenade",
            "SmokeShell",
            "SmokeShellGreen",
            "APERSBoundingMine_Range_Mag",
            "ClaymoreDirectionalMine_Remote_Mag",
            "SLAMDirectionalMine_Wire_Mag",
            "DemoCharge_Remote_Mag",
            "acc_pointer_IR",
            "optic_Holosight",
            "ACE_Clacker",
            "ACE_DefusalKit",
            "ACE_fieldDressing",
            "ACE_packingBandage",
            "ACE_morphine",
            "ACE_tourniquet",
            "MineDetector",
            "U_B_CombatUniform_mcam",
            "V_PlateCarrierGL_rgr",
            "B_Kitbag_rgr_Exp",
            "H_HelmetSpecB",
            "ItemMap",
            "ItemCompass",
            "ItemWatch",
            "ItemRadio",
            "NVGoggles"
        };
        function = "";
    };
};
```
---
### Common Modules
These are shared items between all roles.
```
class CfgGSRAArsenalCommon
{
    class Default;

    class Medical: Default
    {
        displayName = "Medical";
        moduleClass = "GSRA_Module_COM_Medical";
        items[] = {
            "ACE_painkillers",
            "ACE_adenosine",
            "ACE_fieldDressing",
            "ACE_elasticBandage",
            "ACE_packingBandage",
            "ACE_quikclot",
            "ACE_bloodIV",
            "ACE_bloodIV_250",
            "ACE_bloodIV_500",
            "ACE_bodyBag",
            "ACE_bodyBag_blue",
            "ACE_bodyBag_white",
            "ACE_epinephrine",
            "ACE_morphine",
            "ACE_personalAidKit",
            "ACE_plasmaIV",
            "ACE_plasmaIV_250",
            "ACE_plasmaIV_500",
            "ACE_salineIV",
            "ACE_salineIV_250",
            "ACE_salineIV_500",
            "ACE_splint",
            "ACE_suture",
            "ACE_tourniquet",
            "ACE_surgicalKit",
            "B_Bergen_dgtl_F"
        };
        function = "";
    };
};
---
```
### Script Tip
Here is a script you can run in the admin console while in game with the kit equipped to get the content of the module faster.
There are two things to change on this script.
1. Rifleman - This is the display name of the contents.
2. MYTAG_Module_DAU_NAME - This is the class name of the module you are tying it to.
```
params [
    ["_displayName", "Rifleman", [""]],
    ["_moduleClass", "MYTAG_Module_DAU_NAME", [""]],
    ["_unitClassname", typeOf player, [""]],
    ["_functionName", "", [""]]
];

private _weapons = [
    primaryWeapon player,
    secondaryWeapon player,
    handgunWeapon player,
    binocular player
] select { _x != "" };
_weapons = _weapons arrayIntersect _weapons;

private _magazines = magazinesAmmoFull player apply { _x # 0 };
_magazines = _magazines arrayIntersect _magazines;

private _uniforms = [uniform player] select { _x != "" };
private _vests = [vest player] select { _x != "" };
private _backpacks = [backpack player] select { _x != "" };
private _headgear = [headgear player] select { _x != "" };
private _facewear = [goggles player] select { _x != "" };

_uniforms = _uniforms arrayIntersect _uniforms;
_vests = _vests arrayIntersect _vests;
_backpacks = _backpacks arrayIntersect _backpacks;
_headgear = _headgear arrayIntersect _headgear;
_facewear = _facewear arrayIntersect _facewear;

private _roleItems = [];
_roleItems append (primaryWeaponItems player select { _x != "" });
_roleItems append (secondaryWeaponItems player select { _x != "" });
_roleItems append (handgunItems player select { _x != "" });
_roleItems append uniformItems player;
_roleItems append vestItems player;
_roleItems append backpackItems player;

_roleItems = _roleItems select { _x != "" };
_roleItems = _roleItems arrayIntersect _roleItems;
_roleItems = _roleItems select {
    !(_x in _weapons)
    && !(_x in _magazines)
    && !(_x in _uniforms)
    && !(_x in _vests)
    && !(_x in _backpacks)
    && !(_x in _headgear)
    && !(_x in _facewear)
};

private _extraLinkedItems = assignedItems player;
_extraLinkedItems = _extraLinkedItems select { _x != "" };
_extraLinkedItems = _extraLinkedItems arrayIntersect _extraLinkedItems;
_extraLinkedItems = _extraLinkedItems select {
    !(_x in _weapons)
    && !(_x in _magazines)
    && !(_x in _uniforms)
    && !(_x in _vests)
    && !(_x in _backpacks)
    && !(_x in _headgear)
    && !(_x in _facewear)
    && !(_x in _roleItems)
};

private _allItems = [];
_allItems append _weapons;
_allItems append _magazines;
_allItems append _roleItems;
_allItems append _uniforms;
_allItems append _vests;
_allItems append _backpacks;
_allItems append _headgear;
_allItems append _facewear;
_allItems append _extraLinkedItems;

_allItems = _allItems select { _x != "" };
_allItems = _allItems arrayIntersect _allItems;

private _toConfigArray = {
    params ["_arr", ["_indent", "        ", [""]]];

    if (_arr isEqualTo []) exitWith { "{}" };

    private _lines = _arr apply {
        format ['%1"%2"', _indent, _x]
    };

    "{" + endl
    + (_lines joinString ("," + endl))
    + endl
    + "    }"
};

private _className = _displayName;
_className = _className splitString " -/" joinString "_";
_className = _className splitString "()" joinString "";
_className = _className splitString "[]" joinString "";
_className = _className splitString ",." joinString "";

private _text =
    format ["class %1: Default", _className] + endl
    + "{" + endl
    + format ['    displayName = "%1";', _displayName] + endl
    + format ['    moduleClass = "%1";', _moduleClass] + endl
    + format ['    unitClassnames[] = { "%1" };', _unitClassname] + endl
    + "    items[] = " + ([_allItems] call _toConfigArray) + ";" + endl
    + format ['    function = "%1";', _functionName] + endl
    + "};";

copyToClipboard _text;
hint "DAU config block copied to clipboard.";
```
This then converts to something like this
```
class Squad_Leader: Default
    {
        displayName = "Squad Leader";
        moduleClass = "GSRA_Module_DAU_SquadLeader";
        unitClassnames[] = { "B_Soldier_SL_F" };
        items[] = {
            "arifle_MX_Hamr_pointer_F",
            "hgun_P07_F",
            "Binocular",
            "30Rnd_65x39_caseless_mag",
            "30Rnd_65x39_caseless_mag_Tracer",
            "16Rnd_9x21_Mag",
            "HandGrenade",
            "B_IR_Grenade",
            "SmokeShell",
            "SmokeShellGreen",
            "SmokeShellBlue",
            "SmokeShellOrange",
            "Chemlight_green",
            "acc_pointer_IR",
            "optic_Hamr",
            "ACE_fieldDressing",
            "ACE_packingBandage",
            "ACE_morphine",
            "ACE_tourniquet",
            "U_B_CombatUniform_mcam_vest",
            "V_PlateCarrierGL_rgr",
            "H_HelmetB_desert",
            "ItemMap",
            "ItemCompass",
            "ItemWatch",
            "ItemRadio",
            "ItemGPS",
            "NVGoggles"
        };
        function = "";
    };
```
---
# Advanced Features
If you are using a system like HEMTT you can use MACROS so your config does not extend 5000 lines.

---
## Macro utilities
```
#define _QUOTE(x) #x
#define QUOTE(x) _QUOTE(x)
#define CAT(a,b) a##b
```
---
## DAU Macro
```
#define MACRO_ARS_MEMBER(MEMBER) \
class CAT(GSRA_Module_DAU_,MEMBER): GSRA_Module_Base \
{ \
    scope = 2; \
    displayName = QUOTE(DAU - MEMBER); \
    icon = "z\GSRA\addons\modules\data\DAU_ca.paa"; \
    category = "GSRA_DAU_Modules";\
    class Attributes: AttributesBase \
    { \
        class ModuleDescription: ModuleDescription {}; \
    }; \
    class ModuleDescription: ModuleDescription \
    { \
        description = QUOTE(Dedicated Arsenal Unit for MEMBER. Internal role-definition module.); \
        sync[] = { "AnyVehicle", "AnyPerson" }; \
    }; \
};
```
---
## Qual Macro
```
#define MACRO_ARS_QUAL(QUALIFICATION) \
class CAT(GSRA_Module_Qual_,QUALIFICATION): GSRA_Module_Base\
{\
    scope = 2;\
    displayName = QUOTE(QUAL - QUALIFICATION);\
    icon = "z\GSRA\addons\modules\data\qual_ca.paa";\
    category = "GSRA_Qual_Modules";\
    class Attributes: AttributesBase\
    {\
        class ModuleDescription: ModuleDescription {};\
    };\
    class ModuleDescription: ModuleDescription\
    {\
        description = QUOTE(Qualification module for QUALIFICATION. Sync to Arsenal Units or DAU modules to append prefilled allowed items.);\
        sync[] = {};\
    };\
};
```
---
## Common Macro
```
#define MACRO_ARS_COMMON(COMMON) \
class CAT(GSRA_Module_COM_,COMMON): GSRA_Module_Base\
{\
	scope = 2;\
	displayName = QUOTE(COM - COMMON);\
	icon = "z\GSRA\addons\modules\data\arsenal_common_ca.paa";\
    category = "GSRA_Common_Modules";\
	class Attributes: AttributesBase\
	{\
		class ModuleDescription: ModuleDescription {};\
	};\
	class ModuleDescription: ModuleDescription\
	{\
		description = "Common Arsenal preset module";\
		sync[] = {};\
	};\
};
```