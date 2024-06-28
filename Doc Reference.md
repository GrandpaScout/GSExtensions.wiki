[github/figurarewritevsdocs]: https://github.com/GrandpaScout/FiguraRewriteVSDocs

# Reference
This documentation uses a lot of terms to better explain what is possible and what happens when a function or method is
used. This allows users of this library to know what to expect without having to go in blind and take guesses or spend
time debugging the library to see how it works.

This has the unfortunate side-effect of making the documentation more verbose and harder to read for newer users of
Figura. This page is meant to refresh or inform those who need it.

> [!TIP]  
> You are not expected to read this entire page before reading the documentation. You are free to read the documentation
> and return to this page as needed.

&nbsp;
# Concepts
* ## Type
  Types are used to describe the kind of values to expect from a field or function. A type such as
  [<samp>Number</samp>](#number) tells the user that a numerical value is expected.

  This documentation expands on it by adding type modifiers. If the type [<samp>Number</samp>](#number) describes any
  numerical value, then [<samp>finite Number</samp>](#finite-number) describes only finite numbers.

  This documentation will use types from [GrandpaScout's Figura documentation][github/figurarewritevsdocs].

&nbsp;
# Types
* ## <samp>No Value</samp>
  The absence of anything, including [<samp>nil</samp>](#nil).  
  This type will never appear in type definitions and will only be referred to by descriptions due to its internal
  nature.

* ## <samp>Any</samp>
  Represents any value being allowed.

* ## <samp>Unknown</samp>
  A type that is intentionally left out as it should never be important. If you need the real type of something typed
  with this, refer to the source.

* ## <samp>Nil</samp>
  The <samp>null</samp> of Lua. It represents a value that does not exist or is not defined yet.  
  Table keys containing <samp>nil</samp> do not actually exist.

* ## <samp>Boolean</samp>
  A value whos only purpose is to define something as [<samp>true</samp>](#true) or [<samp>false</samp>](#false).

  * ### <samp>True</samp>
    A value that defines something as true or enabled.

  * ### <samp>False</samp>
    A value that defines something as false or disabled.

* ## <samp>Number</samp>
  A numerical value. Can be (almost) any [integral](#integer), decimal, rational, irrational, [undefined](#nan),
  [finite](#finite-number), or [infinite](#infinite-number) value.  
  Numbers cannot be complex.

  * ### <samp>finite Number</samp>
    A number value that is not [infinity](#infinite) or [undefined](#nan).

  * ### <samp>infinite Number</samp>
    A number value that is either infinity.

  * ### <samp>Infinity</samp>
    Positive infinity.

  * ### <samp>-Infinity</samp>
    Negative infinity.

  * ### <samp>NaN</samp>
    Not-a-Number. Appears when a number value that is impossible for Lua to represent is returned.

  * ### <samp>Integer</samp>
    A number value that does not have a fractional part.  
    All integers must be finite by definition.

  * ### <samp>safe Integer</samp>
    An integer that is within the range of integers that Lua's number value can safely represent.  
    [-9007199254740991, 9007199254740991]

* ## <samp>String</samp>
  A list of characters that form text. Strings can also store raw data due to them not using any type of encoding.

* ## <samp>Table</samp>
  A general structure that can be manipulated to act like any object you need.  
  Their most basic use is to store values together.

  Map-like tables are represented as `{[KeyType]: ValueType}`.  
  Array-like tables are represented as `ValueType[]`.

* ## <samp>Function</samp>
  A chunk of code that can be run over and over again whenever needed.  
  Functions have very complex type definitions that are explained in [their own section](#function-functionname).

  Methods are functions that act on the object they are contained in. These use `:` instead of `.` for indexing.  
  Methods have very complex type definitions that are explained in [their own section](#method-methodname).

  All function type modifiers also apply to methods.

  * ### <samp>pure Function</samp>
    Pure functions follow two main rules:
    * **<u>The function will always return the same value if given the same arguments.</u>**  
      This means that if a function is given (1, 2) two different times, then both times must always return the same
      result.

      In the case of methods, Lua actually provides the object the method is being run on in an argument called `self`
      which also must follow this rule.  
      This means methods can only be pure if they are acting on immutable objects or an immutable field of an object.  
      If a method doesn't follow this rule, the object could be modified outside of the method before the method runs
      again, possibly causing the result to change.

    * **<u>The function must not modify anything outside of itself and must not rely on outside mutable data.</u>**  
      If a function modifies anything outside of itself then it is not guaranteed to be consistent, even if given the
      same arguments.  
      The only exceptions to this part of the rule are if the outside data being modified is only used by the function
      itself or if the outside data being modified does not matter to anything else. Despite these exceptions, the
      second part of this rule must also hold true.

      If the function relies on outside data that can change, then the function could return a different result, even if
      given the same arguments.  
      Note that this part of the rule explicitly states that it must not *rely* on the outside data. If the function
      uses outside data but the current state of it does not matter for the final result of its execution, then the rule
      has not been broken.

    TL;DR: The function must return the same thing if given the same arguments and it must not cause side-effects.

  * ### <samp>client Function</samp>
    A function that relies on information given by the client the code is currently running on.  
    This function is never guaranteed to do the same thing for every client.

  * ### <samp>host Function</samp>
    A function that relies on information given by the avatar host.  
    This function is never guaranteed to do anything useful on other clients.

* ## <samp>Vector#</samp>
  Vectors are structures that hold multiple numbers to represent things such as positions, angles, directions, and more.

  * ### <samp>unit Vector#</samp>
    A vector that has a length of 1.

  * ### <samp>finite Vector#</samp>
    A vector that has no [infinite](#infinite-number) or [undefined](#nan) values.

* ## <samp>Matrix#</samp>
  A large collection of numbers that represents transformations.

  * ### <samp>identity Matrix#</samp>
    A matrix that does nothing if applied to a valid [<samp>Vector</samp>](#vector).

  * ### <samp>finite Matrix#</samp>
    A matrix that has no [infinite](#infinite-number) or [undefined](#nan) values.

* ## <samp>Self</samp>
  Used as a return type in some [<samp>methods</samp>](#method) to define that the method returns the exact object it is
  a member of.

  This can be used to allow method chaining `which:looks():like():this()`.

&nbsp;
## Modifiers That Apply to All Types
* ### <samp>readonly</samp>
  This value cannot be modified in any way.

* ### <samp>uneditable</samp>
  Only applies to field types, the field may not be edited in any way.

* ### <samp>serializable</samp>
  Requires the value to be able to be converted to valid JSON.  
  This usually includes [<samp>nil</samp>](#nil), [<samp>booleans</samp>](#boolean),
  [<samp>finite numbers</samp>](#finite-number), [<samp>strings</samp>](#string), and [<samp>tables</samp>](#table)
  containing only serializable values.  
  Config functions also allow [<samp>Vectors</samp>](#vector) and [<samp>Matrices</samp>](#matrix).

&nbsp;
# Member Definitions
> ## `FIELD` <samp>fieldName</samp>
> ```ruby
> FieldType
> ```
> > <samp><table><thead><tr>
> > <th>Properties</th>
> > </tr></thead><tbody><tr>
> > <td>Property&nbsp;1:&nbsp;Value&nbsp;1<br>Property&nbsp;2:&nbsp;Value&nbsp;2</td>
> > </tr></tbody></table></samp>
>
> Field description here.

Field definitions are used to explain all of the details of a field (or global variable if the field is in the
<samp>Globals</samp> section.)

&nbsp;
> ## `ENUM` <samp>enumName</samp>
> ```ruby
> {
>   NAME1: Type,        NAME2: Type,        NAME3: Type,
>   NAME4: Type,        NAME5: Type,        NAME6: Type
> }
> ```
>
> Enum description here.

Enums are tables that hold name references for common values.  
They are always readonly, even if the type does not reflect it.

&nbsp;
> ## `FUNCTION` <samp>functionName</samp>
> ```ruby
> FunctionType(requiredArg: ArgType, optionalArg?: ArgType, ...: ArgType): ReturnType, ReturnType
> ```
> > <samp><table><thead><tr>
> > <th>ARGUMENTS</th>
> > <th>requiredArg</th>
> > <th>optionalArg</th>
> > <th>...</th>
> > </tr></thead><tbody><tr>
> > <th>Properties</th>
> > <td>Property&nbsp;1:&nbsp;Value&nbsp;1<br>Property&nbsp;2:&nbsp;Value&nbsp;2</td>
> > <td>Property&nbsp;1:&nbsp;Value&nbsp;1<br>Property&nbsp;2:&nbsp;Value&nbsp;2</td>
> > <td>Property&nbsp;1:&nbsp;Value&nbsp;1<br>Property&nbsp;2:&nbsp;Value&nbsp;2</td>
> > </tr><tr>
> > <th>Description</th>
> > <td>Argument description here.</td>
> > <td>Argument description here.</td>
> > <td>Argument description here.</td>
> > </tr></tbody></table></samp>
>
> Function description here.

Function definitions are used to explain what a function does and how it's used.

&nbsp;
> ## `METHOD` <samp>methodName</samp>
> ```ruby
> MethodType(requiredArg: ArgType, optionalArg?: ArgType, ...: ArgType): ReturnType, ReturnType
> ```
> > <samp><table><thead><tr>
> > <th>ARGUMENTS</th>
> > <th>requiredArg</th>
> > <th>optionalArg</th>
> > <th>...</th>
> > </tr></thead><tbody><tr>
> > <th>Properties</th>
> > <td>Property&nbsp;1:&nbsp;Value&nbsp;1<br>Property&nbsp;2:&nbsp;Value&nbsp;2</td>
> > <td>Property&nbsp;1:&nbsp;Value&nbsp;1<br>Property&nbsp;2:&nbsp;Value&nbsp;2</td>
> > <td>Property&nbsp;1:&nbsp;Value&nbsp;1<br>Property&nbsp;2:&nbsp;Value&nbsp;2</td>
> > </tr><tr>
> > <th>Description</th>
> > <td>Argument description here.</td>
> > <td>Argument description here.</td>
> > <td>Argument description here.</td>
> > </tr></tbody></table></samp>
>
> Method description here.

Method definitions are used to explain what an object method does and how it's used.
