set dotadir=C:/steam/steamapps/common/dota 2 beta/
set dumpdir=/home/jj/dota_dump

mkdir temp
cd temp
set tempdir=%cd%

ssh jj22.de cd %dumpdir%; git pull

scp jj22.de:%dumpdir%/scripts/vscripts/addon_game_mode.lua "%dotadir%game/dota_addons/dota_dumper/scripts/vscripts/"
start "" "C:\steam\steamapps\common\dota 2 beta\game\bin\win64\dota2.exe" -enable_addons -console +dota_launch_custom_game dota_dumper dota
scp jj22.de:%dumpdir%/filelist.txt ./
ssh jj22.de cd %dumpdir%; rm -rf *

scp ./filelist.txt jj22.de:%dumpdir%/

for /F "tokens=1,2" %%a in (filelist.txt) do (
ssh jj22.de mkdir -p %dumpdir%/%%a
scp "%dotadir%%%a%%b" jj22.de:%dumpdir%/%%a
)

timeout /T 30 /NOBREAK

scp -r "%dotadir%game/dota_addons/dota_dumper/*" jj22.de:%dumpdir%/

ssh jj22.de cd /home/jj/dota_dump; git add .; git commit -m "\"Auto-Update from `date`\""; git push

cd %tempdir%\..
rmdir /S /Q temp

timeout /T 15 /NOBREAK
taskkill /IM dota2.exe