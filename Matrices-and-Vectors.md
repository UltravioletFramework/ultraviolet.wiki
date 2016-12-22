This page describes the Ultraviolet Framework's representation of matrices and vectors and their related mathematical operations.

## Matrices

Matrices are represented by the Ultraviolet Framework's `Matrix` structure.  A `Matrix` contains 16 single-precision floating point values arranged in a 4x4 grid. They are most commonly used by Ultraviolet to represent sequences of linear transformations.

Ultraviolet documentation refers to matrices in **column-major order**. This means that its elements are laid out in memory such that the values in each column are contiguous. For example, the translation matrix

<a href="https://www.codecogs.com/eqnedit.php?latex=M_{uv}&space;=&space;\begin{bmatrix}&space;1&space;&&space;0&space;&&space;0&space;&&space;t_x&space;\\&space;0&space;&&space;1&space;&&space;0&space;&&space;t_y&space;\\&space;0&space;&&space;0&space;&&space;1&space;&&space;t_z&space;\\&space;0&space;&&space;0&space;&&space;0&space;&&space;1&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?M_{uv}&space;=&space;\begin{bmatrix}&space;1&space;&&space;0&space;&&space;0&space;&&space;t_x&space;\\&space;0&space;&&space;1&space;&&space;0&space;&&space;t_y&space;\\&space;0&space;&&space;0&space;&&space;1&space;&&space;t_z&space;\\&space;0&space;&&space;0&space;&&space;0&space;&&space;1&space;\end{bmatrix}" title="M_{uv} = \begin{bmatrix} 1 & 0 & 0 & t_x \\ 0 & 1 & 0 & t_y \\ 0 & 0 & 1 & t_z \\ 0 & 0 & 0 & 1 \end{bmatrix}" /></a>

is laid out in memory as follows:

```csharp
1 0 0 0 0 1 0 0 0 0 1 0 tx ty tz 1
```

**This is different from DirectX and XNA**, which use **row-major order**, where values in each row are contiguous in memory. In these APIs, an equivalent matrix would be represented thus:

<a href="https://www.codecogs.com/eqnedit.php?latex=M_{dx}&space;=&space;\begin{bmatrix}&space;1&space;&&space;0&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;1&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;0&space;&&space;1&space;&&space;0&space;\\&space;t_x&space;&&space;t_y&space;&&space;t_z&space;&&space;1&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?M_{dx}&space;=&space;\begin{bmatrix}&space;1&space;&&space;0&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;1&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;0&space;&&space;1&space;&&space;0&space;\\&space;t_x&space;&&space;t_y&space;&&space;t_z&space;&&space;1&space;\end{bmatrix}" title="M_{dx} = \begin{bmatrix} 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ t_x & t_y & t_z & 1 \end{bmatrix}" /></a>

In all cases, matrix elements are specified by a coordinate pair in the style <a href="https://www.codecogs.com/eqnedit.php?latex=(row,&space;column)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?(row,&space;column)" title="(row, column)" /></a> such that <a href="https://www.codecogs.com/eqnedit.php?latex=M_{1,4}&space;=&space;t_x" target="_blank"><img src="https://latex.codecogs.com/gif.latex?M_{1,4}&space;=&space;t_x" title="M_{1,4} = t_x" /></a> for the Ultraviolet matrix and <a href="https://www.codecogs.com/eqnedit.php?latex=M_{1,4}&space;=&space;0" target="_blank"><img src="https://latex.codecogs.com/gif.latex?M_{1,4}&space;=&space;0" title="M_{1,4} = 0" /></a> for the DirectX matrix. In code, these elements are exposed by the properties named `M11`, `M12`, `M13`, etc.

## Vectors 

The Ultraviolet Framework provides structures which represent 2-, 3-, and 4-vectors, those being the `Vector2`, `Vector3`, and `Vector4` structures, respectively.

Vectors are treated as column vectors in the Ultraviolet documentation, which means that they are represented as n x 1 matrices. For example, the vector <a href="https://www.codecogs.com/eqnedit.php?latex=(x,y,z,w)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?(x,y,z,w)" title="(x,y,z,w)" /></a> is represented as the matrix

<a href="https://www.codecogs.com/eqnedit.php?latex=V&space;=&space;\begin{bmatrix}&space;x&space;\\&space;y&space;\\&space;z&space;\\&space;w&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?V&space;=&space;\begin{bmatrix}&space;x&space;\\&space;y&space;\\&space;z&space;\\&space;w&space;\end{bmatrix}" title="V = \begin{bmatrix} x \\ y \\ z \\ w \end{bmatrix}" /></a>

This implies that, when multiplying vectors with matrices, the vector must be the operand on the right-hand side of the multiplication:

<a href="https://www.codecogs.com/eqnedit.php?latex=MV&space;=&space;\begin{bmatrix}&space;1&space;&&space;0&space;&&space;0&space;&&space;t_x&space;\\&space;0&space;&&space;1&space;&&space;0&space;&&space;t_y&space;\\&space;0&space;&&space;0&space;&&space;1&space;&&space;t_z&space;\\&space;0&space;&&space;0&space;&&space;0&space;&&space;1&space;\end{bmatrix}&space;\begin{bmatrix}&space;x&space;\\&space;y&space;\\&space;z&space;\\&space;w&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?MV&space;=&space;\begin{bmatrix}&space;1&space;&&space;0&space;&&space;0&space;&&space;t_x&space;\\&space;0&space;&&space;1&space;&&space;0&space;&&space;t_y&space;\\&space;0&space;&&space;0&space;&&space;1&space;&&space;t_z&space;\\&space;0&space;&&space;0&space;&&space;0&space;&&space;1&space;\end{bmatrix}&space;\begin{bmatrix}&space;x&space;\\&space;y&space;\\&space;z&space;\\&space;w&space;\end{bmatrix}" title="MV = \begin{bmatrix} 1 & 0 & 0 & t_x \\ 0 & 1 & 0 & t_y \\ 0 & 0 & 1 & t_z \\ 0 & 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} x \\ y \\ z \\ w \end{bmatrix}" /></a>

**This behavior differs from XNA and DirectX**, where vectors are **row vectors**. In these APIs, vectors are represented as 1 x n matrices, and therefore the vector must be the operand on the left-hand side of a vector-matrix multiplication:

<a href="https://www.codecogs.com/eqnedit.php?latex=VM&space;=&space;\begin{bmatrix}&space;x&space;&&space;y&space;&&space;z&space;&&space;w&space;\end{bmatrix}&space;\begin{bmatrix}&space;1&space;&&space;0&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;1&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;0&space;&&space;1&space;&&space;0&space;\\&space;t_x&space;&&space;t_y&space;&&space;t_z&space;&&space;1&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?VM&space;=&space;\begin{bmatrix}&space;x&space;&&space;y&space;&&space;z&space;&&space;w&space;\end{bmatrix}&space;\begin{bmatrix}&space;1&space;&&space;0&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;1&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;0&space;&&space;1&space;&&space;0&space;\\&space;t_x&space;&&space;t_y&space;&&space;t_z&space;&&space;1&space;\end{bmatrix}" title="VM = \begin{bmatrix} x & y & z & w \end{bmatrix} \begin{bmatrix} 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ t_x & t_y & t_z & 1 \end{bmatrix}" /></a>
