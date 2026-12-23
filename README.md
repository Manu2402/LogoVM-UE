# LogoVM-UE

*A tiny virtual machine, living inside Unreal Engine, that turns LOGO code into turtle-drawn art.*

![Unreal Engine](https://img.shields.io/badge/Unreal%20Engine-5.6-313131?logo=unrealengine&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-Editor%20%2B%20Runtime-00599C?logo=cplusplus&logoColor=white)
![Type](https://img.shields.io/badge/Type-Editor%20Plugin-lightgrey)
![License](https://img.shields.io/badge/license-MIT-green)

![Example LOGO render](https://github.com/user-attachments/assets/382fd359-90d8-4ffc-bf55-9e8b00e84a71)<br/>
*Output generated from the [LOGO script](#usage) in the Usage section.*

## 🔎 overview/

LogoVM-UE is an Unreal Engine 5 (.6.x) plugin that implements a small virtual execution environment for the classic **LOGO programming language** — the language famous for teaching generations of programmers the basics of loops and geometry through "turtle graphics."

I built it to explore what it actually takes to write an interpreter from scratch, and to do it in an environment I don't usually associate with that kind of work: Unreal Engine, using its own console and asset pipeline as the delivery mechanism instead of a standalone app. Rather than a toy script running in a terminal, LOGO programs here can be typed straight into Unreal's in-editor/runtime console, dragged in as `.logo` files to generate textures, or triggered from Blueprints via a dedicated function library.

- **What it is:** an editor + runtime plugin that parses and executes LOGO scripts and renders their output as textures.
- **Why:** to build a real (if minimal) interpreter, and to get comfortable extending Unreal's own console/command system.
- **Target use:** developers who want simple procedural line-art/textures generated from readable, LOGO-style scripts, or anyone curious about interpreters built as UE plugins.
- **What I learned:** how to structure a simple interpreter (tokenizing, command dispatch, nested loop handling), and how to hook into and extend Unreal's console command system.
- **Status:** supported, but intentionally minimal — only the base LOGO commands are implemented. The architecture is built to make adding new commands straightforward.

## 🕹️ functional/

### Quick start

**Requirements**

- Unreal Engine 5.6.x (project or engine install)
- A project with a `Plugins` folder (create one if it doesn't exist)

**Setup**

1. Download this repository and unzip it — the archive includes both the plugin itself and an example project.
2. Copy or move the plugin folder into your project's or engine's `Plugins` directory (create the folder if it isn't there yet).
3. Rebuild your project.
4. Open the project and enable the **LogoVM** plugin under `Edit → Plugins`, then confirm it's recognized.

> ⚠️ **Warning:** don't copy, move, rename, or delete any asset inside the plugin's content, except for the `LogoTest` level and the `Example` texture — those are safe to touch.

No public build/demo is available — the example project included in the repo is the way to try it.

### Usage

**Run a LOGO file from the console (Editor + Runtime):**
```
LOGO path/to/file.logo
```

**Generate a texture from a file (Editor):**
Drag and drop a `.logo` file into the editor to generate a texture from it, with optional custom resampling.

**Run LOGO from Blueprints (Runtime):**
A Blueprint Function Library exposes nodes to execute LOGO programs — either single commands or a full script from a file path.

![Blueprint nodes that execute LOGO](https://github.com/user-attachments/assets/b71ce2dd-2e25-4833-acf9-8d3fdde68e22)<br/>
*The two Blueprint nodes: running LOGO from a content string and from a file path.*

<details>
<summary><b>Available commands</b></summary>

| Command | Meaning |
|---|---|
| `fd <steps>` | Forward |
| `bk <steps>` | Backward |
| `rt <angle>` | Right turn |
| `lt <angle>` | Left turn |
| `ct` | Center turtle |
| `cs` | Clear screen |
| `pu` | Pen up |
| `pd` | Pen down |
| `pc <color id>` | Pen color |
| `repeat <cycles> [ ... ]` | Repeat block |

</details>

**Available colors:**
`0` White · `1` Black · `2` Red · `3` Blue · `4` Green · `5` Yellow · `6` Cyan · `7` Magenta · `8` Orange

**Example**

This script draws the two squares shown at the top of the page:

```
cs
ct
pc 3
pd

repeat 4
[
  fd 10
  rt 90
]

pu
bk 5
lt 90
fd 5
rt 90
pd

pc 7

repeat 4
[
  fd 8
  rt 90
]
```

### Configuration

Two Data Assets expose editor-side configuration:
- **Canvas size** — the dimensions of the drawing surface the turtle works on.
- **Texture resolution** — lets you resample the final output at a higher quality than the canvas itself.

### Tech stack

- Unreal Engine 5.6.x, C++ (Editor + Runtime modules)
- Unreal's native console command system
- Unreal Data Assets for editor-side configuration
- Unreal's Blueprint Function Library system for runtime/BP access

## ⚙️ technical/

### Architecture

The plugin splits cleanly between an **Editor** module and a **Runtime** module. At its core sits a small interpreter loop: input LOGO text is tokenized into commands and arguments, dispatched against a command table, and executed against a "turtle" state (position, heading, pen up/down, current color). The turtle's movements are drawn onto an in-memory canvas, which is then converted into a UTexture2D — optionally resampled to a higher resolution than the canvas itself, via the "Texture resolution" Data Asset.

Three entry points feed the same interpreter core:
- The Unreal **console command** (`LOGO path/to/file.logo`), for both Editor and Runtime use.
- **Drag-and-drop** of `.logo` files in the Editor, which routes the file into the interpreter and immediately produces a texture asset.
- A **Blueprint Function Library**, exposing nodes to run either a single LOGO command string or a full script file at Runtime — the same execution path as the console, just callable from Blueprints.

### Key algorithms & data structures

- **Tokenizer/dispatcher:** each line is split into a command keyword and its arguments, then matched against a fixed table of supported commands (`fd`, `bk`, `rt`, `lt`, `pu`, `pd`, `pc`, `cs`, `ct`).
- **Turtle state:** a simple struct tracking position, heading angle, pen state (up/down), and current pen color — mutated in place as commands execute.
- **`repeat` handling:** bracketed blocks (`repeat n [ ... ]`) are parsed recursively, so a repeat block can, in principle, contain further nested commands — the main structural building block for anything beyond a flat command list.
- **Canvas → texture pipeline:** turtle strokes are rasterized onto an intermediate canvas buffer, then blitted into a UTexture2D, with optional resampling driven by the resolution Data Asset.

### Design decisions

**One interpreter behind three entry points**

- **Problem:** The trickiest call was how to expose the same interpreter to three very different call sites — the console, drag-and-drop file import, and Blueprints — without ending up with three divergent implementations.
- **Choice:** I settled on keeping a single interpreter/execution core and treating the console command, the asset-import path, and the Blueprint Function Library as thin adapters around it, rather than letting each one parse and execute LOGO independently.
- **Cost:** It meant more upfront work isolating the interpreter from any one entry point's assumptions (Editor-only APIs crept in more than once), but it kept command support and bug fixes in one place instead of three.

### Known limitations

The current command set covers only the "drawing" subset of LOGO — it isn't Turing-complete yet.

### What I'd change

The natural next steps, in order:

- Variables (`make "n 3`, `:n`) for getting/setting integers.
- `print` for integers and integer variables.
- Control flow: `if`, `ifelse` over integer comparisons.
- Procedures (`to func_name ... end`) and parameterized functions with return values.
- Arithmetic/comparison operators: `+ - * / mod = < <= > >=`, plus `;` for comments.
- Merging the individual drawn tiles into a single procedural mesh instead of separate textures.

## License & credits

Released under the [MIT License](LICENSE).
