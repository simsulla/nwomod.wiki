The mod code is hosted at github.

Clone the repository https://github.com/simsulla/nwomod.git in your "Victoria 2" installation directory. You may use any git client (like GitHub for Windows).

You will now have a nwo directory; C:\...\Victoria 2\nwomod

Copy the nwomdo\NWO.mod fiile to the mod directory

C:\...\Victoria 2\mod\NWO.mod

Edit the NWO.mod in notepad++ (or some other text editor) so that the path indicate nwomod in NWO.mod

    path = "nwomod/NWO"

Check that the nwomod\NWO\map\default.map has 

    definitions = "../nwomod/NWO/map/definition.csv"
