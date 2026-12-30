# Necronomicón Launcher

Accessible mods for your games. En español: [LEEME.md](LEEME.md).

A free Windows program that installs, updates and removes video game mods for you.
It is made to be used with the keyboard and a screen reader (NVDA): you can reach everything
without a mouse, and it tells you what is going on.

What it does for you:

- Finds your Steam, GOG and Epic games, and also the ones you keep in separate folders.
- Downloads mods from a signed catalog and checks every file before installing it.
- Saves a copy of whatever it is about to change. If something goes wrong, your game goes back
  to how it was.
- Tells you when there is a new version of a mod or of the program.
- Lets you propose mods that are missing from the catalog, without creating any account.
- Some mods are PC ports that need your own disc image (Mario Kart Wii, Melee, Tenkaichi 3,
  Mortal Kombat 9). The program checks that it is from the right region and does not modify it.

## Downloading it

1. Go to the latest version: https://github.com/lucifernava/necronomicon-launcher/releases/latest
2. Under "Assets", download the file that starts with `NecronomiconLauncher-` and ends with `.zip`.
3. Extract it to a folder of your own, for example in Documents. Do not use "Program Files",
   because it could not update itself there.
4. Go into the `Necronomicon Launcher` folder and open `Necronomicon Launcher.exe`.

### Windows says it protected my PC

This may appear the first time. The program has no publisher signature, which is a paid
certificate. Choose "More info" and then "Run anyway".

If you want to make sure first that the file is the original one, open PowerShell in the folder
where you downloaded it and type this, with the name of your file:

    Get-FileHash NecronomiconLauncher-0.12.0.zip

The result has to match the sha256 code GitHub shows next to the file, under "Assets". It does
not matter if some letters are uppercase and others lowercase.

### When a new version comes out

You do not need to come back here. The program tells you when it opens, you choose "Update now"
and it opens again already updated, with your mods and options as you left them. You can also
check for yourself in the Help menu, "Check for program updates".

## Language

The first time, the program is in Spanish if your Windows is in Spanish, and in English otherwise.
To change it, go to the View menu, Program language ("Ver", "Idioma del programa" in Spanish).
It changes the next time you open it.

Desktop shortcuts keep their Spanish names in every language: "accesible" means accessible.

## Proposing a mod

Is a mod missing? In the "Propose a mod" tab (Control+3) you type the game, the name of the mod and
its link, and send it (if you have no link, say who made it). It can be any game, even if it is not in the catalog. If you already
have the mod installed, "Load mod" fills in some details for you.

Before sending anything it shows you everything that will leave your computer. It is encrypted and
goes through the ntfy.sh service. Your user name and your folders are not sent. If you want,
you can attach the mod as a zip of up to 100 MB: it is uploaded encrypted to Filebin and only I can open it. The
list will say "Sent", and "Done" once it has reached me; that does not mean it is approved. I review
every mod before adding it to the catalog.

## Keyboard shortcuts

General:
- Control+Tab: switch between the Mods, Games and Propose a mod tabs. Control+1, 2 and 3: go to each one.
- Alt+L: go to the list. Alt+S: go to the Status field, where the last message is kept.
- Escape: stop a download or a search.
- F1: help with all the shortcuts. Control+P: options. Alt+F4: exit.
- Applications key or Shift+F10 on a list: menu with its actions.

Mods tab:
- Alt+W: view (All, Installed, Not installed, With updates, Beta only, No beta,
  What's new: recently added). Control+Shift+1 to 7: change the view directly.
- Alt+A: choose the game. Control+F or Alt+E: search for a mod.
- Alt+O: choose the language of the mods.
- Enter or Alt+N: mod information.
- Alt+I: install. Alt+U: update. Alt+T: uninstall.
- Alt+R: restore the backup. Alt+C: delete the backup.
- F5: check for updates to the installed mods.

Games tab:
- Control+J: open the selected game.
- F5: find games automatically.
- Control+O: choose the game's folder by hand, or the disc image if the game uses one.
  Control+R: remove the chosen folder.
- Control+E: open the folder in Explorer. Control+B: folders where games are searched for.

Propose a mod tab:
- Alt+O: load a new mod. Alt+E: edit it. Alt+D: delete it from the list.
- Alt+W: review what would be sent. Alt+P: send it for review.
- F5: check whether it has arrived.

## License

You can use it for free, but not copy or redistribute it: all rights reserved.
The details are in [LICENCIA.txt](LICENCIA.txt), in Spanish.

It includes 7-Zip (GNU LGPL, https://www.7-zip.org) and other components, each with its own
license. They are all listed in [TERCEROS.txt](TERCEROS.txt).
