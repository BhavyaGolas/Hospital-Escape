# HOSPITAL ESCAPE - Milestone 1 (Foundation + first wing)

First-person survival horror in Godot 4 (GDScript). **This is Milestone 1 of a larger game, not the finished game.**
See `DEVELOPMENT_STATUS.md` for exactly what exists and what has NOT been tested.

## Install / run
1. Install **Godot 4.3 or newer (standard build, not .NET)** from https://godotengine.org/download
2. Unzip this project. Open Godot -> **Import** -> select `project.godot`.
3. The first open takes a minute: Godot imports the textures in `assets/textures/` (this is required, the game uses them).
4. Press **F5** (Play). The main scene is the main menu.
5. If you get a script error, copy the exact text from the **Output / Debugger** panel and send it to me - I could not run Godot while writing this, so a few first-launch fixes are likely.

## What you can do in this build
Wake in a patient room -> find the backpack -> read the clues -> go to the General Ward -> find the Old Key -> open Storage 1 -> take the Screwdriver. The east stairwell door is sealed (Milestone 2).
Avoid the Nurse: she hears footsteps (sprinting is very loud), doors, and the ward nurse-call button.

Regenerate textures (optional): `python3 tools/generate_textures.py assets/textures` (needs numpy + pillow).
Saves are stored at `user://hospital_escape_save.json` (Godot: Project > Open User Data Folder).
