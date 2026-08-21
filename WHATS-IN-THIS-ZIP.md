# What is in this zip - and what is deliberately not

**The Block - Unity port** · `finalproject.zip` · ~4 MB, ~500 files

This archive is the **source** of the Unity project: every line of code I wrote, the Editor
toolchain, the project configuration, the offline scripts and the documentation. It is small on
purpose - the complete Unity project is **3.5 GB** (2.5 GB zipped), which no Moodle upload accepts,
and everything that makes up that size is either third-party art or output that my own code
regenerates.

## In the zip

| Path | What it is |
| --- | --- |
| `Assets/Scripts/` | All runtime C# - gameplay, vehicles, missions, police, HUD, audio. 163 files |
| `Assets/Editor/` | The build toolchain - the **The Block →** menu that builds the world, the crowd, the traffic and the NavMesh from the config. 54 files |
| `ProjectSettings/`, `Packages/` | Unity 6000.5.8f1 configuration and the package manifest |
| `tools/` | Offline scripts - config export from the web build, asset conversion, performance sweeps, the kanban board generator |
| `docs/` | The architecture page (four diagrams), the kanban screenshots, the install guides |
| `README.md` | How to run it, controls, the campaign, the repo layout |
| `PORT-STATUS.md` | The development ledger - every unit, decision, measurement and gotcha, kept throughout |
| `CLAUDE.md` | The rules the project was built under |

## Not in the zip, and where it lives

- **Third-party art and sound - ~3 GB.** `Assets/Models`, `Assets/Textures`, `Assets/Animation`,
  `Assets/Audio`, `Assets/UI`, `Assets/npc_casual_set_00`: city districts and vehicles from
  Sketchfab, characters and animations from Mixamo, a pedestrian pack from the Unity Asset Store,
  fonts. None of it is mine to claim as source.
- **The generated world.** `Assets/Scenes`, `Assets/Prefabs`, `Assets/Materials`, `Assets/Meshes`,
  `Assets/Navigation`, `Assets/Traffic`, `Assets/Resources`, `Assets/Settings`: the scene, the
  prefabs, the materials, the NavMesh and the traffic graph are **produced by the Editor scripts
  above** from the exported config - they are outputs, not inputs.
- **Unity's own folders.** `Library/` (18 GB of import cache), `Builds/`, `Logs/`.

So this zip does **not** open as a playable Unity project on its own. For that, use one of these:

| You want | Where |
| --- | --- |
| The full project, art included, with history | **GitHub (private, you are invited):** <https://github.com/RoeeSivan/theblock-unity> - clone with Git LFS installed, then follow *Running it* in `README.md` |
| To play it without Unity | **Google Drive:** <https://drive.google.com/drive/folders/186tblV6VY5XPdYJDbw1Z-ARdQ-WxO-Du> - macOS and Windows builds, with an install guide beside each |
| The first half of the project - the three.js build this one is a port of | <https://github.com/RoeeSivan/Finalproject> |
| The architecture diagrams, online | <https://theblock-unity.vercel.app/> |
| The kanban board | <https://trello.com/b/MWyCbhhx> |

One honest caveat about the GitHub repo: a handful of large third-party downloads (the city district
models, the Asset Store pedestrian pack, two raw Mixamo files) are outside the free Git LFS quota and
are not committed. `README.md` → *Running it* lists the four menu items that rebuild everything they
feed. The Drive builds have all of it baked in.
