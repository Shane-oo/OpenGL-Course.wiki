# Vector Overview
* A quantity with magnitude and direction
* In other words: How far something is and in what direction
* Can be used for lots of things, normally to represent a direction, or somethings position (e.g. how far and in what direction something is, relative to a certain point)

## Vector Operations
* Addition: [1,2,3] + [2,4,6] = [3,6,9]
* Subtraction: [1,2,3] - [2,4,6] = [-1,-2,-3]
* Multiplication by Scalar: [1,2,3] * 2 = [2,4,6]

### Dot Product
* Also called "Scalar Product" because it returns a scalar value as opposed to a vector
* can be done in two ways:
> * [a,b,c] . [d,e,f] = (a * d) + (b * e) + (c * f)
> * [1,2,3] . [4,5,6] = (1 * 4) + (2 * 5) + (3 * 6) = 4 + 10 + 18 = 32

> * v1 . v2 = |v1| * |v2| * cos(θ)
> * |v1| is the "magnitude" or "length" of v1
> * θ is the angle between v1 and v2

### Magnitude
* Vectors form right-angle triangles
* So we can calculate magnitude with a variation of the Pythagorean Theorem
* In 3D, its just: |v| = sqrt( v(x)^2 + v(y)^2 + v(z)^2)
* v = [1, 2, 2]
> * |v| = sqrt (1^2 + 2^2 + 2^2)
> * |v| = sqrt ( 1 + 4 + 4) = sqrt(9) = 3

### Dot Product continued
* This allows for some interesting scenarios
* v1 . v2 = |v1| * |v2| * cos(θ) 
* If we know v1 . v2 from alternative method
* And we calculate the two magnitudes
* (v1 . v2) / (|v1| * |v2|)) = cos(θ)
* cos^-1((v1 . v2) / (|v1| * |v2|)) = θ
* More on this when we get to lighting!

### Dot Product Visualised
* Scalar Projection
* Dot product with assumption that 'b' is a unit vector
* Unit vector is a vector with magnitude  = 1
* if a and b are at right angles then projected length will be 0
* Makes sense because:
> * |a| * cos(90) = |a| * 0 = 0
* So we can check for angles relative to this

![Screenshot 2023-12-16 at 9 42 10 am](https://github.com/Shane-oo/OpenGL-Course/assets/68227178/00cfdd2d-c883-46cc-9240-16ed170a4231)

### Unit Vector
* Sometimes we only want to know a direction and how to advance in that direction
* A unit vector is a vector with magnitude of 1
* u = v / |v|
* if v = [1, 2, 2]
* |v| = sqrt(1^2 + 2^2 + 2^2) = 3
* u = [1,2,2] / 3 = [1/3, 2/3, 2/3]
* u has the same direction as v but is only one unit in magnitude

### Cross Product
* Creates a vector at right angles to two other vectors

![Screenshot 2023-12-16 at 9 51 27 am](https://github.com/Shane-oo/OpenGL-Course/assets/68227178/6799deff-fc17-44ce-b88e-5f90992f3a21)

![Screenshot 2023-12-16 at 9 51 04 am](https://github.com/Shane-oo/OpenGL-Course/assets/68227178/c7c664cf-3a31-4ab2-a0df-8490837f41a1)

 
# Matrix Overview
* Group of values in an i * j grid
* Example is a 2x3 matrix = 

``` 
| 1, 2, 3 |
| 4, 5, 6 | 
```
* i = rows and j = columns
* can be used for all sorts of things across graphics, game development and scientific fields
* We will use them to handle model transforms (translation, rotation, scaling), projections and views

## Addition and subtraction
* Scalar: Just add/subtract value from each element, much like vectors
* Matrix: Add the values on a per-element basis. Each one matches to its own position in the other matrix
* This means the dimensions of the two matrices must match!
```
| 1 3 |   | 0 0 | = | (1 + 0) (3 + 0) |   | 1 3 |
| 1 0 | + | 7 5 | = | (1 + 7) (0 + 5) | = | 8 5 |
| 1 2 |   | 2 1 | = | (1 + 2) (2 + 1) |   | 3 3 |
```

## Multiplication
* Scalar: Just multiply value with each element much like vectors
* Matrix:...

### Matrix Multiplication
* ORDER MATTERS
* Columns on left-hand matrix MUST equal the number of Rows on the right-hand matrix

![Screenshot 2023-12-16 at 10 07 39 am](https://github.com/Shane-oo/OpenGL-Course/assets/68227178/2ff692b4-f9c8-4012-8939-fc528ca0d0a5)

### Vectors
* How do Matrices work with Vectors
* Vectors are just matrices with a single column
# Multiply a vector by a matrix will create a modified version of that vector
```
| 1 0 2 0 |   | 2 |   | ( 1*2 + 0*5 + 2*1 + 0*8) |    |  4  |
| 0 3 0 4 |   | 5 |   | ( 0*2 + 3*5 + 0*1 + 4*8  |    | 47  |
| 0 0 5 0 | . | 1 | = | ( 0*2 + 0*5 + 5*1 + 0*8  | =  |  5  |
| 6 0 0 7 |   | 8 |   | ( 6*2 + 0*5 + 0*1 + 7*8  |    | 68  |
```

# Matrix Tansforms
* Matrices can be used with vectors to apply transforms to them (translation, rotation, scaling...)
* Most basic is Identity Matrix
```
| 1 0 0 0 |  | x |   | x |
| 0 1 0 0 |  | y |   | y |
| 0 0 1 0 |  | z | = | z |
| 0 0 0 1 |  | 1 |   | 1 |
```
* Simply returns the given vector
* Act as a "Starting point" for applying the other transforms

## Translation
* Translation "moves" the vector
* Use it for changing the position of something
```
| 1 0 0 X |  | x |   | x + X |
| 0 1 0 Y |  | y |   | y + Y |
| 0 0 1 Z |  | z | = | z + Z |
| 0 0 0 1 |  | 1 |   |   1   |
```

## Scaling
* Scaling "resizes" a vector
* Can be used to increase a distance by a factor or more commonly to make an object larger

```
| SX 0 0 0 |  | x |   | SX * x |
| 0 SY 0 0 |  | y |   | SY * y |
| 0 0 SZ 0 |  | z | = | SZ * z |
| 0 0 0  1 |  | 1 |   |    1   |
```
## Rotation
* Rotation rotates a vector
* Should be thought of as rotating around its origin...
* So to choose a point of rotation, translate the vector so the point to rotate around is at the origin
* Three different matrices for handling rotation!

![Screenshot 2023-12-16 at 10 31 13 am](https://github.com/Shane-oo/OpenGL-Course/assets/68227178/1a836229-22ec-43f2-94c9-eff142f67743)

## Combining
* TO combine transform, just multiply them than apply to the vector
translate by 1, 2, 3 and then scale by 2
```
| 1 0 0 1 |    | 2 0 0 0 |   | 2 0 0 1 | | x |   | 2x + 1 |
| 0 1 0 2 |    | 0 2 0 0 |   | 0 2 0 2 | | y |   | 2y + 2 |
| 0 0 1 3 | .  | 0 0 2 0 | = | 0 0 2 3 | | z | = | 2z + 3 |
| 0 0 0 1 |    | 0 0 0 1 |   | 0 0 0 1 | | 1 |   |   1   |
```
* Remember: ORDER MATTERS!
* Transforms happen in reverse order: The scale is applied first and then the translation
* If you swapped them around, the translation would be applied then the scale would be applied
* So the scale would also the transform!

# GLM
* GLM is a free library for hanlding common mathematival operations used with OpenGL
* Most importantly: Vectors and Matrices
* Uses vec4 (vector with 4 values) and mat4 (4x4 matrix)
* Simple code:
> * glm::mat4 trans;
> * trans = glm::translate(trans, glm::vec3(1.0f, 2.0f, 3.0f));

# Uniform variables
* Type of variable in shader.
* Uniforms are values global to the shader that arent associated with a particular vertex
```
in vec3 pos;
uniform mat4 model;
void main(){
    gl_Position = model * vec4(pos, 1.0);
}
```

* Each uniform has a location ID in the shader
* Need to find the location so we can bind a value to it
> * int location = glGetUniformLocation(shaderID, "uniformVarName");
* Now we can bind a value to that location
> * glUniform1f(location, 3.5f);
* Make sure you have set the appropriate shader program to be in use!

* Different variable types:
> * glUniform1f - Single floating value
> * glUniform1i - Single integer value
> * glUnifrom4f - vec4 of floating values
> * glUnifrom4fv - vec4 of floating values, value specified by pointer
> * glUnifromMatrix4fv - mat4 of floating values, value specified by pointer
> * etc...

# Summary
* Vectors are directions and positions in space
* Matrices are 2-dimensional arrays of data used for calculating transforms and various other functions
* Vectors are a type of matrix and can have these functions applied to them
* The order of transform operations matters!!
* Last matrix operation applied happens first
* GLM is used to handle matrix calculations
* Uniform variables pass global data to the shaders
* Need to obtain a uniforms location then bind data to it  