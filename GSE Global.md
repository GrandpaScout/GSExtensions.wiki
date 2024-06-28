[figura/avatar.getname]: https://wiki.figuramc.org/globals/Avatar#getName
[figura/avatar.getsize]: https://wiki.figuramc.org/globals/Avatar#getSize
[figura/host.ishost]: https://wiki.figuramc.org/globals/Host#isHost
[figura/client.getviewer]: https://wiki.figuramc.org/globals/Client#getViewer
[figura/client.getversionname]: https://wiki.figuramc.org/globals/Client#getVersionName
[figura/client.getclientbrand]: https://wiki.figuramc.org/globals/Client#getClientBrand
[figura/client.getjavaversion]: https://wiki.figuramc.org/globals/Client#getJavaVersion
[figura/client.getfiguraversion]: https://wiki.figuramc.org/globals/Client#getFiguraVersion
[figura/avatar.getversion]: https://wiki.figuramc.org/globals/Avatar#getVersion
[figura/global.tojson]: https://wiki.figuramc.org/globals/MiscGlobals#toJson
[figura/client.getframetime]: https://wiki.figuramc.org/globals/Client#getFrameTime

# <samp>Globals</samp>

## `FIELD` <samp>AVATAR_NAME</samp>
```
String
```
The name of the currently worn avatar.

This is a constant version of [<samp>avatar:getName()</samp>][figura/avatar.getname].

&nbsp;
## `FIELD` <samp>AVATAR_SIZE</samp>
```
Integer
```
The size of the avatar in bytes

This is a constant version of [<samp>avatar:getSize()</samp>][figura/avatar.getsize].

&nbsp;
## `FIELD` <samp>HOST</samp>
```
Boolean
```
Whether the viewing client is the avatar host.

This is a constant version of [<samp>host:isHost()</samp>][figura/host.ishost].

&nbsp;
## `FIELD` <samp>viewer</samp>
```
Viewer
```
The viewing client's player entity.

This is a constant version of [<samp>client.getViewer()</samp>][figura/client.getviewer].

&nbsp;
## `FIELD` <samp>_MCVERSION</samp>
```ruby
String
```
The viewing client's Minecraft version.

This is a constant version of [<samp>client.getVersionName()</samp>][figura/client.getversionname].

&nbsp;
## `FIELD` <samp>_MCBRAND</samp>
```ruby
String
```
The viewing client's Minecraft brand.

This is slightly different from [<samp>client.getClientBrand()</samp>][figura/client.getclientbrand] as the string this
variable holds has the first letter capitalized.

&nbsp;
## `FIELD` <samp>_JAVAVERSION</samp>
```ruby
String
```
The viewing client's Java version.

This is a constant version of [<samp>client.getJavaVersion()</samp>][figura/client.getjavaversion].

&nbsp;
## `FIELD` <samp>_FIGURAVERSION</samp>
```ruby
String
```
The viewing client's Figura version.

This is slightly different from [<samp>client.getFiguraVersion()</samp>][figura/client.getfiguraversion] as the string
this variable holds has the build info and Minecraft version stripped.

&nbsp;
## `FIELD` <samp>_AVATARVERSION</samp>
```ruby
String
```
The avatar's recommended Figura version.

This is slightly different from [<samp>avatar:getVersion()</samp>][figura/avatar.getversion] as the string
this variable holds has the build info and Minecraft version stripped.

&nbsp;
## `FIELD` <samp>null</samp>
```ruby
Unknown
```
A value that represents `null` with [<samp>toJson()</samp>][figura/global.tojson].

&nbsp;
## `FUNCTION` <samp>tickDelta</samp>
```ruby
client function(): Number
```
An alias of [<samp>client.getFrameTime()</samp>][figura/client.getframetime].
