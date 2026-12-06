T.OxReTromod

Runs Traveloptics 7.2.0 (Forge 1.20.1) on NeoForge 1.21.1.

T.OxReTromod is a compatibility layer, not a port and not a reupload. It contains no Traveloptics code, assets, or data. At launch it reads the Traveloptics jar already installed in your `mods/` folder and builds a 1.21.1 translation in `retromod-cache/`. The original jar is never modified and stays required.

 Required dependencies

Install all of these before launching. Traveloptics is not included in this download.

 Minecraft  1.21.1  
 L_Ender's Catacysm 1.21.1build.
 (T.O)Traveloptics  7.2.0-1.20.1 Forge,GTBC's SpellLib/API 1.21.1build.
 Alex's Caves  2.0.4, 1.21.1 NeoForge port by TysonTheEmber  Required. 
 Iron's Spellbooks  1.21.1 build  Required by Traveloptics. 
 Citadel  1.21.1 build  Required by Alex's Caves. 
 GeckoLib  1.21.1 build  Required by Traveloptics and L_Ender Catacysm.

⚠️ IMPORTANT: ONLY the Traveloptics jar should be 1.20.1! Every other dependency (Alex's Caves, Iron's Spells, etc.) MUST be for 1.21.1, or the game will crash on startup. This is because this framework is designed for the 1.21.1 environment while mapping the old T.O mod to it.

Traveloptics and Alex's Caves may have additional prerequisites. Install the versions their own project pages list.

 How it works

- At launch, the layer reads the Traveloptics jar from your own `mods/` folder.
- A bytecode translator rewrites its 1.20.1 references into the 1.21.1 API and writes the result to `retromod-cache/translated/`. Your original jar is never modified.
- A small compatibility addon rebuilds the 1.20 rendering and event paths that 1.21.1 removed, such as entity synched data, particle payloads, custom particle render types and the boss screen backdrops.
- Every install translates its own local copy. Nothing translated is downloaded, shipped, or shared with other players.

 Known limitations,some bugs remain

Electrical Glitch some content may not run.
- Explosion and implosion bursts are rebuilt and may look different from the original captured-scene shader.
- Other deep rendering effects may still differ from 1.20.1.
- Only the listed Traveloptics version has been tested, so other versions may not work.
If your game crashes upon entering the Primordial Caves, please check if you have the 'Aquamirae' mod installed. This mod may interrupt chunk generation in Alex's Caves, which could lead to crashes.
These are the currently known issues above, and I will provide relevant fixes in future updates.
 Credits

- Compatibility layer and packaging: MinHei
- Retromod engine: Bownlux (MIT)
- Traveloptics: GameTechBC
- Alex's Caves: AlexModGuy (original author), Noonyeyz (artist)
- Alex's Caves 1.21.1 NeoForge port: TysonTheEmber

This project does not include Traveloptics. Traveloptics remains the property of its author.

Compatibility bugs should be reported to MinHei in the comments of this project, not to the original authors. If the issue is in Traveloptics itself, report it on the original Traveloptics page.
