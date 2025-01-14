# Resource/ui/giveawayitempanel.res

Introducing a menu where you can select stuff in-game.

# How to 

To activate it you need to setup a bind on the options menu.

![image](https://github.com/user-attachments/assets/29fc3bba-25dd-4320-ad21-c1a6ff3366e3)

In my case, I set it up as "p"

![image](https://github.com/user-attachments/assets/edc5ebe3-04dc-4ff1-baf8-ea18ca425c99)

When I press "p" this menu will appear indicating what stuff is available.

# Implementation
```
"Resource/UI/GiveawayItemPanel.res"
{
	"giveaway_item"
	{
		"ControlName"		"Frame"
		"fieldName"		"giveaway_item"
		"xpos"			"0"
		"ypos"			"0"
		"wide"			"f0"
		"tall"			"480"
		"PaintBackground"	"1"
		"bgcolor_override" "0 0 0 0"
		"keyboardinputenabled"	"0"
	}
}
```
# Known bugs

If you execute "hud_reloadscheme" this menu wont work, you need to change of classes to make it work again.