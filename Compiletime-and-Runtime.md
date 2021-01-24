# Compiletime
**Note: this program only generates the neccessary files needed to run. You will have to compile the captions and convert the main directory to a [VPK](https://developer.valvesoftware.com/wiki/VPK) yourself. I highly recommend making a Batch/Bash script if you are going to compile your emulated voicemenu(s) a lot.**
Command-Line syntax: `cvm_generate.exe <source file> [-o=] [/?]`
* `<source file>` - File path to file used for compilation.
* `/?` - Displays the help menu. You can alternatively run the exe itself.
* `-o=` - Output directory; folder with captions will have "captions" appended.

# Runtime

This program generates your voicemenu(s) as a [*library*](https://en.wikipedia.org/wiki/Library_\(computing\)), not as a *stand-alone executable*. That means that you can't just drop your compiled voicemenus in the "custom" folder; you instead have to setup some basic scripts to actually use your voicemenu(s). For instance if you wanted to open/close a page with the formatted name "root" by holding/releasing a key, this is the needed code to do so:

	alias +<name> "exec $pageopen_root"
	alias -<name> "cvm.exitmenu"
	bind <KEY> +<name>
Code if you want to open/close the page "root" by pressing a key once/twice respectivelys: 

	bind <KEY> +<name>
	alias +<name 1> "exec $pageopen_<formatted name>"
	alias -<name 1> "alias -<name> -<name 2>; alias +<name>	+<name 2>"
	alias +<name 2> "cvm.exitmenu"
	alias -<name 2> "alias -<name> -<name 1>; alias +<name> +<name 1>"
	-<name 2>
**You must `exec activate_cvm.cfg` *first* before running your voicemenu, otherwise your voicemenus will not function properly!**

To open the page you want simply look into the complied voicemenu folder for the target page's formatted name, which is prepended with "\$pageopen". If your compiled voicemenu is a [VPK](https://developer.valvesoftware.com/wiki/VPK), then open it with either [GCFScape](https://gamebanana.com/tools/26) or the [VPK](https://developer.valvesoftware.com/wiki/VPK) compiler that generally comes with your target Source game.


(If you need to change the `cc_lang` cvar at any time, the caption language that this program uses is `customvoicemenu`)