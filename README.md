# Player POI

Marks abandoned ships, lockboxes, stations, and any point in space, either automatically or manually.

## Features

- **Creation of custom POIs** on the map at any location or by assignment to objects (non-player stations, gates, abandoned ships, lockboxes).
- **Automatic name generation** for POIs based on the assigned object name or location coordinates.
- **Automatic POI assignment** to newly discovered abandoned ships, lockboxes, and data vaults, with optional exclusion during claim procedures for ships.
- **Selectable position** - a POI assigned to an object is placed above it or beside it (north, east, south or west), and a POI created on the map can be placed above or below the plane of the sector.
- **Duplicate prevention** - checks prevent creating multiple POIs at the same location.
- **POI management tab** in the Property Owned Information menu for centralized access to all your POIs.
- **Context menu** for POIs in space and on the map, with options to rename, self-destruct, or locate POIs.
- **Optimized rename window location** - rename dialog appears near the selected POI instead of at the mouse cursor.
- **A "hidden" feature** - discover it only by using the mod.

## Requirements

- **X4: Foundations**: Version 8.00HF3 or 9.00 and newer.
- **UI Extensions and HUD**: Version v8.0.4.0 or higher by [kuertee](https://next.nexusmods.com/profile/kuertee?gameId=2659).
  - Available on Nexus Mods: [UI Extensions and HUD](https://www.nexusmods.com/x4foundations/mods/552)
- **Mod Support APIs**: Version 1.95 or higher by [SirNukes](https://next.nexusmods.com/profile/sirnukes?gameId=2659).
  - Available on Steam: [SirNukes Mod Support APIs](https://steamcommunity.com/sharedfiles/filedetails/?id=2042901274)
  - Available on Nexus Mods: [Mod Support APIs](https://www.nexusmods.com/x4foundations/mods/503)
- **Options Helper**: Version 1.30 or higher by [Chem O`Dun](https://next.nexusmods.com/profile/ChemODun/mods?gameId=2659).
  - Available on Steam: [Options Helper](https://steamcommunity.com/sharedfiles/filedetails/?id=3715253556)
  - Available on Nexus Mods: [Options Helper](https://www.nexusmods.com/x4foundations/mods/2089)
- **Print Extension List**: Version 1.00 or higher by [Chem O`Dun](https://next.nexusmods.com/profile/ChemODun/mods?gameId=2659).
  - Available on Steam: [Print Extension List](https://steamcommunity.com/sharedfiles/filedetails/?id=3770927339)
  - Available on Nexus Mods: [Print Extension List](https://www.nexusmods.com/x4foundations/mods/2191)
- **Lua Log API**: Version 1.01 or higher by [Chem O`Dun](https://next.nexusmods.com/profile/ChemODun/mods?gameId=2659).
  - Available on Steam: [Lua Log API](https://steamcommunity.com/sharedfiles/filedetails/?id=3823580916)
  - Available on Nexus Mods: [Lua Log API](https://www.nexusmods.com/x4foundations/mods/2473)

## Compatibility

- With [Custom Tabs](https://www.nexusmods.com/x4foundations/mods/842) mod by [Mycu](https://www.nexusmods.com/x4foundations/users/7018859)

### Limitations

- As the standard `Rename` window is used for renaming POIs, there is a standard game limitation on the name length that can be applied.
- `POI` is not attached to the assigned object, but there is a check implemented which will prevent a second `POI` from being assigned to an object that already has one.

## Installation

- **Steam Workshop**: [Player POI](https://steamcommunity.com/sharedfiles/filedetails/?id=3672692813)
- **Nexus Mods**: [Player POI](https://www.nexusmods.com/x4foundations/mods/1990)

### Update from a version before 8.00.10

- Nexus Mods: the new version has to overwrite the files of the old one. Then check in the list of extensions that there are not two mods with the name **Player POI**. If there are, remove the one whose id is not `ws_3672692813` (the `id` is in the file `content.xml` in the folder of the mod).

## Save state

**No** (removing the extension does not break saves).

## Usage

### Creating a POI on the map

To create a `POI` on the map, simply open the holomap, right-click on any location and select `Create POI at ...` from the context menu. A new POI will be created at the selected location with a default name based on the coordinates.

![Creating a POI on the map](docs/images/create_poi_on_map_at_any_point.png)

The created `POI` will be visible on the map and in the `Player POI` tab of the Property Owned Information, where you can manage it (like renaming or self-destructing it) using the context menu.

![POI created at the selected point on the map](docs/images/created_poi_at_point_on_map.png)

Additionally, you can assign a `POI` to an object on the map (like a station, gate, abandoned ship, or lockbox) by right-clicking on the object and selecting `Assign POI` from the context menu. The `POI` will be created and automatically located near the object, and its name will be generated based on the object's name.

Context menu for assigning a `POI` to an object on the map is exactly the same as in space, see the next section for details.

### Creating a POI in space

In space, you can only assign a `POI` to an object (like a station, gate, abandoned ship, or lockbox) by right-clicking on the object and selecting `Assign POI` from the context menu. The `POI` will be created and automatically located near the object, and its name will be generated based on the object's name.

![Assigning a POI to an object in space](docs/images/assign_poi_on_object_in_space.png)

The created `POI` will be visible in space, on a map and in the `Player POI` tab of the Property Owned Information, where you can manage it (like renaming or self-destructing it) using the context menu.

![POI assigned to an object in space](docs/images/poi_assigned_on_object_in_space.png)

### Managing POIs

You can manage your created `POIs` in space, on map and in the `Player POI` tab of the Property Owned Information.
All management actions (like renaming or self-destructing a `POI`) are available in the context menu, which can be accessed by right-clicking on a `POI` in space, on the map or in the tab.

![Some POIs example](docs/images/short_example.png)

#### Managing POIs in space

There is how the context menu for a `POI` in space looks like:

![POI context menu in space](docs/images/poi_context_menu_in_space.png)

##### Renaming a POI in space

When you select "Rename" from the context menu of a `POI` in space, a rename window will open, allowing you to enter a new name for the `POI`.

![Renaming a POI in space](docs/images/poi_rename_in_space.png)

As soon as you enter a new name and confirm it, the `POI` will be renamed.

![POI renamed in space](docs/images/poi_renamed_in_space.png)

#### Managing POIs on the map

Context menu for a `POI` on the map is the same as in space, but with an additional option to center the map on the `POI`:

![POI context menu on map](docs/images/poi_context_menu_on_map.png)

#### Managing POIs in the Player POI tab

There is an additional tab in the Property Owned Information called `Player POI`, where you can see all your created `POIs` in one place. You can also manage your `POIs` from this tab using the same context menu as in space and on the map.

![POI tab in Property Owned Information](docs/images/poi_tab_in_property_owned.png)

##### Self-destructing a POI

When you select "Self-destruct" from the context menu of a `POI`, the `POI` will be immediately removed from the game. This action cannot be undone, so use it with caution.
There is an example of a `POI` that is about to be self-destructed in the following screenshot:

![POI context menu on tab](docs/images/poi_context_menu_on_tab.png)

And here is how the list of `POIs` looks like after the `POI` has been self-destructed:

![POI tab after self-destruct](docs/images/poi_tab_after_self_destruct.png)

##### Renaming a POI from the "Player POI" tab

When you select "Rename" from the context menu of a `POI` in the `Player POI` tab, a rename window will open, allowing you to enter a new name for the `POI`.

![POI rename on tab](docs/images/poi_rename_on_tab.png)

As soon as you enter a new name and confirm it, the `POI` will be renamed.

![POI renamed on tab](docs/images/poi_renamed_on_tab.png)

##### Player POI tab in the Property Owned Information

One more example of the `Player POI` tab in the Property Owned Information, showing several created `POIs` in space and on the map:

![POI tab and map](docs/images/poi_tab_and_map.png)

### Options

You can configure the mod in the options menu, which can be accessed from the `Player POI` item in `Extension Options`  menu.

![Extension Options](docs/images/extension_options.png)

Where the `Player POI` options menu looks like this:

![POI Options](docs/images/poi_options.png)

#### Automatic POI assignment

There are three options group under the `Automatic POI assignment when:` section:

- `Found an abandoned ship` - when enabled, a `POI` will be automatically assigned to every abandoned ship that one of your pilots reports. Enabling the option also marks the ones reported before. A ship you find yourself while flying gets none.

  This option has an additional sub-option `Only if no claim procedure is initiated`, which will only assign `POI`s to abandoned ships that are not currently being claimed by player. This means that if the player set a claim procedure on an abandoned ship as default action or selected this action by event menu, the `POI` will not be assigned to such ship. If the claim fails, for example because the pod is lost, the ship gets its `POI` then. A claim ordered with `Claim` in the context menu of the ship is not recognized.

- `Found a lockbox` - when enabled, a `POI` will be automatically assigned to any found lockbox. And similarly to previous, all already known lockboxes will be assigned with `POI`s on enabling this option. A newly found lockbox gets none when the response of the ship is to collect it or to wait for your orders.

- `Found a data vault` - when enabled, a `POI` will be automatically assigned to any found data vault. And similarly to previous, all already known data vaults (after installing the version 8.00.04) will be assigned with `POI`s on enabling this option.

#### Position of a new POI

These options apply to the `POI`s created from now on, the existing ones stay where they are.

- `POI assigned to an object` - to the `North`, `East` (default), `South` or `West` of it, or `Above the object` as in the versions before. Above the object, the `POI` lies on the icon of the object on the map, so a click there selects the `POI`. Beside the object, both can be clicked.

  ![POI beside a station on the map](docs/images/poi_beside_object_on_map.png)

- `Distance beside the object` - the clear space between the object and the `POI`, 0 to 20 km (default 2 km). It is reckoned for a sphere around the object with a radius of at least 200 m, so a long narrow object leaves more space at its sides. Not used above the object.

- `Height of a POI created on the map` - places a `POI` created with `Create POI at ...` above the plane of the sector, or below it with a negative value, -50 to 50 km (default 0). The menu entry shows the resulting coordinates.

#### Other

In this section, you can enable or disable `optimized` rename window location, which will make the rename window appear near the selected `POI` instead of the last mouse position.

There are two screenshots showing the difference between `optimized` and `standard` rename window location:

- `Optimized` rename window location (enabled):

  ![Rename Optimized Position](docs/images/rename_optimized_position.png)
- `Standard` rename window location (disabled):

  ![Rename Standard Position](docs/images/rename_standard_position.png)

In addition, for the resolving issues, you can enable debug logging in the options menu, which will log detailed information about the mod's operations to the X4 log file. This can be helpful for troubleshooting and understanding how the mod works.

## Video

- [Video demonstration of Player POI](https://www.youtube.com/watch?v=YpPnR0eNdJg)
- [Video demonstration of Automatic POI assignment](https://www.youtube.com/watch?v=RK7KkX5M588)

## Credits

- **Author**: Chem O`Dun, on [Nexus Mods](https://next.nexusmods.com/profile/ChemODun/mods?gameId=2659) and [Steam Workshop](https://steamcommunity.com/id/chemodun/myworkshopfiles/?appid=392160)
- *"X4: Foundations"* is a trademark of [Egosoft](https://www.egosoft.com).

## Acknowledgements

- [EGOSOFT](https://www.egosoft.com) - for the X series.
- [kuertee](https://next.nexusmods.com/profile/kuertee?gameId=2659) - for the `UI Extensions and HUD` that makes this extension possible.
- [SirNukes](https://next.nexusmods.com/profile/sirnukes?gameId=2659) - for the `Mod Support APIs` that power the UI hooks.

## Changelog

### [8.00.10] - 2026-12-30

- **Added**
  - Option for the position of a POI assigned to an object: above it or beside it, with a selectable distance
  - Option for the height of a POI created on the map
- **Changed**
  - **Nexus Mods**: let the new version overwrite the old files, then check that the mod is not listed twice. If it is, remove the one whose id is not `ws_3672692813`
  - A POI assigned to an object is placed to the east of it, no longer above it, so the object itself can be clicked on the map
  - `Options Helper`, `Print Extension List` and `Lua Log API` are required
  - The name of the POI is translated, and the translations use the game's own words for data vault, lockbox and claim
- **Fixed**
  - Abandoned ships found by ships of other factions no longer create a POI
  - With `Only if no claim procedure is initiated` set, a ship gets its POI when the claim fails
  - Enabling `Found an abandoned ship` no longer marks a ship that its finder is just claiming when `Only if no claim procedure is initiated` is set

### [8.00.04] - 2026-07-22

- **Added**
  - Possibility to automatically assign POI's to found data vaults and reveal ErlKing's blueprint data vaults on the map.

### [8.00.03] - 2026-03-01

- **Fixed**
  - Sorting in the `Player POI` tab.

### [8.00.02] - 2026-02-25

- **Added**
  - Possibility to automatically assign POI's to found abandoned ships and lockboxes
  - And another interesting feature that will not be mentioned here

### [8.00.01] - 2026-02-24

- **Added**
  - Initial public version
