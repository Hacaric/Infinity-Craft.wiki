
#### Some of content may be in in-development version in private repository (marked `indev`)


# Game structure
## `class Game`
`class Game` contains almost all game data and is responsible for managing it and (almost) all other classes
One instance is created before game starts and `render()` is called on each frame.
Game uses two primary systems:
- **ticking** (separate thread) - processing user input, updating gui (changing hover textures, but not rendering it), updating world
- **flag** checking (separate thread) - processing action requests from other components (primarily from GUI) - (this is ancient method to avoid direct interaction of GUI with the `class Game`, will be probably removed in the future)
- **rendering** (called from main loop) - rendering gui, game, etc.
### Ticking
Ticking is ran in a separate thread, to improve latency (idk if it affects latency), and to be able to run at different frequency from render (so FPS and TPS can be different), and because why not.
`TODO: make gui ticking independent from world ticking`
#### `Game.startTicking()`
Thread that's started by function `Game.startTicking` calls `Game.tick()` few times per second, defined it `Game.TPS` (`TPS`=ticks per second)
#### `Game.tick()`
Loads user input from pygame, updates GUI, ticks the world, updated player

### Flag checking
_Please, don't make me remember this_
Way of interacting with `Game` in indirect way - by calling `Game.setFlag(*args, **kwargs)`, flag is added and processed on next iteration of the `Game.flagChecking()` thread.
#### `Game.checkFlags()`
*Warning: this is a mess*
Is called from `Game.flagChecking()` thread `self.FlagChecksPerSec` times per second
Checks if `Game.flags` list contains valid flag, if yes, acts accordingly
##### `class Flag`
*Warning: this is a mess*
Individual flag types has their required data, this is just a container for facilitating that
Contains flag data:
- `Flag.type` - `str`, flag type
- `Flag.args` - `list[any]`, contains further data
- `Flag.kwargs` - `dict[str, any]`, contains further data
##### Avaible flags:
1. `"newWorld"` - create new world and prepare `Game` for in-game
Required kwargs:
- `name` - world filename
- `gamemode` - default gamemode (can be changed later)
- `seed` - world's generation random number generator seed, same seeds should create the same world (at least block generation): TODO, make sure it does
2. `loadWorld` - open file selection, load world from file and prepare `Game` for in-game
Required kwargs: none
3. `connectServer` - *SERVER NOT WORKING YET*, TODO
4. `connectServerFullIP` - *SERVER NOT WORKING YET*, TODO
5. `connectWorld` - deprecated, TODO:delete it
6. `changeSettings` - change settings
Set setting with name [kwarg key] to value [kwarg value], convert type if necessary
Avaible settings:
- `FPS`:`int` frames per second
- `TPS`:`int` - ticks per second

### Rendering
Function `Game.render()` is called every frame from the main loop.<br/>
**Q: Why isn't it in thread like ticking?**<br/>
**A: `pygame` doesn't like screen updated from thread, might be possible, but it's easier to implement this way.**<br/>
#### `Game.render()`
Renders GUI, game and everything you see




# Menu structure
### `class Menu`
**The building block of this menu structure is an instance of class Menu which stores information like:**
- Name
- Background
- GUI elements (called `gui_input`)
- What happens GUI elements when activated (called `gui_actions`)
- What happens when Escape key is pressed - default: open parent menu (called `esc_action`)

They are used by calling `render()` and `tick()` functions when the menu is active.
They also support:
- Passing background by reference (when creating instance pass `background_by_reference=True`)
- Changing background (`changeBackground()`)
- Resizing (`resize()`) - only when background is not passed by reference

### `class MenuCollection`, `class Trees`, `class TreeNode`
Menus are assembled into instance of `MenuCollection`, which stores menus in `Trees` for easier access.
`Trees` structure stores all `Menu`s in `TreeNode`s, so it can arrange it in formation where every `TreeNode` knows his parent and childs and they form tree-like structure. There can be multiple trees in `Trees` object. 

Image for ilustration:

<img width="720" height="765" alt="image" src="https://github.com/user-attachments/assets/23a97efc-d79c-42c8-bb90-7f118c7c3fd4" />

### `TreeNode`
- `value` - Reference to Menu
- `parent` - Index of parent in `nodes` of `class Trees`
- `childs` - List of childs - indexes of childs in `nodes` of `class Trees`
- `add_child(child:int)` - Adds index of child in `nodes` of `class Trees` to `childs`
- `remove_child(child:int)` - Removes child from `childs`. Raises error if not found
### `Trees`
- `nodes` - list of `TreeNode`s
- `names` - names of `menu`s
- `is_empty` - True if `nodes` is empty

- `add(value:Menu, parent:(str|int))` - `value` is the value of new `TreeNode` and `parent` is either `str` - name of parent menu or `int` - index of parent `TreeNode` in `nodes`
- `read()` - Debug function, returns `[[self.nodes[j].value for j in i.children] for i in self.nodes]` (lists child menus for all nodes)
- `find(name:str)` - Finds menu with name in menu tree and returns its index. Raises error if not found.
- `get(index:int|str)` - Finds menu with name (if `index` is str) or index (if `index` is int) in menu tree and returns it. Raises error if not found.
- `remove(name:int|str) - Finds menu with name (if `index` is str) or index (if `index` is int) in menu tree and deletes it. Raises error if not found.
- `get_parent(name:str|int)` - Finds menu with name (if `index` is str) or index (if `index` is int) and returns index of parent TreeNode or `None` if TreeNode has no parent.


## Server Protocol

**Note:** This protocol is for my custom server using the `socket` library.

1. The client sends a TCP connection request to the server containing:
   - **Nickname**
   - **its UDP port (ip remains same)**
   - **Authentication code (auth)**

2. The server verifies that the username is not already connected. *(In the future, it may also check if the player is the owner of nickname.)*

3. The server creates a `ClientCommunicator` object with the following attributes:
   - **IP Address**
   - **Nickname**
   - **TCP port**
   - **UDP port**
   - **Auth**  
   The server then waits for a UDP connection. *(At this stage, the `ClientCommunicator` object remains inactive until the UDP connection is established.)*

4. The client sends a UDP connection request to the server containing:
   - **Nickname**

5. The server verifies that the nickname and port are correct, then the `ClientCommunicator` becomes active and starts receiving TCP messages. UDP messages are handled centrally and forwarded to the appropriate `ClientCommunicator` based on the message’s UDP address.

## Multiplayer Game Cycle

### **TCP Communication:**
- The client requests world data when needed.
  - → The server responds with data relevant to the player’s current position.
- The server sends block updates.
- Occasionally, the server sends entity positions via TCP to ensure reliable delivery.
- The server transmits entity properties, including:
  - Player’s held item
  - Newly spawned entities
  - Removed entities

### **UDP Communication:**
- The client sends player input.
- The server sends player movement updates.
- The server sends entity movement updates.


*Grammar refined by llm.*
