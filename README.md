# Obi-Wan Importer for Maya

Obi-Wan Importer is a Windows plug-in for Autodesk Maya 2027.2 that imports levels, environments, props, characters, rigs, textures, and character animations from an extracted Xbox copy of *Star Wars: Obi-Wan*.

The importer does not include game files. You must provide your own legally obtained game data.

## Requirements

- Windows 10 or Windows 11, 64-bit
- Autodesk Maya 2027.2
- An extracted Xbox disc for *Star Wars: Obi-Wan*

This build targets Maya API `20270200` and is not binary-compatible with Maya 2024. Maya 2024 users should use the [0.1.0 release](https://github.com/janglesworthy/ObiWanImporter/releases/tag/v0.1.0).

## Installation

### Installer

1. Close Maya.
2. Run `ObiWanImporter-0.1.1-Windows-Maya2027.2-Setup.exe`.
3. Start Maya 2027.2.
4. Open **Obi-Wan Importer > Open Importer** from Maya's main menu.

The installer uses your personal Maya modules folder and does not require administrator access.

### Portable ZIP

1. Close Maya.
2. Copy `ObiWanImporter.mod` into `Documents\maya\modules`.
3. Copy the `ObiWanImporter` folder beside that file.
4. Start Maya 2027.2.

The final layout should be:

```text
Documents\maya\modules\ObiWanImporter.mod
Documents\maya\modules\ObiWanImporter\plug-ins\ObiWanImporter.mll
```

## Quick start

1. Open **Obi-Wan Importer > Open Importer**.
2. Choose the root folder of your extracted disc.
3. Select a level.
4. Choose the content you want included.
5. Click **IMPORT WORLD / LEVEL**.

Use **Browse / import any entity or character** to import an individual prop or character. Character animations can be selected, applied, played, stopped, and cleared from the animation pane.

## Included features

- Campaign, bonus, training, multiplayer, demo, and cutscene level browsing
- Level geometry, materials, textures, baked lighting, sky, fog, water, lights, and environmental effects
- Placed props and grounded non-player characters
- Character meshes, skeletons, skinning, material variants, and animations
- Independent prop and character browser
- Review-camera selection, automatic clipping, and level framing
- Optional replacement of a previously imported copy of the same level

## Uninstall

Use **Settings > Apps > Installed apps > Obi-Wan Importer**, or use the **Uninstall Obi-Wan Importer** shortcut in the Start menu.

## Help and support

Open [HELP.html](HELP.html) for the complete user guide and troubleshooting information.

Issues can be reported at [github.com/janglesworthy/ObiWanImporter/issues](https://github.com/janglesworthy/ObiWanImporter/issues).

## Legal

This is an unofficial fan-made utility. It is not affiliated with or endorsed by Lucasfilm, Disney, Microsoft, Autodesk, or the original game developers or publishers. *Star Wars* and related names are trademarks of their respective owners.

No copyrighted game assets are distributed with this software.
