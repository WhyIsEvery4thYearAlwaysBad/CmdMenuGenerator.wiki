This program is only for Source games. Also please note that captions will look different if you have a custom HUD or modified how captions are displayed.

## What is a command menu?


A voice command is a pre-defined call that makes the player say a voice line. They are organized in voice menus, which are lists of voice commands.

In Source a voicecommand is a predefined call that can display text in chat and sends an audible version.  
A command menu is a selection of voicecommands that appears generally to your left. 
Like this:

![Zoomed-in older Team Fortress 2 command menu](https://github.com/WhyIsEvery4thYearAlwaysBad/VoicemenuGenerator/blob/master/assets/wiki/voicemenureference.png)  
An emulated command menu is a type of command menu that is simulated using captions and scripting.  
Like this:  
![List of text from captions.](https://github.com/WhyIsEvery4thYearAlwaysBad/VoicemenuGenerator/blob/master/assets/example/pageexample.png)  

Voice menus can be replicated with binds to run *any* command rather than just voice commands. These are called command menus. Command menus can also recursively run other command menus. Examples of this behavior are in Concise Menu scripts.<sup>[\[1\]](https://old.reddit.com/r/Tf2Scripts/comments/42php2/i_made_a_concise_taunt_menu_that_works_similarly)[\[2\]](https://old.reddit.com/r/tf2scripthelp/wiki/complexscripts#wiki_concise_voice_menu)</sup>

## Voice menu vs. Command menu

± - Negligible benefit.  
∓ - Negligible downside.  
? - Dependent on context.  
✓ Benefit.  
❌ Downside.  
Criteria | Voice menu | Command Menu
---------|------------------|--------------------
Quick to setup | ✓ | ? Dependent on complexity.
Localized Strings | ± Users need your custom resource file to see your localized strings. | ∓ Can be mimicked by cycling other voicemenus.
Assignable gestures | ± Yes | ∓ No
Command whitelist | ❌ Only voicecommands. | ✓ Any command.
Maximum VMs usable | ❌ 9 | ✓ Infinite
Maximum Voicecommands per menu | ❌ 9 | ✓ Infinite
Formattable? | ❌ No | ✓ Yes
Cooldown? | ❌ Cooldown increases over spam. | ∓ Only affected by chat cooldown.
Valid with `sv_pure`? | ❌ No | ✓ Yes
Adaptability | ✓ Adaptable | ? Dependent on complexity.
Recursive? | ❌ | ✓