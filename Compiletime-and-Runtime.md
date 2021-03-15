# Compiletime
**Note: this program only generates the neccessary files needed to run. You will have to compile the captions and convert the main directory to a [VPK](https://developer.valvesoftware.com/wiki/VPK) yourself. I highly recommend making a Batch/Bash script if you are going to compile your emulated voicemenu(s) a lot.**

Command-Line syntax: `cvm_generate.exe <source file> [-o, --outputdir] [-h, --help]`
* `<source file>` - Path to file used for compilation.
* `-h`, `--help` - Displays the help menu.
* `-o`, `--output-dir` - Output directory for configuration and caption files.

# Runtime

This program generates your voicemenu(s) as a [*library*](https://en.wikipedia.org/wiki/Library_\(computing\)) and not as a *stand-alone executable*. That means that you can't just drop your compiled voicemenus in the "custom" folder; you will also have to setup some basic scripts to actually use your voicemenu(s). For instance if you wanted to open/close a page with the formatted name "root" by holding/releasing a key, this is the needed code to do so:

	alias +<name> "exec $pageopen_root"
	alias -<name> "cvm.exitmenu"
	bind <KEY> +<name>

Code if you want to open/close the page "root" by pressing a key once/twice respectively: 

	bind <KEY> +<name>
	alias +<name 1> "exec $pageopen_<formatted name>"
	alias -<name 1> "alias -<name> -<name 2>; alias +<name>	+<name 2>"
	alias +<name 2> "cvm.exitmenu"
	alias -<name 2> "alias -<name> -<name 1>; alias +<name> +<name 1>"
	-<name 2>

**You must `exec activate_cvm.cfg` *first* before running your voicemenu, otherwise your voicemenus will not function properly!**

To open the page you want simply look into the complied voicemenu folder for the target page's formatted name, which is prepended with "\$pageopen_". If your compiled voicemenu is a [VPK](https://developer.valvesoftware.com/wiki/VPK), then open it with either [GCFScape](https://gamebanana.com/tools/26) or the [VPK](https://developer.valvesoftware.com/wiki/VPK) compiler that generally comes with your target Source game.

(If you need to change the `cc_lang` cvar at any time, the caption language that this program uses is `customvoicemenu`)

## The Displays

If your voicemenu uses captions, then you may notice that the display is slow and not where you want it to be. This is likely the result of your HUD. To change it locate your HUD's "hudlayout.res" file and find the "HudCloseCaption" element. The HUD element should look close to this:

	HudCloseCaption
	{
		"fieldName" "HudCloseCaption"
		"visible"	"1"
		"enabled"	"1"
		"xpos"		"c-250"
		"ypos"		"276"	[$WIN32]
		"ypos"		"236"	[$X360]
		"wide"		"500"
		"tall"		"136"	[$WIN32]
		"tall"		"176"	[$X360]

		"BgAlpha"	"128"

		"GrowTime"		"0.25"
		"ItemHiddenTime"	"0.2"  // Nearly same as grow time so that the item doesn't start to show until growth is finished
		"ItemFadeInTime"	"0.15"	// Once ItemHiddenTime is finished, takes this much longer to fade in
		"ItemFadeOutTime"	"0.3"
		"topoffset"		"0"
	}

Note that the actual HudCloseCaption you need to modify will vary based on the HUD itself. 

Now set GrowTime, ItemHiddenTime, ItemFadeInTime, and ItemFadeOutTime to 0; those values delay the appearance and disappearance of captions, which is bad if your voicemenu(s) use(s) captions to display your binds. The other values are up to your choosing, as their optimal values are subjective.