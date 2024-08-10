[lua/math.modf]: https://www.lua.org/manual/5.2/manual.html#pdf-math.modf

# <samp>mathlib</samp>

## `FIELD` <samp>nan</samp>
```ruby
NaN
```
Not a Number.

&nbsp;
## `FIELD` <samp>qnan</samp>
```ruby
NaN
```
Quiet Not a Number.  
A special type of NaN that doesn't have much use in standard Lua but may have uses elsewhere.

&nbsp;
## `FIELD` <samp>tiny</samp>
```ruby
finite Number
```
The smallest positive normal number that can be represented in Lua.

&nbsp;
## `FIELD` <samp>subtiny</samp>
```ruby
finite Number
```
The smallest positive subnormal number that can be represented in Lua.

&nbsp;
## `FIELD` <samp>epsilon</samp>
```ruby
finite Number
```
The smallest positive number that can be added to 1 to get a different number.

&nbsp;
## `FIELD` <samp>maxinteger</samp>
```ruby
safe Integer
```
The largest possible *safe* integer that can be represented in Lua.

Safe integers are integers that are not affected by or are the result of floating point inaccuracy.

&nbsp;
## `FIELD` <samp>mininteger</samp>
```ruby
safe Integer
```
The smallest possible *safe* integer that can be represented in Lua.

Safe integers are integers that are not affected by or are the result of floating point inaccuracy.

&nbsp;
## `FIELD` <samp>maxfloat</samp>
```ruby
finite Number
```
The largest positive finite single-precision floating point value.

&nbsp;
## `FIELD` <samp>minfloat</samp>
```ruby
finite Number
```
The smallest positive single-precision floating point value.

&nbsp;
## `FIELD` <samp>e</samp>
```ruby
finite Number
```
Euler's number.

&nbsp;
## `FIELD` <samp>tau</samp>
```ruby
finite Number
```
The value of *τ*. (2*π*)

&nbsp;
## `FIELD` <samp>sqrt2</samp>
```ruby
finite Number
```
The square root of 2.

&nbsp;
## `FUNCTION` <samp>snap</samp>
```ruby
pure function(x: Number, snap: Number): Number
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>x</th>
> <th>snap</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The number to snap.</td>
> <td>The multiple to snap to.</td>
> </tr></tbody></table></samp>

Rounds the first number to the closest multiple of the second number.

&nbsp;
## `FUNCTION` <samp>trunc</samp>
```ruby
pure function(x: Number): Number
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>x</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The number to truncate.</td>
> </tr></tbody></table></samp>

Gets the integral part of a number by rounding it toward zero.

If you want both the integral part and fractional part of a number, see [<samp>math.modf()</samp>][lua/math.modf].  
If you just want the fractional part, see [<samp>math.frac()</samp>](#function-frac).

&nbsp;
## `FUNCTION` <samp>frac</samp>
```ruby
pure function(x: Number): Number
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>x</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The number to get the fractional part of.</td>
> </tr></tbody></table></samp>

Gets the fractional part of a number.

If you want both the integral part and fractional part of a number, see [<samp>math.modf()</samp>][lua/math.modf].  
If you just want the integral part, see [<samp>math.trunc()</samp>](#function-trunc).

&nbsp;
## `FUNCTION` <samp>isinteger</samp>
```ruby
pure function(x: Number): Boolean
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>x</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The number to check.</td>
> </tr></tbody></table></samp>

Checks if a number is an integer.

To test for safe integers only, use [<samp>math.issafeinteger()</samp>](#function-issafeinteger) instead.

&nbsp;
## `FUNCTION` <samp>issafeinteger</samp>
```ruby
pure function(x: Number): Boolean
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>x</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The number to check.</td>
> </tr></tbody></table></samp>

Checks if a number is a safe integer.

To test for any integer, use [<samp>math.isinteger()</samp>](#function-issafeinteger) instead.

&nbsp;
## `FUNCTION` <samp>isfinite</samp>
```ruby
pure function(x: Number): Boolean
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>x</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The number to check.</td>
> </tr></tbody></table></samp>

Checks if a number is not NaN and not infinite.

&nbsp;
## `FUNCTION` <samp>isinfinite</samp>
```ruby
pure function(x: Number): Boolean
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>x</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The number to check.</td>
> </tr></tbody></table></samp>

Checks if a number is infinite.

&nbsp;
## `FUNCTION` <samp>isnan</samp>
```ruby
pure function(x: Number): Boolean
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>x</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The number to check.</td>
> </tr></tbody></table></samp>

Checks if a number is NaN.

&nbsp;
## `FUNCTION` <samp>tobyte</samp>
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
> <td>The number to convert.</td>
> </tr></tbody></table></samp>

Converts a number to a signed byte.

&nbsp;
## `FUNCTION` <samp>toubyte</samp>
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
> <td>The number to convert.</td>
> </tr></tbody></table></samp>

Converts a number to an unsigned byte.

&nbsp;
## `FUNCTION` <samp>toshort</samp>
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
> <td>The number to convert.</td>
> </tr></tbody></table></samp>

Converts a number to a signed short.

&nbsp;
## `FUNCTION` <samp>toushort</samp>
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
> <td>The number to convert.</td>
> </tr></tbody></table></samp>

Converts a number to an unsigned short.

&nbsp;
## `FUNCTION` <samp>toint</samp>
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
> <td>The number to convert.</td>
> </tr></tbody></table></samp>

Converts a number to a signed integer.

&nbsp;
## `FUNCTION` <samp>touint</samp>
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
> <td>The number to convert.</td>
> </tr></tbody></table></samp>

Converts a number to an unsigned integer.

&nbsp;
## `FUNCTION` <samp>tointn</samp>
```ruby
pure function(x: Number, bits: Integer): Integer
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
> <td>The number to convert.</td>
> <td>The amount of bits for the integer to have.</td>
> </tr></tbody></table></samp>

Converts a number to a signed integer with the given number of bits.

&nbsp;
## `FUNCTION` <samp>touintn</samp>
```ruby
pure function(x: Number, bits: Integer): Integer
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
> <td>The number to convert.</td>
> <td>The amount of bits for the integer to have.</td>
> </tr></tbody></table></samp>

Converts a number to an unsigned integer with the given number of bits.

&nbsp;
## `FUNCTION` <samp>fround</samp>
```ruby
pure function(x: Number): Number
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>x</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The number to round to the nearest float.</td>
> </tr></tbody></table></samp>

Rounds a number to the nearest single-precision floating point value.  
If single-precision infinity is the closest value, infinity is returned.

NaN will always return NaN.
