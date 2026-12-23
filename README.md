# PoE 2 Smoother

Windows tool for applying modular Path of Exile 2 client file patches.

The app does **not** inject into the game process, hook memory, or attempt to bypass anti-cheat. It modifies client files only through the configured game file store and creates immutable backups before the first write.

## Warning

Modifying Path of Exile 2 client files may violate the game's terms of service and can risk account or file integrity issues. Use at your own risk and keep a clean restore path available.

## Download

Download the Windows x64 ZIP from the [latest GitHub release](https://github.com/MoonFlowen/PoE2Smoother/releases/latest).

Extract the **entire ZIP** to any folder and run `PoE2Smoother.App.exe`. No .NET runtime installation is required.

## Updating to a new version

The app does not auto-update. To install a newer release:

1. Close PoE 2 Smoother.
2. Download the latest `PoE2Smoother-<version>-win-x64.zip` from [Releases](https://github.com/MoonFlowen/PoE2Smoother/releases).
3. Extract the full archive into your existing install folder (overwrite files) or into a new folder.
4. Run `PoE2Smoother.App.exe`.

Your settings, backups, and license are stored in `%AppData%\PoE2Smoother\` and are kept when you replace the install folder. Keep all files from the ZIP together — do not copy only the exe.

After a game update, use **Re-patch** to apply your selected settings again. **Quick Optimize** applies the preset with 1.8× zoom.

## Requirements

- Windows x64
- Path of Exile 2 (Steam or standalone)

The release already includes `oo2core_9_win64.dll`, which is required to read PoE 2 game bundles. Keep it in the same folder as `PoE2Smoother.App.exe`.

## Quick start

1. Download and extract the latest release ZIP **with all files in one folder**.
2. Start `PoE2Smoother.App.exe` — the app auto-detects PoE 2 if installed via Steam or standalone.
3. Activate a license key (License button).
4. Click **Quick Optimize** to apply map reveal, remove soft particles, set zoom to 1.8x, and patch in one step.
5. After a game patch, use the **Re-patch** banner or Quick Optimize again.
6. Use **Restore** to revert all patched files to their original snapshots.

## Standalone GGG client

When upgrading from a patch made with 1.2.16 or earlier, allow the GGG launcher to finish updating once and close the game. Select the folder containing `Content.ggpk`, check that Smoother shows **Standalone Content.ggpk**, then apply your profile. If you use both Steam and GGG, check the selected path first.

Smoother stores separate local bundles and the original compressed index inside the archive. Keep extra disk space available for these files. While a profile is active the index and folder records retain the original hashes. The actual modified index SHA-256 is stored and checked separately by Smoother. A full file verification or a game update can remove the patch. Use **Restore** before verification to return the original index and resources.

## Colors and exceptions

1. Open **Items → Edit colors**. Filter by text, stat ID or category. Select several rows with Ctrl or Shift and pick a swatch or a custom RGB color. **Starter colors** adds suggestions without replacing your existing colors.
2. Save the list. Smoother enables coloring when it contains at least one modifier. English and Russian descriptions share the same color rules. A shared description can affect several tooltips.
3. Use **Verify** to preview and **Patch** to apply. To remove the colors and keep your choices, turn off **Color modifiers** and patch again. **Restore** removes all applied patches.

Under **Map**, enable **Custom map colors** to pick wall and floor colors, wall brightness and explored floor opacity. The unexplored fill slider stays independent.

Under **Visual**, leave the main fog or light switch off to select individual layers. Under **Skill Gems**, choose the exceptions list to keep effects when removing skills or particles globally. Under **Performance**, use **MTX exceptions** to keep specific cosmetic groups or preserve town portals. Group names come from game resource paths. Exceptions do not override the experimental black screen mode.

Under **Sounds**, the combined sound effects option preserves recognized music, interface and voice events. Recognition depends on the event names in the installed game.

Search above the tabs to locate a setting. **Presets** previews the switches that Clarity, Balanced or Performance will change. Use ↶ to undo the selection before patching. **Quick Optimize** still applies its own preset directly.

## Monster life bars before the first hit

In the game, set **Show Mini Life Bar Above NPCs** to **Enemies Only** or **Allies and Enemies**. Close the game, open **Visual** in Smoother, select **Always show monster life bars**, then click **Verify** and **Patch**.

This experimental option adjusts local life and energy shield calculations in the shared monster template. The bars may be slightly inaccurate. Creatures with their own display rules can still hide them. **Quick Optimize** keeps your selection.

To undo just this change, clear the checkbox and click **Patch** again. **Restore** reverts the entire profile.

## Camera zoom and fog

**Camera zoom** adjusts the distance at which the camera stops drawing geometry in supported campaign areas, maps and hideouts. Smoother recalculates the distance from the original files each time you apply the profile. For Slick, Trail and Entombed Hideout, it estimates the missing distance from similar cameras.

| Desired result | Settings |
|---|---|
| Keep light mist at 2.4× | Leave **Reduce dense fog above 1.8× zoom** on and **Fog** off. |
| Keep the original atmosphere | Turn both options off. |
| Disable supported atmospheric fog at any zoom | Turn **Fog** on. It takes priority over the first option. |

The threshold uses the multiplier saved in Smoother. Moving the mouse wheel in the game leaves the profile unchanged. Close Path of Exile 2, then click **Verify** and **Patch** after changing the settings. **Quick Optimize** sets the multiplier to 1.8×.

## Boss camera

In **Visual**, turn on **Disable boss auto-zoom** below the camera slider. Expand **Boss scripts selected** to choose encounters. All supported scripts start selected. **Shared boss intro** affects every encounter using that intro, including bosses with their own separate arena controls.

Keep **Camera zoom** on to use your chosen multiplier, or turn it off to keep the game's normal distance. With just the boss option enabled, camera pans and rotation are preserved. Close Path of Exile 2, then click **Verify** and **Patch**. Apply the profile again after changing the selection.

The option starts off, which keeps the previous behavior of **Camera zoom**. Quick Optimize preserves your boss selection and sets the multiplier to 1.8×.

## License activation

Patch, Verify, and Quick Optimize require an active license.

1. Click **License** in the app.
2. Enter your license key and click **Activate**.
3. After activation, patch operations are unlocked until the license expires.

If the license server is temporarily unavailable, the app may continue in offline grace mode for up to 72 hours using the last validated license.

## Advanced workflow

1. Configure options in the Map / Visual / Sounds / Performance tabs.
2. Click **Verify** to preview planned changes.
3. Click **Patch** to apply.
4. Use **Restore** to revert all changes.

On first run, the app creates:

- `%AppData%\PoE2Smoother\settings.json`
- `%AppData%\PoE2Smoother\backups`

**Open backup folder** opens the history for the selected game installation. On the first Patch or Restore after upgrading from shared backups, the app checks for matching patched files. Confirm the displayed installation if those originals came from it. The app verifies the backup contents and keeps the shared archive. If several different originals match a patched file, the activity log lists the path. Use the game launcher's file verification to recover that file.

After moving a patched game, select the new folder and run Patch or Restore. When the app finds matching patched files, enter the previous game path to reconnect its verified backup history. Choose a separate history if you are working with an independent copy. Restore reports when the selected installation has no backup history.

## Features

### Map
- Readable map layout with configurable outlines and a light blue tint inside unexplored passages. The mask follows the current map and fades as you explore. Set the fill to 0% for outlines only. The default is 18%.
- Atlas fog removal

### Visual
- Camera zoom with optional dense fog reduction above 1.8×
- Selective control over automatic zoom in boss encounters
- Fog, rain, clouds, environment particles
- Shadows, lights, delirium, particles, effects
- Screen shake removal, corpse removal
- Soft particles, darkness reduction, better lights
- **Keep important effects** — preserves boss telegraphs and league markers

### Sounds
- Disable ambient sounds
- Silent skills and monsters

### Performance
- Soft / full MTX particle removal
- Fast hideout / Black screen (experimental) — scans login/character-selection and hideout dependencies (including Dreadnought) before patching
- Character, per-monster, terrain decoration, stash, and `.epk` packages are left untouched by black-screen mode

### UX
- **Quick Optimize** — one-click map reveal, soft particles removal, and 1.8x camera zoom + patch
- Analyze (Verify) with diff preview before patching
- Re-patch banner after game updates
- Backup status and one-click Restore All

## Package contents

| File | Description |
|------|-------------|
| `PoE2Smoother.App.exe` | Main application |
| `oo2core_9_win64.dll` | Bundled Oodle library for reading PoE 2 bundles |
| `README.md` | This guide |
| `OODLE.txt` | Short note about the bundled Oodle library |

The executable includes the .NET runtime. Keep `oo2core_9_win64.dll` next to it.

## Troubleshooting

### Oodle / Verify errors

The release already includes `oo2core_9_win64.dll`. If Verify still fails with an Oodle error:

1. Make sure you extracted the full ZIP, not only the exe.
2. Keep `oo2core_9_win64.dll` in the same folder as `PoE2Smoother.App.exe`.
3. After a major PoE 2 update, replace `oo2core_9_win64.dll` with the copy from your PoE 2 game folder if needed.

### Game updated / patches stopped working

When the app detects a new game build, click **Re-patch** to reapply your selected profile.

### Verify Game Files

Steam or standalone file verification restores original game files and removes applied patches. Use **Restore** in the app first, or re-patch after verification.

### License issues

- **License expired** — click **License** and activate a new key.
- **Offline grace** — reconnect to the internet and restart the app to re-validate.
