# Interpolation
* Per-vertex attributes passed on are "interpolated" using the other values on the primitive
* In other words: A weighted average of the three vertices on a triangle is passed on
* Fragment Shader picks up the interpolated value and uses that.
* The value is effectively an estimate of what the value should be at that position, had we defined it yourself.
* happens during the rasterization stage.

* classic example: Using position co-ordinates as RGB values
* Top of triangle is green, because in (x,y,z) the y is high.
* Convert to RGB, then G (green) is high
* Midway between red and green areas, colours blend, but we didnt feine that vertex position!
* The value was interpolated.
![Screenshot 2023-12-23 at 10 19 55 am](https://github.com/Shane-oo/OpenGL-Course/assets/68227178/8d261cbb-e36d-4529-9023-8a39e0ad6d03)

* Interpolation is used for quickly and accurately estimating values without defining them
* Can be used for interpolating Texture Co-ordinates when mapping textures
* Can be used for interpolating Normal Vectors when handling Lighting
* Especially useful in Phong Shading to create the illusion of smooth surfaces

# Indexed Draws
* Define vertices to draw a cube
* Cube will consist of 12 Triangles (two for each face)
* 12x3 vertices per triangle = 36 vertices
* But a cube only has 8 vertices
* Some will be defined multiple times, very messy
* Instead, why not define the 8 vertices of the cube..
* Number them 0 to 7 
* and refer to them by their number!

* Just bind them to an Element Array Buffer in the VAO
> * glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, IBO);
* Sometimes they're called an "Element" instead of an "Index". They mean the same thing

* Can still be a bit of a pain...
* Solution: 3D Modelling software
* Load in models 

# Projections
* Used to convert from "View Space" to "Clip Space"
* Can be used to give the scene a '3D' look
* Alternatively can be used to create a 2D style for projects that require it
* Need to understand coordinate systems

## Projections: Coordinate Systems
* Local Space: Raw position of each vertex drawn relative to origin. Multiply by Model Matrix to get...
* World Space: Position of vertex in the world itself, if camera is assumed to be positioned at the origin. Multiply by View Matrix to get...
* View space: Position of vertex in the world, relative to the camera position and orientation. Multiply by Projection Matrix to get...
* Clip Space: Position of vertex in the world, relative to the camera position and orientation, as viewed in the area not to be "clipped" from the final output
* Screen Space: After clipping takes place, the final image is created and placed on the coordinate system of the window itself

## Projections
* To create Clip Space we define an area (frustum) of what is not to be clipped with a Projection Matrix.
* Two commonly used types of Projection: 
> * Orthographic (most common in 2D Applications)
> * Perspective (most common in 3D Applications)

### Projections: Orthographic 
* The frustum for orthographic projections is cuboid.
* Everything between the Far Plane and Near Plane is kept. Rest is discarded
* Parallel nature of Orthographic means 3D Depth is not visible
* Move object closer/further and it won't change size on screen

![Screenshot 2023-12-23 at 10 46 13 am](https://github.com/Shane-oo/OpenGL-Course/assets/68227178/2da7045e-466b-4e93-bcc5-b17b782be915)

### Projections: Perspective
* The frustum for perspective projections is a "truncated pyramid"
* Each pixel on Near plane diverges at an angle to reach matching point on Far Plane
* Gives the illusion of depth

![Screenshot 2023-12-23 at 10 51 22 am](https://github.com/Shane-oo/OpenGL-Course/assets/68227178/50a72eb2-b2e2-491a-b23e-f03e811674b0)

### Projections with GLM and OpenGL
* glm::mat4 proj = glm::perspective(fov,aspect,near,far);
* fov = field of view, the angle of the frustum
* aspect = aspect ratio of the viewport (usually its width/height)
* near = distance of the near plane
* far = distance of the far plane
* Bind the given matrix to a uniform in the shader.
* gl_Position = projection * view * model * vec4(pos, 1.0);

# Summary
* Interpolation calculates weighted values between vertices during rasterization
* Indexed Draws let us define vertices once then reference them to draw them
* Projection Matrices convert View Space into Clip Space
* Orthographic Projections are used for 2D applications and down allow depth perception
* Perspective Projections are for 3D Applications and create the illusion of depth
* GLM has the glm::perspective function to create perspective matrices



