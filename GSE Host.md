# <samp>Host</samp>

## `METHOD` <samp>getStatusEffect</samp>
```ruby
host method(id: String): HostAPI.statusEffect?
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>id</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The effect to get information on.</td>
> </tr></tbody></table></samp>

Gets information for the given status effect on the host.  
Nothing is returned if the status effect is not applied to the host or the current viewer is not the host.

While Figura only supports untranslated ids for status effects, this function also supports namespaced ids.

&nbsp;
# <samp>Viewer</samp>

## `METHOD` <samp>getStatusEffect</samp>
```ruby
client method(id: String): HostAPI.statusEffect?
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>id</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The effect to get information on.</td>
> </tr></tbody></table></samp>

Gets information for the given status effect on the viewer.  
Nothing is returned if the status effect is not applied to the viewer.

While Figura only supports untranslated ids for status effects, this function also supports namespaced ids.
