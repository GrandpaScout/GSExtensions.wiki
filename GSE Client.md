[figura/client.getCameraDir]: https://wiki.figuramc.org/globals/Client#getCameraDir
[figura/vectors.toCameraSpace]: https://wiki.figuramc.org/globals/Vectors#toCameraSpace
[figura/Matrix4.applyDir]: https://wiki.figuramc.org/globals/Matrices/Matrix4#applyDir

# <samp>ClientAPI</samp>

## `FIELD` <samp>fovEffects</samp>
```ruby
finite Number
```
> <samp><table><tbody><tr>
> <th>Properties</th>
> <td>Default: 1.0</td>
> </tr></tbody></table></samp>

> [!WARNING]  
> This field is buggy and should probably be left alone.

Emulates the "FOV Effects" accessibility setting in Minecraft.  
This is used by some client functions internally.

Figura has no way to get settings values by default, requiring this to exist.

&nbsp;
## `FUNCTION` <samp>getCameraForward</samp>
```ruby
client function(): unit Vector3
```
Alias of [<samp>.getCameraDir()</samp>][figura/client.getCameraDir].

&nbsp;
## `FUNCTION` <samp>getCameraRight</samp>
```ruby
client function(): unit Vector3
```
Gets a normalized vector pointing to the camera's right side.

&nbsp;
## `FUNCTION` <samp>getCameraUp</samp>
```ruby
client function(): unit Vector3
```
Gets a normalized vector pointing to the camera's top side.

&nbsp;
## `FUNCTION` <samp>getFOVMultiplier</samp>
```ruby
client function(): finite Number
```
Gets the estimated multiplier on the client's FOV.

The "FOV Effects" setting does not affect this, use [<samp>.fovEffects</samp>](#field-foveffects) instead.

&nbsp;
## `FUNCTION` <samp>getTrueFOV</samp>
```ruby
client function(): finite Number
```
Gets the estimated "true" FOV of the client.

The "FOV Effects" setting does not affect this, use [<samp>.fovEffects</samp>](#field-foveffects) instead.

&nbsp;
## `FUNCTION` <samp>getCameraMatrix</samp>
```ruby
client function(): Matrix4
```
Gets a matrix for converting world positions to camera positions.  
This is slower than using [<samp>vectors.toCameraSpace()</samp>][figura/vectors.toCameraSpace] to convert position
vectors, but this supports direction vectors with [<samp>Matrix4:applyDir()</samp>][figura/Matrix4.applyDir].

&nbsp;
## `FUNCTION` <samp>getAimDir</samp>
```ruby
client function(): unit Vector3
```
Gets the direction the cursor is aiming. If the cursor is not visible or is otherwise unavailable, this acts exactly
like [<samp>.getCameraDir()</samp>][figura/client.getCameraDir].
