# Table of Contents

- [Game](#game)
  * [Reference](#reference)
- [Mesh](#mesh)
  * [Types](#types)
  * [Reference](#reference-1)
- [Mesh3D](#mesh3d)
  * [Reference](#reference-2)
- [Model](#model)
  * [Reference](#reference-3)
- [Shader](#shader)
  * [Reference](#reference-4)
- [Sprite](#sprite)
  * [Reference](#reference-5)
- [Camera](#camera)
  * [Reference](#reference-6)

## Game

### Reference

`Game(unsigned int width, unsigned int height)`\
Creates a game instance and a window.

`void Run()`\
Starts the game's main loop.

`int CreateScene(const char* name)`\
Creates a game scene, returns the created scene's ID.

`int BindScene(Scene* scene)`\
Binds a created scene instance to the game, returns the scene's ID.

`bool SetActiveScene(int id)`\
Sets the game's active scene. Returns `true` if it the scene was set successfully.

`void SetDebugMode(bool mode)`\
Enables or disables the debug mode.

`Scene* GetActiveScene()`\
Returns a pointer to the active scene.

`void OnInit()`\
Function that runs at the first tick.

`void OnUpdate()`\
Function that runs at every tick.

`void OnRender()`\
Function that runs when the render function is called.

`void OnLast()`\
Function that runs at the last tick.

## Mesh

### Types

`MESH_2D_SPRITE`\
A 2D mesh with vertex and texture attributes.

`MESH_3D`\
A 3D mesh with only vertex attributes.

`MESH_3D_TEXTURED`\
A 3D mesh with vertex and texture attributes.

`MESH_3D_TEXTURED_NORMAL`\
A 3D mesh with vertex, texture and normal attributes.

### Reference

`Mesh(vector<Vertex>* m_vertices, vector<GLuint>* m_indices, MeshType type)`\
Creates a mesh object.

`void Render()`\
Renders the mesh.

## Mesh3D

### Reference

`Mesh3D(vector<Vertex>* vertices, vector<GLuint>* indices, Shader* shader, MeshType type)`\
Creates a Mesh3D object using vertex and index arrays.

`Mesh3D(Model model, Shader* shader, MeshType type)`\
Creates a Mesh3D object using a model struct.

`void Render(glm::mat4 projection, glm::mat4 view)`\
Renders the mesh using projection and view matrices.

`glm::vec3 scale`\
Mesh scale. Default : `glm::vec3(1.0f)`

`glm::vec3 pos`\
Mesh position. Default : `glm::vec3(0.0f)`

`glm::vec3 color`\
Mesh color. Default : `glm::vec3(1.0f)`

## Model

A model is just a struct that stores a vertex and index array. Can be imported from an .obj file.

### Reference

`Model loadModelFromFile(const char* path)`\
Loads a model from a .obj file.

**DISCLAIMER** Textures and normals aren't supported yet.

## Shader

### Reference

`Shader(const char* vertexPath, const char* fragmentPath)`\
Loads a shader from a vertex shader file and a fragment shader file.

`Shader(const char* shaderFile)`\
Loads a shader from a shader file. **Not supported yet**

`void destroy()`\
Destroys the shader. Always call this when the shader is no longer being used since there is no destructor.

`void setBool(const char* name, bool value)`\
Sets a boolean uniform.

`void setInt(const char* name, int value)`\
Sets an integer uniform.

`void setFloat(const char* name, float value)`\
Sets a float uniform.

`void setVec3(const char* name, float value1, float value2, float value3)`\
Sets a vec3 uniform using 3 floats.

`void setVec3(const char* name, const glm::vec3 &value)`\
Sets a vec3 uniform using GLM.

`void setVec4(const char* name, float value1, float value2, float value3, float value4)`\
Sets a vec4 uniform using 4 floats.

`void setMat4(const char* name, const glm::mat4 &value)`\
Sets a 4D matrix uniform using GLM.

## Sprite

### Reference

** Coming soon **

## Camera

### Reference 

`Camera(int sizex, int sizey)`\
Creates a camera with its resolution

`void SetDirection(glm::vec3 direction)`\
Sets the direction of the camera.

`glm::mat4 GetView()`\
Returns the camera view.

`glm::mat4 GetProjection()`\
Returns the camera projection.

`glm::vec3 pos`\
Camera's position.

`glm::vec3 front`\
Camera's front vector.

`glm::vec3 up`\ 
Camera's up vector.

`float FOV`\
Camera's field of view. Default : 60.


