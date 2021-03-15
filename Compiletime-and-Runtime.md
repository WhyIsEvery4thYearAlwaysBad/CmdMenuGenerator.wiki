# Compiletime
**Note: this program only generates the neccessary files needed for compilation. You will have to compile the captions and convert the main directory to a [VPK](https://developer.valvesoftware.com/wiki/VPK).**

Command-Line syntax: `cvm_generate.exe <source file> [-o, --outputdir] [-h, --help]`
* `<source file>` - Path to file used for compilation. 
* `-h`, `--help` - Displays the help menu.
* `-o`, `--output-dir` - Output directory for configuration and caption files.

# Runtime

After compiling your voicemenu you then drop the output folder into \<gamepath\>/custom or just \<gamepath\> if there is no custom folder (e.g tf/custom). Now you need to execute "exec activate_cvm" before using your voicemenus' pages, otherwise they will not work; this can be done manually or by putting the aformentioned line into a CFG file executed automatically.

To actually *use* the page you want, you first need to peer into your compiled voicemenu folder (and then the cfg folder), and then use the formatted and unformatted names of your pages to figure the file of the wanted page. After that it's as simple just execing that page and now you're able to use your pages. Now the *way* you actually run your pages is based on preference, but I have templates of ways you can open pages below if you don't want to work out how to open them yourself.

Code template if you want to open/close a page by holding/releasing a key:

	alias +<name> "exec $pageopen_<formatted page name>"
	alias -<name> "cvm.exitmenu"
	bind <KEY> +<name>

Code template if you want to open/close a page by pressing a key once/twice: 

	bind <KEY> +<name>
	alias +<name 1> "exec $pageopen_<formatted page name>"
	alias -<name 1> "alias -<name> -<name 2>; alias +<name>	+<name 2>"
	alias +<name 2> "cvm.exitmenu"
	alias -<name 2> "alias -<name> -<name 1>; alias +<name> +<name 1>"
	-<name 2>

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