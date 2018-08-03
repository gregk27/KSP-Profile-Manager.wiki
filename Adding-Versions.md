While the profile manager currently supports multiple KSP versions, they must be added manually.

# Adding a versions without mods or saves
This is relatively easy, as you do not need to manually setup a profile. However, any mods, saves, and or ships you have attached to that version **will be deleted**.
1. Go to `%appdata%\ksp-profile-manager\profiles`
2. Create the version folder, replacing periods with underscores.  (e.g. `1.4.1`=>`1_4_1`)
3. Create 2 folders, `.stock` and `Kerbal Space Program`
4. Move the contents of your KSP directory into the `Kerbal Space Program` folder
4. Move the `Squad` and `SquadExpansion` from `GameData` to the `.stock` folder. (*If you do not have DLC*, create a blank `SquadExpansion` folder)

# Adding versions with mods and saves
This is somewhat more complicated, as you have to manually create a profile, however this is required if you have saves and mods you wish to transfer.
1. Follow above steps
2. Create a new folder with the name of your profile
3. Move the `GameData`, `Saves`, `Ships` and `CKAN` folders to this folder. (*If you do not have CKAN installed*, create a blank `CKAN` folder)
4. Create symbolic links for `Squad` and `SquadExpansion` in `GameData`. To do this run the following cmd commands:
    * `mklink \J %appdata%\ksp-profile-manager\profiles\[PROFILE VERSION]\[PROFILE NAME]\GameData\Squad %appdata%\ksp-profile-manager\profiles\[PROFILE VERSION]\.stock\Squad`
    * `mklink \J %appdata%\ksp-profile-manager\profiles\[PROFILE VERSION]\[PROFILE NAME]\GameData\SquadExpansion %appdata%\ksp-profile-manager\profiles\[PROFILE VERSION]\.stock\SquadExpansion`
5. Add the new profile to `config.json` by adding the following lines:

```Javascript
{
  "mode":"manual",
  "version":"64",
  "path":"C:\\Steam\\steamapps\\common\\Kerbal Space Program\\KSP_x64.exe",
  "profile":{
  "selected":0,
  "profiles":[
    "Profile 1",
    "Profile 2",
    "[NEW PROFILE NAME]"       `<--- First new line`
  ],
  "versions":[
    "1_4_1",
    "1_4_1",
    "[NEW PROFILE VERSION]"    `<--- Second new line`
   ]
  }
}
```