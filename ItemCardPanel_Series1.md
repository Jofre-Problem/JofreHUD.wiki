# CTFItemCardPanel

Unused TF2 panel controlled by ```ItemCardPanel_Series1.res```

```
#base "../hudmatchsummary.res"

"Resource/UI/Econ/ItemCardPanel_Series1.res"
{
}
```

Use this for testing stuff like this and pasting that ControlName anywhere.

Copy + Paste:

```MainMenuOverride.res```
```
	"TEST:CTFItemCardPanel"
	{
		"ControlName"	"CTFItemCardPanel"
		"xpos"			"cs-0.5"
		"ypos"			"cs-0.5"
		"wide"			"f0"
		"tall"			"480"
		"zpos"			"2000"
		"visible"		"0"
	}
```
```HudLayout```
```
	"TEST:CTFItemCardPanel"
	{
		"ControlName"		"CTFItemCardPanel"
		"wide"				"f0"
		"tall"				"480"
		"zpos"				"2000"
		"visible"			"0"
	}
```