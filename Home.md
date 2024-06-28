# GSExtensions Wiki
The goal of this wiki is to explain the contents of GS Extensions.  
For information on the basics or how to install, refer to the README.

If you want to suggest more functions or features that you think would fit in this then feel free to ask.

> [!NOTE]  
> This wiki makes use of documentation that gives a lot of information in as few words as needed. This keeps the
> information clean and consise, allowing descriptions to spend more words describing the function instead of what it
> expects and returns.
> 
> Some may find this documentation harder to parse. If you are one of those people, just ignore the fancy details and
> just check the name of the function or field as that's the most you'll need to understand it.
> 
> The extensions also have LuaLS support built into them so editors like VSCode will show you documentation as well so
> you don't have to check this wiki every time you want to get information on something.
> 
> [See here for the doc reference.](./Doc%20Reference.md)

## Extensions
###### (Extensions with 🛠️ require GSE Common to work!)

* [***GSE Common***](./GSE%20Common.md)  
  Technically not an extension but it is here because it is important for certain extensions to run properly.

  Contains misc functions used by many extensions to avoid duplicate code.

* [***GSE Client***](./GSE%20Client.md)  
  Adds features involving the Client API in Figura.

  This is mostly functions related to the camera, FOV, and mouse aiming.

* [***GSE Color***](./GSE%20Color.md) 🛠️  
  Adds a new library for handling color vectors and creating them with RGB or HSV values.

* [***GSE Config***](./GSE%20Config.md)  
  Adds new Config API methods to allow accessing config values outside the active config.

* [***GSE Entity***](./GSE%20Entity.md)  
  Adds a new library for getting entities in the world.

  Adds many useful entity-related methods that mainly revolve around getting local vectors and matrices.  
  Also includes some methods for easier hand-item and block intersection handling.

* [***GSE Global***](./GSE%20Global.md)  
  Adds some global variables for common functions or values.

  This extension is up to personal taste as some people do not like polluting the global table with misc values.

* [***GSE Host***](./GSE%20Host.md)  
  Adds some methods related to the host and viewer entities.

  Currently this is only a function that gets a single status effect's information by id.

* [***GSE Item***](./GSE%20Item.md)  
  Adds a new library for manipulating item stacks.

  Also adds some useful methods to item stacks such as checking if an item has a tag or if a stack is empty.

* [***GSE Keybind***](./GSE%20Keybind.md) 🛠️  
  Adds many useful methods and features to keybinds.

  Main features include auto-saving user key preferences, watching vanilla keybinds for key changes, and pinging
  keybinds automatically.

* [***GSE Matrix***](./GSE%20Matrix.md)  
  Adds some global functions for quick matrix creation.

* [***GSE StdLib***](#nowhere)  
  This section specifically targets the Lua standard library itself.

  * [***GSE Bit32***](./GSE%20StdLib%20Bit32.md)  
    Adds some extra functions for checking and manipulating bits.

    A big feature of this extension is the ability to manipulate the bits of floating point numbers.

  * [***GSE Math***](./GSE%20StdLib%20Math.md)  
    Adds some extra math functions and values.

    Extra numbers like euler's number and the finite limits of single-precision floats are available.

  * [***GSE String***](./GSE%20StdLib%20String.md)  
    Adds some extra functions for manipulating strings.

    Also includes a function to convert an amount of bytes to a human-readable file size.

  * [***GSE StringPack***](./GSE%20StdLib%20StringPack.md)  
    Lua 5.3+'s string packing functions brought to Figura.

  * [***GSE Table***](./GSE%20StdLib%20Table.md)  
    Adds some extra functions for manipulating and copying tables.

* [***GSE Util***](./GSE%20Util.md)  
  Contains extra fun utility functions that don't have any other place to belong.

* [***GSE Vector***](./GSE%20Vector.md) 🛠️  
  Adds some methods for manipulating vectors.

  Also adds some functions for creating vectors or shifting them around.

* [***GSE World***](./GSE%20World.md)  
  Adds some functions for getting world features such as the sun's angle or direction.
