> [!IMPORTANT]  
> This extension requires [**<samp>GSECommon</samp>**](./GSE%20Common.md) to function!

# <samp>Globals</samp>

## `FIELD` <samp>colors</samp>
```ruby
ColorLib
```

The global variable holding [<samp>ColorLib</samp>](#colorlib).

&nbsp;
## `FUNCTION` <samp>color</samp>
```ruby
pure function(r?: finite Number, g?: finite Number, b?: finite Number): Vector3
pure function(r?: finite Number, g?: finite Number, b?: finite Number, a: finite Number): Vector4
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>r</th>
> <th>g</th>
> <th>b</th>
> <th>a</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td>Default:&nbsp;0<br>Range:&nbsp;[0,&nbsp;255]</td>
> <td>Default:&nbsp;0<br>Range:&nbsp;[0,&nbsp;255]</td>
> <td>Default:&nbsp;0<br>Range:&nbsp;[0,&nbsp;255]</td>
> <td>Range:&nbsp;[0,&nbsp;255]<br>&nbsp;</td>
> </tr><tr>
> <th>Description</th>
> <td>The amount of red in the color.</td>
> <td>The amount of green in the color.</td>
> <td>The amount of blue in the color.</td>
> <td>How opaque the color is.</td>
> </tr></tbody></table></samp>

Create a color using RGB(A) values.

If an alpha is given a Vector4 will be returned, however many color functions do not have support for them.

&nbsp;
## `FUNCTION` <samp>hsv</samp>
```ruby
pure function(h?: finite Number, s?: finite Number, v?: finite Number): Vector3
pure function(h?: finite Number, s?: finite Number, v?: finite Number, a: finite Number): Vector4
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>h</th>
> <th>s</th>
> <th>v</th>
> <th>a</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td>Default:&nbsp;0<br>Range:&nbsp;[0,&nbsp;360]</td>
> <td>Default:&nbsp;0<br>Range:&nbsp;[0,&nbsp;100]</td>
> <td>Default:&nbsp;0<br>Range:&nbsp;[0,&nbsp;100]</td>
> <td>Range:&nbsp;[0,&nbsp;255]<br>&nbsp;</td>
> </tr><tr>
> <th>Description</th>
> <td>The base of the color in degrees.</td>
> <td>How saturated the color is.</td>
> <td>How bright the color is.</td>
> <td>How opaque the color is.</td>
> </tr></tbody></table></samp>

Create a color using HSV(A) values.

If an alpha is given a Vector4 will be returned, however many color functions do not have support for them.

&nbsp;
## `ENUM` <samp>COLOR</samp>
```ruby
{
  WHITE: Vector3,                  BRIGHT_GRAY: Vector3,            BRIGHT_RED: Vector3,
  BRIGHT_ORANGE: Vector3,          BRIGHT_YELLOW: Vector3,          BRIGHT_LIME: Vector3,
  BRIGHT_GREEN: Vector3,           BRIGHT_TEAL: Vector3,            BRIGHT_AQUA: Vector3,
  BRIGHT_SKYBLUE: Vector3,         BRIGHT_BLUE: Vector3,            BRIGHT_PURPLE: Vector3,
  BRIGHT_MAGENTA: Vector3,         BRIGHT_HOTPINK: Vector3,         MEDIUM_GRAY: Vector3,
  MEDIUM_RED: Vector3,             MEDIUM_ORANGE: Vector3,          MEDIUM_YELLOW: Vector3,
  MEDIUM_LIME: Vector3,            MEDIUM_GREEN: Vector3,           MEDIUM_TEAL: Vector3,
  MEDIUM_AQUA: Vector3,            MEDIUM_SKYBLUE: Vector3,         MEDIUM_BLUE: Vector3,
  MEDIUM_PURPLE: Vector3,          MEDIUM_MAGENTA: Vector3,         MEDIUM_HOTPINK: Vector3,
  DIM_GRAY: Vector3,               DIM_RED: Vector3,                DIM_ORANGE: Vector3,
  DIM_YELLOW: Vector3,             DIM_LIME: Vector3,               DIM_GREEN: Vector3,
  DIM_TEAL: Vector3,               DIM_AQUA: Vector3,               DIM_SKYBLUE: Vector3,
  DIM_BLUE: Vector3,               DIM_PURPLE: Vector3,             DIM_MAGENTA: Vector3,
  DIM_HOTPINK: Vector3,            DARK_GRAY: Vector3,              DARK_RED: Vector3,
  DARK_ORANGE: Vector3,            DARK_YELLOW: Vector3,            DARK_LIME: Vector3,
  DARK_GREEN: Vector3,             DARK_TEAL: Vector3,              DARK_AQUA: Vector3,
  DARK_SKYBLUE: Vector3,           DARK_BLUE: Vector3,              DARK_PURPLE: Vector3,
  DARK_MAGENTA: Vector3,           DARK_HOTPINK: Vector3,           BLACK: Vector3,
  MC_BLACK: Vector3,               MC_DARKBLUE: Vector3,            MC_DARKGREEN: Vector3,
  MC_DARKAQUA: Vector3,            MC_DARKRED: Vector3,             MC_DARKPURPLE: Vector3,
  MC_GOLD: Vector3,                MC_GRAY: Vector3,                MC_DARKGRAY: Vector3,
  MC_BLUE: Vector3,                MC_GREEN: Vector3,               MC_AQUA: Vector3,
  MC_RED: Vector3,                 MC_LIGHTPURPLE: Vector3,         MC_YELLOW: Vector3,
  MC_WHITE: Vector3,               BE_MINECOIN: Vector3,            BE_QUARTZ: Vector3,
  BE_IRON: Vector3,                BE_NETHERITE: Vector3,           BE_REDSTONE: Vector3,
  BE_COPPER: Vector3,              BE_GOLD: Vector3,                BE_EMERALD: Vector3,
  BE_DIAMOND: Vector3,             BE_LAPIS: Vector3,               BE_AMETHYST: Vector3,
  CC_WHITE: Vector3,               CC_ORANGE: Vector3,              CC_MAGENTA: Vector3,
  CC_LIGHTBLUE: Vector3,           CC_YELLOW: Vector3,              CC_LIME: Vector3,
  CC_PINK: Vector3,                CC_GRAY: Vector3,                CC_LIGHTGRAY: Vector3,
  CC_CYAN: Vector3,                CC_PURPLE: Vector3,              CC_BLUE: Vector3,
  CC_BROWN: Vector3,               CC_GREEN: Vector3,               CC_RED: Vector3,
  CC_BLACK: Vector3,               VSC_RED: Vector3,                VSC_ORANGE: Vector3,
  VSC_LIGHTORANGE: Vector3,        VSC_YELLOW: Vector3,             VSC_GREEN: Vector3,
  VSC_LIGHTGREEN: Vector3,         VSC_TEAL: Vector3,               VSC_AQUA: Vector3,
  VSC_LIGHTBLUE: Vector3,          VSC_BLUE: Vector3,               VSC_MAGENTA: Vector3,
  SM_SERVER: Vector3,              SM_CLIENT: Vector3,              SM_MENU: Vector3,
  FIG_PINK: Vector3,               FIG_PURPLE: Vector3,             FIG_AQUA: Vector3,
  FIG_BLUE: Vector3,               FIG_RED: Vector3,                FIG_ORANGE: Vector3,
  FIG_CHEESE: Vector3,             FIG_LUA: Vector3,                FIG_ERROR: Vector3,
  FIG_PING: Vector3,               FIG_DEFAULT: Vector3,            FIG_DISCORD: Vector3,
  FIG_KOFI: Vector3,               FIG_GITHUB: Vector3,             FIG_REDDIT: Vector3,
  FIG_MODRINTH: Vector3,           FIG_CURSEFORGE: Vector3,         USR_GS: Vector3
}
```

Contains a bunch of preset colors.

&nbsp;
# <samp>ColorLib</samp>

## `FUNCTION` <samp>hueShift</samp>
```ruby
pure function(vec: Vector3, shift: finite Number): Vector3
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>vec</th>
> <th>shift</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td>Range:&nbsp;[0.0,&nbsp;1.0]</td>
> <td>Range:&nbsp;mod&nbsp;360</td>
> </tr><tr>
> <th>Description</th>
> <td>The color to start with.</td>
> <td>The hue offset in degrees.</td>
> </tr></tbody></table></samp>

Creates a copy of a color hue-shifted by the given number of degrees.

&nbsp;
## `FUNCTION` <samp>saturate</samp>
```ruby
pure function(vec: Vector3, mult: finite Number): Vector3
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>vec</th>
> <th>mult</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td>Range:&nbsp;[0.0,&nbsp;1.0]</td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The color to start with.</td>
> <td>The value to multiply saturation by.</td>
> </tr></tbody></table></samp>

Creates a copy of a color with its saturation modified by the given multiplier.

&nbsp;
## `FUNCTION` <samp>brighten</samp>
```ruby
pure function(vec: Vector3, mult: finite Number): Vector3
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>vec</th>
> <th>mult</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td>Range:&nbsp;[0.0,&nbsp;1.0]</td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The color to start with.</td>
> <td>The value to multiply value by.</td>
> </tr></tbody></table></samp>

Creates a copy of a color with its value modified by the given multiplier.

&nbsp;
## `FUNCTION` <samp>css</samp>
```ruby
pure function(name: String): Vector3?
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>name</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The name of the color to get.<br>Case-insensitive.</td>
> </tr></tbody></table></samp>

Gets a CSS color by name.  
Invalid names return nothing.

&nbsp;
## `FUNCTION` <samp>rainbow</samp>
```ruby
function(speed: finite Number, offset?: finite Number, sat?: finite Number, val?: finite Number): Vector3
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>speed</th>
> <th>offset</th>
> <th>sat</th>
> <th>val</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td>Default:&nbsp;0<br>Range:&nbsp;mod&nbsp;360</td>
> <td>Default:&nbsp;100<br>Range:&nbsp;[0,&nbsp;100]</td>
> <td>Default:&nbsp;100<br>Range:&nbsp;[0,&nbsp;100]</td>
> </tr><tr>
> <th>Description</th>
> <td>The amount of times the color cycles through the whole rainbow each second.</td>
> <td>The hue offset in degrees.</td>
> <td>The saturation of the color picked.</td>
> <td>The value of the color picked.</td>
> </tr></tbody></table></samp>

Picks a color out of a constantly-cycling color made from the given parameters. The same parameters may give a different
color if the function is run at a different time.
