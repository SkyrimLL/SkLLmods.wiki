## When i turn my male character into a bimbo ... the body changes .... but the head stays the same.
 
Did you install [consoleUtil](http://www.loverslab.com/files/file/2003-consoleutil/)?
 
Without it, the sex change did not happen with script.

It is also possible that consoleUtil just doesn't fire up for some reason.
 
You can still run the bimbo quest but you will have to set the gender of your character to Female in Racemenu when it appears. It is usually a good thing to do anyway since Skyrim doesn't seem to apply face presets correctly when you change sex and race in midflight.
 
What I usually do is, when Racemenu appears after the curse is cast, I switch race from Bimbo to Nord to Bimbo again, and gender from Male to Female (or Female to Male to Female again if you have consoleUtil). That seems to clear most of the ugly effects from bad face presets.

##  I started this mod when my body was already a bit scaled (milkmod and cursed loot). Did hormones now saved it for the "1.0" shape?
Hormones saves your original state and race. Depending on how you start your game, or if you have to use ShowRacemenu and change race after Hormones starts, you may have to force a reset of the default state (use Set default shape) in the menu.

##  I have the feeling that the bodyshape is switching around (again milkmod and for the belly "Fill Her Up" (i turned off the cursed loot bodyshape thing)). Is it just my imagine or how do i fix that?
There is no compatibility across the board between mods that change body shapes and nodes. That's why I added checkboxes in the menu to disable effects as needed. 
If you are using Fill Her Up, you may have to uncheck the Belly node in Hormones menu. Same with the Breasts node for Milkmod.
I don't use these mods, so it will take a while before I can add proper detection of their effects in Hormones.
 
##  When there is no weight variation (0 and 100 are the same for me because im to lazy to change it) can i turn of the weight based changes?
Yes.. If there is no weight variation, having the Weight effect on or off in Hormones should matter.

##  How does this transgender and sexchange thing work in context? Do i get one of those curses (succu/bimbo/tg/sexchange) when the character has to much sex or only when a daedra fucks me?
If you select these curses in the menu, they will be triggered when your character has sex with Dremora, Dremora outcasts or some special character like Honey. 
The idea is that these characters infect the player with primordial energy from Oblivion, which has unique effects on the player's body. 
You can track down Dremora outcasts and ask them for a cure.
Note that after a certain stage of Succubus or if you are pregnant, they will refuse to cure you.

##  I get another body (normaly COS when naked and CT77 when clothes and so on) when turned into a bimbo. I don't know what for a body that is but how to i fix that?
You will have to extract the Hormones folders for meshes and textures from the BSA file and overwrite the files with files from your usual shape (and respecting the same name as used by Hormones).
No need to pack everything again into a BSA file ... folders inside the Data folder take priority over BSA files.

##  What else (excep the haircolor) do i have to change when the character is transformed into a bimbo? I don't know how to get slavetats when im in the racemenu so best thing i can do is just to wait a day so the character gets all the tattoos?
Tats are managed by slavetats MCM menu and directly by script. They are not visible in Racemenu.
You should wait a few days for the full effects of the curse.
Tats and curse effects are reapplied every few days in case you manage to get rid of the effects :)

## Are there problem when i uninstall the mod? Becaus i think i messed a bit up.
If you want to cleanly reinstall or uninstall the mod, I suggest you first use the Reset option in Hormones menu, then uncheck all the effects in the menu and only then, uninstall the mod and clean your save game.