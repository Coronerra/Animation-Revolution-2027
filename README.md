<p align="center">
  <img src="assets/banner.jpg" alt="Animation Revolution 2027 (AR27)" width="100%">
</p>

<h1 align="center">Animation Revolution 2027 (AR27)</h1>

<p align="center">
  <b>Turn a video into animation for your game.</b><br>
  Give AR27 a video, it tracks the people in it, you fix what you like by hand in the Studio,<br>
  and it saves a mod you can install.<br>
  Made by <a href="https://github.com/Coronerra">That Guy (Coronerra)</a>.
</p>

<p align="center">
  <a href="https://github.com/Coronerra/Animation-Revolution-2027/releases"><img alt="Download" src="https://img.shields.io/badge/Download-latest%20release-2ea44f"></a>
  <a href="https://github.com/Coronerra/Animation-Revolution-2027/releases/tag/0.1.0"><img alt="Version 0.1.0" src="https://img.shields.io/badge/version-0.1.0-blue"></a>
  <img alt="Windows 10 / 11, 64-bit" src="https://img.shields.io/badge/Windows-10%20%7C%2011%20(64--bit)-0078D6?logo=windows&logoColor=white">
  <img alt="NVIDIA and AMD graphics cards" src="https://img.shields.io/badge/GPU-NVIDIA%20%7C%20AMD-76b900">
  <a href="LICENSE"><img alt="License: Apache 2.0" src="https://img.shields.io/badge/License-Apache%202.0-lightgrey"></a>
</p>

<p align="center">
  <b>Games:</b> Skyrim Special Edition &nbsp;·&nbsp; Cyberpunk 2077 &nbsp;·&nbsp; Crimson Desert &nbsp;·&nbsp; Conan Exiles &nbsp;·&nbsp; The Witcher 3 Remastered
</p>

<p align="center">
  <img src="assets/features_nvidia_vs_amd.png" alt="AR27: what it does on NVIDIA and AMD graphics cards" width="100%">
</p>

> **Comments, concerns, requests & support:** Please direct all comments, concerns, requests, bug reports, and questions to the **SkyrimNet Discord** in the **Animation Revolution** section — I don't check anywhere else.

---

> **For adults only.** AR27 can be used for adult scenes. Only use videos of adults, and only videos you may use.

## What is AR27?

AR27 (Animation Revolution 2027) turns a video into animation for your game. You give it a video, AR27 tracks the people in it with AI body tracking, and the result is saved as a scene. In the Studio you watch the motion on your game's own characters and fix anything by hand. Then AR27 saves a mod you install like any other mod.

- **Track once, use it in every game.** A tracked video is saved as a scene that belongs to no game (an `.ar27scene` file in `AR27\My scenes`). Every game AR27 supports can open it, so one good tracking can become the same animation in Skyrim SE, Cyberpunk 2077, Crimson Desert, Conan Exiles and The Witcher 3 Remastered without tracking again. Games added later open your old scenes too.
- **The tracking gives you a good base. You finish it by eye.** Every body is different, so the Studio is where you make it fit yours.
- **No game files are bundled.** AR27 comes without any game: each game is its own download, so you only get the ones you play.

## Highlights

- **Video to animation.** Track one person, or several people in one video (two in Skyrim SE, up to four in Cyberpunk 2077 and Crimson Desert), with hands and fingers, and faces if you tick "Also track the faces".
- **Camera angles.** Put 2 to 5 videos of the same moment, filmed from different angles, together into one scene. This is in Skyrim SE, Cyberpunk 2077, Crimson Desert, Conan Exiles and The Witcher 3. Conan takes one person; the others one or two.
- **Automatic fixes.** Level body, foot lock, hands out of the head, smoothing and toe bend are applied for you.
- **Studio.** A 3D view of your game's own characters. Trim with *Start here*, *End here* and *All of it*; pose bones by hand with pose keys, time ranges and undo / redo; hold the first or last pose, breathe while held, and ease the end back into the start for a loop.
- **Edit animation.** Open an animation you already have, join animations before or after it, or start a new one by hand and pose it in the Studio.
- **Convert between games.** *Save as a scene for every game* turns an animation you made (or whose maker allows it) into a scene every game can open.
- **Transitions.** Make the move between two animations from a video, or, on NVIDIA cards, with the optional MotionBricks model.
- **Blender export.** Export animations as `.glb` for Blender.
- **Face Studio.** For every game: the whole face, each of the ten expressions, expressions for a while, a face made by hand, ready-made expressions, Screen Archer Menu presets, one face for every game, and tracking the face from its video.
- **Saved mod lists.** A mod saved from a Movement or MCO attacks list keeps its list beside it, so you can open it again, add more, or put several mods together.

## Supported games and plugins

| Game | What AR27 makes | Optional plugins |
|---|---|---|
| **Skyrim SE** | OStim scenes and packs (Pack builder), OAR mods, plain replacers, MCO attacks, Movement replacers, Blender export | Animation Injector, Beast Form (OStim Beast Form: werewolf, Vampire Lord), SexLab (SexLab P+ and the older SexLab with SL Animation Loader) |
| **Cyberpunk 2077** | Scene mods for one to four people, pose packs (Appearance Menu Mod, World Builder), walk / move replacers, animation replacers, Blender export | NightCityNet |
| **Crimson Desert** | Animation replacers for Kliff or Damiane, walk / run replacers with their starts and stops, Movement (Kliff and Damiane walk and run, every direction, in one mod), F.A.P.S scenes for one to four people, F.A.P.S joins (Starts where this ends, Ends where this starts), Transitions, Edit animation and joins, Blender export | none yet |
| **Conan Exiles** | Replace with the face, Dev Kit cooking, Edit animation, Movement, Emotes (up to 60 in one mod), Transitions | none yet |
| **The Witcher 3 Remastered** | Replace, Movement, Transitions, Edit animation, Photo Mode poses and expressions for one to five people, and the shared Photo Mode mod | none yet |

**New and not tried in the game yet:** the SexLab plugin, the NightCityNet plugin, and everything for Crimson Desert. For Conan Exiles, Replace with the face works in the game; Emotes, Movement, Transitions and the six newer face expressions have not been tried in the game yet. For The Witcher 3 Remastered, Photo Mode packs work in the game; Replace, Movement, Transitions and Edit animation have not been tried in the game yet. If you try them, please tell us how it went.

## Download and install

Get the files from the [**Releases**](https://github.com/Coronerra/Animation-Revolution-2027/releases) page. Download **1, the core**, and the game you play. Plugins are extra.

| File | What it is | Where it goes |
|---|---|---|
| `1_AR27_Core_0.1.0.zip` | The program and its installer. Everyone needs this. | Unzip to a short folder such as `D:\AR27` and double-click `install.bat` |
| `2_AR27_Skyrim_SE_0.1.0.zip` | Skyrim Special Edition | The `Skyrim SE` folder goes into `AR27\Games` |
| `3_AR27_Skyrim_SE_Plugin_Animation_Injector_0.1.0.zip` | Skyrim plugin: mods for Animation Injector | `AR27\Games\Skyrim SE\Plugins` |
| `4_AR27_Skyrim_SE_Plugin_Beast_Form_0.1.0.zip` | Skyrim plugin: scenes for OStim Beast Form | `AR27\Games\Skyrim SE\Plugins` |
| `5_AR27_Skyrim_SE_Plugin_SexLab_0.1.0.zip` | Skyrim plugin: scenes for SexLab | `AR27\Games\Skyrim SE\Plugins` |
| `6_AR27_Cyberpunk_2077_0.1.0.zip` | Cyberpunk 2077 | The `Cyberpunk 2077` folder goes into `AR27\Games` |
| `7_AR27_Cyberpunk_2077_Plugin_NightCityNet_0.1.0.zip` | Cyberpunk plugin: scenes for NightCityNet | `AR27\Games\Cyberpunk 2077\Plugins` |
| `8_AR27_Crimson_Desert_0.1.0.zip` | Crimson Desert | The `Crimson Desert` folder goes into `AR27\Games` |
| `9_AR27_Conan_Exiles_0.1.0.zip` | Conan Exiles | The `Conan Exiles` folder goes into `AR27\Games` |
| `10_AR27_The_Witcher_3_0.1.0.zip` | The Witcher 3 Remastered | The `The Witcher 3` folder goes into `AR27\Games` |
| `AR27 Witcher 3 Remastered Photo Mode.zip` | The one mod every Witcher 3 photo mode pack needs (the script), with its own manual inside. The release copy has no expressions; the copy AR27 builds in `My mods` when you save a pack does. | Unzip and follow its `README` |
| `11_AR27_Source_Code_0.1.0.zip` | The source code of everything above. Only for reading or building on AR27; to use it, take the zips above. | Unzip anywhere |

Each `.sha256` file lets you check that a download arrived complete.

SHA-256 of the 0.1.0 downloads:

```
14fc14f27761a940e2ff8784b6ffff4f44838e9b742f7e15a301d563a1b50363  1_AR27_Core_0.1.0.zip
f0348107597e345906c826eebbd480725c89e2fcc31c4140bab0d6a46ba1bc70  2_AR27_Skyrim_SE_0.1.0.zip
183c716e7c26bb9b63ba451bb5aa3b35aaec850920baf2cd51503585a6022051  3_AR27_Skyrim_SE_Plugin_Animation_Injector_0.1.0.zip
5a831789595e367f2ffe723fc253df92dcb39564d34a736c4f78f1b0f5421585  4_AR27_Skyrim_SE_Plugin_Beast_Form_0.1.0.zip
a6f9cda13e214404a97f530084acd483b38f3bea62597b30a00acb3003f3c51a  5_AR27_Skyrim_SE_Plugin_SexLab_0.1.0.zip
4c50ed09d960862e1d41224185a7d717f3d62745b1696bc318979695e4bd7b47  6_AR27_Cyberpunk_2077_0.1.0.zip
db867f60247fe20cf8283ec3f8656ff63863482d9deee7833337d1e96dfe0b62  7_AR27_Cyberpunk_2077_Plugin_NightCityNet_0.1.0.zip
29c3a7d92a2acd1518dfb2f516fd8f4f41353d6059a4e9415baa18ae4cf37c57  8_AR27_Crimson_Desert_0.1.0.zip
7ca8cf6870b66c0af9979b5d08a1dd6a259baa49dc7ffce480cc80d926be657d  9_AR27_Conan_Exiles_0.1.0.zip
1e4aa982a2aeebf32504923e4d6b4b570bbb424139ba35bbb5003de7d3ed784c  10_AR27_The_Witcher_3_0.1.0.zip
5a61cc598d192055f88b7cff4f717e7a96629865ad8ab77b0ba97e68fc4b03a3  AR27 Witcher 3 Remastered Photo Mode.zip
de2d39e8433c301244b3a35f846f89ae8f94ced93837515eedd19e881f2b81d2  11_AR27_Source_Code_0.1.0.zip
```

> **Don't download "Source code (zip)" on the release page.** GitHub adds that by itself, and it only holds this page, not the program. Use `11_AR27_Source_Code_0.1.0.zip` if you want the source.

### Install in short

1. **Unpack** `1_AR27_Core_0.1.0.zip` to a short folder, for example `D:\AR27`. Don't use OneDrive, Program Files or a deep folder: long paths break some files.
2. **Double-click `install.bat`** and leave the window open until it says DONE. The installer finds your graphics card and sets up Python, PyTorch and the AI models. Nothing is installed on the rest of your PC: no admin rights, no Python, no Git.
3. **The body tracker (SAM 3D Body)** is free, but Meta approves each person by hand on Hugging Face, which takes minutes to a day. The installer walks you through it and asks for a Hugging Face Read token. The token is used for that one download and is never saved.
4. **The transitions model (optional)** is about 9 GB. You can add it later by running `install.bat` again.
5. **Add your games**: unzip a game and drop its folder into `AR27\Games`. Plugins go into the game's `Plugins` folder.
6. **Start AR27** with the **AR27** shortcut.

`README_INSTALL.md` in the core zip goes through it step by step, including updates and what to do when something goes wrong. Each game has its own manual: `MANUAL.html` in the game's folder.

## System requirements

| | |
|---|---|
| **Windows** | 10 or 11, 64-bit |
| **NVIDIA** | An NVIDIA graphics card with a driver from 2025 or newer. At least 8 GB of graphics memory (VRAM); 12 GB or more is recommended. The installer sets up PyTorch with CUDA 12.8. |
| **AMD** | Radeon RX 9070, RX 9070 XT, RX 9060 XT, AI PRO R9700, RX 7900 XTX, PRO W7900 or RX 7700, on **Windows 11**, with AMD graphics driver 26.2.2 or newer. The installer sets up AMD's own PyTorch for Windows (ROCm 7.2.1). **New and not yet tested with AR27: AMD testers wanted.** MotionBricks transitions need NVIDIA, so they are skipped. |
| **Any other PC** | Any other AMD card, an AMD card on Windows 10, or no graphics card: AR27 installs for the processor. Everything works except tracking and MotionBricks: open scenes tracked on another PC, pose them in the Studio and save mods for every game. |
| **Disk space** | About 15 GB, or 30 GB with the optional transitions model |
| **Hugging Face** | A free account, for the body tracker |
| **Internet** | For the first install (about 9 GB of downloads, 18 GB more with the transitions model) |

On AMD cards the GPU and VRAM meters in the top bar show "not available". That is harmless.

## Good to know

- **Videos made by an AI video model:** ask for contrasting colours for each person, a good still camera angle, and as many arms and legs in sight as possible. Where two bodies with the same skin touch, the edge is hard to see; two very different colours show the tracker which is which. The colours don't reach the game.
- **Skyrim:** run Pandora after every change to your animations, then restart the game.
- **Devious Devices isn't supported** in the SexLab plugin. You're welcome to build it as a plugin of your own: see `README.md` in the SexLab plugin.
- **Cyberpunk's Replace tab** works in the game.
- Your antivirus may ask about new programs during the install. The install guide says what to do.

## Something wrong?

Post in the **SkyrimNet Discord** in the **Animation Revolution** section (I don't check GitHub Issues or anywhere else). Say which game, which tab, what you did and what AR27 said. If the install stopped, add `install_log.txt` from your AR27 folder. Look through it first, and remove anything you don't want to share.

## Credits

- **Dr Manfappen:** pointed us to NVIDIA's Kimodo and MotionBricks
- **Benji** ([Benji's AI Playground](https://www.youtube.com/@BenjisAIPlayground)): taught us local AI, ComfyUI and pipelines
- **Swagtea:** told us about toyxyz, whose motion capture work this version started from
- **Min (MinLL):** taught us A.I.
- **Testers:** tetherball88, nicklo8382-sys, JezebelGraves, MinLL, goncalo22, Riotguards
- **Built on:** Meta SAM 3D Body, SAM 3.1 and DINOv3, NVIDIA MotionBricks, Google MediaPipe, hkxc by SARDONYX
- **SexLab plugin, learned from:** SexLab Scene Builder and SexLab P+ by KrisV-777, BabyImpala, MissCorruption, daulvec, osmelmc and the SLP-Community, their wiki (also BepisThrone and krzpgithub), SexLab by Ashal, SL Animation Loader by orxx, FNIS by fore, the SLAL guide by Rydin, and Papyrus for Programmers by mrowrpurr
- **Cyberpunk 2077, learned from:** PinkyDude's pose mods, cp77modding's animation port tools and notes, Appearance Menu Mod by MaximiliumM and team, World Builder by keanuWheeze and team, Cyber Engine Tweaks by maximegmd and team, RED4ext by wopss, WolvenKit by its team, NightCityNet by blackpotoftea, Boneware by Mozz3d
- **Crimson Desert, learned from:** CD Animator by shin2344234, CDMW by Ratty123, lazorr410's archive notes, F.A.P.S by TASx69, and Definitive Mod Manager
- **Skyrim, learned from:** OStim by VersuchDrei and team, OSIS by jturnley, Pandora by Monitor221hz and team, Animation Injector by skypia0147-dev

Links and licences are in `CREDITS.md` in each game's and plugin's folder. None of their code is in AR27, except hkxc, which comes along unchanged.

**AR27 was designed by That Guy (Coronerra):** the original AR27, the first pipeline from a video to videogame animation.

## Licence

AR27 is free and open, under the [Apache License 2.0](LICENSE). Use it, change it, share it, build on it. If you share it or something built on it, keep the [NOTICE](NOTICE) file, put your own names first, and leave Coronerra at the bottom of the credits. **What you make with AR27 is yours and needs no credit.**

Meta's code and the AI models keep their makers' licences: Meta's SAM 3D Body and SAM 3.1 (SAM License), DINOv3 (DINOv3 License), Google's MediaPipe face tracking (Apache 2.0), NVIDIA's MotionBricks (code Apache 2.0, model NVIDIA Open Model Agreement). The models are downloaded from their makers during the install.
