# Examples

These are for reference if you're having trouble understanding the generator.

## Spy Calls

Generator code:

	"root" {
		"Spy Calls" {
			"Scout/Soldier/Pyro" {
				BIND "Scout" "say_team Spy Scout" |
				BIND "Soldier" "say_team Spy Soldier" |
				BIND "Pyro" "say_team Spy Pyro" |
			}
			"Demo/Heavy/Engi" {
				BIND "Demo" "say_team Spy Demo" |
				BIND "Heavy" "say_team Spy Heavy" |
				BIND "Engi" "say_team Spy Engi" |
			}
			"Medic/Sniper/Spy" {
				BIND "Medic" "say_team Spy Medic" |
				BIND "Sniper" "say_team Spy Sniper" |
				BIND "Spy" "say_team Spy Spy" |
			}
		}
	}
	
CFG script code:

	exec cmenu_initialize
	bind <KEY> +menu
	alias +menu1 "exec $cmenu_root"
	alias -menu1 "alias -menu -menu2; alias +menu +menu2"
	alias +menu2 "cmenu.exitmenu"
	alias -menu2 "alias -menu -menu1; alias +menu +menu1"
	-menu2

(Replace \<KEY\> with the key you want to use.)

## Meme binds

Generator code:

	"meme binds" {
		BIND "Crit joke" "say Random crits are fair and balanced!" |
		BIND "Crit joke 2" "say Random crits are- ok this is getting old…" |
		BIND "Lmaobox joke" "say Git gud. Git LMAOBox!" |
	}

CFG script code:

	exec cmenu_initialize
	bind <KEY> +menu
	alias +menu "exec $cmenu_meme_binds"
	alias -menu "cmenu.exitmenu"

(Replace \<KEY\> with the key you want to use.)