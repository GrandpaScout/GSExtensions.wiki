[figura/events.key_press]: https://wiki.figuramc.org/globals/Events#KEY_PRESS
[figura/keybind.press]: https://wiki.figuramc.org/globals/Keybinds/Keybind#press
[figura/keybind.release]: https://wiki.figuramc.org/globals/Keybinds/Keybind#release
[figura/keybindapi.fromvanilla]: https://wiki.figuramc.org/globals/Keybinds/Keybinds#fromVanilla

> [!IMPORTANT]  
> This extension requires [**<samp>GSECommon</samp>**](./GSE%20Common.md) to function!

# <samp>Globals</samp>

## `ENUM` <samp>KEYCODE</samp>
```ruby
{
  UNKNOWN: Integer,              ESCAPE: Integer,               F1: Integer,
  F2: Integer,                   F3: Integer,                   F4: Integer,
  F5: Integer,                   F6: Integer,                   F7: Integer,
  F8: Integer,                   F9: Integer,                   F10: Integer,
  F11: Integer,                  F12: Integer,                  F13: Integer,
  F14: Integer,                  F15: Integer,                  F16: Integer,
  F17: Integer,                  F18: Integer,                  F19: Integer,
  F20: Integer,                  F21: Integer,                  F22: Integer,
  F23: Integer,                  F24: Integer,                  GRAVE: Integer,
  ONE: Integer,                  TWO: Integer,                  THREE: Integer,
  FOUR: Integer,                 FIVE: Integer,                 SIX: Integer,
  SEVEN: Integer,                EIGHT: Integer,                NINE: Integer,
  ZERO: Integer,                 MINUS: Integer,                EQUALS: Integer,
  BACKSPACE: Integer,            TAB: Integer,                  Q: Integer,
  W: Integer,                    E: Integer,                    R: Integer,
  T: Integer,                    Y: Integer,                    U: Integer,
  I: Integer,                    O: Integer,                    P: Integer,
  LEFT_BRACKET: Integer,         RIGHT_BRACKET: Integer,        BACKSLASH: Integer,
  CAPS_LOCK: Integer,            A: Integer,                    S: Integer,
  D: Integer,                    F: Integer,                    G: Integer,
  H: Integer,                    J: Integer,                    K: Integer,
  L: Integer,                    SEMICOLON: Integer,            APOSTROPHE: Integer,
  ENTER: Integer,                RETURN: Integer,               LEFT_SHIFT: Integer,
  Z: Integer,                    X: Integer,                    C: Integer,
  V: Integer,                    B: Integer,                    N: Integer,
  M: Integer,                    COMMA: Integer,                PERIOD: Integer,
  SLASH: Integer,                RIGHT_SHIFT: Integer,          LEFT_CONTROL: Integer,
  LEFT_CTRL: Integer,            LEFT_WIN: Integer,             LEFT_META: Integer,
  LEFT_ALT: Integer,             SPACE: Integer,                RIGHT_ALT: Integer,
  RIGHT_WIN: Integer,            RIGHT_META: Integer,           MENU: Integer,
  RIGHT_CONTROL: Integer,        RIGHT_CTRL: Integer,           PRINT_SCREEN: Integer,
  SCROLL_LOCK: Integer,          PAUSE: Integer,                BREAK: Integer,
  INSERT: Integer,               INS: Integer,                  HOME: Integer,
  PAGE_UP: Integer,              PGUP: Integer,                 DELETE: Integer,
  DEL: Integer,                  END: Integer,                  PAGE_DOWN: Integer,
  PGDN: Integer,                 UP: Integer,                   DOWN: Integer,
  LEFT: Integer,                 RIGHT: Integer,                KP_0: Integer,
  KP_1: Integer,                 KP_2: Integer,                 KP_3: Integer,
  KP_4: Integer,                 KP_5: Integer,                 KP_6: Integer,
  KP_7: Integer,                 KP_8: Integer,                 KP_9: Integer,
  KP_PERIOD: Integer,            KP_DIVIDE: Integer,            KP_SLASH: Integer,
  KP_MULTIPLY: Integer,          KP_SUBTRACT: Integer,          KP_MINUS: Integer,
  KP_ADD: Integer,               KP_PLUS: Integer,              KP_ENTER: Integer,
  KP_RETURN: Integer,            NUM_LOCK: Integer
}
```

An enum containing names for the numerical key codes used by the [<samp>KEY_PRESS</samp>][figura/events.key_press]
event.

&nbsp;
## `ENUM` <samp>KEYMOD</samp>
```ruby
{
  NONE: Integer,         SHIFT: Integer,        CONTROL: Integer,
  CTRL: Integer,         ALT: Integer,          WIN: Integer,
  META: Integer
}
```

An enum containing names for the bits used in the modifier bitmask in several places such as the
[<samp>KEY_PRESS</samp>][figura/events.key_press] event and [<samp>Keybind.press</samp>][figura/keybind.press].

&nbsp;
## `ENUM` <samp>KEYSTATE</samp>
```ruby
{
  RELEASE: Integer,        PRESS: Integer,          HOLD: Integer
}
```

An enum containing names for the key states used by the [<samp>KEY_PRESS</samp>][figura/events.key_press] event.

&nbsp;
# <samp>Keybind</samp>

## `METHOD` <samp>network</samp>
```ruby
method(): Self
```
> [!WARNING]  
> All networked keybinds must have this method run on them in the same order in all clients!  
> Failure to do so will cause keybinds to run the wrong functions on other clients.

Sets this keybind up for networking over pings.  
When a networked keybind is pressed or released, that state is sent over pings to other clients who will then run the
[<samp>.press</samp>][figura/keybind.press] and [<samp>.release</samp>][figura/keybind.release] functions as needed.

&nbsp;
## `METHOD` <samp>isNetworked</samp>
```ruby
method(): Boolean
```

Gets if this keybind is set up to be networked over pings.

&nbsp;
## `METHOD` <samp>autosave</samp>
```ruby
method(id: String): Self
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>id</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The id to autosave to.</td>
> </tr></tbody></table></samp>

> [!NOTE]  
> Autosaving is not instant and may take a second or two to do.  
> During this short period it is possible for a user to change the bound key but not have it save if the avatar errors
> or is unloaded.

Automatically saves user preferences (in the avatar keybinds screen) for this keybind to a global config under the
given id. Generally this id should be unique to avoid conflicts with other scripts (unless you provide a keybind that
does a very generic action, for compatibility with other scripts that also supply that generic action.)

If this method is run on a keybind while the given id already exists in the global config, this keybind will have its
bound key automatically assigned from the config.

&nbsp;
## `METHOD` <samp>isAutosaved</samp>
```ruby
method(): String?
```

Gets the autosave id of this keybind if it is autosaving user preferences.

&nbsp;
## `METHOD` <samp>watch</samp>
```ruby
method(): Self
```
> [!NOTE]  
> This method only works on keybinds created with
> [<samp>KeybindAPI:fromVanilla()</samp>][figura/keybindapi.fromvanilla]!
>
> Watching is not instant and may a quarter of a second to do.

Causes this keybind to watch the vanilla keybind it was created with for bound key changes and then update with them.

&nbsp;
## `METHOD` <samp>isWatching</samp>
```ruby
method(): String?
```
> [!NOTE]  
> This method only makes sense with keybinds created by
> [<samp>KeybindAPI:fromVanilla()</samp>][figura/keybindapi.fromvanilla]!

Gets the id of the vanilla keybind this keybind is watching for key changes if it was created with a vanilla keybind.

&nbsp;
## `METHOD` <samp>reset</samp>
```ruby
method(): Self
```

Resets this keybind to the key it was bound to when it was created.  
If the keybind is autosaved, its id is cleared from the global config.
