(An example IMC Method can be found in [Mo' Glowstone](https://github.com/MasterGeneral156/CTD-Tweaks/blob/1.12/src/main/java/com/themastergeneral/ctdtweaks/imc/enderfuge/IMEEnderfuge.java)!)

Send an `IMC Message` to "enderfuge".  
Acceptable `IMC Messages` are:  
* addenderfugerecipe  
* removeenderfugerecipe  
* addenderfugefuel  
* removeenderfugefuel  
  
Write the data you wish to pass in an `NBTTagCompound`. 
  
# `addenderfugerecipe`  
Requires an `ItemStack input`, `ItemStack output`. Optionally, you can include a `float xp` for experience gained. if `float xp` is omitted, it'll default to `0f`.  
# `addenderfugefuel`  
Requires an `ItemStack input` and `int burntime`.  
# `removeenderfugerecipe` 
Requires an `ItemStack input` and `ItemStack output`. If the recipe you're trying to remove does not exist, Enderfuge will throw an error in the console.  
# `removeenderfugefuel` 
Requires an `ItemStack input`.