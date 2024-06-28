[figura/matrices.mat2]: https://wiki.figuramc.org/globals/Matrices#mat2
[figura/matrices.mat3]: https://wiki.figuramc.org/globals/Matrices#mat3
[figura/matrices.mat4]: https://wiki.figuramc.org/globals/Matrices#mat4

# <samp>Globals</samp>

## `FUNCTION` <samp>mat2</samp>
```ruby
pure function(): identity Matrix2
pure function(c1: Vector2, c2: Vector2): Matrix2
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>c1</th>
> <th>c2</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The first column of the matrix.</td>
> <td>The second column of the matrix.</td>
> </tr></tbody></table></samp>

Alias of [<samp>MatricesAPI.mat2()</samp>][figura/matrices.mat2].

&nbsp;
## `FUNCTION` <samp>mat3</samp>
```ruby
pure function(): identity Matrix3
pure function(c1: Vector3, c2: Vector3, c3: Vector3): Matrix3
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>c1</th>
> <th>c2</th>
> <th>c3</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The first column of the matrix.</td>
> <td>The second column of the matrix.</td>
> <td>The third column of the matrix.</td>
> </tr></tbody></table></samp>

Alias of [<samp>MatricesAPI.mat3()</samp>][figura/matrices.mat3].

&nbsp;
## `FUNCTION` <samp>mat4</samp>
```ruby
pure function(): identity Matrix4
pure function(c1: Vector4, c2: Vector4, c3: Vector4, c4: Vector4): Matrix4
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>c1</th>
> <th>c2</th>
> <th>c3</th>
> <th>c4</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The first column of the matrix.</td>
> <td>The second column of the matrix.</td>
> <td>The third column of the matrix.</td>
> <td>The fourth column of the matrix.</td>
> </tr></tbody></table></samp>

Alias of [<samp>MatricesAPI.mat4()</samp>][figura/matrices.mat4].

&nbsp;
## `FUNCTION` <samp>mat</samp>
```ruby
pure function(size: 2): identity Matrix2
pure function(size: 3): identity Matrix3
pure function(size: 4): identity Matrix4
pure function(c1: Vector2, c2: Vector2): Matrix2
pure function(c1: Vector3, c2: Vector3, c3: Vector3): Matrix3
pure function(c1: Vector4, c2: Vector4, c3: Vector4, c4: Vector4): Matrix4
pure function(v11: Number, v12: Number, v21: Number, v22: Number): Matrix2
pure function(v11: Number, v12: Number, v13: Number, v21: Number, v22: Number, v23: Number, v31: Number, v32: Number, v33: Number): Matrix3
pure function(v11: Number, v12: Number, v13: Number, v14: Number, v21: Number, v22: Number, v23: Number, v24: Number, v31: Number, v32: Number, v33: Number, v34: Number, v41: Number, v42: Number, v43: Number, v44: Number): Matrix4
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>size</th>
> <th>c1</th>
> <th>c2</th>
> <th>c3</th>
> <th>c4</th>
> <th>v11</th>
> <th>v12</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> <td></td>
> <td></td>
> <td></td>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The size of the matrix.</td>
> <td>The first column of the matrix.</td>
> <td>The second column of the matrix.</td>
> <td>The third column of the matrix.</td>
> <td>The fourth column of the matrix.</td>
> <td>The first value of the first column.</td>
> <td>The second value of the first column.</td>
> </tr></tbody><thead><tr>
> <th>ARGUMENTS</th>
> <th>v13</th>
> <th>v14</th>
> <th>v21</th>
> <th>v22</th>
> <th>v23</th>
> <th>v24</th>
> <th>v31</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> <td></td>
> <td></td>
> <td></td>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The third value of the first column.</td>
> <td>The fourth value of the first column.</td>
> <td>The first value of the second column.</td>
> <td>The second value of the second column.</td>
> <td>The third value of the second column.</td>
> <td>The fourth value of the second column.</td>
> <td>The first value of the third column.</td>
> </tr></tbody><thead><tr>
> <th>ARGUMENTS</th>
> <th>v32</th>
> <th>v33</th>
> <th>v34</th>
> <th>v41</th>
> <th>v42</th>
> <th>v43</th>
> <th>v44</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> <td></td>
> <td></td>
> <td></td>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The second value of the third column.</td>
> <td>The third value of the third column.</td>
> <td>The fourth value of the third column.</td>
> <td>The first value of the fourth column.</td>
> <td>The second value of the fourth column.</td>
> <td>The third value of the fourth column.</td>
> <td>The fourth value of the fourth column.</td>
> </tr></tbody></table></samp>

> [!NOTE]  
> When using the `vXX` arguments, even though the values are written in row-major order, they are converted into
> column-major order as expected by matrices.
> ```lua
> mat(
>   1, 2, 3,          ⎡ 1  4  7 ⎤
>   4, 5, 6,    =>    ⎢ 2  5  8 ⎥
>   7, 8, 9           ⎣ 3  6  9 ⎦
> )
> ```

Creates a matrix by converting vectors into columns, numbers into single values, or a single number to the size of the
matrix to create.
