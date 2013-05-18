# Bios (neogeo.zip)

All files have to be zipped in "neogeo.zip" and this file has to be placed in the roms directory within GnGeo-Pi (or whever ever you're storing your roms). 

Bios in neogeo.zip:
* 000-lo.lo
* sfix.sfx
* usa_2slt.bin - _USA_
* vs-bios.rom - _Japan_
* asia-s3.rom - _Asia_
* sp-s2.sp1 - _Europe _
* aes-bios.bin - _A.E.S_
* uni-bios.rom

You can download the latest version of uni-bios at: http://unibios.free.fr


_Note: If you have similar files (like ng-lo.rom, ng-sfix.rom) just rename them properly._

You can configure your bios in /home/$user/.gngeo/gngeorc

Set country to:
japan, usa or europe

Set system type to:
arcade or unibios

Example:
# country?
# japan, usa, europe
country europe

# system type? arcade or home or unibios (unibios.rom needed)
system arcade