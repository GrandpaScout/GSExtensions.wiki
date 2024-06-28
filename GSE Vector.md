[figura/vectors.vec2]: https://wiki.figuramc.org/globals/Vectors#vec2
[figura/vectors.vec3]: https://wiki.figuramc.org/globals/Vectors#vec3
[figura/vectors.vec4]: https://wiki.figuramc.org/globals/Vectors#vec4
[types/nil]: ./Doc%20Reference.md#nil
[types/false]: ./Doc%20Reference.md#false

> [!IMPORTANT]  
> This extension requires [**<samp>GSECommon</samp>**](./GSE%20Common.md) to function!

# <samp>Globals</samp>

## `FUNCTION` <samp>vec2</samp>
```ruby
pure function(x?: Number, y?: Number): Vector2
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>x</th>
> <th>y</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td>Default: 0</td>
> <td>Default: 0</td>
> </tr><tr>
> <th>Description</th>
> <td>The first element of the vector.</td>
> <td>The second element of the vector.</td>
> </tr></tbody></table></samp>

Alias of [<samp>vectors.vec2()</samp>][figura/vectors.vec2].

&nbsp;
## `FUNCTION` <samp>vec3</samp>
```ruby
pure function(x?: Number, y?: Number, z?: Number): Vector3
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>x</th>
> <th>y</th>
> <th>z</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td>Default: 0</td>
> <td>Default: 0</td>
> <td>Default: 0</td>
> </tr><tr>
> <th>Description</th>
> <td>The first element of the vector.</td>
> <td>The second element of the vector.</td>
> <td>The third element of the vector.</td>
> </tr></tbody></table></samp>

Alias of [<samp>vectors.vec3()</samp>][figura/vectors.vec3].

&nbsp;
## `FUNCTION` <samp>vec4</samp>
```ruby
pure function(x?: Number, y?: Number, z?: Number, w?: Number): Vector4
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>x</th>
> <th>y</th>
> <th>z</th>
> <th>w</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td>Default: 0</td>
> <td>Default: 0</td>
> <td>Default: 0</td>
> <td>Default: 0</td>
> </tr><tr>
> <th>Description</th>
> <td>The first element of the vector.</td>
> <td>The second element of the vector.</td>
> <td>The third element of the vector.</td>
> <td>The fourth element of the vector.</td>
> </tr></tbody></table></samp>

Alias of [<samp>vectors.vec4()</samp>][figura/vectors.vec4].

&nbsp;
## `ENUM` <samp>VEC</samp>
```ruby
{
  ZERO: Vector3,         ONE: Vector3,          FORWARD: Vector3,
  RIGHT: Vector3,        UP: Vector3,           NORTH: Vector3,
  SOUTH: Vector3,        WEST: Vector3,         EAST: Vector3,
  DOWN: Vector3
}
```

Contains a few common vectors.

&nbsp;
# <samp>VectorsAPI</samp>

## `FUNCTION` <samp>intersectAABB</samp>
```ruby
pure function(bb1min: Vector3, bb1max: Vector3, bb2min: Vector3, bb2max: Vector3): Vector3?
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>bb1min</th>
> <th>bb1max</th>
> <th>bb2min</th>
> <th>bb2max</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The min corner of the first box.</td>
> <td>The max corner of the first box.</td>
> <td>The min corner of the second box.</td>
> <td>The max corner of the second box.</td>
> </tr></tbody></table></samp>

Checks if two axis-aligned bounding boxes defined by the given corners intersect.

If the two boxes intersect, a vector is returned that will push the second box out of the first box with the least
amount of movement possible. This push vector prefers pushing positive over negative and in YXZ order.

Returns [<samp>nil</samp>][types/nil] if no intersection was found.

&nbsp;
## `FUNCTION` <samp>intersectRayAABB</samp>
```ruby
pure function(origin: Vector3, dir: Vector3, bbmin: Vector3, bbmax: Vector3): Vector3?, Number?
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>origin</th>
> <th>dir</th>
> <th>bbmin</th>
> <th>bbmax</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The origin of the ray.</td>
> <td>The direction of the ray.</td>
> <td>The min corner of the box.</td>
> <td>The max corner of the box.</td>
> </tr></tbody></table></samp>

Checks if a ray intersects with an axis-aligned bounding box.

Returns the hit position and the distance from the origin to the hit position if an intersection is found.

&nbsp;
## `FUNCTION` <samp>intersectRayPlane</samp>
```ruby
pure function(origin: Vector3, dir: Vector3, plane_origin: Vector3, plane_normal: Vector3, backface?: Boolean): Vector3?, Number?
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>origin</th>
> <th>dir</th>
> <th>plane_origin</th>
> <th>plane_normal</th>
> <th>backface</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> <td></td>
> <td></td>
> <td>Default: false</td>
> </tr><tr>
> <th>Description</th>
> <td>The origin of the ray.</td>
> <td>The direction of the ray.</td>
> <td>The origin of the plane.</td>
> <td>The direction of the front face of the plane.</td>
> <td>Whether the ray can collide with the back face of the plane.</td>
> </tr></tbody></table></samp>

Checks if a ray intersects with a plane.  
If <samp>backface</samp> is set, the back face of the plane can be hit by the ray as well.

Returns the hit position and the distance from the origin to the hit position if an intersection is found.

&nbsp;
## `FUNCTION` <samp>order</samp>
```ruby
function(tomin: Vector2, tomax: Vector2)
function(tomin: Vector3, tomax: Vector3)
function(tomin: Vector4, tomax: Vector4)
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>tomin</th>
> <th>tomax</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The vector that will take the smallest values.</td>
> <td>The vector that will take the largest values.</td>
> </tr></tbody></table></samp>

Orders two vectors by giving the first one the smallest of the values in each index and the second one the largest.

&nbsp;
## `FUNCTION` <samp>ordered</samp>
```ruby
pure function(vec1: Vector2, vec2: Vector2): Vector2, Vector2
pure function(vec1: Vector3, vec2: Vector3): Vector3, Vector3
pure function(vec1: Vector4, vec2: Vector4): Vector4, Vector4
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>vec1</th>
> <th>vec2</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The first vector.</td>
> <td>The second vector.</td>
> </tr></tbody></table></samp>

Creates two ordered vectors by giving the smallest values to the first new vector and the largest values to the other
new vector.

&nbsp;
## `FUNCTION` <samp>inAABB</samp>
```ruby
pure function(point: Vector3, bbmin: Vector3, bbmax: Vector3): Boolean
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>point</th>
> <th>bbmin</th>
> <th>bbmax</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The point to check.</td>
> <td>The min corner of the box.</td>
> <td>The max corner of the box.</td>
> </tr></tbody></table></samp>

Checks if a point is in an axis-aligned bounding box.

&nbsp;
## `FUNCTION` <samp>random2</samp>
```ruby
function(min?: Number, max?: Number): Vector2
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>min</th>
> <th>max</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The minimum random value.</td>
> <td>The maximum random value.</td>
> </tr></tbody></table></samp>

Generates a 2-value vector from random values.

If <samp>max</samp> is not defined, random numbers are chosen between 0 and <samp>min</samp>.  
If neither are defined, random numbers are chosen between 0 and 1.

&nbsp;
## `FUNCTION` <samp>random3</samp>
```ruby
function(min?: Number, max?: Number): Vector3
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>min</th>
> <th>max</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The minimum random value.</td>
> <td>The maximum random value.</td>
> </tr></tbody></table></samp>

Generates a 3-value vector from random values.

If <samp>max</samp> is not defined, random numbers are chosen between 0 and <samp>min</samp>.  
If neither are defined, random numbers are chosen between 0 and 1.

&nbsp;
## `FUNCTION` <samp>random4</samp>
```ruby
function(min?: Number, max?: Number): Vector4
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>min</th>
> <th>max</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The minimum random value.</td>
> <td>The maximum random value.</td>
> </tr></tbody></table></samp>

Generates a 4-value vector from random values.

If <samp>max</samp> is not defined, random numbers are chosen between 0 and <samp>min</samp>.  
If neither are defined, random numbers are chosen between 0 and 1.

&nbsp;
# <samp>Vector2</samp>

## `METHOD` <samp>negate</samp>
```ruby
method(): Self
```

Inverts the value of this vector.

&nbsp;
## `METHOD` <samp>mod</samp>
```ruby
method(vec: Vector2): Self
method(x?: Number, y?: Number): Self
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>vec</th>
> <th>x</th>
> <th>y</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The vector to modulo by.</td>
> <td>The value to modulo the x value by.</td>
> <td>The value to modulo the y value by.</td>
> </tr></tbody></table></samp>

Performs modulo on the values of this vector.

If the second form is used, a [<samp>nil</samp>][types/nil] value means the value does not have modulo performed on it.

&nbsp;
## `METHOD` <samp>normalizeAngle</samp>
```ruby
method(unsigned?: Boolean): Self
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>unsigned</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td>Default: false</td>
> </tr><tr>
> <th>Description</th>
> <td>Whether unsigned degrees should be used.</td>
> </tr></tbody></table></samp>

Normalizes the values of this vector to the [-180, 180) range.  
If <samp>unsigned</samp> is set, the range is [0, 360) instead.

&nbsp;
## `METHOD` <samp>normalizedAngle</samp>
```ruby
method(unsigned?: Boolean): Vector2
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>unsigned</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td>Default: false</td>
> </tr><tr>
> <th>Description</th>
> <td>Whether unsigned degrees should be used.</td>
> </tr></tbody></table></samp>

Creates a copy of this vector with the values normalized to the [-180, 180) range.  
If <samp>unsigned</samp> is set, the range is [0, 360) instead.

&nbsp;
## `METHOD` <samp>randomize</samp>
```ruby
method(min?: Number, max?: Number): Self
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>min</th>
> <th>max</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The minimum random value.</td>
> <td>The maximum random value.</td>
> </tr></tbody></table></samp>

Randomizes the values of this vector to numbers between <samp>min</samp> and <samp>max</samp>.

If <samp>max</samp> is not defined, random numbers are chosen between 0 and <samp>min</samp>.  
If neither are defined, random numbers are chosen between 0 and 1.

&nbsp;
## `METHOD` <samp>max</samp>
```ruby
method(): Number
```

Returns the biggest number in the vector.

&nbsp;
## `METHOD` <samp>min</samp>
```ruby
method(): Number
```

Returns the smallest number in the vector.

&nbsp;
## `METHOD` <samp>clamp</samp>
```ruby
method(min?: Number, max?: Number): Self
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>min</th>
> <th>max</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td>Default: -inf</td>
> <td>Default: inf</td>
> </tr><tr>
> <th>Description</th>
> <td>The minimum value.</td>
> <td>The maximum value.</td>
> </tr></tbody></table></samp>

Clamps the values of this vector between the given min and max.

&nbsp;
# <samp>Vector3</samp>

## `METHOD` <samp>negate</samp>
```ruby
method(): Self
```

Inverts the value of this vector.

&nbsp;
## `METHOD` <samp>mod</samp>
```ruby
method(vec: Vector3): Self
method(x?: Number, y?: Number, z?: Number): Self
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>vec</th>
> <th>x</th>
> <th>y</th>
> <th>z</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The vector to modulo by.</td>
> <td>The value to modulo the x value by.</td>
> <td>The value to modulo the y value by.</td>
> <td>The value to modulo the z value by.</td>
> </tr></tbody></table></samp>

Performs modulo on the values of this vector.

If the second form is used, a [<samp>nil</samp>][types/nil] value means the value does not have modulo performed on it.

&nbsp;
## `METHOD` <samp>normalizeAngle</samp>
```ruby
method(unsigned?: Boolean): Self
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>unsigned</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td>Default: false</td>
> </tr><tr>
> <th>Description</th>
> <td>Whether unsigned degrees should be used.</td>
> </tr></tbody></table></samp>

Normalizes the values of this vector to the [-180, 180) range.  
If <samp>unsigned</samp> is set, the range is [0, 360) instead.

&nbsp;
## `METHOD` <samp>normalizedAngle</samp>
```ruby
method(unsigned?: Boolean): Vector3
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>unsigned</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td>Default: false</td>
> </tr><tr>
> <th>Description</th>
> <td>Whether unsigned degrees should be used.</td>
> </tr></tbody></table></samp>

Creates a copy of this vector with the values normalized to the [-180, 180) range.  
If <samp>unsigned</samp> is set, the range is [0, 360) instead.

&nbsp;
## `METHOD` <samp>randomize</samp>
```ruby
method(min?: Number, max?: Number): Self
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>min</th>
> <th>max</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The minimum random value.</td>
> <td>The maximum random value.</td>
> </tr></tbody></table></samp>

Randomizes the values of this vector to numbers between <samp>min</samp> and <samp>max</samp>.

If <samp>max</samp> is not defined, random numbers are chosen between 0 and <samp>min</samp>.  
If neither are defined, random numbers are chosen between 0 and 1.

&nbsp;
## `METHOD` <samp>max</samp>
```ruby
method(): Number
```

Returns the biggest number in the vector.

&nbsp;
## `METHOD` <samp>min</samp>
```ruby
method(): Number
```

Returns the smallest number in the vector.

&nbsp;
## `METHOD` <samp>clamp</samp>
```ruby
method(min?: Number, max?: Number): Self
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>min</th>
> <th>max</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td>Default: -inf</td>
> <td>Default: inf</td>
> </tr><tr>
> <th>Description</th>
> <td>The minimum value.</td>
> <td>The maximum value.</td>
> </tr></tbody></table></samp>

Clamps the values of this vector between the given min and max.

&nbsp;
# <samp>Vector4</samp>

## `METHOD` <samp>negate</samp>
```ruby
method(): Self
```

Inverts the value of this vector.

&nbsp;
## `METHOD` <samp>mod</samp>
```ruby
method(vec: Vector4): Self
method(x?: Number, y?: Number, z?: Number, w?: Number): Self
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>vec</th>
> <th>x</th>
> <th>y</th>
> <th>z</th>
> <th>w</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The vector to modulo by.</td>
> <td>The value to modulo the x value by.</td>
> <td>The value to modulo the y value by.</td>
> <td>The value to modulo the z value by.</td>
> <td>The value to modulo the w value by.</td>
> </tr></tbody></table></samp>

Performs modulo on the values of this vector.

If the second form is used, a [<samp>nil</samp>][types/nil] value means the value does not have modulo performed on it.

&nbsp;
## `METHOD` <samp>normalizeAngle</samp>
```ruby
method(unsigned?: Boolean): Self
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>unsigned</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td>Default: false</td>
> </tr><tr>
> <th>Description</th>
> <td>Whether unsigned degrees should be used.</td>
> </tr></tbody></table></samp>

Normalizes the values of this vector to the [-180, 180) range.  
If <samp>unsigned</samp> is set, the range is [0, 360) instead.

&nbsp;
## `METHOD` <samp>normalizedAngle</samp>
```ruby
method(unsigned?: Boolean): Vector4
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>unsigned</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td>Default: false</td>
> </tr><tr>
> <th>Description</th>
> <td>Whether unsigned degrees should be used.</td>
> </tr></tbody></table></samp>

Creates a copy of this vector with the values normalized to the [-180, 180) range.  
If <samp>unsigned</samp> is set, the range is [0, 360) instead.

&nbsp;
## `METHOD` <samp>randomize</samp>
```ruby
method(min?: Number, max?: Number): Self
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>min</th>
> <th>max</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The minimum random value.</td>
> <td>The maximum random value.</td>
> </tr></tbody></table></samp>

Randomizes the values of this vector to numbers between <samp>min</samp> and <samp>max</samp>.

If <samp>max</samp> is not defined, random numbers are chosen between 0 and <samp>min</samp>.  
If neither are defined, random numbers are chosen between 0 and 1.

&nbsp;
## `METHOD` <samp>max</samp>
```ruby
method(): Number
```

Returns the biggest number in the vector.

&nbsp;
## `METHOD` <samp>min</samp>
```ruby
method(): Number
```

Returns the smallest number in the vector.

&nbsp;
## `METHOD` <samp>clamp</samp>
```ruby
method(min?: Number, max?: Number): Self
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>min</th>
> <th>max</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td>Default: -inf</td>
> <td>Default: inf</td>
> </tr><tr>
> <th>Description</th>
> <td>The minimum value.</td>
> <td>The maximum value.</td>
> </tr></tbody></table></samp>

Clamps the values of this vector between the given min and max.
