# Changelog

## 1.1.21

- Restored support for Path of Valheiman's *Mending at Sea* through its public stats API. While the effect is active, you can repair ships without Wood, even in boiling water.
- If your version of Path of Valheiman lacks the stats API, the usual BottleShips repair rules apply.

## 1.1.20

- Dropped bottles can now roll down slopes.
- Restored the individual crafting station and level for each of the 11 bottle recipes. For example, a longship bottle requires a level 1 forge and a drakkar bottle requires a level 2 artisan table by default.
- All 11 pieces now default to `Build Station = None`, so you can place them outside station range. Existing configurations keep their saved values. Reset the `Recipe Station` and `Build Station` entries for any pieces where you want the new defaults.
- Reorganized the README gallery with side-by-side examples of crafting and placement. All 18 images and animations are visible inline and link to their originals.

## 1.1.19

- Added the client-only `Enable Vehicle Map Pins` setting under General, defaulting to `On`. Set it to `Off` to hide BottleShips' boat and cart pins across map openings and game sessions when using another mod's vehicle markers.
- Turning the setting off removes BottleShips' pins, key hint and cached positions, cancels local scans, and ignores late replies. Turning it back on with the map open requests fresh positions. Hosts continue serving other players' authenticated requests with their own display turned off.
- Removed Path of Valheiman's Harbor Mark requirement and ship-marker suppression from BottleShips. Each mod now controls its own markers; turn BottleShips' setting off to use Path of Valheiman's talent-based display.

## 1.1.18

- Fixed Harbor Mark map integration with Path of Valheiman 6.0.7's live-ship scan and remote-ship deduplication. The active effect still unlocks BottleShips' boat and cart display, replacing only Path of Valheiman's ship markers.
- Extended the compatibility checks for the new ship scan while retaining the earlier supported scan. Unsupported changes disable only BottleShips' replacement display and preserve Path of Valheiman's own map behavior.
- Changed all eleven bottle sections to default to `Recipe Station = None, 1` for hand crafting and `Can Be Removed = On`. Existing saved settings and separate `Build Station` requirements are preserved.
- Updated the BepInExPack dependency to `5.4.2360`.

## 1.1.17

- Made Path of Valheiman's active Harbor Mark effect unlock BottleShips' boat and cart map display through its public stats API. Without Path of Valheiman, the display remains available without a talent.
- Replaced Path of Valheiman's ship markers with BottleShips' large-map vehicle icons while this integration is active. Positions refresh when the map opens; there are no minimap pins or periodic position updates. Other Path of Valheiman map markers retain their behavior.
- Removed vehicle pins, key hints, and cached positions when Harbor Mark is refunded or disabled. Local scans stop, late responses are ignored, and unlocking the effect again requests fresh positions.
- Kept Path of Valheiman's own ship display when the map API or patch checks fail, disabling only BottleShips' replacement display.
- Moved the vehicle-map shortcut after the action text in English and Korean key hints, matching the game's map hint order.

## 1.1.16

- Added optional Path of Valheiman integration using its active talent effects, without requiring or bundling the mod.
- Let active Mending at Sea use Path of Valheiman's free repair without a Wood charge or Wood-repair HUD. Its area repairs skip ships requiring paid field repair or blocked by BottleShips' boiling-water rule, including Build Station=None ships.
- Disabled Power Paddling input, stamina consumption, hint, FOV bonus, and owner-side extra force while Path of Valheiman's anchor is deployed.
- Preserved the original free-construction flag and paid-material factor through newly packed Path of Valheiman ship crates, retaining resource-refund protection after redeployment. Existing crates without this metadata remain unchanged.
- Respected Can Be Removed for BottleShips-managed ships after Path of Valheiman initialization; set it to On to enable its ship-packing path. Sailing, exploration, cargo, and cart bonuses retain their existing behavior.

## 1.1.15

- Added a short Power Paddling HUD hint for eligible helmsmen and seated passengers at Back or Slow, with English and Korean text and the player's current Run key or gamepad button.
- Positioned the helmsman's hint beside the steering icon and the seated passenger's hint at the bottom center of the screen, independent of camera direction.
- Added the client-only `Show Power Paddling HUD` On/Off setting, enabled by default and independent of the game's Key Hints setting. Hiding the hint leaves Power Paddling behavior unchanged.

## 1.1.14

- Added the server-synced `Ashlands Field Repair Prefabs` whitelist for Wood repairs in boiling waters. Defaults to `VikingShip_Ashlands` (Drakkar); an empty list allows no field repairs in those waters.
- Checks the ship's position using the game's Ashlands ocean damage-region check, including Expand World Data's custom boiling regions without additional biome configuration or a hard dependency.
- Preserved repairs within station range and existing no-cost/no-workbench exceptions. Blocked field repairs consume no Wood, hide the repair-cost indicator, and display an English or Korean message.
- Updated the BepInExPack dependency to `5.4.2351`.

## 1.1.13

- Added large-map icons for boats and carts built by your current character, using each vehicle's build icon. Compatible Ship- and Vagon-based vehicles are included.
- Vehicle positions refresh when the large map opens, including vehicles outside your loaded area. Pins are temporary, do not appear on the minimap, and do not track movement while the map stays open.
- Added a map key hint and the client-only `Toggle My Vehicle Pins Key` setting at the bottom of General, defaulting to `V`. Pins start visible whenever the map opens; hiding them does not save a setting.
- Added English and Korean vehicle-map messages and updated the mod description and map documentation.

## 1.1.12

- Updated the bundled ServerSync for Valheim 1.0.7, removing obsolete routed-RPC field access while preserving configuration identifiers, locking, version checks, and the existing wire format.
- Recompiled BottleShips against the original Valheim 1.0.7 game assemblies and updated changed item initialization, player message, and effect creation calls.
- Replaced direct compilation against private game members with public APIs, cached accessors, or Harmony field injection while preserving the existing patch targets, priorities, and state restoration.

## 1.1.11

- Reduced repeated build-station lookups and resource parsing when applying piece settings to existing world objects, while preserving per-piece resource data and field-scoped updates.
- Reduced redundant visibility toggles and transform updates in the field ship-repair Wood indicator.
- Prevented duplicate Power Paddling and field-repair setting callbacks when configurations are rebound, and detached those callbacks on plugin shutdown.
- Simplified recipe application and grouped ballista ammunition patches with their existing handling code.

## 1.1.10

- Fixed Recycle_N_Reclaim compatibility for BottleShips' dynamically registered recipes. Bottle items now appear in Reclaim tabs after recipe changes without adding a hard dependency.
- Replaced `Ballista Ammo Capacity` with the server-synced `Ballista Ammo Capacity Multiplier`. It defaults to `1`, accepts `1-20`, and multiplies the captured original capacity while preserving stored excess ammunition when lowered. The removed absolute-capacity setting is not migrated.

## 1.1.9

- Fixed `Extended Cart Interaction` compatibility with mods such as OdinHorse that replace `Vagon.FixedUpdate`. The wider attach distance now applies only during the requested local player's `Vagon.CanAttach` checks and is restored immediately afterward, preserving other attachment targets and mod behavior.
- Reordered the General settings so `Battering Ram Size` appears before `Ballista Targeting Tweaks`.

## 1.1.8

- Added `Ballista Ammo Capacity`, a server-synced `0-1000` setting that raises the vanilla ballista's actual ammunition limit for its hover display and compatible fill-all mods. Existing excess ammunition is preserved when the setting is lowered, owner-side RPCs reject overfill, and large stores are returned in item stacks when the ballista is destroyed.
- Expanded `Extended Cart Interaction` from carts to valid `Vagon`-based vehicles, including battering rams and catapults.
- Fixed repeated configuration application progressively shrinking the Battering Ram by preserving its original transform baseline for the process lifetime.

## 1.1.7

- Expanded `Ballista Targeting Tweaks` protection to players, tamed creatures, and `PlayerSpawned`-faction creatures across normal selection, trophy fallback, and network target assignment while continuing to select valid enemies behind protected targets.

## 1.1.6

- Restricted Power Paddling to the paddle-driven Back and Slow gears. Half and Full now use sail propulsion without consuming paddlers' stamina, adding rowing force, or applying the Power Paddling FOV effect.

## 1.1.5

- Added field ship repair outside the required build-station range. Repairs consume one Wood per configured amount of missing durability, rounded up; `Build Station = None` ships use a Workbench as the repair fallback. `Ship Repair Durability Per Wood` defaults to `200`, accepts `0-1000`, and is disabled at `0`.
- Added a hammer-hover Wood requirement indicator with corrected orientation and a large centered amount while preserving the vanilla durability-bar display conditions.
- Replaced the fixed Power Paddling toggle with `Power Paddling Bonus Per Player`. It defaults to `0.5`, accepts `0-1`, and is disabled at `0`; each active player still consumes 10 stamina per second and receives an individual smooth 10-degree FOV increase.
- Removed `Camera Max Distance` and its distance patches so BottleShips no longer controls ship camera zoom.
- Reordered the Configuration Manager display to `01 - General`, `02 - Ship Tweaks`, then bottle sections `03-13` without changing persisted config identities.
- Applied live configuration changes only to the affected bottle and field, avoiding unrelated recipe or piece settings being reapplied.
- Applied BottleShips defaults before DataForge database patches and retained bounded, field-scoped retries for unavailable or transiently failing game data, reducing delayed full-reapply conflicts with downstream overrides.

## 1.1.4

- Added cooperative Power Paddling for the helmsman and seated passengers. Each active player holds Run, consumes a base 10 stamina per second, contributes 50% additional paddling force at Back, Slow, Half, or Full, and receives a smooth 10-degree FOV increase.
- Simplified ship configuration by applying tweaks to every `Ship` component and replacing the separate scope, sailing, paddling, steering, and passive passenger-bonus settings with `Ship Power Multiplier`. Removed legacy keys are ignored.
- Made the default `Camera Max Distance = 6` a no-op so other camera and ship mods retain control until a larger distance is configured.
- Required BottleShips on both the server and connecting clients to prevent network-prefab and ownership mismatches.
- Deferred database-triggered configuration application to a next-frame, coalesced worker and isolated apply failures so late initialization and transient prefab errors do not disrupt the game lifecycle.

## 1.1.3

- Updated the bundled ServerSync to v1.19 so server-admin changes made through Configuration Manager, including `Build Station = None`, are written to the dedicated-server config file and persist across restarts.
- Added ship scope, camera distance, minimap exploration radius, sailing, paddling, steering, and passenger paddling bonus settings.
- Fixed bottle settings and recipes being lost or retaining stale prefab references when game databases and scenes are recreated.
- Restricted extended cart interaction to carts, made troll trap reload survive unloads, and kept the vanilla ballista target-update flow while adding trophy fallback targeting.
- Improved external translation fallback and removed the unused runtime icon-rendering path.

## 1.1.2

- Rebuilt the bottle asset bundle with D3D11 and Vulkan shader support for better Proton/Vulkan compatibility.

## 1.1.1

- Reworked extended cart interaction to use the normal Use key without adding a separate tooltip.
- You can just press [E] near cart to attach/detach to it.

## 1.1.0

- Added configurable bottle recipes and build recipes through config. (Removed the dependency on WackysDatabase)
- Added extended cart interaction using the normal Use key.
- Added troll trap auto reload, ballista targeting tweaks, and battering ram size control.
- Updated bottle icon snapshots.

## 1.0.5

- readme fix, dependency bump

## 1.0.1

- Rebuilt the whole asset in Unity6
- Slight optimization for some asset
- readme fix

## 1.0.0

- Initial release
