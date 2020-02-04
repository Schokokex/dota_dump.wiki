```cmd
@echo off
cd %~dp0
SETLOCAL

:: check for dota update
comp /m "C:\Program Files (x86)\Steam\steamapps\common\dota 2 beta\game\dota\steam.inf" "steam.inf" && exit
wsl cp "/mnt/c/Program Files (x86)/Steam/steamapps/common/dota 2 beta/game/dota/steam.inf" "./steam.inf"

:: empty the git
wsl rm -rf dota_dump/
wsl git clone ssh://git@github.com/Jochnickel/dota_dump
wsl rm -rf dota_dump/*

:: run dota2, which will create dump files
wsl rm -rf "/mnt/c/Program Files (x86)/Steam/steamapps/common/dota 2 beta/game/dota_addons/dota_dump/"
wsl mkdir -p "/mnt/c/Program Files (x86)/Steam/steamapps/common/dota 2 beta/game/dota_addons/dota_dump/scripts/vscripts/"; cp "dota_dump/.addon_game_mode.lua" "/mnt/c/Program Files (x86)/Steam/steamapps/common/dota 2 beta/game/dota_addons/dota_dump/scripts/vscripts/addon_game_mode.lua"
start "" "C:\Program Files (x86)\Steam\steamapps\common\dota 2 beta\game\bin\win64\dota2.exe" -tools -condebug +dump_modifier_list +dota_launch_custom_game dota_dump dota

:: copy regular files
FOR /F "tokens=1,2" %%i in (dota_dump/.filelist.txt) do wsl mkdir -p "dota_dump/%%i"; cp "/mnt/c/Program Files (x86)/Steam/steamapps/common/dota 2 beta/%%i%%j" "./dota_dump/%%i%%j"

:: wait for dota to finish and stop dota
start "" cmd /c "timeout /t 60 && echo timeout > "C:\Program Files (x86)\Steam\steamapps\common\dota 2 beta\game\dota_addons\dota_dump\DONE"
:S
IF NOT EXIST "C:\Program Files (x86)\Steam\steamapps\common\dota 2 beta\game\dota_addons\dota_dump\DONE" (
timeout /T 1
GOTO S
)
taskkill /F /IM dota2.exe

:: copy dump files
wsl cp "/mnt/c/Program Files (x86)/Steam/steamapps/common/dota 2 beta/game/dota/console.log" "./dota_dump/console.log"
wsl cp -r "/mnt/c/Program Files (x86)/Steam/steamapps/common/dota 2 beta/game/dota_addons/dota_dump/" "./dota_dump/lua/"

:: update git
wsl cd dota_dump; git add .; git commit -m "Auto-Update from `date`"; git push

::
timeout /T 15