<div align="center">

# ✦ Soulweaver ✦

### Final Fantasy XIV ⇄ Blender, live.

Send characters, mounts, the camera and whole maps to Blender in one click,<br>
then pose and animate them live, in GPose and outside it.<br>
**Soulweaver Studio** is its Blender add-on.

<br>

<img src="images/soulweaver-in-blender.webp" alt="A character sent from Final Fantasy XIV, posed and lit in Blender with Soulweaver" width="900">

<br>

![Version](https://img.shields.io/badge/version-0.5.43.0-8a5cf6?style=for-the-badge)
![Blender](https://img.shields.io/badge/Blender-5.2%2B-e87d0d?style=for-the-badge&logo=blender&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-3fb950?style=for-the-badge)

[![Support me on Ko-fi](https://img.shields.io/badge/Support_me_on_Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/mekuumaki)
[![Join the Discord](https://img.shields.io/badge/Join_Meku_Studios-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/98DqcKE)

<br>

[About](#-about-soulweaver) · [Install](#-install) · [Features](#-features) · [Phases](#-phases) · [Phase 5 to-do](#-phase-5-to-do) · [Support](#-support-the-project)

</div>

> [!NOTE]
> Soulweaver is still in development and not finished yet: expect rough edges, and report anything odd in the Discord.

---

## ✦ About Soulweaver

**Soulweaver is the successor to MekTools.**

It is a tool made strictly by one person: it is a project by **Meku Maki** and only Meku Maki. With it I'm pushing
**16+ years of Blender experience** to its edge, building a tool for animators and modders alike.

Soulweaver's goal is to create the advanced tools that no one else wanted to make, so I made them myself. It is meant
to be efficient, and to bring professional animator tools and industry-standard workflows to every FFXIV creative,
with an experience that stays user friendly and intuitive.

---

## ✦ Install

> About two minutes.

1. In game, open Dalamud settings › **Experimental** › **Custom Plugin Repositories** and add:
   ```
   https://raw.githubusercontent.com/MekuMaki/Soulweaver/main/repo.json
   ```
   Tick the box, then **Save**.
2. In the plugin installer, install **Soulweaver**.
3. Type `/soulweaver` in game. The first time you send something, Soulweaver finds Blender (5.2 or newer) and offers
   to install **Soulweaver Studio** in it. Say yes, and that's all.

Updates come through Dalamud like any other plugin. Soulweaver Studio updates itself in Blender when you send.

---

## ✦ Features

### 📤 Send to Blender
- **One click**: right-click a character in game, or use the GPose button.
- **Everything you can see**: players, NPCs, monsters, minions, mounts (rider and mount linked together), weapons, and
  background NPCs the game won't let you target.
- **Entity Select**: click things in the game world to add them to the list, with see-through boxes and a wireframe
  overlay showing what you've picked.
- **One list** with a progress bar per item, several hidden imports running at once, and Cancel at any time.
- **Reuses earlier sends** of the same outfit, in and out of GPose, so a repeat send is instant.
- **Blender set up for you**: Soulweaver finds Blender, installs Soulweaver Studio, restarts it to load, and keeps it up
  to date. If a send fails, it tells you why in chat.
- **Live activity graph** while sending, with details on hover.

### 🎨 Soulweaver's own exporter and materials
- Reads the game's model files directly: skeleton, shape keys, hidden parts and racial reshape. No Meddle or TexTools
  needed.
- **Penumbra mods** come through exactly as the game shows them.
- Every material is **baked on the GPU to PBR textures** (original size, up to 2K or up to 4K) and built into clean,
  labelled Principled BSDF node trees that look the same in EEVEE and Cycles.
- **Skin, eyes, hair and makeup** use the game's own colour maths: a skin colour group, eyes with two colours, Au Ra
  limbal rings, vibrant eyes that glow, hair colour and shine, and face paint baked into the face.
- **Gear that looks right**: Dawntrail and legacy metals, a metal shine slider, fine fabric tiles drawn live, and skin
  showing under see-through stockings.
- **Clean meshes**: doubled cloth faces the right way, skin is welded at the neck, UV seams are rejoined, and characters
  keep their in-game height.

### 🔗 The live link
- **GPose ⇄ Blender posing**, with Brio and Ktisis.
- **Game / Layer / Blender control** per character: watch the game, add your own animation layer on top of the live
  animation, or drive the character from Blender.
- **Record** everything linked onto Blender's timeline: named takes, camera takes, and saving to the asset library.
- **World objects and furniture** move live in game as you move them in Blender, and go back when you let go.
- **Linked bones** per bone group (face, nose, body and more). Customize+ scales are respected.

### 🎥 Camera link
- Mirror the game camera in Blender, or drive the game camera from Blender.
- Focal length, tilt, and **depth of field that drives the game's own DoF**.
- Markers cut between shots, and Lock Camera to View is one toggle. Works outside GPose too.

### 🌍 Environment
- **Send Full Instance**: the map around you within a range you choose (100 m is a good start), sent in waves,
  thousands of objects at once, with terrain and the map's moving props recorded.
- The game's **sun and lights** in Blender, with a map lights slider and lamps that shine through their fixtures.
- A **sky map** from high above, a character-level **POV HDR**, or a **Sky 360** at the end of a send.
- **Compositor fog** with presets and cloudy fog.
- **Weather, time of day and pause** controls from the Environment tab.

### 🦴 Rigs
- **Rig templates**, with **Mekrig** for every race built in.
- **Pick your default rig template** in the preferences, and every character arrives in Blender already rigged and
  ready to animate.
- An opt-in **Mekrig V12 upgrade** for characters rigged with MekTools.
- **IK / FK switches** for every limb, snapping, and Bake IK / FK buttons.
- Hair controls, skirts that follow the legs, eye trackers per race, and control shapes that fit every race.
- **Weapons follow the bone the game attached them to**, each with its own armature, a sheathed bow following its
  quiver, all of it followed and recorded live.

### 💃 Animation library
- Browse the game's emotes and **capture any animation by playing it on you**: modded ones too, with faces, racial
  offsets and loops kept.
- Captured animations go into the **Soulweaver Library** as assets, tagged with race and gender.
- **No retargeting**: animations recorded from the game go straight onto the animation rig you chose, ready to edit.
- **Drop an animation onto a character**, or apply it by bone group.
- An accuracy check compares captures against the live game.

### 📚 Soulweaver Library and history
- Every send becomes a **library asset** with its name, tags, outfit and type (Player, NPC, Monster, Minion, Mount).
- **Import history** in Studio, and an info file beside every sent `.blend`.

### ✨ VFX (early, in Phase 5)
- Soulweaver reads the game's `.avfx` effect files itself.
- Furniture and prop VFX come along with a send: meshes, sprite particles, additive glows and scrolling textures,
  animated on Blender's timeline.
- The **VFX recorder** captures the game's own VFX sprites and plays them back in Blender.

### 🧰 Studio extras
- A sidebar with Environment, Recording, Library and Help tabs.
- Optional extra tools: **Quick Shot**, **Quick Mark** and an **FPS switcher**.

---

## ✦ Phases

Soulweaver is built in phases. Each phase is finished and tested before the next one starts.

| Phase | Name | What it covers |
| :---: | --- | --- |
| **1** | Send to Blender | Testing and confirming the idea: a character in Blender in one click. |
| **2** | The live link | GPose ⇄ Blender posing (Brio and Ktisis), Game / Layer / Blender control, Record, every character type, mounts, the camera link with depth of field, Multiselect and parallel sends. |
| **3** | The exporter | Soulweaver's own exporter, baked PBR textures, the new shader setup, and the game's environment, sun and lights in Blender. |
| **4** | Rigs and animation | Rig templates, weapons that follow your character, and the animation library (capture any animation, modded ones too). |
| **5** | Extras | The big extras, each a project of its own: see the [Phase 5 to-do](#-phase-5-to-do) below. |

---

## ✦ Phase 5 to-do

Phase 5 is split into separate projects, since each one needs a lot of work on its own. Click one to see its steps.

<details open>
<summary><b>✨ VFX</b> &nbsp;·&nbsp; 🔨 In progress</summary>

- [x] Read the game's `.avfx` effect files with Soulweaver's own reader
- [x] Capture the VFX of sent furniture and props
- [x] Model particles with animated textures (stage 1: the waterfall)
- [x] Sprite particles: quads, billboards, additive glows, UV scroll and rotation
- [x] Record the game's own VFX sprites and play them back in Blender
- [ ] Character, weapon and emote VFX that follow their bones
- [ ] World VFX outside furniture and props
- [ ] Lines, decals, lasers and light particles
- [ ] Effectors such as wind and gravity

</details>

<details>
<summary><b>👤 MCDF characters</b> &nbsp;·&nbsp; ⏳ Planned</summary>

- [ ] Work out the real `.mcdf` file layout
- [ ] Export MCDF-loaded characters from GPose
- [ ] Load an MCDF character into the live game outside GPose (on your PC only)
- [ ] Link and pose MCDF characters live like any other character

</details>

<details>
<summary><b>📦 Mod files without TexTools</b> &nbsp;·&nbsp; ⏳ Planned</summary>

- [ ] Open `.pmp`, `.ttmp2`, `.mcdf`, `.pap` and `.pose` files directly in Soulweaver Studio
- [ ] A browser that shows what's inside (models, textures, materials, animations and their game paths)
- [ ] Import chosen files or the whole character
- [ ] Export edited work as a ready-to-install `.pmp`, with game paths filled in
- [ ] Export as `.ttmp2`

</details>

<details>
<summary><b>🧑‍🎤 VRM export (VTuber / VRChat)</b> &nbsp;·&nbsp; ⏳ Planned</summary>

- [ ] One button that sets up textures for VRM
- [ ] Generate the 52 ARKit face shape keys on any FFXIV character
- [ ] Write the `.vrm` with Blender running in the background
- [ ] Author and licensing info asked at export time

</details>

<details>
<summary><b>🖌️ NPR shaders</b> &nbsp;·&nbsp; ⏳ Planned</summary>

- [ ] List what the baked PBR look can't match against GPose
- [ ] Hair sheen
- [ ] Eye and iris highlights
- [ ] Skin tone ramps
- [ ] Optional NPR node groups (Blender 5.3+)

</details>

<details>
<summary><b>🎞️ Render animation to image sequences</b> &nbsp;·&nbsp; ⏳ Planned</summary>

- [ ] Choose an output folder in Blender
- [ ] The game steps through a Blender-driven animation frame by frame
- [ ] Save a screenshot of each frame, ready for an image sequencer

</details>

<details>
<summary><b>⚙️ In-game render settings</b> &nbsp;·&nbsp; ⏳ Planned</summary>

- [ ] Hide other players and NPCs from Blender
- [ ] VFX toggles
- [ ] The game's other render options, set from Blender for renders

</details>

<details>
<summary><b>🎯 The GPose gizmo</b> &nbsp;·&nbsp; ⏳ Planned</summary>

- [ ] A move / rotate / scale gizmo in GPose
- [ ] Spawn items, with preview pictures

</details>

<details>
<summary><b>🕺 Motion capture retargeting</b> &nbsp;·&nbsp; ⏳ Planned</summary>

- [ ] Retargeting that works between different motion capture systems
- [ ] New systems added on request: ask in the Discord

</details>

---

## ✦ Support the project

Soulweaver is made by one person in their own time. If it helps your work, support keeps it going:

<div align="center">

[![Support me on Ko-fi](https://img.shields.io/badge/☕_Support_me_on_Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/mekuumaki)
&nbsp;
[![Join the Discord](https://img.shields.io/badge/💬_Join_Meku_Studios_on_Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/98DqcKE)

**[ko-fi.com/mekuumaki](https://ko-fi.com/mekuumaki)** · **[discord.gg/98DqcKE](https://discord.gg/98DqcKE)**

Help, bug reports and sneak peeks all happen in the Discord.

</div>

---

## ✦ Licence

Soulweaver and Soulweaver Studio: MIT (see `LICENSE`). Build on it freely.

Soulweaver is a fan project, not affiliated with Square Enix. Everything it does is on your PC only: nothing is sent
to the game's servers.

<div align="center">
<sub>Made with ♥ by <b>Meku Maki</b></sub>
</div>
