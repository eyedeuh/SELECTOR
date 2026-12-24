![Selector](selector_main.png)

# SELECTOR

Fire modes for automatic guns in GTA VI. Switch between full auto, three round burst, semi & safe on any automatic.

Hold your reload with an automatic out to switch. A tap still just reloads, & a hold that turns into a real reload never switches.

<table>
<tr>
<td align="center"><img src="auto.gif" width="100%"><br><b>FULL AUTO</b></td>
<td align="center"><img src="burst.gif" width="100%"><br><b>BURST</b></td>
<td align="center"><img src="semi.gif" width="100%"><br><b>SEMI</b></td>
</tr>
</table>

## FEATURES

✣ Full auto, burst & semi on every automatic: assault rifles, SMGs & light machine guns  
✣ Hold reload to switch, or pick your own key, with a real selector click  
✣ Burst fires three & stops, or 2 to 5 if you change it. Semi fires once per pull. Let go of the trigger to fire again  
✣ Each gun keeps its own mode, & remembers it between sessions  
✣ The mode shows just under your crosshair when you switch & when you draw the gun, in the game's own HUD style  
✣ Works with your own binds. It reads the game's reload & learns your trigger key, so it fits any keyboard & mouse setup  
✣ Automatics it doesn't know yet are learned the first time they fire twice in one pull  
✣ No menus  

## INSTALL

✣ Download the latest **Selector** zip from [Releases](https://github.com/eyedeuh/SELECTOR/releases)  
✣ Put **Selector.asi** & the **Selector** folder in your mods folder, next to ViceHook  
✣ Requires ViceHook 0.26.0 or newer  

## SETTINGS

✣ `Selector\selector.ini`: `switch_volume` sets how loud the switch click is, 0 to 100  
✣ `Selector\selector.ini`: `show_hud = 0` hides the fire mode text & notes completely. It takes effect in game within a couple of seconds  
✣ `Selector\selector.ini`: `safe_mode = 1` adds SAFE after SEMI. Off by default. Updating from an older version? Add the line `safe_mode = 1` to your selector.ini yourself, or use the new one from the zip  
✣ `Selector\selector.ini`: `burst` sets the shots in a burst, 2 to 5  
✣ `Selector\selector.ini`: `hold_ms` sets how long you hold reload to switch, 200 to 1500 milliseconds  
✣ `Selector\selector.ini`: `switch_key` is `reload` by default. Set it to a letter, a number, F1 to F12, MOUSE3 to MOUSE5 or names like CAPSLOCK, ALT & INSERT to switch with one press of that key instead  

## WHAT'S NEW IN 1.1.0

✣ Pick your own switch key. Set `switch_key` in selector.ini to a key like `B`, `F6` or `MOUSE4` & one press switches modes, no holding. Leave it on `reload` to keep holding reload like before  
✣ Holding reload in a melee fight no longer switches your fire mode, since it's the heavy attack too  
✣ Updating? Your modes & settings carry over. Add `switch_key = reload` to your selector.ini if you want to change it, or use the new one from the zip  

## WHAT'S NEW IN 1.0.9

✣ Bursts finish themselves. Tap the trigger quick & you still get the whole burst, not one or two shots  
✣ No more switching fire modes by accident while you walk or shoot. Selector used to mistake a movement key for your reload key  
✣ It never switches with the trigger down, or right after a shot  
✣ Safe mode holds from the first click. A quick tap could sneak a shot out before  
✣ New `burst` setting: 2 to 5 shots in a burst  
✣ New `hold_ms` setting: how long you hold reload to switch  
✣ Three more automatics known from the start: Vom Feuer VF5C, Kozlov Hind & Kozlov KVGA-12  
✣ Updating? Your modes & settings carry over. Add `burst = 3` & `hold_ms = 450` to your selector.ini if you want to change them, or use the new one from the zip  

## WHAT'S NEW IN 1.0.5
  
✣ Working on two reports: semi sometimes firing two shots, & semi not holding in the full screen scope. Selector now writes more detail to logs\selector.log for every burst & semi pull that looks off: the real shots counted from your ammo, the shots Selector counted, whether the scope was up & what let the trigger go  
✣ If either one happens to you, play a few pulls, close the game & send your logs\selector.log. The fix comes from those logs  
✣ Nothing else changes, your modes & settings carry over  

## WHAT'S NEW IN 1.0.4

✣ New safe mode. Turn on `safe_mode = 1` in selector.ini & SAFE comes after SEMI when you switch. On safe the trigger does nothing, the gun stays quiet until you switch back to full auto  
✣ No more switching by accident while you reload. If your reload kicks in while you hold, that hold won't change the mode. Let go & hold again once the reload is done  
✣ A hold right after a reload finishes doesn't count either, so a reload can't run straight into a mode change  
✣ With a full mag (no reload), holding switches just like before  
✣ Fire mode switching inside the weapon wheel's customization menu is planned for a future update  

## WHAT'S NEW IN 1.0.3

✣ No more switching by accident while you reload. If your reload kicks in while you hold, that hold won't change the mode. Let go & hold again once the reload is done  
✣ A hold right after a reload finishes doesn't count either, so a reload can't run straight into a mode change  
✣ With a full mag (no reload), holding switches just like before  

## WHAT'S NEW IN 1.0.2

✣ New `show_hud` setting: set it to 0 in selector.ini to turn the on screen text off  

## WHAT'S NEW IN 1.0.1

✣ Burst & semi now hold the trigger inside the game's own controls, so they no longer depend on your input setup or get undone by BBC Mods' free combat  
✣ If burst or semi can't hold on your setup, a short note under the crosshair tells you, & selector.log says why  

## KNOWN ISSUES

✣ Semi firing two shots or not holding in the full screen scope: I can't get either one to happen on my end anymore. If you still do, send your logs\selector.log  
✣ Controllers & LARP's own keyboard & mouse should now hold burst & semi, but aren't fully tested yet. If a mode doesn't hold, Selector says so on screen. Send your logs\selector.log  
✣ Vehicle guns & drive by aren't covered yet  

Made by eyedeuh (Veil Studios). Do not re-upload or redistribute without permission.
