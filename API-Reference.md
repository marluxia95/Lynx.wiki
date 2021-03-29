# Table of Contents

- [Game](#game)
  * [Reference](#reference)
- [Mesh](#mesh)
  * [Types](#types)
  * [Reference](#reference-1)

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

