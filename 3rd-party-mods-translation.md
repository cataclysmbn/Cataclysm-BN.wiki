Here is simplified steps that most of the modders will be able to follow, this one is for Windows:

1. Install PoEdit
2. Install Python
3. Open Windows CMD and type pip install polib
4. Copy extract_json_strings.py and dedup_pot_file.py from the lang folder of repository to the mod folder you wish to translate
5. In the folder mod create batch file with next content:
```
CD /D %~dp0
md lang
python extract_json_strings.py -i "%cd%" -o "%cd%\lang\extracted_strings.pot" --project Mod_Translation
python dedup_pot_file.py "%cd%\lang\extracted_strings.pot"
```
6. After launching this .bat file there will be extracted_strings.pot in the mod's lang directory, which can be edited with Poedit
[Poedit instructions here, there are simple enough already]

7. the .bat file could be distributed along the scripts too, if it's applicable; in that case step 4 should include that file as well, and step 5 will be obsolete.

For further details look into: 
https://github.com/cataclysmbnteam/Cataclysm-BN/blob/upload/doc/TRANSLATING_MODS.md
PR for reference:
https://github.com/cataclysmbnteam/Cataclysm-BN/pull/505
Example of the mod translation: https://github.com/Kenan2000/Bright-Nights-Kenan-Mod-Pack/pull/36