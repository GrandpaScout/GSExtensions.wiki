[lua/bit32.bnot]: https://www.lua.org/manual/5.2/manual.html#pdf-bit32.bnot
[lua/bit32.band]: https://www.lua.org/manual/5.2/manual.html#pdf-bit32.band
[lua/bit32.bor]: https://www.lua.org/manual/5.2/manual.html#pdf-bit32.bor
[lua/bit32.bxor]: https://www.lua.org/manual/5.2/manual.html#pdf-bit32.bxor
[lua/bit32.lshift]: https://www.lua.org/manual/5.2/manual.html#pdf-bit32.lshift
[lua/bit32.rshift]: https://www.lua.org/manual/5.2/manual.html#pdf-bit32.rshift
[lua/bit32.arshift]: https://www.lua.org/manual/5.2/manual.html#pdf-bit32.arshift
[lua/bit32.lrotate]: https://www.lua.org/manual/5.2/manual.html#pdf-bit32.lrotate
[lua/bit32.rrotate]: https://www.lua.org/manual/5.2/manual.html#pdf-bit32.rrotate

# <samp>Globals</samp>

## `FUNCTION` <samp>NOT</samp>
```ruby
pure function(x: Integer): Integer
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>x</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The integer to perform bitwise not on.</td>
> </tr></tbody></table></samp>

Alias of [<samp>bit32.bnot()</samp>][lua/bit32.bnot].

&nbsp;
## `FUNCTION` <samp>AND</samp>
```ruby
pure function(...: Integer): Integer
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>...</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The integers to perform bitwise and on.</td>
> </tr></tbody></table></samp>

Alias of [<samp>bit32.band()</samp>][lua/bit32.band].

&nbsp;
## `FUNCTION` <samp>OR</samp>
```ruby
pure function(...: Integer): Integer
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>...</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The integers to perform bitwise or on.</td>
> </tr></tbody></table></samp>

Alias of [<samp>bit32.bor()</samp>][lua/bit32.bor].

&nbsp;
## `FUNCTION` <samp>XOR</samp>
```ruby
pure function(...: Integer): Integer
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>...</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The integers to perform bitwise exclusive or on.</td>
> </tr></tbody></table></samp>

Alias of [<samp>bit32.bxor()</samp>][lua/bit32.bxor].

&nbsp;
## `FUNCTION` <samp>SHL</samp>
```ruby
pure function(x: Integer, bits: Integer): Integer
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>x</th>
> <th>bits</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The integer to shift left.</td>
> <td>The amount of bits to shift left.</td>
> </tr></tbody></table></samp>

Alias of [<samp>bit32.lshift()</samp>][lua/bit32.lshift].

&nbsp;
## `FUNCTION` <samp>SHR</samp>
```ruby
pure function(x: Integer, bits: Integer): Integer
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>x</th>
> <th>bits</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The integer to shift right.</td>
> <td>The amount of bits to shift right.</td>
> </tr></tbody></table></samp>

Alias of [<samp>bit32.rshift()</samp>][lua/bit32.rshift].

&nbsp;
## `FUNCTION` <samp>SHAR</samp>
```ruby
pure function(x: Integer, bits: Integer): Integer
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>x</th>
> <th>bits</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The integer to arithmetically shift right.</td>
> <td>The amount of bits to shift right.</td>
> </tr></tbody></table></samp>

Alias of [<samp>bit32.arshift()</samp>][lua/bit32.arshift].

&nbsp;
## `FUNCTION` <samp>ROL</samp>
```ruby
pure function(x: Integer, bits: Integer): Integer
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>x</th>
> <th>bits</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The integer to rotate left.</td>
> <td>The amount of bits to rotate left.</td>
> </tr></tbody></table></samp>

Alias of [<samp>bit32.lrotate()</samp>][lua/bit32.lrotate].

&nbsp;
## `FUNCTION` <samp>ROR</samp>
```ruby
pure function(x: Integer, bits: Integer): Integer
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>x</th>
> <th>bits</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The integer to rotate right.</td>
> <td>The amount of bits to rotate right.</td>
> </tr></tbody></table></samp>

Alias of [<samp>bit32.rrotate()</samp>][lua/bit32.rrotate].

&nbsp;
## `FUNCTION` <samp>NAND</samp>
```ruby
pure function(...: Integer): Integer
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>...</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The integers to perform bitwise nand on.</td>
> </tr></tbody></table></samp>

Alias of [<samp>bit32.bnand()</samp>](#function-bnand).

&nbsp;
## `FUNCTION` <samp>NOR</samp>
```ruby
pure function(...: Integer): Integer
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>...</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The integers to perform bitwise nor on.</td>
> </tr></tbody></table></samp>

Alias of [<samp>bit32.bnor()</samp>](#function-bnor).

&nbsp;
## `FUNCTION` <samp>XNOR</samp>
```ruby
pure function(...: Integer): Integer
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>...</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The integers to perform bitwise xnor on.</td>
> </tr></tbody></table></samp>

Alias of [<samp>bit32.bxnor()</samp>](#function-bxnor).

&nbsp;
# <samp>bit32lib</samp>

## `FUNCTION` <samp>bnand</samp>
```ruby
pure function(...: Integer): Integer
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>...</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The integers to perform bitwise nand on.</td>
> </tr></tbody></table></samp>

Performs a bitwise and on the given values and then inverts the result.

&nbsp;
## `FUNCTION` <samp>bnor</samp>
```ruby
pure function(...: Integer): Integer
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>...</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The integers to perform bitwise nor on.</td>
> </tr></tbody></table></samp>

Performs a bitwise or on the given values and then inverts the result.

&nbsp;
## `FUNCTION` <samp>bxnor</samp>
```ruby
pure function(...: Integer): Integer
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>...</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The integers to perform bitwise xnor on.</td>
> </tr></tbody></table></samp>

Performs a bitwise xor on the given values and then inverts the result.

&nbsp;
## `FUNCTION` <samp>clz</samp>
```ruby
pure function(x: Integer): Integer
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>x</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The integer to count leading zeros of.</td>
> </tr></tbody></table></samp>

Counts the amount of consecutive leading zeros in this number if it is converted to a 32-bit binary number.

&nbsp;
## `FUNCTION` <samp>clo</samp>
```ruby
pure function(x: Integer): Integer
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>x</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The integer to count leading ones of.</td>
> </tr></tbody></table></samp>

Counts the amount of consecutive leading ones in this number if it is converted to a 32-bit binary number.

&nbsp;
## `FUNCTION` <samp>floatbits</samp>
```ruby
pure function(x: Number): Integer
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>x</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The float to convert into bits.</td>
> </tr></tbody></table></samp>

Converts the given single-precision floating point number to its representing bits and returns them as a 32-bit integer.

This is the opposite operation of [<samp>bit32.tofloat()</samp>](#function-tofloat).

&nbsp;
## `FUNCTION` <samp>doublebits</samp>
```ruby
pure function(x: Number): Integer, Integer
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>x</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The double to convert into bits.</td>
> </tr></tbody></table></samp>

Converts the given double-precision number to its representing bits and returns them as as two 32-bit integers
containing the high and low bits (in that order.)

This is the opposite operation of [<samp>bit32.todouble()</samp>](#function-todouble).

&nbsp;
## `FUNCTION` <samp>tofloat</samp>
```ruby
pure function(bits: Integer): Number
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>bits</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The bits to convert into a float.</td>
> </tr></tbody></table></samp>

Converts the given 32-bit integer number to its representing bits and returns them as a single-precision floating point
number.

This is the opposite operation of [<samp>bit32.floatbits()</samp>](#function-floatbits).

&nbsp;
## `FUNCTION` <samp>todouble</samp>
```ruby
pure function(high: Integer, low: Integer): Number
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>high</th>
> <th>low</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The high bits to convert into a double.</td>
> <td>The low bits to convert into a double.</td>
> </tr></tbody></table></samp>

Converts the two given 32-bit integer numbers to their representing bits and returns them as a double-precision number
using the first integer as the high bits and the second integer as the low bits.

This is the opposite operation of [<samp>bit32.doublebits()</samp>](#function-doublebits).
