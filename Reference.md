# Game
`Game(unsigned int width, unsigned int height)`
Creates a game instance and a window.

## Game::Run()
`void Run()`
Starts the game's main loop.

## Game::CreateScene()
`int Game::CreateScene(const char* name)`
Creates a game scene, returns the created scene's ID.

## Game::BindScene()
`int BindScene(Scene* scene)`
Binds a created scene instance to the game, returns the scene's ID.

## Game::SetActiveScene()
`bool SetActiveScene(int id)`
Sets the game's active scene. Returns `true` if it the scene was set successfully.

## Game::SetDebugMode()
`void SetDebugMode(bool mode)`
Enables or disables the debug mode.

## Game::GetActiveScene()
`Scene* GetActiveScene()`
Returns a pointer to the active scene.

## Game::OnInit()
`void OnInit()`
Function that runs at the first tick.

## Game::OnUpdate()
`void OnUpdate()`
Function that runs at every tick.

## Game::OnRender()
`void OnRender()`
Function that runs when the render function is called.

## Game::OnLast()
`void OnLast()`
Function that runs at the last tick.


