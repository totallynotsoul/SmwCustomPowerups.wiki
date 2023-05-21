
# PLEASE GIVE CREDIT TO lX5 IF YOU ARE USING THIS. I AM JUST MANTAINING THIS PATCH AND MAKING IT WORK UNTIL THE POWERUP EXPANSION KIT IS FINISHED!!!!!!!

You will need experience with the following tools. If you cannot figure things out, read the tool readmes
Requirements:
* PIXI 1.31 or higher
* GPS 1.4.21 or higher
* UberASM Tool 1.6 or higher
* Lunar Magic 3.30 or higher
* AddMusicK / AddmusicKFF
* Clean SMW ROM, patched with SA-1 (optinal)
* Asar 1.81 or newer
* No more sprite tile limits (not needed if using SA-1)

# Step 1
Keep track of this patch in a patches list. This can save you from a headache (or worse) later

# Step 2
**NOT NEEDED FOR SA-1 ROMS. SKIP TO STEP 3 IF USING SA-1**
Open your rom in LM (Lunar Magic)
Enable the FastROM Patch (Options -> Use FastROM addressing for this ROM)
Change the compression to LC_LZ2 or LC_LZ3 (Options -> Compression options for this ROM -> LC_LZ2 or LC_LZ3

# Step 3
Save a level and the overworld in LM

# Step 4
Copy all the files from the tools folder into your folders, and Insert the SFX with AddMusicK

# Step 5
apply powerup_gfx.asm to your ROM with asar. Ignore the warning messages, and press enter to insert the patch

# Step 6
Apply powerup.asm to your ROM with asar

# Step 7
Run PIXI on your ROM

# Step 8
Insert the included blocks into your ROM with GPS

# Step 9
Insert the UberASM codes into your ROM. Use the list.txt file included in the UberASM dictionary

# Step 10
**ONLY FOR NON SA-1 ROMS**
Apply No more sprite tile limits to your ROM

# Step 11
Apply the GFX, Palette and Map16 to your ROM

# Step 12
Change the SP4 GFX slot in levels 0 and 100 to FFF

# Step 13
Use sprite header 08 for any new level you make


Enjoy!


