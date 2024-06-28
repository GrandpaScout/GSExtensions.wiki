[types/novalue]: ./Doc%20Reference.md#no-value
[types/nil]: ./Doc%20Reference.md#nil

# <samp>ConfigAPI</samp>

## `METHOD` <samp>loadFrom</samp>
```ruby
host method(name: String): {[String]: serializable Any}
host method(name: String, key: String): serializable Any
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>name</th>
> <th>key</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The name of the config file to read from.</td>
> <td>The name of the key to read from the config file.</td>
> </tr></tbody></table></samp>

> [!WARNING]  
> Errors from this function cannot be safely caught without side-effects.  
> The active config may be changed after the error.

Loads a key from the given config without switching the active config.

If no key is given, then entire config is returned instead.

&nbsp;
## `METHOD` <samp>saveTo</samp>
```ruby
host method(name: String, key: String, value?: serializable Any): Self
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>name</th>
> <th>key</th>
> <th>value</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The name of the config file to write to.</td>
> <td>The name of the key to write to in config file.</td>
> <td>The value to write to the config.</td>
> </tr></tbody></table></samp>

> [!WARNING]  
> Errors from this function cannot be safely caught without side-effects.  
> The active config may be changed after the error.

Writes a value to the given config without switching the active config.

If [<samp>no value</samp>][types/novalue] or [<samp>nil</samp>][types/nil] is given, the key is deleted instead.
